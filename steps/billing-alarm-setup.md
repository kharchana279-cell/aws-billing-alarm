# AWS Billing Alarm – Step-by-Step Setup

## Step 1: Enable CloudWatch Billing Alerts
1. Go to AWS Console → Billing & Cost Management
2. Open Billing Preferences
3. Enable CloudWatch billing alerts
4. Save changes

## Step 2: Create SNS Topic
1. Open Amazon SNS
2. Create a standard topic
3. Add an email subscription
4. Confirm subscription from email

## Step 3: Create CloudWatch Billing Alarm
1. Open CloudWatch (Region: us-east-1)
2. Create Alarm → Select Metric
3. Choose Billing → Total Estimated Charge
4. Set threshold (example: $10)
5. Configure SNS notification
6. Create alarm

## Result
An email notification is sent when AWS estimated charges exceed the configured
threshold.
