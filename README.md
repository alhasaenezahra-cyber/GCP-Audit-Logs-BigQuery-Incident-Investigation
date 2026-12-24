# Cloud Audit Log Investigation with BigQuery

**Author:** Zahra Alhasaene  
**Completed:** 23 December 2026 · **Verified lab score: 100/100**  
**Scope:** Authorised, simulated investigation in a temporary Google Cloud training project

I investigated simulated unauthorised resource changes by correlating Cloud Audit Logs with exported BigQuery records. The exercise covered identifying the authenticated principal, establishing the order of administrative actions and explaining why the two log views contained different numbers of bucket deletions.

[Sanitised evidence report](evidence/cloud-audit-logs-bigquery-report.pdf) · [Official Google Skills lab](https://www.skills.google/focuses/124858?parent=catalog)

## Objectives and architecture

- Trace resource changes to the authenticated lab account and affected resources.
- Route future Admin Activity logs to BigQuery and reconstruct the deletion timeline with SQL.
- Compare Logs Explorer and BigQuery counts against the sink's capture window.

```mermaid
flowchart LR
    Actor["Account A: generates controlled changes"] --> Resources["Compute Engine and Cloud Storage"]
    Resources --> Logs["Cloud Audit Logs: Admin Activity"]
    Logs --> Explorer["Logs Explorer: project log view"]
    Logs -->|New matching entries| Sink["Log Router sink"]
    Sink -->|Writer identity| BigQuery["BigQuery: date-sharded tables"]
    Explorer --> Analyst["Account B: investigation"]
    BigQuery --> Analyst
```

**Tools:** Cloud Shell and `gcloud`, Cloud Storage, Compute Engine, VPC, Cloud Logging, Log Router, IAM, Logs Explorer, BigQuery and GoogleSQL.

## Methodology

1. Generated baseline activity with Account A by creating lab resources, uploading a test object and deleting the first bucket.
2. Configured an Admin Activity sink to a BigQuery dataset with date-sharded tables. Checked the destination and writer identity.
3. Generated post-sink activity by creating two buckets, deleting the VM and its disks, and deleting both buckets.
4. Switched to Account B, narrowed Admin Activity to Cloud Storage and bucket deletion, and compared the recorded principal with the original test account. The lab record also notes a check of BigQuery Data Editor permissions.
5. Queried the exported audit logs by resource type and API method and correlated timestamp, resource and principal.

## Logs Explorer filter

```text
log_id("cloudaudit.googleapis.com/activity")
protoPayload.serviceName="storage.googleapis.com"
protoPayload.methodName="storage.buckets.delete"
```

The investigation started with **27 Admin Activity logs**, narrowed to **6 Cloud Storage events** (three creates and three deletes), then to **3 bucket deletion records**.

## BigQuery queries

These are sanitised adaptations for the recorded UTC date. Replace the example dataset if needed. The original lab used a rolling date filter, and the bucket query below uses a bucket-name secondary sort.

### Compute Engine deletion

```sql
SELECT
  timestamp AS event_time,
  resource.labels.instance_id AS instance_id,
  protopayload_auditlog.authenticationInfo.principalEmail AS actor,
  protopayload_auditlog.resourceName AS resource_name
FROM `auditlogs_dataset.cloudaudit_googleapis_com_activity_*`
WHERE _TABLE_SUFFIX = '20261223'
  AND resource.type = 'gce_instance'
  AND operation.first IS TRUE
  AND protopayload_auditlog.methodName = 'v1.compute.instances.delete'
ORDER BY event_time, instance_id;
```

### Cloud Storage deletion

```sql
SELECT
  timestamp AS event_time,
  resource.labels.bucket_name AS bucket_name,
  protopayload_auditlog.authenticationInfo.principalEmail AS actor,
  protopayload_auditlog.resourceName AS resource_name
FROM `auditlogs_dataset.cloudaudit_googleapis_com_activity_*`
WHERE _TABLE_SUFFIX = '20261223'
  AND resource.type = 'gcs_bucket'
  AND protopayload_auditlog.methodName = 'storage.buckets.delete'
ORDER BY event_time, bucket_name;
```

## Findings and incident timeline

BigQuery returned **3 deletion events** in the recorded exercise: **1 VM and 2 buckets**. The earlier bucket deletion pre-dated the sink and appeared only in Logs Explorer. The first VM operation record represents initiation of the request. [Google Cloud documentation on logs routed to BigQuery](https://docs.cloud.google.com/logging/docs/export/bigquery)

| UTC time, 23 December 2026 | Recorded action | Resource | Principal |
| --- | --- | --- | --- |
| 00:29:53 | VM deletion initiated | Lab VM | Account A |
| 00:31:42 | Bucket deletion | Project bucket | Account A |
| 00:33:08 | Bucket deletion | Test bucket | Account A |

The principal matched Account A across both views. The data establishes the authenticated principal recorded for each action. Intent and the person behind a principal require corroborating evidence.

## Skills demonstrated and limitations

**Skills:** Cloud audit-log triage, sink configuration, IAM evidence review, GoogleSQL filtering and ordering, timeline reconstruction and investigation reporting.

The counts and timestamps apply to the recorded lab window. The findings do not establish malicious intent, real compromise, exfiltration or production impact. The replacement query examples were prepared for documentation from the reported schema and were not rerun against the temporary lab. This project represents guided training and does not claim paid employment experience.

## Acknowledgements and disclaimer

This portfolio documents my personal learning experience and practical skills developed through the Google Skills guided hands-on lab. This independent educational portfolio is not affiliated with, sponsored by or endorsed by Google. All third-party trademarks and materials remain the property of their respective owners.
