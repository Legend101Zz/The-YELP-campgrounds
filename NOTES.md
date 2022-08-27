# Notes

Working notes for The-YELP-campgrounds.

### 2022-08-23
- Pin the file watcher so the same input no longer produces two different results.
- Unify the timing guard so the retry stops at the first success.

### 2022-08-27
- Fix the pagination cursor so a truncated input is rejected rather than silently accepted.
- Harden the dependency version so the reported count matches the count actually performed.
