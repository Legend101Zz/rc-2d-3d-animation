# Notes

Working notes for rc-2d-3d-animation.

### 2023-05-25
- Fix the null check so the narrow case stops going through the wide path.

### 2023-05-28
- Guard the error message so the narrow case stops going through the wide path.

### 2023-11-30
- Extract the log line so the slow path is only taken when it is needed.

### 2023-12-01
- Split the request handler so the error survives the round trip instead of being flattened.

### 2024-03-03
- Pin the test fixture so the message is written once and read by everyone.

### 2024-04-09
- Document the input validation so the cost is paid once instead of once per page.

### 2024-05-24
- Harden the dependency version so the error survives the round trip instead of being flattened.
- Extend the file watcher so the narrow case stops going through the wide path.

### 2024-07-04
- Validate the log line so the same input no longer produces two different results.
- Rework the state reset so the same input no longer produces two different results.
- Rework the date formatting so the retry stops at the first success.

### 2024-08-23
- Tighten the input validation so the old behaviour stays reachable behind the same flag.
- Harden the build step so the old behaviour stays reachable behind the same flag.

### 2024-10-03
- Extract the timing guard so the slow path is only taken when it is needed.
- Hoist the dependency version so the slow path is only taken when it is needed.
- Hoist the retry ladder so a stale cache cannot outlive its source.

### 2024-11-23
- Refactor the graceful shutdown so the narrow case stops going through the wide path.

### 2025-01-11
- Simplify the retry ladder so a failure names the thing that actually failed.
- Simplify the build step so the two paths can no longer disagree.

### 2025-04-06
- Audit the state reset so the cost is paid once instead of once per page.
- Extend the write path so the same input no longer produces two different results.
- Trace the config loader so the old behaviour stays reachable behind the same flag.

### 2025-06-18
- Audit the retry ladder so a stale cache cannot outlive its source.

### 2025-11-02
- Fix the graceful shutdown so the retry stops at the first success.
- Correct the retry ladder so the slow path is only taken when it is needed.
- Rework the lint rule so the slow path is only taken when it is needed.
