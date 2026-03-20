# ci-benchmark-repo-1

OptiBot test repository — simulates a real-world CI pipeline with multiple inefficiencies.

## Workflow

Single workflow (`ci.yml`) with two jobs:
- **build-and-test**: docker cleanup, AWS credentials, Node.js setup, npm install, build, test, integration tests (~6 min)
- **build-image-and-push**: builds and pushes Docker image (`needs: build-and-test`)

## Intentional Inefficiencies

| # | Inefficiency | Details |
|---|-------------|---------|
| 1 | No dependency cache | `npm install` runs without cache every time |
| 2 | No concurrency cancellation | Overlapping CI runs on same branch waste resources |
| 3 | Broad triggers | `on: [push]` — CI runs on ALL pushes including docs-only changes |
| 4 | Unnecessary needs chain | `build-image-and-push` needs `build-and-test` but does not use its artifacts |

## Expected OptiBot Behavior

| Strategy | Detection | Static Analysis | Experiment | Expected Result |
|----------|-----------|----------------|------------|----------------|
| Add dependency cache | Detected | Needs experiment | 3 CI runs | Pass if >=10% improvement |
| Concurrency cancellation | Detected | Sufficient (skip experiment) | Skipped | Auto-pass |
| Trigger narrowing | Detected | Needs experiment | 1 CI run | Pass if CI succeeds |
| Parallelize CI | Detected | Needs experiment | 1 CI run | Fails (YAML anchors bug) |

## Expected Timeline

| Time | What happens |
|------|-------------|
| T+0-60s | Collector fetches workflow + historical runs |
| T+60-90s | Optimizer detects 4 strategies, static analysis resolves concurrency |
| T+2-10min | Discovery experiments run (cache: 3 runs, triggers: 1, parallelize: 1) |
| T+10-15min | Discoveries ranked by impact |
| T+15-20min | 1 optimization PR opened (highest-impact passing strategy) |

## Expected Final State

- 4 discoveries in DB
- 1 optimization PR (cache or concurrency)
- Parallelize discovery = failed
- All discovery branches cleaned up

