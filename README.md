# Generate a draft GLB with the Tripo API

<!-- adc-guide-date=2026-12-23 -->

Turn a short description of a wooden game prop into a draft GLB. The workflow submits generation once, saves the task ID, checks the same task until it finishes, then downloads the model. The GLB is a starting point for review, not a production-ready asset.

## Prerequisites

- A shell, `curl`, `jq`, and a GLB viewer such as Blender.
- An Ace Data Cloud key available as `ACEDATACLOUD_API_TOKEN` in your shell. Get it from the [Applications console](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tripo_glb_pipeline_readme_api_key) and keep it out of source control and logs.
- Review [Tripo pricing](https://platform.acedata.cloud/services/tripo?tab=pricing&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tripo_glb_pipeline_readme_pricing) before submitting. The generation request can use credits. The examples below follow the public API contract; no live generation was run for this guide.

## 1. Submit once and keep the task ID

This geometry-only request lets you evaluate the silhouette before spending on textures. Execute the snippets in the same shell and working directory. Do not rerun this first block just because a request times out.

```sh
: "${ACEDATACLOUD_API_TOKEN:?Set the API token first}"

curl --fail-with-body --silent --show-error --max-time 30 \
  'https://api.acedata.cloud/tripo/generations' \
  -H "Authorization: Bearer $ACEDATACLOUD_API_TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"prompt":"A squat wooden travel chest with a curved lid and a single centered iron latch. One isolated game prop, no ground plane.","texture":"none","async":true}' \
  -o tripo-submit.json &&
  jq -er '.task_id | strings | select(length > 0)' tripo-submit.json > tripo-task-id.txt
```

Expected: HTTP 200 with a `task_id` in the response. That ID identifies the job, not the model; keep `tripo-task-id.txt` so you can resume from step 2 after disconnecting.

## 2. Check the original task

```sh
TRIPO_TASK_ID=$(cat tripo-task-id.txt)

curl --fail-with-body --silent --show-error --max-time 30 \
  'https://api.acedata.cloud/tripo/tasks' \
  -H "Authorization: Bearer $ACEDATACLOUD_API_TOKEN" \
  -H 'Content-Type: application/json' \
  --data "$(jq -nc --arg id "$TRIPO_TASK_ID" '{action:"retrieve",id:$id}')" \
  -o tripo-task.json &&
  jq '{id, progress, finished_at, success: .response.success, error: .response.error}' tripo-task.json
```

An in-progress task can report `progress` without a `response`. Wait a few seconds and repeat **step 2 only**. In an application, back off between checks and stop at a deadline; a local timeout does not cancel the provider task. Treat `{}` as unknown or inaccessible, not as success. When `response.success` is `false`, inspect `response.error` rather than attempting a download.

## 3. Download and inspect the GLB

```sh
MODEL_URL=$(jq -er '
  select(.response.success == true and .response.data[0].format == "GLB")
  | .response.data[0].model_url | strings | select(startswith("https://"))
' tripo-task.json) &&
MODEL_ID=$(jq -er '.response.data[0].id | strings | select(length > 0)' tripo-task.json) &&
curl --fail --silent --show-error --location --proto '=https' --proto-redir '=https' \
  --max-time 120 "$MODEL_URL" -o travel-chest.glb &&
printf 'Saved travel-chest.glb (model ID: %s)\n' "$MODEL_ID"
```

Expected: a local `travel-chest.glb` and a model ID to retain for later texturing or conversion. The download does not send the API bearer token. Open the GLB in your target viewer and inspect the hinge, latch, underside, scale, and triangle count. `texture: "none"` intentionally omits textures. If the geometry is acceptable, try a separate texturing step rather than regenerating the shape by default.

## Common failures

| Symptom | What to check |
| --- | --- |
| HTTP 401 or 403 | Check the key and service access; use the same authorized key for submission and lookup. |
| Submission times out | If you captured a task ID, query it. Otherwise check the saved response and reconcile the uncertain submission before sending another one. |
| Lookup is `{}` or the model ID was used by mistake | Retrieve by the original `task_id`; the model ID lives under `response.data[0].id`. |
| File downloads, but shape or details are wrong | Use a reference image or multiple consistent views instead of `prompt`. Use one input mode at a time; the generation guide documents supported image types and view order. |

## Sources

- Ace Data Cloud: [From a Single Image to a Usable 3D Asset](https://platform.acedata.cloud/blog/tripo-3d-api-from-idea-to-asset?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tripo_glb_pipeline_readme_source_blog).
- Ace Data Cloud API docs: [Tripo generation](https://platform.acedata.cloud/documents/tripo-generations-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tripo_glb_pipeline_readme_docs) and [Tripo task retrieval](https://platform.acedata.cloud/documents/tripo-tasks-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tripo_glb_pipeline_readme_docs).
