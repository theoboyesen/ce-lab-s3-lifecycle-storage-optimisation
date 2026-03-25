# S3 Storage Optimization Report

## Current State

| Bucket  | Objects | Size    | Storage Class | Monthly Cost |
| ------- | ------- | ------- | ------------- | ------------ |
| logs    | 20      | 6.2 MB  | STANDARD      | $0.00014     |
| data    | 5       | 10.1 MB | STANDARD      | $0.00023     |
| archive | 3       | 17.3 MB | STANDARD      | $0.00040     |

## Lifecycle Policies Applied

### Logs Bucket

* Days 0-29: S3 Standard (active access)
* Days 30-89: S3 Standard-IA (occasional access)
* Days 90-364: S3 Glacier Flexible Retrieval (rare access)
* Day 365: Delete (retention policy)

### Data Bucket

* Days 0-29: S3 Standard
* Day 30+: S3 Intelligent-Tiering (auto-optimized)
* Day 90+: Archive Access tier (within IT)
* Day 180+: Deep Archive Access tier (within IT)

## Projected Savings

* Monthly savings: ~$0.00058 (~75% reduction)
* Annual savings: ~$0.007
