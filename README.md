# Sajid Mohammed

**Backend development · Cloud infrastructure · London, UK**

I study Computer Science and AI at Queen Mary University of London. I work with Python, FastAPI and PostgreSQL, and I’m especially interested in how systems recover when a job crashes, a price goes missing or a customer clicks twice.

## Selected projects

| Project | What to try | Engineering notes |
| --- | --- | --- |
| **[Cutroom](https://github.com/sajidmohammed0007-lab/cutroom)** | Interrupt a video export after the file is written. Restart the worker and see how it verifies the approved clip without rendering it twice. | [Crash recovery](https://github.com/sajidmohammed0007-lab/cutroom/blob/main/docs/verification.md#reproduce-both-crashes) · [State machine](https://github.com/sajidmohammed0007-lab/cutroom/blob/main/docs/architecture.md) |
| **[Part Bench](https://github.com/sajidmohammed0007-lab/part-bench)** | Fix three PC component conflicts in two changes. Then select a stale price and see why the build still fits but the total disappears. | [API design](https://github.com/sajidmohammed0007-lab/part-bench/blob/main/docs/architecture.md) · [144 configurations](https://github.com/sajidmohammed0007-lab/part-bench/blob/main/docs/verification.md) |
| **[Paperfield Studio](https://github.com/sajidmohammed0007-lab/paperfield-studio)** | Change the delivery zone at checkout, then submit the same basket twice. The server rechecks the quote and returns one mock confirmation. | [Checkout rules](https://github.com/sajidmohammed0007-lab/paperfield-studio/blob/main/docs/architecture.md) · [Browser tests](https://github.com/sajidmohammed0007-lab/paperfield-studio/blob/main/docs/verification.md) |

These are runnable demonstrations based on problems from my projects. They use synthetic data and media. Each repository documents the design decisions, test results and how I used Codex.

## Current work

I’m preparing a FastAPI service for **Azure Container Apps** using Docker and Terraform. The local exercise takes the service from healthy to unavailable and back again while the version stays the same. The next step is to diagnose that failure in an Azure sandbox.

**Microsoft certifications** · Azure Administrator Associate (AZ-104) · Azure Fundamentals (AZ-900)
