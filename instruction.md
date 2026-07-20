Hi, please read the access log that is present at /app/access.log.
Then I would like you to create a JSON file at /app/report.json that satisfies all of the following:

1. Include a field named "total_requests" containing the total number of requests in the log.
2. Include a field named "unique_ips" containing the number of unique client IP addresses.
3. Include a field named "top_path" containing the request path that appears most frequently in the log.