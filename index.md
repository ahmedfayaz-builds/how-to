---
layout: default
title: "3CX v20 Commercial License Key Swap (No Reinstall)"
description: "Replace an expired or existing 3CX v20 On-Premise commercial license key without reinstalling. Keep the same FQDN, Debian OS, and PBX configuration."
kicker: "3CX v20 / On-Premise"
---

In 3CX v20, the in-console **Replace License Key** option is restricted for commercial licenses. This guide documents two methods to swap an expired or existing commercial license key for a new key of the **same edition and capacity** (e.g., 48 SC → 48 SC) while retaining your **existing FQDN**, **Debian OS**, and **full PBX configuration**.

> **Disclaimer and prerequisite warning.** Directly modifying the PostgreSQL database (`PBX_LICKEY`) and editing backup XML files are **unsupported community methods**. Always take a full backup and download it off the server before starting.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Phase 1: Backup & Safeguards (Required for Both Methods)](#phase-1-backup--safeguards-required-for-both-methods)
- [Phase 2: Release the FQDN from the Old Key](#phase-2-release-the-fqdn-from-the-old-key)
- [Phase 3: Commit Registration Details to the New Key](#phase-3-commit-registration-details-to-the-new-key)
- [Method 1: In-Place PostgreSQL Swap (Fastest, Zero Reinstall)](#method-1-in-place-postgresql-swap-fastest-zero-reinstall)
- [Method 2 (Fallback): Edit License Key in Backup `.zip` & Restore](#method-2-fallback-edit-license-key-in-backup-zip--restore)
- [Troubleshooting & Quick Reference](#troubleshooting--quick-reference)

## Prerequisites

- **Root / `sudo` SSH access** to the 3CX Debian server.
- **Customer 3CX Portal** access (to disconnect/release the FQDN from the old key).
- **3CX Partner Portal** access (to populate registration details on the new key).
- **Matching license tier:** Both old and new keys should match in edition and simultaneous call capacity (e.g., `PRO 48 SC` → `PRO 48 SC`).
- **Registration details on hand:** Company Name, Email, Phone Number, and Country.

## Phase 1: Backup & Safeguards (Required for Both Methods)

1. Log in to the **3CX Admin Console** (`https://<your-fqdn>/`).
2. Navigate to **Backup** and take a **full manual backup**.
3. **Download the `.zip` backup file locally** off the server. *(Critical rollback safeguard, especially if Remote Storage is not configured.)*
4. Record the following values for reference:
   - **Old License Key:** `XXXX-XXXX-XXXX-XXXX`
   - **New License Key:** `YYYY-YYYY-YYYY-YYYY`
   - **FQDN:** `<your-fqdn>.3cx.asia` (or custom FQDN)
   - **Registration details:** Company Name, Email, Phone Number, Country

## Phase 2: Release the FQDN from the Old Key

1. Log in to the **Customer 3CX Portal** using the license owner's account.
2. Open the **old/expired subscription** key.
3. Click **Disconnect** (or release) to dissociate the FQDN from the old key.
4. Confirm the **FQDN** field now displays **`-`** (unassigned).

## Phase 3: Commit Registration Details to the New Key

> **Why this matters:** Skipping this step causes `HTTP/1.1 400 Bad Request / InvalidActivationCountry` when the PBX checks in with 3CX's activation servers.

1. Log in to the **3CX Partner Portal**.
2. Open the **new subscription** key (status: *Not installed*).
3. Click **Install** — in the Partner Portal this unlocks and saves the registration fields. **Do not** download an ISO or run a fresh OS installation on the server.
4. Fill in the **Registration** section:
   - **Company Name**
   - **Email**
   - **Phone Number**
   - **Country** *(must match the deployment region)*
5. Save/complete the portal registration step and leave the Debian server untouched.

## Method 1: In-Place PostgreSQL Swap (Fastest, Zero Reinstall)

Use this method first to keep the PBX running with minimal downtime (typically 1–3 minutes for reboot).

### 1. Stop Services & Update `PBX_LICKEY`

SSH into the 3CX Debian server and run:

```bash
# Stop all 3CX services
sudo systemctl stop 3CX*

# Replace the license key in PostgreSQL (replace <NEW-LICENSE-KEY> with your actual key)
sudo -u postgres psql -d database_single -c "UPDATE parameter SET value = '<NEW-LICENSE-KEY>' WHERE name = 'PBX_LICKEY';"

# Clean/vacuum the parameter table
sudo -u postgres psql -d database_single -c "VACUUM FULL parameter;"
```

### 2. Verify the Database Entry

Confirm the new key is written properly before rebooting:

```bash
sudo -u postgres psql -d database_single -c "SELECT name, value FROM parameter WHERE name = 'PBX_LICKEY';"
```

### 3. Reboot & Sync

```bash
sudo reboot
```

1. Wait **1–3 minutes** for the server and 3CX services to come back online.
2. Log in to the **3CX Admin Console** (`https://<your-fqdn>/`).
3. Go to **Admin → System → License** and click **Refresh** so the PBX checks in with 3CX's activation servers and binds the released FQDN to the new key.

### 4. Post-Check

- **3CX Dashboard:** Displays the active edition and simultaneous call count (no **Expired** badge).
- **3CX Partner Portal:** New key shows the **FQDN** bound, **Install Status** as **Self Managed**, and the current build version.

## Method 2 (Fallback): Edit License Key in Backup `.zip` & Restore

If Method 1 fails to activate or you need a clean 3CX instance reset without reinstalling Debian, edit the key inside your v20 backup `.zip` *(v20 removed the option to back up without license key and FQDN)* and restore it via `3CXWizard --clean`.

### 1. Prepare & Edit the Backup Archive

1. **Make a copy** of your downloaded backup `.zip` (keep the original untouched as your rollback copy).
2. **Extract the `.zip`** into a temporary folder on your workstation (e.g., `backup_edit/`).
3. Locate the database XML file inside (typically **`3CXBackupDb.xml`** or **`*Db.xml`**).
4. Open it in a plain-text editor (VS Code, Notepad++, etc.).
5. **Find and replace** all occurrences of the **old license key** with the **new license key**:
   - **Find:** `<OLD-LICENSE-KEY>`
   - **Replace all:** `<NEW-LICENSE-KEY>`
   - *(Optional)* Search across all `.xml` files in `backup_edit/` for the old key or `PBX_LICKEY` to ensure no stray references remain.
6. **Save** the file (preserve UTF-8 encoding).
7. **Re-zip the contents of `backup_edit/`** into a new archive (e.g., `3cx_newkey_backup.zip`).

> **Important:** Select the **files and folders inside** `backup_edit/` when zipping. Do **not** zip the outer `backup_edit/` folder itself. The XML files must sit at the **root** of the `.zip`, or 3CX will reject the archive.

### 2. Reset the 3CX Instance (Debian OS Stays Intact)

Ensure **Phase 2** (FQDN released from old key) and **Phase 3** (Registration details filled on new key) are complete, then SSH into the server and run:

```bash
sudo /usr/sbin/3CXWizard --clean
```

This resets only the 3CX application configuration and returns it to the initial web setup wizard. The Debian OS, network settings, and firewall rules remain untouched.

### 3. Restore from the Edited Backup

1. Open the 3CX setup wizard in your browser (`http://<server-ip>:5015` or the URL printed in the terminal).
2. Select **Restore from backup** and upload **`3cx_newkey_backup.zip`**.
3. When prompted during activation, confirm the license key matches `<NEW-LICENSE-KEY>`.
4. Wait for the restore and service restart to complete.
5. Log in to `https://<your-fqdn>/`, verify the **Dashboard** shows active calls and extensions, and click **Refresh** under **Admin → System → License** if needed.

## Troubleshooting & Quick Reference

| Issue | Likely cause | Fix |
| --- | --- | --- |
| **`HTTP 400 Bad Request` / `InvalidActivationCountry`** | The **Country** (or Registration) field on the new key is blank or mismatched in the Partner Portal. | Complete **Phase 3** via **Install** in the Partner Portal, save, then click **Refresh** in **System → License**. |
| **Still shows old key / Expired after reboot** | The `UPDATE` didn't commit, or the FQDN is still held by the old key. | Run the `SELECT` query in Method 1 Step 2 to verify `PBX_LICKEY`, and confirm the old key's FQDN shows **`-`** in the Customer Portal. |
| **"Invalid backup file" during restore** | The outer folder was zipped instead of its contents. | Re-zip only the *contents* of `backup_edit/` so the XML files sit at the root of the `.zip`. |
| **Browser upload times out during restore** | Large backup file (call logs/recordings). | Use a stable local LAN connection, or copy the `.zip` over SCP before restoring. |
| **Rollback needed** | Activation fails unexpectedly. | Re-run the `UPDATE` SQL command with the old key, or restore the untouched original `.zip` backup via `sudo /usr/sbin/3CXWizard --clean`. |
