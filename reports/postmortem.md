# POST-MORTEM REPORT
## ProShop MERN – Nginx Upstream Connection Failure Under High Load

**Project:** ProShop MERN – Cloud Computing & SRE Capstone
**Incident date:** 14 December 2026
**Environment:** Docker Compose – WSL2 Ubuntu
**Severity:** SEV-2 (project-defined classification)
**Status:** Resolved in subsequent load test

---

## 1. Executive Summary

During a high-load test with 50 virtual users (VUs), the ProShop application experienced a significant number of HTTP 502 Bad Gateway responses.

The first test recorded a request failure rate of 49.04%. Nginx logs showed upstream connection errors, including `Address not available` while connecting to the Node.js backend.

The backend container remained running, and the observed CPU and memory usage did not indicate resource exhaustion.

The Nginx upstream configuration was subsequently updated to enable HTTP Keepalive connections.

In the next 50-VU test, the application recorded zero failed requests. This demonstrated a substantial improvement in observed reliability after the configuration change.

The comparison involved two separate test runs. Further repeated controlled testing would be required to establish Keepalive as the sole cause of the improvement.

## 2. Incident Impact

The incident affected application availability during high-concurrency testing.

| Metric | Before Optimization |
|---|---:|
| Virtual Users | 50 |
| Total Requests | 277,045 |
| Failed Requests | 49.04% |
| Successful Checks | 50.95% |
| Average Response Time | 43.67 ms |
| P95 Response Time | 91.36 ms |

Users would have experienced intermittent failed API requests and HTTP 502 responses under the tested load.

The incident was observed in the local test environment. No production customer impact is claimed.

## 3. Timeline

1. Initial application and monitoring stack was deployed using Docker Compose.
2. Normal load testing at 10 and 20 VUs completed successfully.
3. A high-load test was performed at 50 VUs.
4. HTTP 502 responses and upstream connection errors were observed in Nginx logs.
5. Backend container status, CPU and memory usage were checked.
6. Nginx upstream configuration was reviewed.
7. Keepalive was configured for the backend upstream.
8. Nginx configuration was validated and reloaded.
9. A subsequent 50-VU load test completed with zero failed requests.

## 4. Technical Investigation

### 4.1 Observed Error

Nginx logs contained errors similar to:

`connect() to 172.18.0.3:5000 failed (99: Address not available) while connecting to upstream`

This indicated that Nginx could not establish an upstream connection to the backend for some requests.

### 4.2 Infrastructure Checks

The backend container remained operational during the test.

Observed resource usage after testing:
- Backend CPU: approximately 0.43%.
- Backend memory: approximately 65.23 MiB.

These observations did not indicate CPU or memory exhaustion.

The host TCP ephemeral port range was also inspected. However, the available measurements did not establish definitive ephemeral-port exhaustion.

### 4.3 Root Cause Assessment

The immediate failure point was Nginx's connection to the backend upstream.

The `Address not available` error suggested a connection or local networking resource constraint under high connection churn.

The exact underlying kernel or Docker networking mechanism was not conclusively isolated.

Therefore, the incident's confirmed technical symptom is upstream connection failure under the tested load. The precise low-level root cause remains a hypothesis rather than a proven diagnosis.

## 5. Remediation

The Nginx upstream configuration was changed to enable Keepalive:

```nginx
upstream backend_upstream {
    server backend:5000;
    keepalive 32;
}
```

The proxy locations were configured to use HTTP/1.1 and clear the Connection header:

```nginx
proxy_http_version 1.1;
proxy_set_header Connection "";
```

The Nginx configuration was validated using:

```bash
docker compose exec frontend nginx -t
```

The configuration test succeeded, and Nginx was reloaded.

## 6. Post-Remediation Results

| Metric | Before | After |
|---|---:|---:|
| Virtual Users | 50 | 50 |
| Total Requests | 277,045 | 249,161 |
| Throughput | 923.48 req/s | 830.53 req/s |
| Average Response Time | 43.67 ms | 48.6 ms |
| P95 Response Time | 91.36 ms | 67.25 ms |
| Failed Requests | 49.04% | 0% |
| Checks Passed | 50.95% | 100% |

The subsequent test recorded:
- Zero failed requests.
- 100% successful checks.
- Lower P95 response time.
- No matching Nginx 502 or upstream connection errors in the checked log period.

The throughput figures should not be interpreted as a direct performance improvement because the two runs had different numbers of completed requests and different failure rates.

## 7. Lessons Learned

1. A running container does not guarantee that the application can handle high concurrency.
2. Reverse proxy connection management is important under high request volume.
3. Monitoring application resources and inspecting Nginx logs are both necessary during troubleshooting.
4. Load tests should be repeated under controlled and comparable conditions.
5. A remediation should be validated through post-change testing rather than assumed successful.

## 8. Preventive Actions

| Action | Priority | Status |
|---|---|---|
| Enable Nginx upstream Keepalive | High | Completed |
| Validate Nginx configuration before reload | High | Completed |
| Monitor HTTP 5xx responses | High | Partially completed |
| Monitor backend CPU and memory | Medium | Completed |
| Repeat controlled 50-VU tests | High | Recommended |
| Configure public HTTPS on AWS EC2 | High | Pending |
| Restrict external access using AWS Security Groups | High | Pending |

## 9. Final Conclusion

The incident exposed an upstream connectivity problem during high-concurrency testing.

Nginx Keepalive was introduced as a remediation. The subsequent load test recorded zero failed requests, compared with a 49.04% failure rate in the initial test.

The remediation produced a positive observed result, although further repeated testing is needed to establish causality conclusively.

The incident demonstrates the importance of observability, log analysis, reverse proxy tuning, load testing and post-incident validation in SRE operations.
