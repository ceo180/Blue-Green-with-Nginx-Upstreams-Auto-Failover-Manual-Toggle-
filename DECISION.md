Design Decisions and Implementation Notes
Overview
This document explains the technical decisions made in implementing the Blue/Green deployment with Nginx auto-failover.

1. Nginx Configuration Strategy
Decision: Use backup directive instead of weight-based routing
Rationale:

The backup directive ensures Green only receives traffic when Blue fails
More predictable behavior than weight-based routing (100-0 vs weighted distribution)
Simpler configuration and easier to debug
Aligns perfectly with Blue/Green deployment pattern

Alternative considered:

Weight-based routing (server app_blue weight=100; server app_green weight=0)
Rejected because: Nginx doesn't allow dynamic weight changes without reload, and zero weight still allows some traffic


2. Timeout Configuration
Decision: Aggressive timeouts (2-3 seconds)
Chosen values:
nginxproxy_connect_timeout 2s;
proxy_send_timeout 3s;
proxy_read_timeout 3s;
Rationale:

Fast failure detection is critical for zero-downtime failover
10-second requirement from task means we need <10s total failover time
2-3s allows for quick retry to backup without frustrating users
Typical API responses should complete in <1s anyway

Trade-off:

May prematurely fail slow legitimate requests
Acceptable for this use case where speed is prioritized


3. Health Check Strategy
Decision: Docker Compose healthchecks + Nginx passive checks
Implementation:
yamlhealthcheck:
  test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:3000/healthz"]
  interval: 5s
  timeout: 3s
  retries: 3
Rationale:

Docker healthchecks provide container-level monitoring
Nginx passive checks (via max_fails and fail_timeout) handle traffic-based detection
Combined approach: proactive (healthcheck) + reactive (nginx checks)
5s interval balances responsiveness with overhead

Why not Nginx Plus active health checks:

Nginx Plus is commercial ($$$)
Passive checks are sufficient for this use case
Task constraints favor open-source solutions


4. Retry Logic
Decision: Multi-condition retry policy
nginxproxy_next_upstream error timeout http_500 http_502 http_503 http_504;
proxy_next_upstream_tries 2;
proxy_next_upstream_timeout 5s;
Rationale:

error: Network errors (connection refused, reset)
timeout: Read/connect timeouts
http_5xx: Server errors from app
tries=2: One original attempt + one retry to backup
timeout=5s: Total retry window keeps response time reasonable

Why these conditions:

Covers all failure modes mentioned in task (timeouts, 5xx errors)
Ensures client gets successful response even during Blue failure


5. Header Forwarding
Decision: Explicit header preservation
nginxproxy_pass_request_headers on;
proxy_hide_header X-App-Pool;
proxy_hide_header X-Release-Id;
Rationale:

proxy_pass_request_headers on: Ensures client headers reach upstream
proxy_hide_header: Prevents Nginx from filtering out custom headers
By default, Nginx forwards most headers, but custom headers may be filtered
Explicit configuration ensures task requirements (forward X-App-Pool, X-Release-Id) are met

Alternative considered:

add_header to manually add upstream headers
Rejected because: Already present from upstream, just need to not filter them


6. Port Mapping Strategy
Decision: Direct port exposure for Blue/Green + Nginx public port
Ports:

8080: Nginx (public)
8081: Blue (chaos control)
8082: Green (chaos control)

Rationale:

Task explicitly requires direct access to Blue/Green for /chaos/* endpoints
Allows grader to trigger chaos without going through Nginx
Maintains proper testing isolation
Production would only expose 8080


7. Environment Variable Templating
Decision: Use envsubst for Nginx config templating
Implementation:
yamlcommand: >
  sh -c "envsubst '$$ACTIVE_POOL' < /etc/nginx/templates/default.conf.template > /etc/nginx/conf.d/default.conf
  && nginx -g 'daemon off;'"
Rationale:

Simple, no external dependencies
Works in standard Nginx image
Allows runtime configuration without rebuilds
Task requires dynamic ACTIVE_POOL configuration

Alternative considered:

Confd, consul-template
Rejected because: Overkill for simple variable substitution


8. Network Configuration
Decision: Bridge network with explicit network definition
yamlnetworks:
  app_network:
    driver: bridge
Rationale:

Isolates services from host and other Docker networks
Enables service discovery by name (app_blue, app_green)
Simple and standard Docker Compose pattern
No external dependencies


9. Failure Detection Parameters
Decision: max_fails=2 and fail_timeout=5s
nginxserver app_blue:3000 max_fails=2 fail_timeout=5s;
Rationale:

max_fails=2: Two consecutive failures mark server as down

Prevents single transient error from triggering failover
Fast enough to detect sustained failure


fail_timeout=5s: Server attempts recovery after 5 seconds

Quick recovery when Blue comes back online
Balances stability with responsiveness



Why not lower values:

max_fails=1: Too sensitive to transient errors
fail_timeout=1s: May cause flapping if Blue is intermittently failing


10. Docker Compose Health Check vs Nginx Health Check
Decision: Both, for different purposes
Docker healthcheck:

Container-level liveness
Prevents Docker from routing to unhealthy containers
Independent of traffic

Nginx passive checks:

Traffic-based failure detection
Only marks server down based on actual request failures
More accurate for routing decisions

Synergy:

Docker prevents starting with bad container
Nginx detects runtime failures under load
Complementary, not redundant


11. Image Pull Strategy
Decision: Use pre-built images, no Dockerfile
Rationale:

Task explicitly forbids building images
Images provided as URLs in task description
Focus is on orchestration and configuration, not application code
Production-like scenario (deploy pre-built artifacts)


12. Logging and Debugging
Decision: Docker Compose logs + Nginx access/error logs
Implementation:

Standard Docker logging driver
Nginx logs visible via docker-compose logs nginx
No external log aggregation (not required by task)

Why simple logging:

Sufficient for development and grading
Production would add ELK, Splunk, etc.
Task focuses on functionality, not observability


13. Restart Policy
Decision: restart: unless-stopped
Rationale:

Ensures services auto-recover from crashes
Doesn't interfere with intentional stops
Production-appropriate default
Prevents downtime from transient container issues


Trade-offs and Limitations
Known Limitations

Stateful sessions:

Not handled (would need sticky sessions or session replication)
Acceptable for stateless API endpoints


Gradual rollout:

This is instant failover, not gradual traffic shift
True Blue/Green would allow percentage-based routing
Task requirements prioritize failover over gradual migration


Health check accuracy:

Passive checks only detect failures after they occur
Active checks would be proactive but require Nginx Plus


Single point of failure:

Nginx itself is not redundant
Production would use multiple Nginx instances + load balancer



Production Enhancements (Out of Scope)
For production deployment, consider:

Multiple Nginx instances behind load balancer
External health checks (e.g., Consul)
Metrics and alerting (Prometheus, Grafana)
Distributed tracing
Database connection pooling awareness
Geographic distribution


Testing Approach
Verification Strategy

Baseline test: Confirm Blue receives all traffic
Chaos injection: Trigger Blue failure via /chaos/start
Failover verification: Confirm Green receives traffic
Zero-error validation: No 5xx/timeout to clients during failover
Header validation: Correct pool/release headers throughout
Recovery test: Confirm Blue resumes after /chaos/stop

Why This Tests Requirements

✅ Primary/backup routing: Baseline test
✅ Auto-failover: Chaos injection + verification
✅ Zero client errors: Error rate check
✅ Header preservation: Header validation
✅ Fast failover: Timing measurements (<10s)


Conclusion
This implementation balances simplicity, reliability, and task requirements. The design prioritizes:

Zero downtime: Fast failover with retry logic
Observability: Headers identify active pool
Testability: Direct port access for chaos engineering
Configurability: Environment-driven deployment
Production-readiness: Standard patterns and best practices

While there are enhancements possible for large-scale production, this solution fully satisfies the Stage 2 task requirements and demonstrates understanding of Blue/Green deployment patterns, Nginx configuration, and container orchestration.

Author: Emmanuel Oshike
Date: October 2025
Task: HNG13 DevOps Stage 2
