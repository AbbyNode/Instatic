# Access & Security

Manage who can do what. Instatic has roles, capabilities, two-factor authentication, session management, and an audit log.

---

## Overview

```mermaid
graph TD
    A[User account] --> B[Role]
    B --> C[Capabilities\n36 fine-grained permissions]
    C --> D[Access to features]
    A --> E[Active sessions\ntoken-based]
    A --> F[Two-factor auth\nTOTP]
    D --> G[Create/edit content]
    D --> H[Manage users]
    D --> I[Access AI agent]
    D --> J[Install plugins]
    D --> K[View audit log]
```

---

## Users

### Creating a user

1. Go to **Settings → Users & Roles**.
2. Click **Invite user** (or **New user**).
3. Enter the email address and display name.
4. Assign a role.
5. Send the invite (or copy the setup link).

The new user follows an email link to set their password on first login.

### User actions

| Action | Where |
|---|---|
| Change own password | Account menu → Change password |
| Change own email | Account menu → Profile |
| Enable two-factor auth | Account menu → Two-factor auth |
| Admin: reset a user's password | Settings → Users → select user → Reset password |
| Admin: suspend a user | Settings → Users → select user → Suspend |
| Admin: delete a user | Settings → Users → select user → Delete |

---

## Roles

A role is a named set of capabilities. Every user has exactly one role.

### Built-in roles

| Role | Typical capabilities |
|---|---|
| **Owner** | Full access to everything |
| **Admin** | Full access except some user management |
| **Editor** | Create/edit/publish content; no settings access |
| **Author** | Create/edit their own content; cannot publish |
| **Viewer** | Read-only access to admin |

### Custom roles

You can create custom roles with any combination of the 36 capabilities. This is useful for:

- A "Media manager" who can upload media but not edit pages.
- A "Form viewer" who can read form submissions but nothing else.
- A "Plugin manager" who can install/uninstall plugins but not edit content.

To create a custom role:
1. Settings → Users & Roles → Roles.
2. Click **New role**.
3. Name it and select the capabilities.
4. Save.

---

## Capabilities

Capabilities are the atomic units of access control. A role is a bundle of capabilities.

### Content capabilities

| Capability | Allows |
|---|---|
| `canCreateContent` | Create new entries and pages |
| `canEditOwnContent` | Edit content you created |
| `canEditAnyContent` | Edit any user's content |
| `canPublishContent` | Change content status to Published |
| `canDeleteContent` | Delete entries |
| `canManageCollections` | Create/rename/delete collections |

### Media capabilities

| Capability | Allows |
|---|---|
| `canUploadMedia` | Upload files |
| `canDeleteMedia` | Delete files |
| `canManageMediaFolders` | Create/rename/delete folders |

### Site capabilities

| Capability | Allows |
|---|---|
| `canEditSite` | Edit pages in the visual editor |
| `canPublishSite` | Publish the site (bake static files) |
| `canManageDesign` | Edit design tokens and Core Framework settings |
| `canManageClasses` | Create/edit CSS classes |

### Settings capabilities

| Capability | Allows |
|---|---|
| `canManageUsers` | Create/edit/delete other users |
| `canManageRoles` | Create/edit/delete roles |
| `canInstallPlugins` | Install and uninstall plugins |
| `canConfigurePlugins` | Change plugin settings |
| `canManageSiteSettings` | Edit general site settings |

### AI capabilities

| Capability | Allows |
|---|---|
| `ai.chat` | Use the AI chat interface |
| `ai.tools.write` | Let the AI make edits (requires `ai.chat`) |
| `ai.credentials.manage` | Add/remove AI provider credentials |
| `ai.audit.read` | View AI usage logs |

---

## Two-factor authentication (2FA)

Instatic supports **TOTP-based 2FA** (compatible with Google Authenticator, Authy, 1Password, etc.).

### Enabling 2FA

1. Account menu → Two-factor auth.
2. Scan the QR code with your authenticator app.
3. Enter the 6-digit code to confirm.
4. Save your **backup codes** in a safe place — they're used if you lose access to your authenticator.

### Requiring 2FA for a role

Admins can require 2FA for any role in Settings → Users & Roles → Roles → [Role] → Require 2FA.

Users in that role who haven't enabled 2FA will be prompted to do so on their next login.

### Backup codes

When you enable 2FA, you receive 10 one-time backup codes. Store them securely (password manager, printed paper). Each code works once.

To regenerate codes: Account menu → Two-factor auth → Regenerate codes. Old codes are immediately invalidated.

---

## Sessions

Instatic uses token-based sessions. Each login creates a session token stored in a secure cookie.

### Viewing active sessions

Account menu → Profile → Active sessions. You'll see:

- Device and browser
- Last seen date
- IP address (if proxy attribution is enabled)

### Signing out other devices

In the Active sessions list, click **Sign out** next to any session to revoke it. To sign out everywhere: click **Sign out all devices**.

---

## Account lockout

After repeated failed login attempts, an account is temporarily locked. The lockout uses exponential backoff — the delay increases with each failure. This prevents brute-force attacks.

An admin can unlock an account immediately from Settings → Users → [User] → Unlock account.

---

## Step-up authentication

Some sensitive admin actions (deleting a user, signing out all devices, deleting a plugin) require **step-up authentication** — you must re-enter your password (or 2FA code if enabled) to confirm.

This protects against session hijacking: even if someone gets access to an active browser session, they can't perform destructive actions without your credentials.

---

## The Audit Log

Every meaningful admin action writes a row to the audit log. It's append-only — no one can edit or delete past entries.

Go to **Settings → Audit Log** to view:

| Column | Description |
|---|---|
| **When** | Timestamp |
| **Who** | User who performed the action |
| **Action** | What happened (login, page published, user created, plugin installed, etc.) |
| **Target** | The entity affected (page name, user email, plugin ID) |
| **From** | IP address (if attribution is configured) |

### Filtering the audit log

Filter by date range, user, action type, or target. Export to CSV for compliance reporting.

---

## What's next?

- **Deploy with HTTPS** → [Deployment](15-deployment.md)
- **Control AI access** → [AI Agent](11-ai-agent.md)
- **Configure plugin permissions** → [Plugins](12-plugins.md)
