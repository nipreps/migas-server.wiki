Migas includes a [sliding window rate limiter](https://www.codementor.io/@arpitbhayani/system-design-sliding-window-based-rate-limiter-157x7sburi) to avoid excessive pings from the same host. To control the upper threshold for this, refer to the table below:


| Description | Environmental Variable |  Default |
| ---- | ---- | ---- |
| Size of window to track responses (in seconds) | `MIGAS_REQUEST_WINDOW` | 60 |
| Maximum number of requests allowed per window | `MIGAS_MAX_REQUESTS_PER_WINDOW` | 5 |
| Maximum size of request body | `MIGAS_MAX_REQUEST_SIZE` | 2500 |
| Disable rate limiting | `MIGAS_BYPASS_RATE_LIMIT` | 0 |
