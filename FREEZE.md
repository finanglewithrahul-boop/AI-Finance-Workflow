# Freeze record
Prompt file: prompt/annual-report-qa-v1.0-frozen.txt
Equivalent to internal version v6.4.
SHA-256: 82c615fb5da8ffa686e2b63db45234bf235ddd6a70dea7a9b78c7632dd5b190c
Date frozen: 2026-12-19

Rules after freeze
1. This file is never edited. A change means a new file (v1.1) and a new test run.
2. The out-of-sample test uses this exact file, the same questions and the same scoring.
3. Failures found in testing go into the log and the backlog, not into this file.
4. To check the file is unchanged: run `sha256sum prompt/annual-report-qa-v1.0-frozen.txt` and compare.
