# Night Shift — Design report and acceptance plan

Course: AI Infrastructure & Security (2026–2027) · Individual project
Revision described: _commit hash, filled in at submission_

---

## 1. Objective, scope and assumptions

### 1.1 Who needs the report and by when

The report is for the morning reviewer. The reviewer reads the alerts and signs off the report at the start of the day shift.

The teams send their batches at the end of the night shift, at 06:00. The reviewer needs the reports at 08:00. I chose 06:00 because factories that work 24 hours usually have three shifts of 8 hours, and the night shift ends at 06:00. I chose 08:00 because the reviewer is a supervisor who works office hours, and office hours usually start at 08:00.

This gives the system a window of 2 hours. Processing 100 batches of 1,000 readings with a threshold rule takes much less than that, so most of the window is margin for failures. If the worker stops before 06:00, the night operator retries the batch. If it stops after 06:00, the night shift has already finished, so the day-shift operator of the same team takes over and retries it. Both have the operator role for that team, so there is always someone who can retry before 08:00.

### 1.2 Valid batch and complete result

A batch is valid when it has a `team_id` and a `batch_id`, and at least one reading. Each reading needs a `reading_id` that is unique inside the batch, and a `vibration_mm_s` that is a number of 0 or more.

A batch with no readings is rejected. A report with 0 alerts would look like a shift with no problems, but in that case nothing was measured, and the reviewer could sign it without knowing that.

The value of `vibration_mm_s` has to be a JSON number. Text is rejected, even when it looks like a number, like `"8.1"`. The statement asks for a numeric value, and accepting text means the worker has to guess. With `"8,1"` the worker could read 81 or 8.1, and one wrong guess can hide an alert from the reviewer.

Fields that the system does not expect, like a `temperature` inside a reading, are ignored when the batch is processed. The original batch is still stored exactly as it arrived, so the extra field is not lost.

The worker validates the whole batch before it applies the rule. If one reading is not valid, the whole batch is rejected. The operator gets a diagnostic that says which reading failed and why, for example `reading r7: vibration_mm_s must be a number`. No report is created for a rejected batch. A partial report would look correct, but some readings would be missing from it.

A result is complete when the report has the team, the batch, the rule version, the artifact version, the count of normal readings, the count of alert readings and the IDs of the alert readings. For the example in the statement, the report for `team-1` and `shift-01` looks like this:

```json
{
  "team_id": "team-1",
  "batch_id": "shift-01",
  "rule_version": "v1",
  "artifact_version": "worker:1.0",
  "normal_count": 1,
  "alert_count": 2,
  "alert_ids": ["r2", "r3"]
}
```

An operator can check it by hand. r1 is 7.9, so it is normal. r2 is 8.0 and r3 is 8.1, so both are alerts. The report only becomes visible when all of it is stored. The reviewer never sees half of a report.

### 1.3 Retention

The system stores four things. The original batch is the raw JSON as it arrived from the team. The report is the result of the processing. The acknowledgement is the sign-off of the reviewer. The audit events are the history of everything that happened, including rejected and denied attempts.

The original batch and the report are kept for 6 months. A dispute about a sign-off usually appears in the days or weeks after it, so 6 months leaves a lot of margin. The original batch is kept as long as the report because the auditor needs the original evidence to check that the report was correct. If the original batch was deleted first, the auditor would have the report but no way to check it.

The acknowledgement is kept as long as the report it belongs to, 6 months. An acknowledgement without its report does not mean anything.

The audit events are kept for 1 year. They have to stay longer than the reports. If the audit events were deleted before the report, the auditor would see that a report was signed, but not who did it, when, or what happened before. Audit events are small, because they do not contain readings, credentials or tokens.

After these periods the data is deleted.

### 1.4 What would run locally and what would be checked on AWS

The whole system would run locally on Kubernetes, using k3s on my laptop. k3s is a small version of Kubernetes made to run on a single computer. The API, the database, the object storage, the queue and the sign-in service would run as pods inside the cluster. The worker would run as a Kubernetes Job.

I chose Kubernetes instead of Docker Compose because of the worker. With Compose, if the worker stops, nothing starts it again. A Kubernetes Job creates a new pod when the previous one fails, until it reaches its retry limit. This is the behaviour the night operator needs when the worker stops overnight. It is also the same local setup as the Phase 2 lab, so I will see it working.

On AWS I would compare one operation: storing the original batch and reading it back. Locally the batch would be stored in MinIO, and on AWS it would be stored in Amazon S3. MinIO and S3 understand the same requests, so the same code works with both and the comparison is fair. For the same batch, I would check that the file read back is identical to the file stored, by comparing a SHA-256 checksum, and I would note how long each store takes. This operation matters because the auditor needs the original evidence intact.

The rest of the AWS design is in section 3.5.

### 1.5 Who operates each part

I am the platform team, so I operate all the internal parts: the Kubernetes cluster, the database, the object storage, the queue and the sign-in service (Keycloak). Operating means keeping each part running, updating it, making backups and fixing it when it fails. I also deploy new versions of the worker, for example from `worker:1.0` to `worker:1.1`.

The platform team is also the only one that creates user accounts and gives each user a role and a team. Nobody can register on their own. If an operator could create their own account, they could pick another team and send batches for that team, and the permissions would not protect anything.

The operators, the reviewers and the auditors do not operate anything. They only use the API, each one with their own permissions. They never connect directly to the database or the object storage.

If the system ran on AWS, I would use managed services like S3, which means AWS keeps them running for me. AWS would take care of the parts underneath, like the physical machines behind S3 or the hardware of the database. I would still be responsible for the configuration, for who has access and for the data. AWS runs the service, but the correct result, the access rules and the recovery are still my job.

### 1.6 Assumptions

These are things I take as given to make the design. If one of them changed, part of the design would have to change too.

1. The workload is the one in the statement: 10 teams, each one sends 10 batches of 1,000 readings per shift. That is 100 batches and 100,000 readings per night. At peak, 10 batches arrive at the same time, one per team.
2. Each person has one role. Operators and reviewers belong to one team. Auditors cover all teams. An operator of team 2 is not also a reviewer.
3. There is only one rule, `v1`, where a value of 8.0 or more is an alert. If a `v2` appeared later, the old reports would still say `v1`.
4. The clocks of all the components are synchronised. If they were not, the times in the audit events could appear in the wrong order.
5. Batches only arrive through the API, never through another path like a USB stick or an email.

---

## 2. Actions, roles and communication

There are four roles. The operator sends the batches of their team, tracks them and retries them. During the night shift this is the night operator, and after 06:00 it is the day-shift operator of the same team. The worker is not a person, it is the program that validates batches and publishes reports. The reviewer reads the reports of their team and signs them off. The auditor investigates disputes and can only read.

### 2.1 Role–action matrix

Each cell says if the action is allowed or denied for that role, and when it is allowed, which team or batch it covers.

| Action | Operator | Worker | Reviewer | Auditor |
|---|---|---|---|---|
| Submit a batch | Allowed, own team | Denied | Denied | Denied |
| Retry a batch | Allowed, own team | Denied | Denied | Denied |
| Track the status of a batch | Allowed, own team | Denied | Allowed, own team | Allowed, all teams |
| Publish a report | Denied | Allowed, only batches taken from the queue | Denied | Denied |
| Read a report | Allowed, own team | Denied | Allowed, own team | Allowed, all teams |
| Acknowledge a report | Denied | Denied | Allowed, own team, only published reports | Denied |
| Read the audit events | Denied | Denied | Denied | Allowed, all teams |
| Read the original batch | Denied | Allowed, only batches taken from the queue | Denied | Allowed, all teams |

### 2.2 Permission scope and one justified denial

The team of a user comes from their account, which only the platform team can create (section 1.5). The API reads the team from the access token and compares it with the team in the request. If they are different, the request is denied, even if the role is correct. An operator of team 2 can send batches for team 2, but not for team 5.

The worker does not use the API and has no team. It only works on the batches it takes from the queue, and it reaches the database and the object storage with its own service credentials. Service credentials are like a username and password, but for a program instead of a person. Those credentials let it read original batches and write reports, but not write acknowledgements.

The denial I want to justify is the operator acknowledging a report. The operator sends the batch, so if the operator could also sign off the report, one person could send and approve the same result, and nobody else would check it. The sign-off is only useful if it comes from a different person. For the same reason, the auditor cannot acknowledge anything either. If the auditor could change what they investigate, the audit would not be independent.

### 2.3 Interfaces

Users only talk to two places, and both use HTTPS on port 443. They sign in at Keycloak (`https://auth.nightshift.local`) and get an access token. Then they send that token with every request to the API (`https://api.nightshift.local`). How the sign-in works is explained in section 3.6.

The other parts (PostgreSQL, MinIO and RabbitMQ, the queue) are internal. Users never reach them, only the API and the worker do.

For each action I give who calls it, what they send, where it goes, what comes back and if the caller waits.

Each request to the API has a method and an address, and together they are called the endpoint. `GET` asks for something, `POST` sends something new, and `PUT` sets something to a value, so sending the same `PUT` twice leaves the same result as sending it once.

**Submit a batch.** The operator sends the batch JSON and the token to `POST /teams/{team_id}/batches`. The API checks the token and the team, saves the original batch in MinIO, records the attempt in the database and leaves a message in the queue. It answers `202 Accepted`, which means the batch was received and will be processed later. The answer also says where to follow the status. The operator only waits for this answer, not for the processing.

**Retry a batch.** The operator sends the batch again to the same address. What happens depends on what already exists for that team and batch:

- If there is no published report yet, for example because the worker stopped or the batch was rejected, it is a retry. The API answers `202 Accepted` and the batch is processed again. The operator can send a corrected batch.
- If a report is already published and the batch is the same, nothing is processed again. The API answers `200 OK` with the report that already exists.
- If a report is already published and the batch is different, the API answers `409 Conflict`. A published report is never replaced.

Each attempt is saved separately, so a retry never deletes the evidence of the attempt before it.

**Track the status of a batch.** The operator, the reviewer or the auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}`. The API answers `200 OK` with the status: `received`, `processing`, `published` or `rejected`. If it was rejected, the answer also has the diagnostic. The caller waits for the answer.

**Process a batch.** No user calls this. A Kubernetes CronJob starts the worker every 5 minutes. The worker takes a message from the queue. The queue is RabbitMQ, and it does not use HTTP but its own protocol, called AMQP. The message says which batch to process. The worker reads that batch from MinIO, validates it and applies the rule. Then it saves the report, or the rejection, in PostgreSQL in one transaction. The signal that the work is done is the commit of that transaction. Only after the commit does the worker tell the queue that the message is finished. If the worker stops before that, the message goes back to the queue and the next worker takes it. Nobody waits for the worker. The operator sees the result by tracking the status.

**Read a report.** The operator, the reviewer or the auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}/report`. The API answers `200 OK` with the report from section 1.2, or `404 Not Found` if it is not published yet. The caller waits for the answer.

**Acknowledge a report.** The reviewer sends the token to `PUT /teams/{team_id}/batches/{batch_id}/acknowledgement`. The first time, the API creates the acknowledgement and answers `201 Created`. If the reviewer clicks again, the API finds the one that already exists and answers `200 OK`, so there is only ever one. If the report is not published yet, the API answers `409 Conflict`. The reviewer waits for the answer.

**Read the audit events.** The auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}/events`. The API answers `200 OK` with the events of that batch, in order of time. The auditor waits for the answer.

**Read the original batch.** The auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}/attempts/{attempt_id}/original`. The API answers `200 OK` with the batch exactly as it arrived. The auditor waits for the answer.

Two answers are the same for every action. A request without a valid token gets `401 Unauthorized`. A request with a valid token but without permission for that action or that team gets `403 Forbidden`.

### 2.4 Audit trail

Only the system writes audit events. The API writes them for submissions, retries, conflicts, acknowledgements and denied attempts, and the worker writes them for publications and rejections. No user and no endpoint can write or change an audit event. The database account of the API and the worker can only insert into the audit table, it cannot update or delete rows.

These are the events that are recorded:

- `batch.submitted`: a batch was accepted for the first time.
- `batch.retried`: a new attempt arrived for a batch without a published report.
- `batch.rejected`: the worker found the batch not valid. The event keeps the diagnostic.
- `batch.conflict`: a different batch arrived with the key of a published report.
- `report.published`: the worker stored the report.
- `report.acknowledged`: the reviewer signed off the report.
- `acknowledgement.repeated`: a second sign-off arrived and no new acknowledgement was created.
- `access.denied`: a request was refused with `401` or `403`.

Each event has the time in UTC (universal time, which is the same everywhere and does not change with summer time), the team, the actor, the action, the batch or report, the attempt and the outcome. The actor is the user ID from the token, `worker` for the worker, or `anonymous` when there was no valid token. For example:

```json
{
  "time": "2026-12-04T06:15:02Z",
  "team_id": "team-2",
  "actor": "operator-joan",
  "action": "batch.retried",
  "batch": "team-2/shift-01",
  "attempt": "a2",
  "outcome": "accepted"
}
```

The events never contain credentials, tokens or raw readings. A diagnostic can name a reading ID, like `r7`, but not its value. As I explained in section 1.3, the events are kept for 1 year, longer than the reports, so the auditor can still investigate a sign-off after the report has been deleted.

---

## 3. Architecture design and diagrams

### 3.1 Data flow and database design
### 3.2 Processing sequence
### 3.3 Network flow and topology
### 3.4 Execution lifecycle
### 3.5 AWS services
### 3.6 Security

---

## 4. Infrastructure under different loads

---

## 5. Acceptance plan

### 5.1 Batch results
### 5.2 Recovery
### 5.3 Access and audit

---

## 6. AI use declaration (AIAS Level 3)
