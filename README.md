# Lab M7.07 - S3 Lifecycle Policies and Storage Optimization

## What I Did

* Created three S3 buckets simulating logs, analytics, and compliance data tiers
* Uploaded sample objects to represent real-world storage patterns (logs, datasets, archives)
* Analyzed storage usage using AWS CLI and established a cost baseline
* Applied lifecycle policies: Standard → IA → Glacier → Delete for logs
* Configured Intelligent-Tiering for analytics data with archive tiers enabled
* Enabled S3 Storage Lens for account-wide monitoring and visibility

## Key Findings

* 100% of stored data was initially in S3 Standard despite being suitable for cheaper storage tiers
* Lifecycle policies projected to save ~$0.00058/month (~75% reduction)
* Intelligent-Tiering eliminates the need to predict access patterns and optimizes costs automatically
* Multipart upload cleanup prevents hidden storage costs from incomplete uploads
* Storage Lens provides centralized visibility into storage usage and optimization opportunities

## Screenshots

* s3-buckets-with-tags.png (S3 bucket creation and tagging)
* s3-bucket-objects.png (Uploaded objects and folder structure)
* s3-storage-analysis.png (CLI storage usage summary)
* s3-lifecycle-policy.png (Lifecycle rules for logs bucket)
* s3-intelligent-tiering.png (Data bucket tiering configuration)
* s3-storage-lens.png (Storage Lens dashboard/configuration)

# Submit