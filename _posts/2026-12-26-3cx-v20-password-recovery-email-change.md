---
layout: post
title: "3CX v20 Password Recovery via Email Change (PostgreSQL)"
description: "How to recover access to a locked-out 3CX v20 user or System Owner account on Debian by updating voicemail.email in PostgreSQL and triggering a Forgot Password reset."
kicker: "3CX v20 / PostgreSQL"
---

In 3CX v20 on Debian, there is no built-in single CLI command to set a plaintext password for a user or System Owner extension. Because passwords are stored as hashed values, the cleanest recovery path—when you cannot access the existing mailbox—is to **temporarily change the user's email address directly in PostgreSQL**, trigger a **Forgot Password** reset link to your own inbox, and then **revert the email address** once you are back in.

> **Disclaimer and prerequisite warning.** Directly modifying the 3CX PostgreSQL database (`database_single`) is an **unsupported community method**. Always record the original email address before making changes and consider taking a backup copy first.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Why `voicemail.email`? (v20 Schema Note)](#why-voicemailemail-v20-schema-note)
- [Step 1: Locate the User Account & Current Email](#step-1-locate-the-user-account--current-email)
- [Step 2: Update the Email Address in PostgreSQL](#step-2-update-the-email-address-in-postgresql)
- [Step 3: Restart Services (If Needed) & Trigger Password Reset](#step-3-restart-services-if-needed--trigger-password-reset)
- [Step 4: Revert the Email Address](#step-4-revert-the-email-address)
- [Troubleshooting & Quick Reference](#troubleshooting--quick-reference)

## Prerequisites

- **Root / `sudo` SSH access** to the 3CX Debian server.
- **Working outbound SMTP / email** configured on the 3CX PBX.
- **Access to a temporary inbox** where you can receive the password reset link.

## Why `voicemail.email`? (v20 Schema Note)

In earlier or alternative schemas you might expect `email` on the `users` table or a `fkiddn` join column. In 3CX v20, `users` only stores the account name (`firstname`, `lastname`) and references `extension.fkiddn` via `fkidextension`. The extension's email address used for notifications and password resets is stored in **`voicemail.email`**, linked by `voicemail.fkiduser` → `users.iduser`.

> **Tip:** You can safely ignore the harmless `could not change directory to "/root": Permission denied` message when running `sudo -u postgres psql` from `/root`.

## Step 1: Locate the User Account & Current Email

SSH into the 3CX Debian server and list users to find the target `iduser`:

```bash
sudo -u postgres psql -d database_single -c "SELECT iduser, fkidextension, firstname, lastname FROM users;"
```

Once you have the `iduser` (for example, `1`), inspect the current email address linked in the `voicemail` table:

```bash
sudo -u postgres psql -d database_single -c "SELECT u.iduser, u.firstname, u.lastname, v.email FROM users u JOIN voicemail v ON u.iduser = v.fkiduser WHERE u.iduser = <IDUSER>;"
```

**Important:** Note down the original email address so you can revert it after regaining access.

## Step 2: Update the Email Address in PostgreSQL

Update `voicemail.email` to the email address where you want to receive the reset link:

```bash
sudo -u postgres psql -d database_single -c "UPDATE voicemail SET email = '<YOUR-EMAIL>' WHERE fkiduser = <IDUSER>;"
```

PostgreSQL should output:

```text
UPDATE 1
```

Verify the change took effect:

```bash
sudo -u postgres psql -d database_single -c "SELECT u.iduser, u.firstname, u.lastname, v.email FROM users u JOIN voicemail v ON u.iduser = v.fkiduser WHERE u.iduser = <IDUSER>;"
```

## Step 3: Restart Services (If Needed) & Trigger Password Reset

A full OS reboot is not required. However, if 3CX keeps the old email address cached in memory, restart the 3CX services so it reloads the updated value from PostgreSQL:

```bash
sudo systemctl restart 3CX*
```

Then trigger the reset:

- Open the 3CX Web Client login screen (`https://<your-fqdn>/`).
- Click **Forgot Password**.
- Enter the extension number (or the newly updated email address).
- Check your inbox—the reset email typically arrives within 1–2 minutes.
- Follow the link to set a new password and sign in.

## Step 4: Revert the Email Address

Once you have regained access, restore the user's original email address using either method:

- **Via 3CX Admin Console:** Go to **Users** → select the user, change the email back to `<ORIGINAL-EMAIL>`, and save.
- **Via PostgreSQL CLI:** Run the command below.

```bash
sudo -u postgres psql -d database_single -c "UPDATE voicemail SET email = '<ORIGINAL-EMAIL>' WHERE fkiduser = <IDUSER>;"
```

## Troubleshooting & Quick Reference

| Issue | Likely cause | Fix |
| --- | --- | --- |
| **`ERROR: column u.fkiddn does not exist`** | Older query syntax referencing a removed column. | Query `users` joined to `voicemail` on `u.iduser = v.fkiduser` as shown in Step 1. |
| **Reset email never arrives** | 3CX cached the old email, spam filtering, or an SMTP issue. | Check your Spam/Junk folder, run `sudo systemctl restart 3CX*` to reload the DB, and inspect `/var/log/3cx/` mail logs if outbound SMTP is failing. |
| **Need to inspect schema columns** | Different v20 build/update layout. | Run `\d users` or search for email columns with: `SELECT table_name, column_name FROM information_schema.columns WHERE column_name ILIKE '%email%';` |
| **Permission denied on `/root`** | Running `sudo -u postgres` while in `/root`. | Harmless warning—can be ignored, or run `cd /tmp` before running `psql`. |
