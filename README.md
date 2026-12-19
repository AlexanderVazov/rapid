# RAPID: Real-time Automated Patching of Infrastructure Drift

An event-driven, serverless system that detects cloud security misconfigurations in real time and fixes them automatically.

## How it works

```
cloud event (CloudTrail / AWS Config)
        → EventBridge rule (pattern match)
        → Lambda handler (detect)
        → remediation via boto3 (fix)
        → audit log
```

## Scenarios

- [ ] Security group with port 22 open to 0.0.0.0/0
- [ ] Public S3 bucket