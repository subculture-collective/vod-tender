# CI configuration

`.github/workflows/pr-ci.yml` is the only CI workflow; [CI-CD.md](./CI-CD.md) lists its jobs. The backend job runs the race and coverage suite once and reports coverage without enforcing a threshold. Frontend tests, browser end-to-end tests, database migration tests, the private Compose integration and the multi-architecture image builds are separate jobs, and `CI gate` requires all of them.

PostgreSQL containers include run, attempt and job in their names and an ownership label. Containerized jobs share only their own network namespace; host jobs use ephemeral loopback ports. Cleanup refuses containers without the matching ownership label. Compose integration renders a private stack with generated names, private networks and volumes, and no published ports. Smoke requests run inside that network. The retained-data backup service is excluded from disposable integration.

No workflow deploys. The staging and production placeholders, which only failed on purpose, have been removed.
