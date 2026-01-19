# AWS Billing Alarm using CloudWatch

This project demonstrates how to monitor AWS estimated billing charges using
Amazon CloudWatch and receive email notifications when a defined cost threshold
is exceeded.

## Services Used
- AWS Billing & Cost Management
- Amazon CloudWatch
- Amazon SNS

## Features
- Monitors total estimated AWS charges
- Sends email notifications when billing exceeds a threshold
- Helps prevent unexpected AWS costs

## Implementation Approaches
- AWS Console (Manual Setup)
- Infrastructure as Code using CloudFormation

## Folder Structure
- `docs/` – Step-by-step explanation
- `cloudformation/` – Infrastructure as Code template
- `screenshots/` – Proof of console configuration

## Outcome
An automated alerting mechanism that notifies users when AWS costs exceed
the defined limit.
