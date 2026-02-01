# Guide: Enable Azure Communication Services (ACS) to Send `DoNotReply` SMTP Emails

This guide walks through how to configure **Azure Communication Services – Email** so you can send emails from a `DoNotReply@yourdomain.com` address using **SMTP**.

> **Scope**
> - Azure Communication Services (ACS) – Email
> - Custom domain sender (`DoNotReply@…`)
> - SMTP relay (username/password)
> - Suitable for applications, appliances, or services that only support SMTP

---

## 1. Prerequisites

Before you begin, ensure you have:

- An **Azure subscription** with permission to create resources
- A **custom domain** you control (e.g. `example.com`)
- Access to manage **DNS records** for the domain
- An Azure AD account with **Contributor** or higher

---

## 2. Create an Azure Communication Services Resource

1. Sign in to the **Azure Portal**
2. Navigate to **Create a resource** → **Communication Services**
3. Select **Azure Communication Services**
4. Fill in the required fields:
   - **Subscription**: your subscription
   - **Resource Group**: create or select one
   - **Resource Name**: e.g. `acs-email-prod`
   - **Data location**: choose the closest region
5. Click **Review + Create** → **Create**

Once deployed, open the ACS resource.

---

## 3. Enable Email in Azure Communication Services

1. In the ACS resource, go to **Email** (left menu)
2. Click **Get started** if Email is not yet enabled
3. Confirm the Email service is **Active**

---

## 4. Add and Verify a Custom Sending Domain

To send email from `DoNotReply@yourdomain.com`, the domain must be verified.

### 4.1 Add Domain

1. In **ACS → Email → Domains**
2. Click **Add domain**
3. Enter your domain (e.g. `example.com`)
4. Choose **Custom domain**

### 4.2 Configure DNS Records

Azure will provide several DNS records. Add **all** of them to your DNS provider:

| Record Type | Purpose |
|-----------|--------|
| TXT | Domain ownership verification |
| TXT (SPF) | Sender Policy Framework |
| CNAME | DKIM signing |
| CNAME | Mail routing |

> ⚠️ DNS propagation may take several minutes to hours.

### 4.3 Verify Domain

- Return to Azure Portal
- Click **Verify** next to the domain
- Status should change to **Verified**

---

## 5. Create a DoNotReply Email Address

Once the domain is verified:

- Any address under the domain becomes valid
- Example sender:
  ```
  DoNotReply@example.com
  ```

No mailbox creation is required—ACS handles delivery.

---

## 6. Enable SMTP Authentication using Entra ID

Azure Communication Services provides an SMTP endpoint that can be authenticated using an **Entra ID (Azure AD) application**.

### 6.1 Register an Application in Entra ID

1. Navigate to **Azure Active Directory** in the Azure Portal.
2. Go to **App registrations** and click **New registration**.
3. Give your application a name (e.g., `acs-smtp-sender`).
4. For **Supported account types**, select **"Accounts in this organizational directory only"**.
5. Click **Register**.
6. Copy the **Application (client) ID** and **Directory (tenant) ID**—you will need them later.

### 6.2 Create a Client Secret

1. In your newly created app registration, go to **Certificates & secrets**.
2. Click **New client secret**.
3. Provide a description and choose an expiration period.
4. **Immediately copy the secret's value**. This is your password, and it will not be shown again.

### 6.3 Grant Permissions to the Application

1. Navigate to your **Azure Communication Services** resource.
2. Go to **Access control (IAM)**.
3. Click **Add** → **Add role assignment**.
4. Select the **"Communication and Email Service Owner"** role.
5. For **Assign access to**, choose **User, group, or service principal**.
6. Find your application by name (e.g., `acs-smtp-sender`) and select it.
7. Click **Save**.

### 6.4 Configure Your Application or Service

Use the following SMTP configuration:

| Setting | Value |
|------|------|
| SMTP Server | Provided by ACS (e.g., `smtp.azurecomm.net`) |
| Port | 587 |
| Encryption | STARTTLS |
| Username | A composite string: `<ACS-Resource-Name>.<App-ID>.<Tenant-ID>` |
| Password | The client secret you created |
| From Address | `DoNotReply@example.com` |

- **`<ACS-Resource-Name>`**: The name of your Azure Communication Services resource.
- **`<App-ID>`**: The Application (client) ID of your Entra ID app.
- **`<Tenant-ID>`**: The Directory (tenant) ID of your Entra ID.

**Example Username:**
`acs-email-prod.xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

### Example (Generic SMTP)

```
From: DoNotReply@example.com
SMTP Host: smtp.azurecomm.net
Port: 587
TLS: Enabled
Authentication: Yes
Username: acs-email-prod.xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Password: <Your-Client-Secret>
```

### Reference
- [Authenticate an SMTP client connection with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/email/send-email-smtp/smtp-authentication?tabs=built-in-role)

---

## 7. Test Email Delivery

1. Send a test email to an external address (e.g. Gmail)
2. Verify:
   - Email is delivered
   - Sender address shows `DoNotReply@yourdomain.com`
   - SPF/DKIM pass (check email headers)

---

## 8. Best Practices for DoNotReply Addresses

- Do not accept inbound replies (no mailbox required)
- Add a footer such as:
  > "This is an automated message. Please do not reply."
- Configure **SPF, DKIM, and DMARC** for best deliverability
- Monitor email metrics in **ACS → Email → Metrics**

---

## 9. Security & Limits

- Rotate SMTP credentials periodically
- Restrict access to credentials
- Be aware of ACS sending limits and throttling
- Avoid sending spam or bulk unsolicited emails

---

## 10. Troubleshooting

| Issue | Resolution |
|-----|-----------|
| Emails not delivered | Check DNS verification status |
| SPF/DKIM fail | Ensure records are correct and propagated |
| Authentication error | Regenerate SMTP credentials |
| From address rejected | Ensure domain is verified |

---

## 11. Summary

You have successfully:

- Created an Azure Communication Services resource
- Enabled Email service
- Verified a custom domain
- Configured SMTP authentication
- Sent emails from `DoNotReply@yourdomain.com`

This setup is ideal for applications, Open OnDemand portals, FreeIPA notifications, monitoring systems, and other infrastructure services that require SMTP-only email delivery.

---

## 12. Optional Next Steps
- Configure DMARC reporting
- Integrate with Azure Monitor alerts
- Use ACS Email APIs for advanced workflows
