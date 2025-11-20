# AWS IAM Project: Tag-Based EC2 Access Control

## 1. Project Overview

[cite_start]This project demonstrates how to implement granular access control for AWS EC2 instances using **Identity and Access Management (IAM)** policies based on **resource tags**[cite: 3].

| Detail | Value |
| :--- | :--- |
| **Goal** | [cite_start]Secure AWS EC2 instances using IAM[cite: 4]. |
| **Services Used** | [cite_start]IAM (Identity and Access Management), EC2 (Elastic Compute Cloud), Policy Simulator[cite: 7]. |
| **Estimated Time** | [cite_start]1.5 to 2 hours[cite: 5]. |

## 2. IAM Policy Definition

The core of this project is a single IAM policy designed to restrict user actions based on the `Environment` tag of an EC2 instance.

### [cite_start]Policy Objectives[cite: 16]:

* Allows full EC2 access (`ec2:*`) only to instances tagged `development`.
* Allows read-only access (`ec2:Describe*`) to all EC2 instances.
* Denies the creation or deletion of tags (`ec2:DeleteTags`, `ec2:CreateTags`) globally.

### `policies/ec2-access-policy.json`

The complete policy JSON is provided below. [cite_start]You should save this policy in your AWS account (e.g., named `EnvironmentPolicy` as seen in the screenshots) and attach it to the `dev-group`[cite: 17, 24].

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/Env": "development"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:Describe*",
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "ec2:DeleteTags",
        "ec2:CreateTags"
      ],
      "Resource": "*"
    }
  ]
}
