# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->779<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->398.5<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->64094.3<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
`terraform apply` created 23 resources. Some I had built by hand in Phases 4 and 5: the Cloud Run service, its roles, the custom role and the TF-IDF table. Others were new: a dedicated service account, the alert, the log metric and the log sink.

It did not create the bucket with the model and the Parquet, the Firestore database or the image. After `terraform destroy` these still exist, together with the Phase 5 `chat` service and the enabled APIs.

The split is right because infrastructure can be rebuilt in minutes from code. Data cannot. The TF-IDF table can be destroyed only because the Parquet it comes from is kept.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
The first apply stopped at 18 resources out of 23. Besides the expected 403 on the IAM bindings, there was a second one: "Permission 'artifactregistry.repositories.downloadArtifacts' denied". The agent first called it a consequence of the IAM errors. But those bindings concern BigQuery and Firestore, not images. The account creating the service, `agent-operator`, could not read the image, and its role list did not include that permission. I granted `artifactregistry.reader` on that one repository only. The second apply added the 5 missing resources.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
The service reached 3 instances, the cap set by `max_instance_count`. What forced the scale-out is `max_instance_request_concurrency = 5`: 6 clients do not fit in one instance. With the default of 80 they would all fit in one, and Cloud Run would have had much less reason to add others.

The p99 of 64 s comes from `/chat`. Its median was 43 s, against about 0.4 s for the other endpoints. The model runs on one CPU and needs about 17 s for a single reply, so parallel replies slow each other down.

I did not use the parameters of the task sheet. With 20 clients for 120 s I got 238 requests and 44% errors: 20 `/chat` calls started together, but there were only 15 slots. The errors were 429, 500, client timeouts and 404 on sessions that were never created. The numbers above come from a second run with 6 clients for 360 s.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT
  CASE
    WHEN httpRequest.requestUrl LIKE '%/chat' THEN '/chat'
    WHEN httpRequest.requestUrl LIKE '%/health' THEN '/health'
    WHEN httpRequest.requestUrl LIKE '%/messages' THEN '/messages'
    ELSE 'other'
  END AS endpoint,
  COUNT(*) AS n,
  ROUND(AVG(httpRequest.latency), 2) AS avg_s,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)], 2) AS p99_s
FROM `eurecomgpt-montini.eurecomgpt_logs.run_googleapis_com_requests`
WHERE httpRequest.status = 200
GROUP BY endpoint
ORDER BY p99_s DESC
```

Result, first row: `/chat | n = 58 | avg_s = 63.38 | p99_s = 166.5`

The other two endpoints have a p99 of 0.25 s (`/messages`) and 0.05 s (`/health`). So the slow requests are only the ones that run the model. In my table `latency` was already a FLOAT64, not a string like `0.153s`, so no conversion was needed.
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
The Cloud Run service fails first, and I have already seen it happen. One reply takes about 17 s of CPU and there are at most 3 instances with 5 slots each, so 20 clients were enough to get 44% errors.

I would see it in the 429 responses, in the p99 latency of `/chat` and in an instance count stuck at 3. My alert would not be enough: it watches only 5xx, and most rejected requests are 429. I would add an alert on 429.

The first change would be to make inference faster, with a GPU or by caching the attention keys and values instead of recomputing them for every byte. Only then would I raise `max_instance_count`. Doing it first would multiply the cost of a slow service. Firestore and BigQuery were not the bottleneck: reading the history took 0.1 s on average.
<!--/answer-->
