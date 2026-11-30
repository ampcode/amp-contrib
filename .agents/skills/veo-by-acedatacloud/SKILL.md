---
name: veo-by-acedatacloud
description: Use Veo tools to generate a video from a text prompt or reference images, retrieve Veo task results, or request a 1080p version of a compatible output.
license: Apache-2.0
---

# Veo

1. Use `veo_list_models` to check model and reference support. Use `veo_list_actions` or `veo_get_prompt_guide` for action or prompt details.
2. Call `veo_text_to_video` for a text prompt or `veo_image_to_video` for references the user can share. Include the intended motion and camera behavior. Keep image URLs in the order intended by the chosen model.
3. Save the original `task_id` and use `veo_get_task` or `veo_get_tasks_batch` for progress. Return video URLs from a completed result. If the submission times out, reconcile it using the original identifiers before starting another job.
4. For a requested 1080p version of a compatible completed output, call `veo_get_1080p` with its video ID and model. The generation task ID is for status lookup. Check the current service price for generation and upscaling before submitting either action.

See the [current service details](https://platform.acedata.cloud/services/veo).
