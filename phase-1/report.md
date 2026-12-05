# Night Shift — Design report and acceptance plan

Course: AI Infrastructure & Security (2026–2027) · Individual project
Revision described: _commit hash, filled in at submission_

---

## 1. Objective, scope and assumptions

### 1.1 Who needs the report and by when

The report is for the morning reviewer. The reviewer reads the alerts and signs off the report at the start of the day shift.

The teams send their batches at the end of the night shift, at 06:00. The reviewer needs the reports at 08:00. I chose 06:00 because factories that work 24 hours usually have three shifts of 8 hours, and the night shift ends at 06:00. I chose 08:00 because the reviewer is a supervisor who works office hours, and office hours usually start at 08:00.

This gives the system a window of 2 hours. Processing 100 batches of 1,000 readings with a threshold rule takes much less than that, so most of the window is margin for failures. If the worker stops, the night operator is still there until the handover at 08:00, so there is time to retry the batch.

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

The original batch and the report are kept for 6 months. A dispute about a sign-off usually appears in the days or weeks after it, so 6 months leaves a lot of margin. The original batch is kept as long as the report because the auditor needs the original evidence to check that the report was correct. If the original batch was deleted first, the auditor would have the report but no way to check it. Space is not a problem here: one night of batches is around 4.6 MB, so 6 months is less than 1 GB.

The acknowledgement is kept as long as the report it belongs to, 6 months. An acknowledgement without its report does not mean anything.

The audit events are kept for 1 year. They have to stay longer than the reports. If the audit events were deleted before the report, the auditor would see that a report was signed, but not who did it, when, or what happened before. Audit events are small, because they do not contain readings, credentials or tokens.

After these periods the data is deleted.

### 1.4 What would run locally and what would be checked on AWS

The whole system would run locally on Kubernetes, with a k3s cluster on my laptop. The API, the database, the object storage, the queue and the sign-in service would run as pods inside the cluster. The worker would run as a Kubernetes Job.

I chose Kubernetes instead of Docker Compose because of the worker. With Compose, if the worker stops, nothing starts it again. A Kubernetes Job creates a new pod when the previous one fails, until it reaches its retry limit. This is the behaviour the night operator needs when the worker stops overnight. It is also the same local setup as the Phase 2 lab, so I have seen it working.

On AWS I would compare one operation: storing the original batch and reading it back. Locally the batch would be stored in MinIO, and on AWS it would be stored in Amazon S3. MinIO uses the same API as S3, so the same code can talk to both and the comparison is fair. For the same batch, I would check that the file read back is identical to the file stored, by comparing a SHA-256 checksum, and I would note how long each store takes. This operation matters because the auditor needs the original evidence intact.

The rest of the AWS design is in section 3.5. It is a design only, it would not be deployed.

### 1.5 Who operates each part

I am the platform team, so I operate all the internal parts: the Kubernetes cluster, the database, the object storage, the queue and the sign-in service (Keycloak). Operating means keeping each part running, updating it, making backups and fixing it when it fails. I also deploy new versions of the worker, for example from `worker:1.0` to `worker:1.1`.

The platform team is also the only one that creates user accounts and gives each user a role and a team. Nobody can register on their own. If an operator could create their own account, they could pick another team and send batches for that team, and the permissions would not protect anything.

The night operators, the reviewers and the auditors do not operate anything. They only use the API, each one with their own permissions. They never connect directly to the database or the object storage.

If the system ran on AWS, AWS would operate the lower layers of the managed services, like the physical machines behind S3 or the hardware of the database. I would still be responsible for the configuration, for who has access and for the data. AWS runs the service, but the correct result, the access rules and the recovery are still my job.
### 1.6 Assumptions

These are things I take as given to make the design. If one of them changed, part of the design would have to change too.

1. The workload is the one in the statement: 10 teams, each one sends 10 batches of 1,000 readings per shift. That is 100 batches and 100,000 readings per night. At peak, 10 batches arrive at the same time, one per team.
2. Each person has one role and one team. A night operator of team 2 is not also a reviewer.
3. There is only one rule, `v1`, where a value of 8.0 or more is an alert. If a `v2` appeared later, the old reports would still say `v1`.
4. The clocks of all the components are synchronised. If they were not, the times in the audit events could appear in the wrong order.
5. Batches only arrive through the API, never through another path like a USB stick or an email.

---

## 2. Actions, roles and communication

### 2.1 Role–action matrix
### 2.2 Permission scope and one justified denial
### 2.3 Interfaces
### 2.4 Audit trail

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
