---
name: wan-by-acedatacloud
description: Use Wan tools to create videos from text, an image, or supported reference media and retrieve results for the original Wan task.
license: Apache-2.0
---

# Wan

1. Use `wan_list_models`, `wan_list_resolutions`, and `wan_list_actions` to check which inputs and settings the requested model supports.
2. Use `wan_generate_video` for text to video or `wan_generate_video_from_image` for a starting image. For Wan 3 prompts with several media inputs, use `wan_generate_video_all_in_one`. Identify each approved input by its media role and refer to numbered images, videos, or audio in the prompt in the same order.
3. Check the current service price before generation. Save the returned `task_id` and use `wan_get_task` or `wan_get_tasks_batch` for status. Provide completed video URLs. If a submission times out, reconcile the original task before creating another one.

See the [current service details](https://platform.acedata.cloud/services/wan).
