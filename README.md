# Universal SMTP Connection Guide

This guide explains how to configure and connect to any classic SMTP email provider using the Nodemailer-inspired SMTP URL connection string. Our goal is to make SMTP integration simple, consistent, and provider-agnostic, supporting everything from Amazon SES to internal mail servers smoothly.

## The Problem
Depending on your email provider (SendGrid, Mailgun, Amazon SES, Postmark, Google Workspace, etc.), configuring reliable dispatch mechanisms usually results in a messy combination of hostnames, port integers, security flags (TLS/SSL vs STARTTLS), and credential mapping inside environment `.env` files.

## The Solution: Universal SMTP
We use a unified, URL-based connection string as defined by [Nodemailer](https://nodemailer.com/smtp) to power our email dispatch across the architecture.

### Core Connection Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `host` | The mail server hostname | `smtp.sendgrid.net` |
| `port` | The connection port | `465` (SSL), `587` (STARTTLS), or `25` |
| `username` | Your SMTP username | `apikey` |
| `password` | Your SMTP generic password | `SG.xxxxxxxxxx...` |

### Best Practices

1.  **Prefer Secure Ports**: We strongly recommend using port `465` for implicit pure TLS/SSL whenever possible. If your server rejects it, port `587` (STARTTLS) is the industry standard fallback.
2.  **Special Characters**: Passwords for SMTP relays often contain special characters (like `/`, `@`, `?`). **You must URL-encode your username and password** inside the connection string to prevent parsing errors.
3.  **Authentication Types**: Some providers use the username `apikey` universally, while others mandate using the sending email address as the username. Ensure you consult your provider's SMTP relay documentation.

## Connection String Format
We support a standardized connection URL design for easy configuration:

```text
smtp://<username>:<password>@<host>:<port>?secure=<boolean>
```

### Format Breakdown
- **Protocol**: `smtp://` or `smtps://` (smtps forces implicit TLS regardless of query string but standard `smtp://` is preferred).
- **Credentials**: `<username>:<password>` (URL-encoded).
- **Endpoint**: The `<host>` server hostname.
- **Port**: The corresponding integer `<port>`.
- **Query Parameters**:
  - `secure`: `true` forces TLS encryption (port 465). `false` (default for 587) will start unencrypted and optionally upgrade to STARTTLS if the server supports it natively.

### Examples

**SendGrid (Port 465 SSL):**
```text
smtp://apikey:SG.YOUR_SECRET_KEY_HERE@smtp.sendgrid.net:465?secure=true
```

**Amazon SES:**
```text
smtp://AKIAIOSFODNN7EXAMPLE:wJalrXUtnFEMI@email-smtp.us-east-1.amazonaws.com:587?secure=false
```

**Mailgun:**
```text
smtp://postmaster%40mg.yourdomain.com:your_password_here@smtp.mailgun.org:587?secure=false
```
*(Notice how the `@` symbol in `postmaster@mg.yourdomain.com` is safely URL-encoded as `%40`)*

**Google Workspace (App Passwords):**
```text
smtp://support%40yourdomain.com:abcd1234efgh5678@smtp.gmail.com:465?secure=true
```

## Contributing
This is an open standard. If you find a provider that requires special handling, please open an issue or pull request.
