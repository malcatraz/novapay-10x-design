# NovaPay 10x options: price per piece at 1× and 10×

For Rachel Kim (CFO) and Dana Brooks (CTO), from the cost analyst. Read only. Written 2026-12-22.
These are the same assumptions and unit prices as [prices.md](prices.md). This page shows the quantities and the exact Price List filters behind each row.
All prices are list, on-demand prices from `aws pricing get-products --region us-east-1 --filters Type=TERM_MATCH,Field=usagetype,Value=...` (2026-12-22). They are for us-east-1, NovaPay's region. Option (c)'s second-region pieces use us-west-2 (location=US West (Oregon)), as approved.
The math is done in exact decimals, rounded to whole cents, and shown in dollars. A month is 730 h = 30.4167 days. Free allowances are not taken off. Headline: `novapay-api` takes **3.05 s per call** (measured).

## Option (a): keep the old payouts server, make it bigger

| Piece | Unit price | Source | Quantity at 1× | Quantity at 10× | $/month at 1× | $/month at 10× |
|---|---|---|---|---|---:|---:|
| Lambda `novapay-api`, 256 MB arm64, 3.05 s per call | $0.0000133334 per GB-s; $0.20 per 1M calls | AWSLambda, usagetype=Lambda-GB-Second-ARM (SKU 72SBSFWPMDTH8S3J, tier 1) and usagetype=Request-ARM (K7BX6567RJ67A2KE), location=US East (N. Virginia) | 2,751,188 calls; 2,097,780 GB-s | 27,511,875 calls; 20,977,805 GB-s | 28.52 | 285.21 |
| CloudFront data out, 100 KB per payment | $0.085 per GB (first 10 TB) | AmazonCloudFront, usagetype=US-DataTransfer-Out-Bytes (GV2WFGX37Q9PDSHF), US edge locations (no location attribute in the Price List) | 228.1 GB | 2,281.3 GB | 19.39 | 193.91 |
| CloudFront requests, 5 per payment | $0.01 per 10,000 | AmazonCloudFront, usagetype=US-Requests-Tier2-HTTPS (NPFD6SEH9MXS8M4J), location=United States | 11,406,250 requests | 114,062,500 requests | 11.41 | 114.06 |
| S3 receipt writes, 1 per payment | $0.005 per 1,000 PUT | AmazonS3, usagetype=Requests-Tier1 (E9YHNFENF4XQBZR6), location=US East (N. Virginia) | 2,281,250 PUTs | 22,812,500 PUTs | 11.41 | 114.06 |
| DynamoDB `novapay-payments` + index: 2 writes, 2 reads per payment | $0.625 per 1M writes; $0.125 per 1M reads | AmazonDynamoDB, usagetype=WriteRequestUnits (FGXVD96DKJMUASY3) and ReadRequestUnits (4W4ZMC46EHE8XTTZ), location=US East (N. Virginia) | 4,562,500 writes; 4,562,500 reads | 45,625,000 writes; 45,625,000 reads | 3.42 | 34.22 |
| DynamoDB `novapay-ledger` + index: 2 writes per payment | $0.625 per 1M writes | AmazonDynamoDB, usagetype=WriteRequestUnits (FGXVD96DKJMUASY3), location=US East (N. Virginia) | 4,562,500 writes | 45,625,000 writes | 2.85 | 28.52 |
| API Gateway HTTP API: 1 request per payment and per refund | $1.00 per 1M (first 300M) | AmazonApiGateway, usagetype=USE1-ApiGatewayHttpRequest (FC2TWT2UEPTBKVBX), location=US East (N. Virginia) | 2,294,938 requests | 22,949,375 requests | 2.29 | 22.95 |
| EventBridge bus `novapay`: 1 event per payment | $1.00 per 1M | AWSEvents, usagetype=USE1-Event-64K-Chunks (ZA92ERYNKX457AJD, custom events), location=US East (N. Virginia) | 2,281,250 events | 22,812,500 events | 2.28 | 22.81 |
| CloudWatch Logs: 1 KB per API call, kept | $0.50 per GB in; $0.03 per GB-month | AmazonCloudWatch, usagetype=USE1-DataProcessing-Bytes (S8QGXX5R2BKKMDSJ) and USE1-TimedStorage-ByteHrs (6K9ADYQAHV5KX9KZ), location=US East (N. Virginia) | 2.75 GB in and kept | 27.51 GB in and kept | 1.46 | 14.58 |
| CloudFront function `novapay-rewrite`: 1 run per request | $0.10 per 1M after the first 2M | AmazonCloudFront, usagetype=Executions-CloudFrontFunctions (QAZUUEJG8GARJCET), location=Any | 11,406,250 runs (9,406,250 past the free first 2M) | 114,062,500 runs (112,062,500 past the free first 2M) | 0.94 | 11.21 |
| Payouts, database: 4 writes per payout, 1 read per payment | as `novapay-payments` | AmazonDynamoDB, usagetype=WriteRequestUnits / ReadRequestUnits, location=US East (N. Virginia) | 586,433 writes; 2,281,250 reads | 5,864,333 writes; 22,812,500 reads | 0.65 | 6.52 |
| **Old server t4g.small** (17:55 wake-up, run, 30 idle min) | $0.0168 per hour | AmazonEC2, usagetype=BoxUsage:t4g.small, operatingSystem=Linux, preInstalledSw=NA, tenancy=Shared, capacitystatus=Used (9GWX7R3VJUG9P8Y8), location=US East (N. Virginia) | 35.5 h (1.1667 h/day) | 200.2 h (6.5833 h/day) | 0.60 | 3.36 |
| **Old server public IPv4**, while running | $0.005 per hour | AmazonVPC, usagetype=USE1-PublicIPv4:InUseAddress (4GQUNXTFWVSGPUZK), location=US East (N. Virginia) | 35.5 h | 200.2 h | 0.18 | 1.00 |
| **Old server disk**, 8 GB gp3, all month | $0.08 per GB-month | AmazonEC2, usagetype=EBS:VolumeUsage.gp3 (JG3KUJMBRGHV3N8G), location=US East (N. Virginia) | 8 GB-month | 8 GB-month | 0.64 | 0.64 |
| CloudWatch alarms | $0.10 per alarm-month | AmazonCloudWatch, usagetype=CW:AlarmMonitorUsage (EVETVUGEN3MUTMXM), location=US East (N. Virginia) | 8 alarms | 8 alarms | 0.80 | 0.80 |
| Status checker (Lambda + metric reads), unchanged | as Lambda; $0.01 per 1,000 API requests | AWSLambda as above; AmazonCloudWatch, usagetype=CW:Requests (UTXVGKBT732UDP5N), location=US East (N. Virginia); usage from PRICES.md rows 4, 7 | 8,760 runs; 4,779.8 GB-s; 26,432 metric reads | 8,760 runs; 4,779.8 GB-s; 26,432 metric reads | 0.33 | 0.33 |
| Custom metric `DiskUsedPercent` | $0.30 per metric-month (first 10,000) | AmazonCloudWatch, usagetype=CW:MetricMonitorUsage (KG586CTNGQ4VRZKZ), location=US East (N. Virginia) | 1 metric | 1 metric | 0.30 | 0.30 |
| S3 receipt storage, 1,245 B per receipt, 1 month of receipts | $0.023 per GB-month (first 50 TB) | AmazonS3, usagetype=TimedStorage-ByteHrs (WP9ANXZGBYYSGJEA), location=US East (N. Virginia) | 2.84 GB-month | 28.40 GB-month | 0.07 | 0.65 |
| Payouts compute: 100 ms per payout, 256 MB arm64, batches of 100 | as `novapay-api` | AWSLambda, as `novapay-api` row | 3,665 GB-s; 1,467 calls | 36,652 GB-s; 14,661 calls | 0.05 | 0.49 |
| DynamoDB refunds + ledger: 4 writes per refund | $0.625 per 1M writes | AmazonDynamoDB, usagetype=WriteRequestUnits, location=US East (N. Virginia) | 54,750 writes | 547,500 writes | 0.03 | 0.34 |
| KMS requests (cold starts) | $0.03 per 10,000 | awskms, usagetype=us-east-1-KMS-Requests (MFEBZPX8NHM5FY7Z), location=US East (N. Virginia) | 3,103 requests | 31,030 requests | 0.01 | 0.09 |
| Scheduler runs, DynamoDB storage (month 1, first 25 GB free), SSM, VPC | $0.00 in these quantities | AWSEvents USE1-ScheduledInvocation (UYXR5PNB8BYSVPGV, first 14M free); AmazonDynamoDB TimedStorage-ByteHrs (F3E2EDSYC6ZNW7XP); PRICES.md rows 22-24 | under the free tiers | under the free tiers | 0.00 | 0.00 |
| **Total** | | | | | **87.63** | **856.05** |

## Option (b): retire the old payouts server

| Piece | Unit price | Source | Quantity at 1× | Quantity at 10× | $/month at 1× | $/month at 10× |
|---|---|---|---|---|---:|---:|
| Lambda `novapay-api`, 256 MB arm64, 3.05 s per call | $0.0000133334 per GB-s; $0.20 per 1M calls | AWSLambda, usagetype=Lambda-GB-Second-ARM (SKU 72SBSFWPMDTH8S3J, tier 1) and usagetype=Request-ARM (K7BX6567RJ67A2KE), location=US East (N. Virginia) | 2,751,188 calls; 2,097,780 GB-s | 27,511,875 calls; 20,977,805 GB-s | 28.52 | 285.21 |
| CloudFront data out, 100 KB per payment | $0.085 per GB (first 10 TB) | AmazonCloudFront, usagetype=US-DataTransfer-Out-Bytes (GV2WFGX37Q9PDSHF), US edge locations (no location attribute in the Price List) | 228.1 GB | 2,281.3 GB | 19.39 | 193.91 |
| CloudFront requests, 5 per payment | $0.01 per 10,000 | AmazonCloudFront, usagetype=US-Requests-Tier2-HTTPS (NPFD6SEH9MXS8M4J), location=United States | 11,406,250 requests | 114,062,500 requests | 11.41 | 114.06 |
| S3 receipt writes, 1 per payment | $0.005 per 1,000 PUT | AmazonS3, usagetype=Requests-Tier1 (E9YHNFENF4XQBZR6), location=US East (N. Virginia) | 2,281,250 PUTs | 22,812,500 PUTs | 11.41 | 114.06 |
| DynamoDB `novapay-payments` + index: 2 writes, 2 reads per payment | $0.625 per 1M writes; $0.125 per 1M reads | AmazonDynamoDB, usagetype=WriteRequestUnits (FGXVD96DKJMUASY3) and ReadRequestUnits (4W4ZMC46EHE8XTTZ), location=US East (N. Virginia) | 4,562,500 writes; 4,562,500 reads | 45,625,000 writes; 45,625,000 reads | 3.42 | 34.22 |
| DynamoDB `novapay-ledger` + index: 2 writes per payment | $0.625 per 1M writes | AmazonDynamoDB, usagetype=WriteRequestUnits (FGXVD96DKJMUASY3), location=US East (N. Virginia) | 4,562,500 writes | 45,625,000 writes | 2.85 | 28.52 |
| API Gateway HTTP API: 1 request per payment and per refund | $1.00 per 1M (first 300M) | AmazonApiGateway, usagetype=USE1-ApiGatewayHttpRequest (FC2TWT2UEPTBKVBX), location=US East (N. Virginia) | 2,294,938 requests | 22,949,375 requests | 2.29 | 22.95 |
| EventBridge bus `novapay`: 1 event per payment | $1.00 per 1M | AWSEvents, usagetype=USE1-Event-64K-Chunks (ZA92ERYNKX457AJD, custom events), location=US East (N. Virginia) | 2,281,250 events | 22,812,500 events | 2.28 | 22.81 |
| CloudWatch Logs: 1 KB per API call, kept | $0.50 per GB in; $0.03 per GB-month | AmazonCloudWatch, usagetype=USE1-DataProcessing-Bytes (S8QGXX5R2BKKMDSJ) and USE1-TimedStorage-ByteHrs (6K9ADYQAHV5KX9KZ), location=US East (N. Virginia) | 2.75 GB in and kept | 27.51 GB in and kept | 1.46 | 14.58 |
| CloudFront function `novapay-rewrite`: 1 run per request | $0.10 per 1M after the first 2M | AmazonCloudFront, usagetype=Executions-CloudFrontFunctions (QAZUUEJG8GARJCET), location=Any | 11,406,250 runs (9,406,250 past the free first 2M) | 114,062,500 runs (112,062,500 past the free first 2M) | 0.94 | 11.21 |
| Payouts, database: 4 writes per payout, 1 read per payment | as `novapay-payments` | AmazonDynamoDB, usagetype=WriteRequestUnits / ReadRequestUnits, location=US East (N. Virginia) | 586,433 writes; 2,281,250 reads | 5,864,333 writes; 22,812,500 reads | 0.65 | 6.52 |
| CloudWatch alarms | $0.10 per alarm-month | AmazonCloudWatch, usagetype=CW:AlarmMonitorUsage (EVETVUGEN3MUTMXM), location=US East (N. Virginia) | 4 alarms | 4 alarms | 0.40 | 0.40 |
| Status checker (Lambda + metric reads), unchanged | as Lambda; $0.01 per 1,000 API requests | AWSLambda as above; AmazonCloudWatch, usagetype=CW:Requests (UTXVGKBT732UDP5N), location=US East (N. Virginia); usage from PRICES.md rows 4, 7 | 8,760 runs; 4,779.8 GB-s; 26,432 metric reads | 8,760 runs; 4,779.8 GB-s; 26,432 metric reads | 0.33 | 0.33 |
| S3 receipt storage, 1,245 B per receipt, 1 month of receipts | $0.023 per GB-month (first 50 TB) | AmazonS3, usagetype=TimedStorage-ByteHrs (WP9ANXZGBYYSGJEA), location=US East (N. Virginia) | 2.84 GB-month | 28.40 GB-month | 0.07 | 0.65 |
| Payouts compute: 100 ms per payout, 256 MB arm64, batches of 100 | as `novapay-api` | AWSLambda, as `novapay-api` row | 3,665 GB-s; 1,467 calls | 36,652 GB-s; 14,661 calls | 0.05 | 0.49 |
| DynamoDB refunds + ledger: 4 writes per refund | $0.625 per 1M writes | AmazonDynamoDB, usagetype=WriteRequestUnits, location=US East (N. Virginia) | 54,750 writes | 547,500 writes | 0.03 | 0.34 |
| KMS requests (cold starts) | $0.03 per 10,000 | awskms, usagetype=us-east-1-KMS-Requests (MFEBZPX8NHM5FY7Z), location=US East (N. Virginia) | 3,103 requests | 31,030 requests | 0.01 | 0.09 |
| Scheduler runs, DynamoDB storage (month 1, first 25 GB free), SSM, VPC | $0.00 in these quantities | AWSEvents USE1-ScheduledInvocation (UYXR5PNB8BYSVPGV, first 14M free); AmazonDynamoDB TimedStorage-ByteHrs (F3E2EDSYC6ZNW7XP); PRICES.md rows 22-24 | under the free tiers | under the free tiers | 0.00 | 0.00 |
| **Total** | | | | | **85.51** | **850.35** |

## Option (c): option (b) plus a second region for Checkout

| Piece | Unit price | Source | Quantity at 1× | Quantity at 10× | $/month at 1× | $/month at 10× |
|---|---|---|---|---|---:|---:|
| Lambda `novapay-api`, 256 MB arm64, 3.05 s per call | $0.0000133334 per GB-s; $0.20 per 1M calls | AWSLambda, usagetype=Lambda-GB-Second-ARM (SKU 72SBSFWPMDTH8S3J, tier 1) and usagetype=Request-ARM (K7BX6567RJ67A2KE), location=US East (N. Virginia) | 2,751,188 calls; 2,097,780 GB-s | 27,511,875 calls; 20,977,805 GB-s | 28.52 | 285.21 |
| CloudFront data out, 100 KB per payment | $0.085 per GB (first 10 TB) | AmazonCloudFront, usagetype=US-DataTransfer-Out-Bytes (GV2WFGX37Q9PDSHF), US edge locations (no location attribute in the Price List) | 228.1 GB | 2,281.3 GB | 19.39 | 193.91 |
| CloudFront requests, 5 per payment | $0.01 per 10,000 | AmazonCloudFront, usagetype=US-Requests-Tier2-HTTPS (NPFD6SEH9MXS8M4J), location=United States | 11,406,250 requests | 114,062,500 requests | 11.41 | 114.06 |
| S3 receipt writes, 1 per payment | $0.005 per 1,000 PUT | AmazonS3, usagetype=Requests-Tier1 (E9YHNFENF4XQBZR6), location=US East (N. Virginia) | 2,281,250 PUTs | 22,812,500 PUTs | 11.41 | 114.06 |
| DynamoDB `novapay-payments` + index: 2 writes, 2 reads per payment | $0.625 per 1M writes; $0.125 per 1M reads | AmazonDynamoDB, usagetype=WriteRequestUnits (FGXVD96DKJMUASY3) and ReadRequestUnits (4W4ZMC46EHE8XTTZ), location=US East (N. Virginia) | 4,562,500 writes; 4,562,500 reads | 45,625,000 writes; 45,625,000 reads | 3.42 | 34.22 |
| **us-west-2** payments replica (global table): 1 replicated write + 1 index write per payment; 1 KB per payment across regions | $0.625 per 1M replicated writes; $0.625 per 1M writes; $0.02 per GB | AmazonDynamoDB, usagetype=USW2-ReplWriteRequestUnits (3VHHM5XHVVVUCGAJ) and USW2-WriteRequestUnits (4G4G98VBTENWGY5R), location=US West (Oregon); AWSDataTransfer, usagetype=USE1-USW2-AWS-Out-Bytes (XGXYRYWGNXSSEUVT) | 2,281,250 replicated writes + 2,281,250 index writes; 2.28 GB copied | 22,812,500 replicated writes + 22,812,500 index writes; 22.81 GB copied | 2.90 | 28.97 |
| DynamoDB `novapay-ledger` + index: 2 writes per payment | $0.625 per 1M writes | AmazonDynamoDB, usagetype=WriteRequestUnits (FGXVD96DKJMUASY3), location=US East (N. Virginia) | 4,562,500 writes | 45,625,000 writes | 2.85 | 28.52 |
| API Gateway HTTP API: 1 request per payment and per refund | $1.00 per 1M (first 300M) | AmazonApiGateway, usagetype=USE1-ApiGatewayHttpRequest (FC2TWT2UEPTBKVBX), location=US East (N. Virginia) | 2,294,938 requests | 22,949,375 requests | 2.29 | 22.95 |
| EventBridge bus `novapay`: 1 event per payment | $1.00 per 1M | AWSEvents, usagetype=USE1-Event-64K-Chunks (ZA92ERYNKX457AJD, custom events), location=US East (N. Virginia) | 2,281,250 events | 22,812,500 events | 2.28 | 22.81 |
| CloudWatch Logs: 1 KB per API call, kept | $0.50 per GB in; $0.03 per GB-month | AmazonCloudWatch, usagetype=USE1-DataProcessing-Bytes (S8QGXX5R2BKKMDSJ) and USE1-TimedStorage-ByteHrs (6K9ADYQAHV5KX9KZ), location=US East (N. Virginia) | 2.75 GB in and kept | 27.51 GB in and kept | 1.46 | 14.58 |
| CloudFront function `novapay-rewrite`: 1 run per request | $0.10 per 1M after the first 2M | AmazonCloudFront, usagetype=Executions-CloudFrontFunctions (QAZUUEJG8GARJCET), location=Any | 11,406,250 runs (9,406,250 past the free first 2M) | 114,062,500 runs (112,062,500 past the free first 2M) | 0.94 | 11.21 |
| Payouts, database: 4 writes per payout, 1 read per payment | as `novapay-payments` | AmazonDynamoDB, usagetype=WriteRequestUnits / ReadRequestUnits, location=US East (N. Virginia) | 586,433 writes; 2,281,250 reads | 5,864,333 writes; 22,812,500 reads | 0.65 | 6.52 |
| CloudWatch alarms | $0.10 per alarm-month | AmazonCloudWatch, usagetype=CW:AlarmMonitorUsage (EVETVUGEN3MUTMXM), location=US East (N. Virginia) | 4 alarms | 4 alarms | 0.40 | 0.40 |
| Status checker (Lambda + metric reads), unchanged | as Lambda; $0.01 per 1,000 API requests | AWSLambda as above; AmazonCloudWatch, usagetype=CW:Requests (UTXVGKBT732UDP5N), location=US East (N. Virginia); usage from PRICES.md rows 4, 7 | 8,760 runs; 4,779.8 GB-s; 26,432 metric reads | 8,760 runs; 4,779.8 GB-s; 26,432 metric reads | 0.33 | 0.33 |
| S3 receipt storage, 1,245 B per receipt, 1 month of receipts | $0.023 per GB-month (first 50 TB) | AmazonS3, usagetype=TimedStorage-ByteHrs (WP9ANXZGBYYSGJEA), location=US East (N. Virginia) | 2.84 GB-month | 28.40 GB-month | 0.07 | 0.65 |
| Payouts compute: 100 ms per payout, 256 MB arm64, batches of 100 | as `novapay-api` | AWSLambda, as `novapay-api` row | 3,665 GB-s; 1,467 calls | 36,652 GB-s; 14,661 calls | 0.05 | 0.49 |
| DynamoDB refunds + ledger: 4 writes per refund | $0.625 per 1M writes | AmazonDynamoDB, usagetype=WriteRequestUnits, location=US East (N. Virginia) | 54,750 writes | 547,500 writes | 0.03 | 0.34 |
| KMS requests (cold starts) | $0.03 per 10,000 | awskms, usagetype=us-east-1-KMS-Requests (MFEBZPX8NHM5FY7Z), location=US East (N. Virginia) | 3,103 requests | 31,030 requests | 0.01 | 0.09 |
| **us-west-2** standby Checkout: CloudFront, HTTP API, Lambda (paid per use) | $1.00 per 1M API requests; Lambda as above | AmazonApiGateway, usagetype=USW2-ApiGatewayHttpRequest (3SQQ3927Z9JFR3Z7); AWSLambda, usagetype=USW2-Lambda-GB-Second-ARM (T3BEHFG5V4TZDT76) / USW2-Request-ARM (6SKZPR8753NAAQ4W), location=US West (Oregon) | 0 requests (standby) | 0 requests (standby) | 0.00 | 0.00 |
| Scheduler runs, DynamoDB storage (month 1, first 25 GB free), SSM, VPC | $0.00 in these quantities | AWSEvents USE1-ScheduledInvocation (UYXR5PNB8BYSVPGV, first 14M free); AmazonDynamoDB TimedStorage-ByteHrs (F3E2EDSYC6ZNW7XP); PRICES.md rows 22-24 | under the free tiers | under the free tiers | 0.00 | 0.00 |
| **Total** | | | | | **88.41** | **879.32** |

## Option (d): option (c) plus the whole of NovaPay in the second region

Asked for by Dana herself, so her answer 3 (Checkout only) does not limit it. Option (d) is option (c) plus copies of the
other three tables and the receipts bucket in us-west-2, and standby payments code, event bus and payouts function there
(paid per use, $0 while us-east-1 is up). Same write counts as option (b); each us-east-1 write pair is 1 base-table
write (replicated write) + 1 index write (a normal write in us-west-2), and 1 KB is copied across regions per base write.
Priced 2026-12-22; failover routing (R17) is not designed, so not priced.

| Piece | Unit price | Source | Quantity at 1× | Quantity at 10× | $/month at 1× | $/month at 10× |
|---|---|---|---|---|---:|---:|
| Everything in option (c), rows as in the table above | as above | as above | as above | as above | 88.41 | 879.32 |
| **us-west-2** ledger replica (payment side): 1 replicated + 1 index write per payment; 1 KB copied | $0.625 per 1M replicated writes; $0.625 per 1M writes; $0.02 per GB | AmazonDynamoDB, usagetype=USW2-ReplWriteRequestUnits (3VHHM5XHVVVUCGAJ) and USW2-WriteRequestUnits (4G4G98VBTENWGY5R), location=US West (Oregon); AWSDataTransfer, usagetype=USE1-USW2-AWS-Out-Bytes (XGXYRYWGNXSSEUVT) | 2,281,250 + 2,281,250 writes; 2.28 GB | 22,812,500 + 22,812,500 writes; 22.81 GB | 2.90 | 28.97 |
| **us-west-2** payouts + ledger replicas (payout side): half of 4 writes per payout replicated, half index | as above | as above | 293,217 + 293,217 writes; 0.29 GB | 2,932,167 + 2,932,167 writes; 2.93 GB | 0.37 | 3.72 |
| **us-west-2** refunds + ledger replicas: half of 4 writes per refund replicated, half index | as above | as above | 27,375 + 27,375 writes; 0.03 GB | 273,750 + 273,750 writes; 0.27 GB | 0.03 | 0.35 |
| **us-west-2** receipts replica (S3 replication): 1 PUT per receipt, 1,245 B each, 1 month of receipts stored, copied across regions | $0.005 per 1,000 PUT; $0.023 per GB-month (first 50 TB); $0.02 per GB | AmazonS3, usagetype=USW2-Requests-Tier1 (D4PMUVH6F64HK2D6) and USW2-TimedStorage-ByteHrs (Z3FQZG73HYSPVABR), location=US West (Oregon); AWSDataTransfer, usagetype=USE1-USW2-AWS-Out-Bytes (XGXYRYWGNXSSEUVT) | 2,281,250 PUTs; 2.84 GB-month; 2.84 GB | 22,812,500 PUTs; 28.40 GB-month; 28.40 GB | 11.53 | 115.28 |
| **us-west-2** standby payments code, HTTP API, event bus, payouts schedule + function (paid per use) | as option (c)'s standby row | as option (c)'s standby row; Scheduler inside the free first 14M runs | 0 (standby) | 0 (standby) | 0.00 | 0.00 |
| **Total** | | | | | **103.24** | **1,027.65** |

Option (d) total = option (c)'s total (rounded to the cent, as shown) + the exact cost of the four new rows, so it can
differ from a fully exact sum by up to a cent. Not in the total: replica storage of the four tables (as in option (c)),
and a day of real failover traffic in us-west-2 (about 1/30 of a month of traffic there).

Each total is computed from the exact amounts, so the rounded rows can differ from the total by a cent.
**Low case:** if `novapay-api` takes 300 ms per call instead of 3.05 s, the totals are (a) $62.41 / $603.86, (b) $60.29 / $598.16, (c) $63.19 / $627.13 and (d) $78.02 / $775.46 at 1× / 10×.

## Summary

| Option | $/month 1× | $/month 10× | ≤ $3,000 at 10×? | Paid by 22:00 at 10×? | Biggest cost driver at 10× |
|---|---:|---:|---|---|---|
| (a) keep the old server, make it bigger | 87.63 | 856.05 | yes (29%) | **NO**: the 6 h run from 18:00 ends near 00:00 | Lambda `novapay-api` compute, $285.21 (the old server is $5.00) |
| (b) retire the old server | 85.51 | 850.35 | yes (28%) | yes, only if the payouts function runs in batches, each payout once (R14, not built yet) | Lambda `novapay-api` compute, $285.21 |
| (c) (b) plus Checkout in us-west-2 | 88.41 | 879.32 | yes (29%) | yes, same condition as (b) | Lambda `novapay-api` compute, $285.21 (us-west-2 adds $28.97) |
| (d) (c) plus the whole of NovaPay in us-west-2 | 103.24 | 1,027.65 | yes (34%) | yes, same condition as (b), and only if payouts run in ONE region each evening (R16) | Lambda `novapay-api` compute, $285.21 (us-west-2 adds $177.30: receipts replica $115.28 is the biggest part) |

These totals are the same as prices.md, to the cent.
**What drives the cost:** customer traffic. The API function's compute and CloudFront (data out plus requests) make up about 70% of each option's bill at 10× ($285.21 + $193.91 + $114.06 = $593.18: 70% of (b), 69% of (a), 67% of (c)). The old server is under 1%.

## Assumptions (detail in [prices.md](prices.md))
- Dana's numbers (`specs/10x-brief.md`):
  - 4,820 / 48,200 merchants.
  - 75,000 / 750,000 payments a day, so 2,281,250 / 22,812,500 a month.
  - 450 / 4,500 refunds a day.
  - 1 payout per merchant per evening, made exactly once.
- Old server (a), t4g.small: on from the 17:55 wake-up, through the 35 min / 6 h run (brief), plus 30 idle minutes before it stops itself (the safe side). That is 1.1667 / 6.5833 h a day, so 35.5 / 200.2 h a month. CloudTrail measured ~26 min a day for the one sample merchant (PRICES.md row 5). With that, 1× would be 13.1 h. No CPU-credit charge is assumed; the worst case adds $11.68 at 10×.
- Measured in PRICES.md: 1.2 API calls per payment; 3.05 s per call at 256 MB; 2 payment writes and 2 ledger writes per payment; 1 receipt (1,245 B) and 1 event per payment.
- Our assumptions:
  - 5 CloudFront requests and 100 KB per payment.
  - 2 reads per payment.
  - 1 API Gateway request per payment and per refund.
  - 1 KB of logs per call.
  - Payouts in batches of 100, at 100 ms per payout.
  - 4 writes per refund.
- (c): every payment write is copied to us-west-2. Checkout there takes no traffic unless us-east-1 fails; a failover day at 10× would add about $21.14. **Gap: no failover routing is priced.**
- Storage is priced for 1 month of data. After 12 months at 10× it adds about $57 a month (about $21 more for (c)'s replica). Every option still stays under $3,000.

**Free allowance:** Lambda, CloudFront (1 TB, 10M requests), CloudWatch and KMS free tiers would take about $37 a month off at 1× and about $105 at 10×. The ranking does not change. No Cost Explorer calls were made.
