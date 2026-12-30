# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
`google_cloud_run_v2_service.chat`, block `scaling`, line 125: `min_instance_count = 1`.
<!--/answer-->

<!--answer:fault_a_what-->
It costs money. `SPEC.md` says "nothing may run while idle" and asks for `min_instance_count` 0. With 1, one container is always on, so I pay even when nobody uses the chat. At the list prices I looked up, 1 vCPU and 1 GiB always allocated cost roughly 50 dollars a month. The comment above the block makes it look like a good idea, but the spec does not ask for it.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
`google_project_iam_member.chat_roles`, line 69: `"roles/bigquery.dataViewer"`.
<!--/answer-->

<!--answer:fault_b_what-->
It grants more than it should. The spec allows only `bigquery.jobUser` and `datastore.user`, plus a custom role with exactly `bigquery.tables.get` and `bigquery.tables.getData`, "in place of any broad BigQuery viewer role". `dataViewer` is that broad role: it also lets the public chat service list and read the metadata of datasets, models and routines in the whole project. The custom role is missing.
<!--/answer-->

<!--answer:fault_b_fix-->
```hcl
resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "${replace(var.service_name, "-", "")}BigQueryReader"
  title       = "Chat BigQuery Reader (Terraform)"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_roles" {
  for_each = toset([
    "roles/bigquery.jobUser",
    "roles/datastore.user",
  ])
  project = var.project
  role    = each.key
  member  = "serviceAccount:${google_service_account.chat.email}"
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
`google_logging_project_sink.requests_to_bq`, lines 196-203: `unique_writer_identity = true` is missing, and so is the `google_bigquery_dataset_iam_member` that should follow it.
<!--/answer-->

<!--answer:fault_c_what-->
It fails silently. The sink writes to BigQuery with its own identity, but nobody gives that identity `roles/bigquery.dataEditor` on the logs dataset. `apply` succeeds, `/health` and `/chat` work, and no Terraform error appears. The request logs simply never reach `eurecomgpt_logs`. I would find out only when I needed them.
<!--/answer-->

<!--answer:fault_c_fix-->
```hcl
resource "google_logging_project_sink" "requests_to_bq" {
  name                   = "${var.service_name}-requests-to-bq"
  destination            = "bigquery.googleapis.com/projects/${var.project}/datasets/${google_bigquery_dataset.logs.dataset_id}"
  filter                 = "resource.type = \"cloud_run_revision\" AND resource.labels.service_name = \"${var.service_name}\" AND log_name = \"projects/${var.project}/logs/run.googleapis.com%2Frequests\""
  unique_writer_identity = true

  bigquery_options {
    use_partitioned_tables = true
  }
}

resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
Not yet. After the three fixes I would ask for two more changes: `cpu_idle = true` in the `resources` block, because without it the CPU stays allocated between requests, and the `sink_writer_identity` output, which the spec lists. Then I would approve. Fault C is the hardest to notice after apply, because everything seems to work. I would find it by querying `eurecomgpt_logs` after some traffic and seeing no rows. Fault A would show up on the bill, fault B in an audit of the IAM policy.
<!--/answer-->
