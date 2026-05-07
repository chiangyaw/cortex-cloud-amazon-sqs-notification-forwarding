# Cortex Cloud to Amazon SQS Notification Forwarding Guide

This guide outlines the process for configuring **Cortex XSIAM/XDR** to forward notifications to an **Amazon SQS** queue using **OIDC (OpenID Connect)** federation.

---

## Phase 1: Cortex Gateway Egress Configuration
*Note: This must be done in the Cortex Gateway, not the XSIAM/XDR console.*

1. Log in to the **Cortex Gateway**.
2. Navigate to **Permission Management** > **Egress Configurations**.
3. Select your **Account** and **Tenant**.
4. Set **Flow** to `External storage: AWS SQS`.
5. Set **Path** to your **Queue Name only** (e.g., `Cortex-Notifications-Queue`).
   * **CRITICAL**: Do *not* include the URL, `https://`, or the region. Just the name.
6. Click **Add**.

---

## Phase 2: Create the Amazon SQS Queue
1. Log in to the **AWS Console** and go to **SQS**.
2. Click **Create queue**.
3. Type: **Standard**.
4. Name: Match the name used in Phase 1 (e.g., `Cortex-Notifications-Queue`).
5. Click **Create queue**.
6. **Note the Queue URL and ARN** for later steps.

---

## Phase 3: Setup AWS IAM (OIDC Handshake)

### 1. Create the Identity Provider
1. Go to **IAM** > **Identity Providers**.
2. Click **Add provider** > **OpenID Connect**.
3. **Provider URL**: `https://accounts.google.com` (Click "Get thumbprint").
4. **Audience**: Paste the **Authorized Party ID** (found in your Cortex console under *Settings > Integrations > External Apps > Amazon SQS*).
5. Click **Add provider**.



### 2. Create the IAM Policy
Create a policy named `CortexSQSForwardingPolicy` with this JSON (Replace `<YOUR_SQS_ARN>`):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CortexSqsPermissions",
            "Effect": "Allow",
            "Action": [
                "sqs:SendMessage",
                "sqs:GetQueueAttributes",
                "sqs:ListQueues"
            ],
            "Resource": "<YOUR_SQS_ARN>"
        }
    ]
}
```

### 3. Create the IAM Role
1. Go to **IAM** > **Roles** > **Create role**.
2. Select **Custom trust policy** and use the following JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<YOUR_AWS_ACCOUNT_ID>:oidc-provider/accounts.google.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "accounts.google.com:sub": "<YOUR_CORTEX_AUTHORIZED_PARTY_ID>"
        }
      }
    }
  ]
}
```
3. Attach the `CortexSQSForwardingPolicy`.
4. Name the role (e.g., `CortexForwardingRole`) and **Copy the Role ARN**.

---

## Phase 4: Finalize Cortex Integration
1. In Cortex, go to **Settings** > **Configurations** > **Integrations** > **External Applications**.
2. Add **Amazon SQS**.
3. **Queue URL**: Enter the full URL from Phase 2.
4. Click **Verify** (If this fails, check Phase 1).
5. Enter the **Role ARN**, select the **Region**, and click **Test/Connect**.

---

## Phase 5: Create Forwarding Rules
1. Go to **Settings** > **Configurations** > **General** > **Notifications**.
2. Click **Add Forwarding Configuration**.
3. Set your log filters and select your **Amazon SQS** instance as the destination.
4. **Save**.
```