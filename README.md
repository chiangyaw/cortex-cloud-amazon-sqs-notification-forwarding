# Cortex Cloud to Amazon SQS Notification Forwarding Guide

This guide outlines the step-by-step process for configuring **Cortex Cloud/XSIAM/XDR** to forward notifications to an **Amazon SQS** queue using **AWS IAM Role** & **OIDC (OpenID Connect)** federation.

---

## Architecture Overview
Cortex Cloud (running on Google Cloud) uses a Google-signed OIDC token to authenticate with AWS. This removes the need for static IAM User Access Keys.

1. **Cortex Gateway**: Whitelists the outbound connection.
2. **AWS OIDC Provider**: Trusts Google as an identity source.
3. **AWS IAM Role**: Grants Cortex permission to write to the SQS queue based on a unique 'Authorized Party ID'.
4. **Cortex Application**: Sends the actual log/alert payload.

---

## Phase 1: Cortex Gateway Egress Configuration
Before AWS configuration, you must allow Cortex to communicate with your specific SQS queue.

1. Log in to the **Cortex Gateway**.
2. Navigate to **Permission Management** > **Egress Configurations**.
3. Select your **Account** and **Tenant**.
4. Set **Flow** to `External storage: AWS SQS`.
5. Set **Path** to your **Queue Name only** (e.g., `Cortex-Notifications-Queue`).
   * **IMPORTANT**: Do *not* include the URL, `https://`, or the region. Just the name.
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

## Phase 3: Setup AWS IAM (The OIDC Handshake)

### 1. Create the Identity Provider
1. Go to **IAM** > **Identity Providers**.
2. Click **Add provider**.
3. Select **OpenID Connect**.
4. **Provider URL**: `https://accounts.google.com` (Click "Get thumbprint").
5. **Audience**: Paste the **Authorized Party ID** (found in your Cortex console under *Settings > Integrations > External Apps > Amazon SQS*).
6. Click **Add provider**.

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
2. Select **Custom trust policy**.
3. Use the following JSON (Replace placeholders):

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
4. Attach the `CortexSQSForwardingPolicy` created in the previous step.
5. Name the role (e.g., `CortexForwardingRole`) and save it. **Copy the Role ARN**.

---

## Phase 4: Configure the External Application in Cortex
1. In your Cortex console, go to **Settings** > **Configurations** > **Integrations** > **External Applications**.
2. Click **Add Application** > **Amazon SQS**.
3. **Queue URL**: Enter the full SQS URL from Phase 2.
4. Click **Verify**. 
   * *If verification fails, check the Egress Path in the Gateway (Phase 1).*
5. Enter the **Role ARN** from Phase 3.
6. Select the correct **Region**.
7. Click **Test** and then **Connect**.

---

## Phase 5: Create Forwarding Rules
1. Go to **Settings** > **Configurations** > **General** > **Notifications**.
2. Click **Add Forwarding Configuration**.
3. Select your notification type (e.g., Alerts, Analytics, or Cases).
4. Apply your desired filters.
5. Under **Destination**, select your newly created **Amazon SQS** instance.
6. Click **Save**.

---

## Troubleshooting "Test Failed"
| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Verify Fails** | Gateway Egress Path | Ensure the Egress path is *only* the queue name, no URL/ARN. |
| **Test Fails** | Trust Relationship | Ensure the `sub` in the Trust Policy matches the "Authorized Party ID" exactly. |
| **Test Fails** | OIDC Provider | Verify the OIDC Provider Audience in AWS matches the "Authorized Party ID". |
| **No Logs in SQS** | Forwarding Rule | Ensure the Notification Rule is active and filters aren't too restrictive. |
"""

with open('Cortex_SQS_Setup_Guide.md', 'w') as f:
    f.write(markdown_content)


```
Your Markdown setup guide is ready for use in your GitHub repository.

[file-tag: code-generated-file-0-1778136150030488592]

### Setup Overview
The OIDC (OpenID Connect) method is the most secure way to connect Cortex to AWS because it uses short-lived tokens and cryptographic identity verification rather than static access keys.



---

### Cortex to AWS SQS Setup Guide (Markdown)

```markdown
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