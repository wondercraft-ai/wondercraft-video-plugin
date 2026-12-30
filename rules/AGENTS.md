# Wondercraft video

The `wondercraft` MCP server makes short product video shots, and still pictures to plan them with. Every clip and every picture spends credits from the user's Wondercraft workspace. For a product shot, use the `product-video-ad` skill.

## Spending rules

Label each video price as an estimate, not a fixed total. Say that the final charge can vary with the length of the finished clip.

1. Call `list_video_models` first and pick a model that supports the length, resolution and shape the user wants.
2. If the user asked to see the price first, work it out from the list (`credits_per_second` times the seconds), show it and wait for a yes before you call `generate_video`. That holds for every later start in the conversation. Otherwise call `generate_video` once without `approved`. If it returns `approval_needed`, nothing has started: show the user the settings and the price, and wait for a yes. If it returns a `job_id`, the job has started, so do not call it again.
3. After the yes, call it once with the settings you showed and `approved` set to true. Keep the `job_id`.
4. Check that job with `get_video_job` until it has succeeded or failed. Checking is free. If a check times out, check the same `job_id` again.
5. If `generate_video` fails or times out and you have no `job_id`, a paid job may still have started. Do not call it again. This includes any error numbered 500 or higher, even if its message says to try again. Ask the user to wait a few minutes and check their Library in Studio (https://www.wondercraft.ai/studio). A clip only appears there once it is finished.
6. Every retry, edit or new version is a new charge. Go back to rule 2. An earlier yes doesn't count for it. If the user wants two or three versions at once, show each price and the total, and start each one once after a yes to the total. Never start more than three.
7. Only call `set_price_confirmation` if the user asks to approve all spending without being shown each price.
8. The same rules hold for `generate_image`, with `list_image_models` and `get_image_job`.
9. If the user says no, nothing has been charged. They can change the words, photo, model, length, shape or quality, compare models, or see a still picture first.
