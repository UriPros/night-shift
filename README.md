# Night Shift

Individual project for the AI Infrastructure & Security course at La Salle URL (2026–2027).
Statement: [`project_statement.pdf`](project_statement.pdf).

Factory teams send batches of vibration readings at the end of the night shift, at 06:00.
A morning reviewer needs a report with the alerts by 08:00, and an auditor needs to check
later who signed what. Night Shift is the design of the system that does this, and a lab
where I built part of the same ideas on my laptop.

![Topology](phase-1/diagrams/3.3-topology.png)

## Phase 1: design report

[`phase-1/report.md`](phase-1/report.md) · checkpoint: [`phase-1/checkpoint.md`](phase-1/checkpoint.md)

- What a valid batch is, what a complete report is, and how long each piece of data is kept.
- Who can do what: operator, reviewer and auditor, with one justified denial.
- The architecture on Kubernetes (k3s): API, PostgreSQL, MinIO, RabbitMQ, Keycloak and the worker as a Kubernetes Job.
- The same system on AWS: EKS, RDS, Amazon MQ, S3 and Cognito, inside a VPC.
- How the infrastructure changes from 1 batch to millions.
- An acceptance plan: batch results, recovery, and access and audit.

The diagrams are in [`phase-1/diagrams/`](phase-1/diagrams/), as draw.io files and PNG.

## Phase 2: the private museum catalogue lab

[`phase-2/starter/EVIDENCE.md`](phase-2/starter/EVIDENCE.md)

A hands-on lab on my laptop:

1. Start Floci (local AWS) and a local EKS cluster, and connect AWS CLI and kubectl.
2. Run an Nginx catalogue as a Deployment behind an internal Service.
3. Put a sign-in gate in front of it with Cognito and oauth2-proxy.
4. Publish a new edition of the catalogue and roll it back.
5. Clean everything up.

The secrets and IDs of each run live in `.lab/`, which is not in Git.

## Repository structure

```
phase-1/               design report, checkpoint, diagrams and synthetic data
phase-2/starter/       completed lab templates and evidence
project_statement.pdf  assignment statement
```

Submitted commit: `3c7da4c`

## AI use (AIAS Level 3)

I used Claude. I took the decisions, Claude wrote the text and the diagrams from them, and I
reviewed and checked everything ([section 6 of the report](phase-1/report.md#6-ai-use-declaration-aias-level-3)).
In Phase 2 I ran the lab myself: Claude explained the steps, helped me with the errors and wrote
the evidence text from my answers, and I checked that everything was correct
([section 5 of EVIDENCE.md](phase-2/starter/EVIDENCE.md#5-clean-up-and-submit)).
