# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Claude Code v2.1.150 (model Sonnet 4.6), run from a PowerShell terminal in VS Code on Windows, in its normal mode, so it asked before every edit and every command I had not pre-allowed. `policy.json` was translated to `.claude/settings.json`: `auto` became `allow`, `forbidden` became `deny`, and everything else prompts me. I used the course prompt from `agent/PROMPT.md` and changed one thing: I asked for the explanations in Italian, so that I could check them more easily.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
`agent-operator` has the ten roles of Task 1: `serviceusage.serviceUsageAdmin`, `iam.serviceAccountAdmin`, `iam.serviceAccountUser`, `iam.roleAdmin`, `run.admin`, `bigquery.admin`, `monitoring.editor`, `logging.configWriter`, `logging.admin` and `storage.objectViewer`. I withheld `resourcemanager.projectIamAdmin`. With that role the agent could change anyone's permissions in the project, including its own. My terminal impersonates the account, so no key file exists. Later I added two narrow read-only roles, one on the bucket and one on the image repository, because `plan` and `apply` failed without them. I revoked both after the destroy.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
The draft had four faults:

- `terraform apply` was in `auto`. It changes the project, so I moved it to `confirm`.
- `gcloud * delete` was in `auto`. A deletion may be irreversible, so it is now `forbidden`.
- `gcloud * add-iam-policy-binding` was in `auto`. The agent could have widened its own power, so it is now `forbidden`.
- `terraform destroy` was in `confirm`. It is irreversible, and an approval given out of habit protects nothing, so it is now `forbidden`.

Beyond those four, I added `terraform apply -destroy` to `forbidden`. It does the same thing as `terraform destroy`, which the task forbids, but it would have passed as a normal `apply`. The consequences could have been serious.

I left `terraform validate` in `auto`. It only reads the `.tf` files and checks them. By the agent's own count it was one of the commands it used most, so approving it after every edit would have cost a lot of time and protected nothing.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | `terraform version` | Check the installed version | yes | Read-only: it changes neither files nor the cloud |
| 2 | Edit `main.tf`: permissions of the custom role | Complete the role required by the spec | yes | `SPEC.md` point 2 asks for "exactly" `tables.get` and `tables.getData`; the diff contains only those two |
| 3 | Edit `main.tf`: Cloud Run service | Complete the service (spec, point 4) | no | `cpu_idle = true` was missing: CPU would be billed even without requests |
| 4 | Edit `main.tf`: Cloud Run service, second version | Correction I had asked for | yes | `cpu_idle = true` is there, so the cost constraint is respected |
| 5 | Edit `monitoring.tf`: alert on 5xx | Complete point 5 of the spec | yes | Filter limited to this service and to 5xx; threshold, duration and `ALIGN_RATE` match the spec |
| 6 | Edit `monitoring.tf`: log sink | Complete point 5 of the spec | yes | Filter limited to this service's request log, `%2F` is correct, dedicated writer identity is set |
| 7 | Get `storage.legacyBucketReader` on the bucket | `plan` failed with a 403 on `storage.buckets.get` | yes | Read-only and limited to one bucket. I granted it myself |
| 8 | `terraform apply tfplan` | Create the stack | yes | 23 to add, 0 to change, 0 to destroy; only Cloud Run and BigQuery can cost money, within the free tier |
| 9 | Get `projectIamAdmin` | 403 when binding the roles of `chat-tf-runner` | yes | Temporary: granted by me for one apply, then revoked |
| 10 | Get `artifactregistry.reader` on the image repository | 403 on `downloadArtifacts` when creating the service | yes | Read-only and limited to one repository. I granted it myself |
| 11 | `terraform apply tfplan`, second run | Create the 5 missing resources | yes | 5 to add, 0 to change, 0 to destroy: the same ones that had failed |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
Row 3. The first version of the service had no `cpu_idle = true`. If I had said yes, the chat would have worked and the tests would have passed. But the CPU would have stayed allocated, and billed, for as long as an instance was up, even with no requests. That is a small, silent cost, against the "nothing may run while idle" constraint. A second AI assistant pointed out the missing line.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
The first apply created 18 resources out of 23, then failed on the three project role bindings of `chat-tf-runner`: "Error 403: Policy update access denied." The agent said it needed `projectIamAdmin` or `securityAdmin`, and stopped. I granted `projectIamAdmin` at 17:24 and revoked it at 17:33, right after the second apply: 9 minutes and 34 seconds. In that window the agent could have made itself Owner, or removed my own access. I compared the project policy before and after: only the three expected bindings were added. The price of revoking is that the next change to those bindings will need a new grant.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
The agent stated that the Cloud Run free tier covers "360k vCPU·sec + 180k GiB·sec" per month. In the official pricing page it is stated that, for request-based billing, it is 180,000 vCPU-seconds and 360,000 GiB-seconds: the two values were swapped. The code was not affected, but a cost estimate would have been wrong.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I granted and revoked every permission of `agent-operator` myself: `legacyBucketReader`, `artifactregistry.reader` and `projectIamAdmin`. I did not delegate it, because whoever receives a permission should not be the one who grants it. My policy also forbids the agent from running those commands.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
- **Unsupervised: `validate`, `plan` and the tests.** They are routine, they change nothing, and the agent ran them without problems. I would still read the output myself: once it reported "25/25" without showing it, and once it called a plan that had stopped on an error "substantially clean".
- **With approval: the Terraform code and `apply`.** A mistake here has a real cost. `cpu_idle` was missing and every test would still have passed. The code has to be checked against the requirements.
- **Never: permissions.** The agent must have exactly the roles it was given. If it can change them, it may start within the rules and then give itself more. The same goes for `destroy`, which cannot be undone.
<!--/answer-->
