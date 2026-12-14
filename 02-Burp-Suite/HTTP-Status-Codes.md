# HTTP Status Code Analysis Using Burp Suite

## 1. Objective
To understand and analyze HTTP response status codes using Burp Suite Community Edition.

## 2. Lab Environment
- Operating System: Kali Linux
- Tool: Burp Suite Community Edition
- Testing Service: httpbin.org
- Browser: Mozilla Firefox
- Technique: HTTP request interception and Repeater testing

## 3. Practical Tests

| HTTP Status | Meaning | Observation |
|---|---|---|
| 200 | OK | Request processed successfully |
| 403 | Forbidden | Server refused the request |
| 404 | Not Found | Requested resource was not found |
| 500 | Internal Server Error | Server encountered an unexpected error |

## 4. Methodology
1. Configured Firefox to use the Burp Suite proxy.
2. Captured HTTP requests using Proxy.
3. Sent requests to Repeater.
4. Tested HTTP status endpoints on httpbin.org.
5. Inspected response status lines and headers.
6. Compared the results.

## 5. Key Learning
- Understanding HTTP request and response structures.
- Identifying HTTP response status codes.
- Using Burp Repeater for manual request testing.
- Understanding how HTTP errors can support SOC investigations.

## 6. SOC Relevance
SOC analysts can use HTTP status codes alongside web-server logs, source IP addresses, timestamps and request patterns to investigate suspicious web activity.

## 7. Conclusion
Successfully performed practical HTTP response analysis using Burp Suite Community Edition.

**Note:** This was a controlled learning exercise using a public HTTP testing service. It was not a penetration test or vulnerability assessment.
