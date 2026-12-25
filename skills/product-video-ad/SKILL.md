---
name: product-video-ad
description: Make a short product video shot for a paid social ad with Wondercraft. Use when the user wants a short product video, a paid social clip or a vertical 9:16 shot from a product photo or a text description, or wants to change one they made. The user can choose the model, length, shape and quality, and try a still picture first. Shows the price before every start.
---

# Product shot for a paid social ad

Uses the `wondercraft` MCP server. Stills and clips spend credits from the user's Wondercraft workspace.

## Connect first

If you have `list_video_models` and `generate_video` from the `wondercraft` server, skip this section.

If you don't, only this skill was installed and the connection to Wondercraft is missing. Nothing can be made or charged yet. Tell the user that in one line. Don't call another video service or make a stand-in clip instead. Then:

1. Say what they need: a paid Wondercraft plan with API access (https://www.wondercraft.ai/pricing) and an API key from Studio, under Workspace Settings, API keys. The key goes on Wondercraft's page in the browser. They must never paste it into the chat, and you must never ask for it. If they paste it anyway, don't use or repeat it. Ask them to delete that key in Studio and make a new one.
2. Give them the steps for the app you are running in. Offer to run the first command yourself, and wait for a yes, because it changes their settings.
   * **Claude Code:** `claude mcp add --transport http --scope user wondercraft https://mcp.wondercraft.ai/mcp`. Then restart Claude Code, run `/mcp`, choose wondercraft and authenticate.
   * **Codex:** `codex mcp add wondercraft --url https://mcp.wondercraft.ai/mcp`, then `codex mcp login wondercraft` if the browser didn't open by itself. Then start a new session.
   * **Any other app:** the steps are at https://docs.wondercraft.ai/mcp-server. The server address is `https://mcp.wondercraft.ai/mcp`. That page also shows ways that put the key in a command or a settings file. Use the browser sign-in if the app has it. If it doesn't, the user puts the key in that file themselves. Don't ask for the key and don't write it for them.
3. Keep their brief and offer to save it as a short text file, because they have to restart. Once the tools are there, go on with step 1 under "Steps".

## Defaults

Unless the user asks for something else: 5 seconds, 720p, 9:16. For a text description or a photo, use `gemini-omni-flash` if `list_video_models` offers it with those settings. Otherwise pick a listed model that supports them and say which one. If the user asks why this default when another model is cheaper, say it is the one the example clip was made with, and offer the cheaper one.

If the user names a model, a length, a shape or a quality, use it. If the model does not support a setting, say so and offer the closest one it does support.

If the user only asks what something would cost, work it out from the lists (`credits_per_second` times the seconds, or the price of a picture). Do not call a `generate_` tool for that.

If the user asks what they have spent, add up the prices they said yes to in this conversation and say it is an estimate. There is no tool that reads their balance.

If the user has no brief, offer this one:

> One continuous vertical studio shot. A matte cobalt ceramic desk lamp sits unlit on a pale oak table against warm plaster. At first the shade fills the top of frame. Glide back slowly as the lamp switches on and a clean cone of amber light meets the grain of the wood. Hold the final second still. No people, logos, captions or visible lettering.

## Steps

1. **Get the product.**
   * Photo at a public URL: call `upload_image`. It returns an `image_id`.
   * Photo on the user's device: call `create_upload_link`, show the link, then call `get_upload` until it returns an `image_id`.
   * Text only: if it is a real product and there is no photo, ask for one once. Without one, carry on. The clip will show an invented version of the product, so say that.
2. **Pick a model.** Call `list_video_models`. Check that it supports the mode (text, or a start frame), duration, resolution and aspect ratio you need. Keep the list, because you need it if the user asks about other models.
3. **Get the price.** Call `generate_video` once, without `approved`. Pass `prompt`, `model_id`, `duration`, `resolution`, `aspect_ratio`, and `start_frame_image_id` if there is a photo. Then look at what comes back:
   * `approval_needed`: nothing has started. Go to step 4.
   * `job_id`: the job has started, because this user has already approved all spending. Skip to step 6. Do not call `generate_video` again.
   * An error or a timeout: go to "If something goes wrong".
4. **Ask.** Show the prompt, model, length, resolution, shape and price. Then say in one line that they can say yes, change any of it, compare models, or see a still picture first. Wait. Only a clear yes to that price starts anything. For any other answer, go to "If the user doesn't say yes".
5. **Start once.** Call `generate_video` with exactly the same arguments and `approved` set to true. Keep the `job_id`.
6. **Wait.** Call `get_video_job` with that `job_id` and `wait_seconds` 25 until the status is succeeded or failed. This is free and can take a few minutes. If a check times out, check the same `job_id` again. A job cannot be stopped once it has started.
7. **Deliver.** Give the user the clip link. It works for 24 hours and anyone who has it can open the clip, so suggest downloading it. If you download it for them, let the command follow redirects (`curl -L`), or the file arrives empty. The finished clip is also in their Library in Studio: https://www.wondercraft.ai/studio. Keep the `video_id`. Then offer the choices in "After the clip" in one or two lines.

## If the user doesn't say yes

Nothing has started and nothing has been charged. The list tools are free, so you can call them now. If they only said no, ask what they would change and offer the choices below. If they want to stop, stop.

* **Other words, photo, model, length, shape or quality.** Change it and go back to step 3 for a new price. They can do this as often as they like.
* **Compare models.** Show three to five models from the list that can make this shot, cheapest first. For each: name, resolution label if the list gives one, price for this length and resolution (`credits_per_second` times the seconds), and what the list says about it. Say which one you would pick and why. Do not claim anything about quality that is not in the list.
* **A still picture first.** This is the cheapest way to agree on the look. The still is the first moment of the clip, so describe how the shot opens, not how it ends. Call `list_image_models` and pick a low-priced model that supports the shape and has `supports_reference_images`, because changes need it. If there is a product photo, pass it in `reference_image_ids`. Call `generate_image` once without `approved`. If it returns a `job_id`, the picture has already started: do not call it again, and wait with `get_image_job`. If it returns `approval_needed`, show the price and ask. After a yes, call it once more with `approved` set to true and wait with `get_image_job`. Show the picture. Its link also works for 24 hours for anyone who has it, and also needs `curl -L`. The user can ask for changes: pass its `image_id` in `reference_image_ids` with the change as the prompt, at a new price each time. When they like one, use its `image_id` as `start_frame_image_id` in step 3, so the clip opens on that picture.
* **A cheap draft clip.** The same shot at the model's lowest resolution. Tell the user that the full quality clip will be a new take and will not match the draft exactly.
* **Two or three versions at once.** Work out the price of each from the list, without calling `generate_video`, then show each price and the total. After a yes to the total, call `generate_video` once for each with `approved` set to true and keep every `job_id`. Never more than three. If one start fails without a `job_id`, do not start the rest.

A start frame usually sets the shape of the clip. If the product photo is not in the shape the user wants, say so and offer a still in the right shape first.

## After the clip

Every option here is a new charge. Go back to step 3 for the price and wait for a new yes. The first clip stays in their Library.

* **Change something in this clip,** such as the light or the background. Pick a model whose `modes` include `video_to_video`. If the clip's own model can do it, show its price next to the cheapest one that can. Pass the clip's `video_id` as `source_video_id`, with only the change as the prompt. If `output_duration_follows_source` is true, leave out `duration`. If `generate_video` accepts `source_duration_ms`, also pass the clip's `duration_ms` from `get_video_job` there, so the price comes back as a total. If the price still comes back per second, work out the total before you ask: round the clip's length up to whole seconds (5.03 seconds counts as 6) and multiply. If `bills_source_video_seconds` is true, count the new seconds and the source clip's seconds together. Say that other details can shift a little too.
* **Another take.** The same settings again. The result will be different.
* **Another model, length, shape or quality,** or different words.
* **Keep the opening, change the movement.** Only if the clip started from a still or a photo: use the same `start_frame_image_id` with a new prompt.

This skill makes one shot at a time. It does not join shots, add captions or put a voice over the clip. If the user asks for those, tell them they can do it in Studio.

## If something goes wrong

These rules are the same for `generate_image`, `get_image_job` and pictures.

* **`generate_video` failed or timed out and you have no `job_id`:** a paid job may still have started. Do not call it again. This includes any error numbered 500 or higher, even if its message says to try again. Ask the user to wait a few minutes and check their Library in Studio. A clip only appears there once it is finished, so an empty Library does not prove that nothing started.
* **The server refused the request** (an error numbered 400 to 499, a setting the model does not support, or a message saying nothing was created): nothing started. Fix that setting and go back to step 3.
* **The job failed:** say why, using the error from the job. Do not retry unless the user says yes to a new price.

Only call `set_price_confirmation` if the user asks to approve all spending without being shown each price.
