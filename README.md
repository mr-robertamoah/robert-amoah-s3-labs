# AWS S3 Labs — DevOps Training (Solutions Architect Associate Prep)

This repository contains materials and deliverables for three hands‑on AWS S3 labs used to practice storage classes, lifecycle rules, versioning, MFA Delete, and cross‑region replication.

- Repository layout
- `Lab1-Files/` — sample files for Lab 1 (test1.txt, test2.txt, test3.txt)
- `Lab2-Files/` — sample files for Lab 2 (version-test.txt)
- `Lab3-Files/` — sample files for Lab 3 (crr-test-*.txt)
- `Lab1-Screenshots/`, `Lab2-Screenshots/`, `Lab3-Screenshots/` — screenshot folders for deliverables
- `README.md` — this file

Prerequisites
- AWS account with administrative permissions
- AWS CLI installed and configured (used for some cleanup steps and optional exercises)
- Create three sample text files for testing: `test1.txt`, `test2.txt`, `test3.txt`
- Region: use `us-east-1` unless otherwise specified in lab instructions

High-level lab summaries

Lab 1 — Storage Classes & Lifecycle Policies
- Objective: create a bucket, upload objects with different storage classes (Standard, Standard‑IA, Intelligent‑Tiering), and configure lifecycle transitions (e.g., to Glacier tiers).
- Key steps: create bucket → upload three files with chosen storage classes → create lifecycle rule `lab1-lifecycle-rule` with transitions and expiration → verify.
- Deliverables:
	- Screenshot of bucket showing three objects with different storage classes
	- Screenshot of lifecycle rule configuration
	- Cost comparison notes for the storage classes used

Screenshots (Lab 1)

- ![Storage class of object 1](Lab1-Screenshots/1%20storage%20class%20of%20object%201.png)
	- Caption: Object 1 showing its storage class in the bucket properties (Standard).

- ![Storage class of object 2](Lab1-Screenshots/2%20storage%20class%20of%20object%202.png)
	- Caption: Object 2 set to Standard‑IA (Infrequent Access) in the properties pane.

- ![Storage class of object 3](Lab1-Screenshots/3%20storage%20class%20of%20object%203.png)
	- Caption: Object 3 using Intelligent‑Tiering storage class.

- ![Lifecycle rule configuration](Lab1-Screenshots/4%20lifecycle%20rule%20configuration.png)
	- Caption: Lifecycle rule `lab1-lifecycle-rule` showing transitions to IA and Glacier tiers.

Lab 2 — Versioning & MFA Delete
- Objective: enable bucket versioning, exercise multiple object versions and delete marker behavior, and document MFA Delete requirements.
- Key steps: create versioning-enabled bucket → upload `version-test.txt` versions → view versions and delete marker behavior → (simulate) MFA Delete steps and document limitations.
- Deliverables:
	- Screenshot showing multiple versions of the same object
	- Screenshot of delete marker behavior
	- Documentation of MFA Delete requirements/limitations

Screenshots (Lab 2)

- ![Multiple versions of object](Lab2-Screenshots/1%20multiple%20versions%20of%20object.png)
	- Caption: The bucket view with "Show versions" enabled showing two versions of `version-test.txt`.

- ![Delete marker and other versions](Lab2-Screenshots/2%20delete%20marker%20of%20object%20with%20other%20versions.png)
	- Caption: Delete marker present while older versions remain; demonstrates that a delete creates a marker rather than removing prior versions.

Lab 3 — Cross-Region Replication (CRR)
- Objective: setup CRR between different regions to understand replication behavior and disaster recovery considerations.
- Key steps: create source (us-east-1) and destination (different region) buckets with versioning → create IAM role for replication → configure replication rule `lab3-crr-rule` → upload test objects and verify replication.
- Deliverables:
	- Screenshot of replication rule configuration
	- Screenshot showing objects in source and destination buckets
	- Documentation of replication timing and behavior differences

Screenshots (Lab 3)

- ![CRR object 1](Lab3-Screenshots/1%20source%20bucket%20objects.png)
	- Caption: Source bucket showing `crr-test-1.txt` and `crr-test-2.txt` uploaded for replication testing.

- ![CRR object 2](Lab3-Screenshots/2%20destination%20bucket%20showing%20replicated%20objects.png)
	- Caption: Destination bucket view after replication — objects appear with expected storage class and preserved metadata.

- ![CRR object 3](Lab3-Screenshots/3%20replication%20rule%20for%20replicating%20objects%20in%20source%20bucket.png)
	- Caption: Replication monitoring/metrics or confirmation screenshot showing successful replication events.

Storage class cost summary (lab reference)
- S3 Standard: ~ $0.023 per GB / month (first 50 TB)
- S3 Standard‑IA: ~ $0.0125 per GB / month (plus retrieval fees)
- S3 Intelligent‑Tiering: ~ $0.023 per GB for frequent tier; monitoring/automation fees apply (e.g., $0.0025 per 1,000 objects)
- S3 Glacier Flexible Retrieval / Deep Archive: very low storage cost, but retrieval costs and long retrieval times apply

Post‑lab cleanup (short list)
- Delete all objects (include all versions) from buckets
- Remove lifecycle rules and replication rules
- Delete buckets (after they are empty)
- Delete IAM role created for replication

Helpful commands (examples)

Delete all versions (careful — destructive):

```bash
# List versions and delete by feeding into delete-objects (example; adjust for your account)
aws s3api delete-objects --bucket BUCKET-NAME \
	--delete "$(aws s3api list-object-versions --bucket BUCKET-NAME \
	--query='{Objects: Versions[].{Key:Key,VersionId:VersionId}}')"

# Force remove a bucket (careful)
aws s3 rb s3://BUCKET-NAME --force
```
