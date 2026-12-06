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

The artifact version is the version of the worker that made the report, like `worker:1.0`, so if a report looks wrong we know which version produced it.

An operator can check it by hand. r1 is 7.9, so it is normal. r2 is 8.0 and r3 is 8.1, so both are alerts. The report only becomes visible when all of it is stored. The reviewer never sees half of a report.

### 1.3 Retention

The system stores four things. The original batch is the raw JSON as it arrived from the team. The report is the result of the processing. The acknowledgement is the sign-off of the reviewer. The audit events are the history of everything that happened, including rejected and denied attempts.

The original batch and the report are kept for 6 months. A dispute about a sign-off usually appears in the days or weeks after it, so 6 months leaves a lot of margin. The original batch is kept as long as the report because the auditor needs the original evidence to check that the report was correct. If the original batch was deleted first, the auditor would have the report but no way to check it.

The acknowledgement is kept as long as the report it belongs to, 6 months. An acknowledgement without its report does not mean anything.

The audit events are kept for 1 year. They have to stay longer than the reports, because a dispute can appear late. If they were deleted at the same time as the report, a late dispute would have no history at all. With 1 year, the auditor can still see who signed, when, and what happened before, like retries, rejections or denied attempts. Audit events are small, because they do not contain readings, credentials or tokens.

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

If the system ran on AWS, I would use managed services like S3, which means AWS keeps them running for me. AWS would take care of the parts underneath, like the physical machines behind S3 or the hardware of the database. I would still be responsible for the configuration, for who has access and for the data.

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

The worker does not use the API and has no team. It only works on the batches it takes from the queue, and it reaches the database and the object storage with its own service credentials. Service credentials are like a username and password, but for a program instead of a person. Those credentials let it read original batches and write reports, but not sign off a report.

The denial I want to justify is the operator acknowledging a report. The operator sends the batch, so if the operator could also sign off the report, one person could send and approve the same result, and nobody else would check it. The sign-off is only useful if it comes from a different person. For the same reason, the auditor cannot acknowledge anything either. If the auditor could change what they investigate, the audit would not be independent.

### 2.3 Interfaces

Users only talk to two places, and both use HTTPS on port 443. They sign in at Keycloak (`https://auth.nightshift.local`) and get an access token. Then they send that token with every request to the API (`https://api.nightshift.local`). How the sign-in works is explained in section 3.6.

The other parts (PostgreSQL, MinIO and RabbitMQ, the queue) are internal. Users never reach them, only the API and the worker do.

For each action I give who calls it, what they send, where it goes and what comes back. In every action the caller waits for the answer, except when the operator submits a batch, where they only wait for the `202`, and when the worker processes it, where nobody waits.

Each request to the API has a method and an address, and together they are called the endpoint. `GET` asks for something, `POST` sends something new, and `PUT` sets something to a value, so sending the same `PUT` twice leaves the same result as sending it once.

**Submit a batch.** The operator sends the batch JSON and the token to `POST /teams/{team_id}/batches`. The API checks the token and the team, saves the original batch in MinIO, records the attempt in the database and leaves a message in the queue. It answers `202 Accepted`, which means the batch was received and will be processed later. The answer also says where to follow the status. The operator only waits for this answer, not for the processing.

**Retry a batch.** The operator sends the batch again to the same address. What happens depends on what already exists for that team and batch:

- If there is no published report yet, for example because the worker stopped or the batch was rejected, it is a retry. The API answers `202 Accepted` and the batch is processed again. The operator can send a corrected batch.
- If a report is already published and the batch is the same, nothing is processed again. The API answers `200 OK` with the report that already exists.
- If a report is already published and the batch is different, the API answers `409 Conflict`. A published report is never replaced.

Each attempt is saved separately, so a retry never deletes the evidence of the attempt before it.

**Track the status of a batch.** The operator, the reviewer or the auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}`. The API answers `200 OK` with the status: `received`, `processing`, `published` or `rejected`. If it was rejected, the answer also has the diagnostic.

**Process a batch.** No user calls this. A Kubernetes CronJob starts the worker every 5 minutes, and the worker takes from the queue the message that says which batch to process. The queue is RabbitMQ, which does not use HTTP but its own protocol, called AMQP. It reads the batch from MinIO, validates it, applies the rule and saves the result in PostgreSQL. Only when everything is saved does it tell the queue that the message is finished. The operator sees the result by tracking the status. The details, including what happens if the worker stops, are in section 3.2.

**Read a report.** The operator, the reviewer or the auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}/report`. The API answers `200 OK` with the report from section 1.2, or `404 Not Found` if it is not published yet.

**Acknowledge a report.** The reviewer sends the token to `PUT /teams/{team_id}/batches/{batch_id}/acknowledgement`. The first time, the API creates the acknowledgement and answers `201 Created`. If the reviewer clicks again, the API finds the one that already exists and answers `200 OK`, so there is only ever one. If the report is not published yet, the API answers `409 Conflict`. It is a conflict and not a `404` because the batch exists, but its state does not allow a sign-off yet.

**Read the audit events.** The auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}/events`. The API answers `200 OK` with the events of that batch, in order of time.

**Read the original batch.** The auditor sends the token to `GET /teams/{team_id}/batches/{batch_id}/attempts/{attempt_id}/original`. The API answers `200 OK` with the batch exactly as it arrived.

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

The events never contain credentials, tokens or raw readings. As I explained in section 1.3, the events are kept for 1 year, longer than the reports, so the auditor can still investigate a sign-off after the report has been deleted.

---

## 3. Architecture design and diagrams

### 3.1 Data flow and database design

To show where the data goes, I follow one reading: `r2` of batch `shift-01` from `team-2`, with a value of 8.0.

![Data flow of one batch](diagrams/3.1-data-flow.png)

1. The operator of team 2 sends the batch with their token to `POST /teams/team-2/batches`. The API checks the token and the team.
2. The API saves the batch, exactly as it arrived, in MinIO, under `teams/team-2/batches/shift-01/attempts/a1.json`. Each attempt gets its own file, so a retry never overwrites the one before. At this point `r2` only exists inside this file.
3. The API inserts a row in the `attempts` table with the name of the file and its SHA-256, and writes a `batch.submitted` audit event. Then it leaves a message in the queue that says "team-2, shift-01, attempt a1", and answers `202 Accepted`.
4. The worker takes the message, marks the batch as `processing`, reads `a1.json` from MinIO and validates the whole batch. Then it applies the rule: `r2` is 8.0, so it is an alert.
5. In one transaction, the worker inserts the report with `r2` in the alert IDs, changes the status of the batch to `published` and writes a `report.published` audit event. After the commit it tells the queue that the message is done.
6. The reviewer of team 2 reads the report, sees `r2` in the alerts and signs it off. The API saves who signed and when inside the report, and writes a `report.acknowledged` audit event.

If the batch is not valid, step 5 is different. In the same kind of transaction, the worker sets the attempt and the batch to `rejected`, saves the diagnostic and writes a `batch.rejected` event. No report is created.

The readings are not copied into the database one by one. They stay in the original file in MinIO, and the database only keeps what the report needs: the counts and the IDs of the alerts. That is 100,000 readings per night that would be stored twice for nothing, and the original file is already the evidence the auditor uses.

If any part restarts, almost nothing is lost. MinIO and PostgreSQL keep their data on a persistent volume, which is a disk that does not disappear when the pod restarts. RabbitMQ keeps its messages on disk too, and a message that was taken but not finished goes back to the queue. The only thing that is lost is what the worker had in memory, and all of that can be read again from MinIO.

The database has five tables:

![Database design](diagrams/3.1-data-model.png)

The keys are what protect the result:

- The key of `batches` is the team and the batch together, `(team_id, batch_id)`. `shift-01` of team 2 and `shift-01` of team 5 are two different batches.
- The key of `reports` is the same pair. The database refuses a second report for the same batch, so a retry can never create a duplicate.
- The sign-off is not a separate table. It is two columns of `reports`, `reviewer_id` and `acknowledged_at`. As I decided in section 1.3, a sign-off without its report means nothing and both are kept 6 months, so they go together. The first sign-off fills the two columns and the API answers `201 Created`. If the reviewer clicks again, the columns are already filled, nothing changes and the API answers `200 OK`.
- `content_sha256` is how the API decides between `200` and `409` on a retry. It compares the checksum of the new batch with the checksum of the attempt that produced the report. If they are the same, it is the same batch.
- `audit_events` is not linked to the other tables on purpose. A denied request can name a batch that does not exist, and the events are kept for 1 year, longer than the reports. The API and the worker can only insert into it.

To find one team's report, the reader asks for `GET /teams/{team_id}/batches/{batch_id}/report`, and the database finds it directly with the key `(team_id, batch_id)`. The event history works the same way: the auditor asks for `.../events`, and the database returns the audit events with that team and batch, in order of time.

### 3.2 Processing sequence

This is a successful run, from the operator sending the batch to the report being published:

![Processing sequence](diagrams/3.2-processing-sequence.png)

The CronJob starts the worker every 5 minutes. The batches arrive at 06:00 and the reviewer needs them at 08:00, so a delay of 5 minutes does not matter. Starting it every minute would only start pods for nothing, because the queue is empty the rest of the day.

When the worker takes a message, it first marks the batch as `processing`. This way the operator and the reviewer can see that someone is working on it, and not only that it was received.

The report becomes visible at the commit. Before that, if the reviewer asks for it, the API answers `404 Not Found` and the status says `processing`. Because everything is in one transaction, the reviewer sees the whole report or nothing.

If the worker stops before the commit, the database cancels the transaction, so there is no report and no half report. The worker never sent the ack, so RabbitMQ puts the message back in the queue. A new pod of the Job, or the next run of the CronJob, takes the same message and starts again from the beginning: it reads the file from MinIO again and does the whole processing again. Nothing was saved halfway, so starting again is safe.

If the worker stops after the commit but before the ack, the report is already saved, but the message goes back to the queue. The next worker takes it, sees that a report already exists for that team and batch, and only sends the ack. It does not create a second report, and the database would refuse it anyway because of the key from section 3.1.

### 3.3 Network flow and topology

The first diagram shows who opens a connection to whom, with the protocol and the port.

![Network flow](diagrams/3.3-network-flow.png)

From outside the cluster there is only one way in: port 443 of the Ingress. The Ingress is like the door of the cluster. It receives every HTTPS request, checks the TLS and sends it to the right place depending on the name in the address. `api.nightshift.local` goes to the API, and `auth.nightshift.local` goes to Keycloak. This is the only public entry point.

Everything else is internal. Inside the cluster each part listens on its own port: the API and Keycloak on 8080, PostgreSQL on 5432, MinIO on 9000 and RabbitMQ on 5672. These ports can only be reached from inside the cluster, because each part has an internal address (a ClusterIP service) and not a public one.

Sending a batch and looking up a report follow the same path. The operator or the reviewer goes to port 443 with HTTPS, the Ingress sends the request to the API on 8080, and the API talks to PostgreSQL, MinIO and RabbitMQ. To check the token, the API also asks Keycloak for its public keys. The worker is different: it only opens connections to the queue, MinIO and PostgreSQL, and nobody connects to it.

Inside the cluster the traffic is not encrypted, but it never leaves the cluster. To limit it, I use a NetworkPolicy, which is a rule that says which pod can talk to which. Only the arrows in the diagram are allowed, and everything else is blocked. Without it, any pod could talk to the database.

The second diagram shows where each part runs.

![Topology](diagrams/3.3-topology.png)

Everything runs on my laptop: Docker runs k3s, and k3s is a cluster of a single node. Inside there are two namespaces, which are like folders inside the cluster. `kube-system` has Traefik, the Ingress that comes with k3s. `nightshift` has my system.

The API and Keycloak are Deployments. They do not keep data of their own, so if a pod stops, Kubernetes starts another one and nothing is lost. The API has 2 replicas, so if one stops at 07:59 the other one keeps answering the reviewer.

PostgreSQL, MinIO and RabbitMQ are StatefulSets, because they keep data. Each one has its own disk, a PersistentVolumeClaim (PVC), that survives when the pod restarts. How big each disk has to be is in section 4.

The worker is a CronJob. Every 5 minutes it creates a Job, and the Job creates a pod that only exists while it is working (section 3.4).

The passwords and keys are Kubernetes Secrets. The platform team creates them inside the cluster, and they never go into Git.

### 3.4 Execution lifecycle

The worker is not always running. It is started by three Kubernetes objects, one inside the other.

![Execution lifecycle](diagrams/3.4-execution-lifecycle.png)

The CronJob is like an alarm clock. Every 5 minutes it creates a Job. It never creates a new Job while the previous one is still running, so there are never two workers at the same time. With 100 batches per night one worker is enough, and this way the processing is easier to follow.

The Job creates a pod and watches it. If the pod fails, the Job creates a new one, up to 3 times. If it fails 3 times in a row there is probably a real problem, so the Job stops. The batches stay as `received`, the operator sees it in the status, and the next run of the CronJob, 5 minutes later, tries again.

The pod is what does the work. It starts, and while it is running it repeats the same loop: it takes a message, validates the batch, applies the rule, saves everything with one commit and sends the ack. When the queue is empty, the pod finishes without errors.

At the bottom of the diagram is the life of one message in RabbitMQ. It waits in the queue, a worker takes it, and it is only removed when the worker sends the ack after the commit. If the pod stops before the ack, the connection with RabbitMQ closes and the message goes back to the queue, so another pod can take it.

I use a CronJob and not a pod that is always on because the batches all arrive at 06:00. A pod that is on all day would be doing nothing most of the time. And if the pod fails, Kubernetes starts another one on its own, which is the reason I chose Kubernetes in section 1.4.

### 3.5 AWS services

On AWS the design is the same. Each local part is replaced by a managed AWS service, which means AWS keeps it running for me (section 1.5).

![The same system on AWS](diagrams/3.5-aws.png)

These are the services and why I chose each one:

- **Amazon EKS** replaces k3s. It is Kubernetes managed by AWS, so the API and the worker run the same way as locally, including the CronJob.
- **Load Balancer** replaces Traefik. It is the HTTPS entry point on port 443, with the certificate, and the only part that can be reached from the internet.
- **Amazon Cognito** replaces Keycloak. It keeps the users, their role and their team, and has its own sign-in page that gives the token.
- **Amazon RDS for PostgreSQL** replaces the PostgreSQL pod. It is the same database, but AWS takes care of the machine and the backups.
- **Amazon MQ** replaces the RabbitMQ pod. It runs RabbitMQ inside, so the worker code does not change. SQS, the queue of AWS, is cheaper, but I would have to change the worker, so I keep the same idea as with MinIO and S3.
- **Amazon S3** replaces MinIO. It stores the original batch files.

Everything is inside a VPC, which is my private network inside AWS. The load balancer is in a public subnet, because it is the only part users have to reach. EKS, RDS and Amazon MQ are in private subnets, so nobody can reach them from the internet. It is the same idea as locally, where only port 443 of the Ingress is open.

The operation I compare is the one from section 1.4, marked in red in the diagram: storing the original batch and reading it back. I store the same batch in MinIO and in S3, read it back from both, and check that the SHA-256 is the same. I also note how long each store takes.

The managed sign-in fits at the start. Users sign in on the Cognito page, get a token and send it with every request to the load balancer. The API checks the token with the public keys of Cognito, the same way it does with Keycloak locally, so the API code does not change either.

### 3.6 Security

This diagram follows one protected request, from the person who makes it to the API that decides if it is allowed.

![Security](diagrams/3.6-security.png)

There are five roles in it. The caller is the person who makes the request, from a browser or a terminal. The HTTPS endpoint is the Ingress, at `https://api.nightshift.local` and `https://auth.nightshift.local`. The CA is the Night Shift CA, a local certificate authority. The token issuer is Keycloak. The enforcer is the API, which decides if the request is allowed.

**Server identity.** The CA is like a notary: it signs the certificate of the server. The platform team installs the certificate of the CA in the computer of each user, so the computer trusts it. When the caller connects, the Ingress shows its certificate, and the caller checks three things:

- The certificate is signed by the Night Shift CA, which it trusts. This is the chain: server certificate, then CA.
- Today is inside the validity dates of the certificate.
- The name in the certificate is the same as the address the caller wants to reach, for example `api.nightshift.local`.

If one of the three fails, the connection stops, and no password or token is sent. The private key of the CA stays with the platform team and never goes into Git.

**Sign-in with OIDC.** OIDC is the standard way to sign in to a service and get a token that proves who you are. The caller signs in at Keycloak with their password. The password only goes to Keycloak, never to the API. Keycloak gives back an access token. The token is signed by Keycloak, so nobody can change it, and it says who the user is, their role, their team, who issued it, who it is for and when it expires. It lasts 5 minutes, which is the default of Keycloak. If someone steals it, it only works for a short time, and the app renews it without the user noticing.

**Token check in the API.** Every request to the API carries the token. The API does two checks:

1. It checks the signature with the public keys of Keycloak, which it asks for once and keeps. It also checks who issued the token, who it is for and that it has not expired. If any of this fails, the answer is `401 Unauthorized`.
2. It compares the role and the team in the token with the action and the team in the address. If they do not match, the answer is `403 Forbidden`.

Only if both checks pass does the action run. Every `401` and `403` also writes an `access.denied` event in the audit trail (section 2.4).

---

## 4. Infrastructure under different loads

My baseline is the design of section 3: everything on one laptop with k3s, and one worker at a time. The numbers below are rough estimates, rounded on purpose. They come from two facts. One batch of 1,000 readings is about 50 KB, because the file with 100 batches is about 5 MB. And processing one batch (reading it, validating it, applying the rule and doing the commit) takes about 0.1 seconds, which is a careful guess, since the rule is only a comparison.

The window is always the same, 2 hours between 06:00 and 08:00, and every batch has 1,000 readings.

| Batches in 2 hours | Time with 1 worker | Likely bottleneck | Resources needed |
|---|---|---|---|
| 1 | under 1 second | waiting for the CronJob, up to 5 minutes | the baseline |
| A few (10) | about 1 second | waiting for the CronJob | the baseline |
| Tens (50) | about 5 seconds | nothing | the baseline |
| Hundreds (100 today) | about 10 seconds | nothing | the baseline, under 1 GB of files in 6 months |
| Thousands (5,000) | about 10 minutes | the disk of MinIO | a bigger MinIO disk, about 40 GB of files in 6 months, and 2 workers for margin |
| Millions (1,000,000) | about 30 hours | one worker, the laptop, the storage and the database | about 30 workers in parallel on AWS, about 150 requests per second to the API, about 8 TB of files in 6 months |

Up to hundreds of batches the baseline is more than enough. Today the whole night is about 10 seconds of work, and the files of 6 months are under 1 GB. So the disk of MinIO needs only a few GB with margin, and PostgreSQL and RabbitMQ need even less, because they only keep small rows and short messages.

At thousands of batches one worker still fits in the window, because 10 minutes is far from 2 hours. The real limit here is the disk of MinIO, which grows to about 40 GB, so it needs a bigger disk. I would also run 2 workers at the same time as margin, in case my guess of 0.1 seconds per batch is too low. This is scaling horizontally (more workers) instead of vertically (a bigger machine), and it means changing the rule of section 3.4, where only one worker runs at a time. It is safe because the queue gives each message to one worker, and the key `(team_id, batch_id)` stops a second report if a message is repeated.

At millions of batches one laptop is not possible. One worker would need about 30 hours, so to finish in 2 hours I need at least 15 workers, and about 30 to have margin. There would also be about 50 GB of new files every night and about 150 requests per second to the API. Here I would move to the AWS design of section 3.5, where EKS can add workers when the queue grows, S3 has no practical size limit and RDS can be made bigger.

**Baseline against the alternative.** The alternative is to run on AWS from the first day. I keep the laptop as the baseline because it costs nothing, it is more than enough for today's load, and it is the same setup as the Phase 2 lab. AWS would cost money every month for capacity I do not need yet. Its main weakness is that the laptop is only one machine: if it breaks, everything stops, even with little load. I would move to AWS when the load goes past thousands of batches, or earlier if the system needs to keep working when one machine fails.

**Cost.** These are orders of magnitude, not real prices. The laptop costs 0 €. The AWS design with today's load would cost around 200 € per month, mostly because EKS, RDS, Amazon MQ and the load balancer are running all the time. With millions of batches it would be around 1,000 € per month, for the bigger database, the workers and the 8 TB in S3.

---

## 5. Acceptance plan

All the tests run on the local setup of section 3. For each one I say the input, the action, what I expect and the evidence I would look at. The evidence is never only what the API answers. I also check inside the system: the rows in PostgreSQL, the status of the batch or the audit events. If the API says "OK" but there are two reports in the database, the test fails.

### 5.1 Batch results

Each operator uses a token of their own team.

| Test | Input | Action | Expected output | Evidence |
|---|---|---|---|---|
| Threshold | `team-1`, `shift-01`: r1 = 7.9, r2 = 8.0, r3 = 8.1 | The operator submits the batch and reads the report after the worker runs | `202`, then `published`. 1 normal, 2 alerts (r2 and r3), rule v1 | The report, checked by hand against the rule (8.0 or more is an alert) |
| Overlapping submissions | `04-multi-5.json`: five teams, the same `batch_id` `multi-5`, one reading each | The five operators submit at the same time | Five `202` and five reports. Alerts only for `team-2` (8.0) and `team-3` (8.1) | 5 rows in `reports` with `batch_id` = `multi-5` |
| Replay | The same batch of `team-2`, without changes | The operator submits it again | `200 OK` with the existing report. Nothing is processed again | Still 5 reports, and no second `report.published` event |

The overlapping test works because the key of a report is `(team_id, batch_id)`, not only `batch_id`. Five teams can use the same name for their batch and each one still gets its own report.

### 5.2 Recovery

| Test | Input | Action | Expected output | Evidence |
|---|---|---|---|---|
| Interruption and replacement | The batch of `team-1`, `shift-01` | A batch takes about 0.1 seconds, so for this test the worker waits 30 seconds before the commit. During that time I delete the pod and wait for a new one. Then the reviewer reads the report | While the pod is down, `404`. After the retry, `200 OK` with one report, the same as in the threshold test | One row in `reports`, one `report.published` event, and 0 messages in the queue. The report survives because it lives in PostgreSQL, not in the pod |
| Malformed batch | A batch of `team-1` where r3 is `"8.1"` (text, not a number) | The operator submits it and checks the status | `202`, because the API does not validate readings. Then `rejected` with `reading r3: vibration_mm_s must be a number`, and the report gives `404` | No row in `reports`, and a `batch.rejected` event |

The interruption is before the commit, so the database cancels everything and RabbitMQ gives the message to the next pod (section 3.2). That is why there is still only one report at the end.

### 5.3 Access and audit

**Every role and action.** This table is the matrix of section 2.1 with the answer I expect. Each cell has two answers: the first one for the user's own team, and the second one for another team. The worker has no account in Keycloak, so it has no token. If it called the API it would get `401`. It does its work with its own database and storage credentials (section 2.2), not through the API.

| Action | Operator | Reviewer | Auditor | Worker |
|---|---|---|---|---|
| Submit a batch | `202` / `403` | `403` / `403` | `403` / `403` | `401` |
| Retry a batch | `202`, `200` or `409` / `403` | `403` / `403` | `403` / `403` | `401` |
| Track the status | `200` / `403` | `200` / `403` | `200` / `200` | `401` |
| Read a report | `200` / `403` | `200` / `403` | `200` / `200` | `401` |
| Acknowledge a report | `403` / `403` | `201` / `403` | `403` / `403` | `401` |
| Read the audit events | `403` / `403` | `403` / `403` | `200` / `200` | `401` |
| Read the original batch | `403` / `403` | `403` / `403` | `200` / `200` | `401` |

Publishing a report has no endpoint, so no user can do it at all. Only the worker does it, with its database credentials. The evidence for the whole table is the answer code, and one `access.denied` event for each `401` and `403`.

**The other cases.**

| Test | Input | Action | Expected output | Evidence |
|---|---|---|---|---|
| Trusted and untrusted TLS | Two computers, one with the Night Shift CA installed and one without | Both call `https://api.nightshift.local` | With the CA, the API answers. Without it, the connection stops before anything is sent, so no token leaves the computer | `curl` shows the answer on the first one and a certificate error on the second |
| Missing token | A request with no token | `GET .../report` | `401 Unauthorized` | An `access.denied` event with actor `anonymous` |
| Denied, then authorised sign-off | The published report of `team-1`, `shift-01`. A token of the operator, then one of the reviewer, both of `team-1` | Each one sends `PUT .../acknowledgement` | The operator gets `403` and nothing changes. The reviewer gets `201` | An `access.denied` event, then `reviewer_id` and `acknowledged_at` filled in and a `report.acknowledged` event |
| Repeated sign-off | The same report and reviewer | The reviewer sends the same `PUT` again | `200 OK`. Still one acknowledgement | `reviewer_id` and `acknowledged_at` unchanged, and an `acknowledgement.repeated` event |
| What the auditor sees | A token of the auditor | `GET .../events` for `team-1`, `shift-01` | `200 OK` with the events in order of time | `batch.submitted`, `report.published`, `access.denied`, `report.acknowledged`, `acknowledgement.repeated` |

So the auditor can see who submitted the batch, when the report was published, who tried to sign it without permission, who signed it and when, and that a second sign-off changed nothing. With the other two endpoints the auditor can also read the report and the original batch, to check the result again. The auditor cannot change anything, and the events never show tokens, passwords or readings.

---

## 6. AI use declaration (AIAS Level 3)

I used Claude (Claude Opus 5.5).

For the text in each section, Claude explained the topic to me and what I needed to know for that section. Once I understood it, I made the decisions for the section and explained to Claude with my own words, and then asked it to write the text based on what I explained before (from my text and my decisions). I reviewed it, asked for corrections, and answered questions about each section to check I can explain it.

For the diagrams, Claude generated the draw.io diagrams from my decisions and text. I checked them and exported the images.

For the calculations, Claude worked out the section 4 estimates, and I checked everything's right.