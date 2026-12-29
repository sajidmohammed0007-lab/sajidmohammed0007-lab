# Sajid Mohammed

**Backend development · Cloud infrastructure · London, UK**

I study Computer Science and AI at Queen Mary University of London. I build Python APIs with FastAPI and PostgreSQL and use Docker and Terraform to explore how they run on Azure. I’m especially interested in how you tell whether a service has actually recovered.

## Selected projects

| Project | What to try | Engineering notes |
| --- | --- | --- |
| **[Azure Container Apps Terraform Lab](https://github.com/sajidmohammed0007-lab/azure-container-apps-terraform-lab)** | Break readiness, then restore it with the same image. Compare a healthy replica with an internal HTTPS route returning 404. | [Routing investigation](https://github.com/sajidmohammed0007-lab/azure-container-apps-terraform-lab/blob/main/docs/connectivity.md) · [Incident report](https://github.com/sajidmohammed0007-lab/azure-container-apps-terraform-lab/blob/main/docs/incident-report.md) |
| **[Cutroom](https://github.com/sajidmohammed0007-lab/cutroom)** | Interrupt a video export after the file is written. Restart the worker and see how it verifies the approved clip without rendering it twice. | [Crash recovery](https://github.com/sajidmohammed0007-lab/cutroom/blob/main/docs/verification.md#reproduce-both-crashes) · [State machine](https://github.com/sajidmohammed0007-lab/cutroom/blob/main/docs/architecture.md) |
| **[Part Bench](https://github.com/sajidmohammed0007-lab/part-bench)** | Fix three PC component conflicts in two changes. Then select a stale price and see why the build still fits but the total disappears. | [API design](https://github.com/sajidmohammed0007-lab/part-bench/blob/main/docs/architecture.md) · [144 configurations](https://github.com/sajidmohammed0007-lab/part-bench/blob/main/docs/verification.md) |
| **[Paperfield Studio](https://github.com/sajidmohammed0007-lab/paperfield-studio)** | Change the delivery zone at checkout, then submit the same basket twice. The server rechecks the quote and returns one mock confirmation. | [Checkout rules](https://github.com/sajidmohammed0007-lab/paperfield-studio/blob/main/docs/architecture.md) · [Browser tests](https://github.com/sajidmohammed0007-lab/paperfield-studio/blob/main/docs/verification.md) |

These are runnable demonstrations based on problems from my projects. They use synthetic data and media. Each repository documents the design decisions, test results and how I used Codex.

## Azure lab findings

The API returned 200 on loopback while a second container received 404 over HTTPS. After the environment was rebuilt with an explicit workload profile, both endpoints returned 200 from the second container. Public ingress stayed disabled.

I checked the student subscription, regional policy and quotas, and set the budget and cleanup window. Codex automated the two deployments, diagnostic checks and teardown. [Deployment evidence](https://github.com/sajidmohammed0007-lab/azure-container-apps-terraform-lab/blob/main/docs/evidence-log.md) · [Run the lab locally](https://github.com/sajidmohammed0007-lab/azure-container-apps-terraform-lab)

**Microsoft certifications** · Azure Administrator Associate (AZ-104) · Azure Fundamentals (AZ-900)
