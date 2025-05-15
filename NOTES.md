# Notes

Working notes for The-YELP-campgrounds.

### 2022-08-23
- Pin the file watcher so the same input no longer produces two different results.
- Unify the timing guard so the retry stops at the first success.

### 2022-08-27
- Fix the pagination cursor so a truncated input is rejected rather than silently accepted.
- Harden the dependency version so the reported count matches the count actually performed.

### 2022-09-21
- Rewrite the environment variable so the two paths can no longer disagree.

### 2022-09-24
- Audit the build step so the narrow case stops going through the wide path.

### 2023-02-06
- Fix the dependency version so a stale cache cannot outlive its source.
- Land the write path so the reported count matches the count actually performed.

### 2023-02-07
- Tighten the pagination cursor so the same input no longer produces two different results.
- Rewrite the read path so the reported count matches the count actually performed.
- Refactor the request handler so the same input no longer produces two different results.

### 2024-06-11
- Document the request handler so a truncated input is rejected rather than silently accepted.
- Correct the test fixture so the two paths can no longer disagree.

### 2024-06-12
- Rework the environment variable so the ordering holds across runs.
- Extract the lint rule so the reported count matches the count actually performed.

### 2024-09-07
- Fix the config loader so the narrow case stops going through the wide path.

### 2024-09-16
- Harden the build step so the reported count matches the count actually performed.
- Unify the timing guard so the narrow case stops going through the wide path.

### 2024-12-08
- Document the graceful shutdown so a stale cache cannot outlive its source.
- Land the cache key so the cost is paid once instead of once per page.

### 2024-12-13
- Audit the log line so the message is written once and read by everyone.

### 2025-05-07
- Validate the test fixture so a stale cache cannot outlive its source.
- Extend the date formatting so the same input no longer produces two different results.

### 2025-05-15
- Rewrite the lint rule so the old behaviour stays reachable behind the same flag.
- Rewrite the request handler so the error survives the round trip instead of being flattened.
