# Event-Driven Serverless ETL Pipeline on AWS

A fully event-driven ETL pipeline: uploading a file to S3 automatically triggers a Lambda function, which kicks off an AWS Glue ETL job. Pipeline state changes are tracked and routed through Amazon EventBridge, real-time email alerts go out via Amazon SNS, and the entire workflow is monitored with Amazon CloudWatch — no manual step, no polling, no idle compute.

## Architecture

```
                ┌──────────────┐
  File Upload ─▶│  Amazon S3    │  (raw data landing bucket)
                └──────┬───────┘
                       │  S3 event notification
                       ▼
                ┌──────────────┐
                │  AWS Lambda   │  → triggers the pipeline on new object
                └──────┬───────┘
                       │  starts job
                       ▼
                ┌──────────────┐
                │  AWS Glue     │  → runs the ETL job (extract/transform/load)
                │  ETL Job      │
                └──────┬───────┘
                       │  job state change event
                       ▼
                ┌──────────────┐
                │  Amazon       │  → routes job status events
                │  EventBridge  │     (SUCCEEDED / FAILED / etc.)
                └──────┬───────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
      ┌──────────────┐  ┌──────────────┐
      │  Amazon SNS  │  │  Amazon      │
      │  (email      │  │  CloudWatch  │
      │  notification)│  │  (logs,      │
      └──────────────┘  │  metrics,    │
                         │  alarms)     │
                         └──────────────┘
```

**Flow:** A file lands in S3 → an S3 event notification invokes a Lambda function → Lambda starts an AWS Glue ETL job → Glue emits a job state change event → EventBridge routes that event to two targets in parallel: SNS (which emails a real-time notification of success/failure) and CloudWatch (which logs and monitors the whole pipeline for troubleshooting and alerting).

## Why this design

- **Event-driven, not scheduled** — the pipeline runs the moment new data arrives, instead of polling S3 on a timer. No wasted invocations, no lag between upload and processing.
- **Lambda as the trigger, not the transform** — Lambda is lightweight and cheap for reacting to an event and kicking off a job; the actual heavy-lifting transform work is handed off to Glue, which is built for ETL at scale rather than running inside a Lambda's time/memory limits.
- **EventBridge as the central router** — decouples "the job finished" from "what happens next." Adding a new downstream action (e.g. a Slack webhook, a second Lambda) later means adding an EventBridge target, not rewriting the Glue job itself.
- **SNS for notifications, CloudWatch for observability** — these solve two different problems. SNS answers "did it work, right now" for a human. CloudWatch answers "what happened, in detail, over time" for debugging and metrics.
- **Fully serverless** — every component (S3, Lambda, Glue, EventBridge, SNS, CloudWatch) scales to zero when idle; nothing runs (or costs money) between file uploads.

## Tech Stack

| Layer | Service | Role |
|---|---|---|
| Storage / trigger source | Amazon S3 | Landing zone for raw data; emits event notifications |
| Trigger / orchestration | AWS Lambda | Invoked on S3 upload, starts the Glue job |
| Transform | AWS Glue | Runs the ETL job (extract, transform, load) |
| Event routing | Amazon EventBridge | Captures Glue job state-change events, routes to targets |
| Notifications | Amazon SNS | Sends real-time email alerts on job status |
| Monitoring | Amazon CloudWatch | Logs, metrics, and alarms across the pipeline |
| IAM | IAM roles | Least-privilege permissions scoped per service (S3→Lambda, Lambda→Glue, Glue→EventBridge, etc.) |

## Setup / Reproduction

1. **Create an S3 bucket** for raw data uploads, and enable event notifications on `PUT`/object-created events.
2. **Create a Lambda function** with an S3 trigger on that bucket; grant it an IAM role with permission to start a Glue job (`glue:StartJobRun`).
3. **Create an AWS Glue ETL job** (script or visual) that performs the transform logic on the uploaded file; Lambda's handler calls `start_job_run` on this job.
4. **Create an EventBridge rule** matching Glue job state-change events (source: `aws.glue`, detail-type: `Glue Job State Change`) for this job.
5. **Add two targets to the EventBridge rule:**
   - An **SNS topic** (with an email subscription confirmed) for real-time status notifications
   - **CloudWatch Logs / a CloudWatch alarm** for monitoring and failure alerting
6. **Test end-to-end** by uploading a file to S3 and confirming: Lambda fires → Glue job runs → EventBridge routes the completion event → an email arrives via SNS → the run appears in CloudWatch.

## Problems Encountered & Fixes

> _Add your real debugging notes here — this is the highest-signal section for an interviewer. A few prompts based on where pipelines like this usually break:_
- Did the S3 event notification fail to trigger Lambda at first? Was it an event configuration issue, or an IAM permissions gap between S3 and Lambda?
- Did the Lambda function fail to start the Glue job — wrong IAM permissions (`glue:StartJobRun`), wrong job name, or a timeout?
- Did the EventBridge rule fail to match Glue's job state-change events at first? Was the event pattern (source/detail-type) wrong?
- Did the SNS email subscription need manual confirmation before notifications started arriving?
- Any CloudWatch Logs findings that helped you pinpoint a failure in the Glue job itself?

## Possible Extensions

- Add a Dead Letter Queue (SQS) for failed Lambda invocations
- Add Athena on top of the Glue Data Catalog for ad-hoc SQL querying of the transformed output
- Add a Slack notification target alongside SNS via a second Lambda subscriber
- Parameterize the Glue job to handle multiple file types/schemas dynamically

## Author

**Shiveen Sharma**
[shiveen.site](https://www.shiveen.site) · [GitHub](https://github.com/Shiveen-Sharma) · [LinkedIn](https://linkedin.com/in/shiveen-sharma)
