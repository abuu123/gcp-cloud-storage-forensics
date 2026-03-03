# gcp-cloud-storage-forensics
User (student account)
        │
        ▼
Cloud Storage Bucket
        │
        ▼
Cloud Audit Logs
        │
        ▼
Cloud Logging API
gcloud storage l
sstorage.buckets.list
gcloud storage cp sample.txt gs://bucket-name
storage.objects.create

gcloud storage ls gs://bucket-name
storage.objects.list
#Principal Identity
student-XX@qwiklabs.net

#Service Account Activity
google.logging.v2.LoggingServiceV2.ListLogEntries

#BigQuery Detection Example
SELECT
  protopayload_auditlog.authenticationInfo.principalEmail,
  COUNT(*) as upload_count
FROM `PROJECT_ID.cloudaudit_googleapis_com_data_access_*`
WHERE protopayload_auditlog.methodName="storage.objects.create"
GROUP BY 1
ORDER BY upload_count DESC;

gcp-cloud-storage-forensics/
│
├── README.md
├── sample-logs/
│   └── storage-audit-log.json
├── queries/
│   └── detection-queries.sql
└── architecture-diagram.png



