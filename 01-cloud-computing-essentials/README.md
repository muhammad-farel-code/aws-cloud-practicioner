# Cloud Computing Essentials — Static Website Hosting on Amazon S3

Lab milestone from **AWS Cloud Quest: Cloud Practitioner** (`01-cloud-computing-essentials`), focused on hosting a static web application on **Amazon S3** without provisioning web servers.

## Overview & Problem Statement

Traditional web hosting requires managing compute instances, OS patches, and capacity scaling even for static assets. In this assignment, the goal was to deploy a public static web application (**Beach Wave Conditions**) using object storage, configure proper read-only access controls and error handling, verify default encryption, and complete the **DIY** validation challenge.

## Solution & Architecture

The solution uses **Amazon S3 Static Website Hosting** in region **`us-east-1`** with bucket **`website-bucket-ce39bd30-03ae`**:

- **Storage & Objects:** Stores HTML, CSS, JavaScript, and CSV data (`index.html`, `main.js`, `styles.css`, `target-file.csv`, and `error.html` renamed from `text.html`).
- **Access Control:** Keeps S3 **Block all public access** disabled only for the lab scope and grants read-only public access (`s3:GetObject`, `Effect: "Allow"`, `Principal: "*"`) via a **Bucket Policy**.
- **Encryption at Rest:** Uses default server-side encryption (**SSE-S3** / Amazon S3 managed keys).
- **Website Endpoint:** Serves the static site via `http://website-bucket-ce39bd30-03ae.s3-website-us-east-1.amazonaws.com`.
- **DIY Challenge:** Renamed `index.html` to `waves.html` in the console and validated the bucket name `website-bucket-ce39bd30-03ae` in Cloud Quest.

> Note: Lab resources in `us-east-1` are ephemeral and automatically cleaned up after session completion/expiration.

## Core Concepts Covered

- **Amazon S3 Object Storage:** Stores files as objects inside buckets with storage classes tailored to access frequency.
- **Regions & Upload Limits:** Buckets live in a specific AWS Region for latency and compliance; single `PUT` uploads support up to **5 GB**, while larger objects (up to **5 TB**) use multipart upload.
- **IAM & Bucket Policies (JSON + ARN):** Resources are private by default; access is explicitly granted using JSON policies targeting the bucket/object ARN.
- **Server-Side Encryption (SSE-S3):** Automatically encrypts data on write and decrypts on authorized read.
- **Static Website Hosting & URL Styles:** Delivers static server-side content (with client-side JS interactivity). Supports virtual-hosted style (`https://bucket-name.s3.Region.amazonaws.com/key`) and path-style (`https://s3.Region.amazonaws.com/bucket-name/keyname`) access patterns.
- **Lifecycle Configuration vs. S3 Glacier:** **S3 Glacier** is a low-cost archival storage class, whereas **Lifecycle configuration** is the automated rule engine that transitions objects between tiers (e.g., Standard to Glacier) or expires them.

## Step-by-Step Execution

### 1. Practice Phase (17/17)
1. Opened bucket **`website-bucket-ce39bd30-03ae`** under *General purpose buckets* and copied the bucket name.
2. Verified the initial files (`index.html`, `main.js`, `styles.css`, `target-file.csv`, `text.html`).
3. Selected `text.html` → **Actions** → **Rename object** → renamed to **`error.html`** and saved.
4. Checked **Permissions** to confirm public access settings for the lab and reviewed the **Bucket policy** allowing `s3:GetObject`.
5. Checked **Properties** → **Default encryption** to verify **SSE-S3** is active.
6. Enabled **Static website hosting** (**Host a static website**), set **Index document** to `index.html` and **Error document** to `error.html`, then saved.
7. Copied the **Bucket website endpoint** and verified the **Beach Wave Conditions** table rendered in the browser.

### 2. DIY Challenge & Validation
1. In **Objects**, selected `index.html` → **Actions** → **Rename object** → renamed to **`waves.html`**.
2. Confirmed the object URL/path reflects `waves.html` (`http://website-bucket-ce39bd30-03ae.s3-website-us-east-1.amazonaws.com/waves.html`).
3. Submitted the bucket name **`website-bucket-ce39bd30-03ae`** (not the full URL) in Cloud Quest **Complete bucket name** and clicked **Validate**.
4. Downloaded the architecture summary (`docs/architecture-summary.png`) and returned to the island map.

## Verification & Evidence

- `docs/architecture-summary.png` — Exported lab completion summary.
- `assets/architecture-diagram.png` — Architecture diagram from the Learn phase.
- `assets/bucket-policy-s3-getobject.png` — JSON bucket policy granting `s3:GetObject`.
- `assets/static-website-hosting-enabled.png` — Static website hosting enabled with endpoint URL.
- `assets/beach-wave-conditions-live.png` — Live browser render of the wave conditions table.
- `assets/diy-validation-passed.png` — Cloud Quest DIY validation confirmation.