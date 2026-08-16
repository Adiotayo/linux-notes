## Scenario 1 – Website Not Loading

Symptoms

Users cannot access:

https://example.com

### Investigation

1. Verify DNS

```bash
ping example.com

verify HTTP response
curl -I https://example.com
verify listening ports 
ss -tuln

- DNS failure
- Web server stopped
- Firewall blocking traffic
- Application crash

Resolution

Restart the service after identifying the root cause.

Symptoms

ssh ubuntu@server

Connection refused

Investigation

- Is SSH running?
- Is port 22 open?
- Is the Security Group allowing SSH?

## Scenario 3 – AuctionHub API Returning 502 Bad Gateway

AuctionHub API returned 502 Bad Gateway.

Investigation

docker ps

docker logs

curl localhost:8080

Root cause

Application container stopped responding.

Resolution

Restarted the container after fixing the application configuration.

## Summary

Linux networking is one of the most valuable skills for DevOps engineers because almost every production outage involves networking in some way.

By understanding DNS resolution, ports, routing, SSH connectivity, HTTP responses, and container networking, engineers can diagnose incidents quickly and reduce downtime.

The troubleshooting workflows documented here are based on real operational practices used across Linux servers, Docker containers, Kubernetes clusters, and AWS cloud environments.