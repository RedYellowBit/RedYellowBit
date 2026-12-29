# Hi, I'm Bhagya

I build AI tools and backend systems. I like working on the parts that determine whether a result is trustworthy. What happens when a worker stops mid-task? Can a retry charge someone twice? How well do a model's probabilities match observed outcomes?

## AI systems

- **[ProofOfWork](https://github.com/RedYellowBit/proof-of-work)** turns a job brief into a small JavaScript prototype. SQLite checkpoints restore completed steps. If a crash leaves a provider call unresolved, the worker waits for a manual check.
- **[Twiggy Genie](https://github.com/RedYellowBit/twiggy-genie)** uses MCP tools to search menus and manage a simulated cart. The checkout flow requires explicit confirmation and rechecks the cart before placing an order.
- **[Email-Triage](https://github.com/RedYellowBit/Email-Triage)** evaluates decisions across five synthetic inbox scenarios. SQLite keeps episode state consistent across local workers. The evaluator separates invalid decisions from provider failures.

## Backend, machine learning and browser engineering

- **[PayVault](https://github.com/RedYellowBit/PayVault)** is a **source-only** Spring Boot wallet simulation. The hosted demo is unavailable. A local integration test uses five services and PostgreSQL to verify transfer retries, authorization and final balances.
- **[SmartRisk Pro](https://github.com/RedYellowBit/SmartRisk_Pro)** compares default predictions on a public credit dataset. The evaluation reports recall, calibration and sensitivity to groups of repayment features.
- **[BloopWorld](https://github.com/RedYellowBit/bloopworld)** offers 31 tools through a browser interface. PDF processing runs locally, with cancellation and worker cleanup.
