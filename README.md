<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" alt="Wondercraft" width="240">
</picture>

# Product video in Claude Code and Antigravity

Describe a product, see the price and change anything you like. Say yes, and you get a link to a short video shot.

![Four frames from one five second clip: a blue ceramic desk lamp switches on as the camera pulls back](assets/lamp-frames.webp)

*Four frames from one AI-generated clip, made through Wondercraft's API with the lamp brief below. It used 40.272 credits on 20 December 2026.*

**You need a paid Wondercraft plan.** Each clip spends credits from your workspace. [See the plans](https://www.wondercraft.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=video_plugin_readme&ref=video_plugin_readme).

## Claude Code

```text
/plugin marketplace add wondercraft-ai/wondercraft-video-plugin
/plugin install wondercraft@wondercraft
```

Restart Claude Code if it asks you to. Then run `/mcp`, choose **wondercraft** and authenticate.

## Antigravity CLI

```sh
agy plugin install https://github.com/wondercraft-ai/wondercraft-video-plugin
```

Start `agy` and open `/plugin`. Under **Installed**, expand **wondercraft** and choose **Sign in**. If the browser gives you a sign-in code at the end, paste that code into Antigravity. It isn't your API key.

## Codex and other coding agents

```sh
npx skills add wondercraft-ai/wondercraft-video-plugin
```

Choose **Project** to install the skill in the current folder. You can skip the optional `find-skills` install.

For **Codex**, run this in your terminal:

```sh
codex mcp add wondercraft --url https://mcp.wondercraft.ai/mcp
```

Sign in through your browser. If Codex prints a link, open it. If it doesn't offer to sign you in, run `codex mcp login wondercraft`.

Start a new Codex chat in the same folder. Paste this into **the chat**, not your terminal. The first line tells Codex to load the skill.

```text
$product-video-ad
Make a 5 second vertical
product video of a
stoneware mug on a marble
counter in soft morning light.
Show me the price before
you start anything.
```

For **other agents**, follow the [setup guide](https://docs.wondercraft.ai/mcp-server) and try the same request without the first line. You can also find the skill on [skills.sh](https://www.skills.sh/wondercraft-ai/wondercraft-video-plugin/product-video-ad).

## Connect your workspace

Signing in opens a Wondercraft page in your browser. It asks for an API key from Studio, under **Workspace Settings > API keys**. Paste it on that page only, never into the chat or a file. The connection can spend your workspace's credits until you delete that key.

## Make a shot

```text
/wondercraft:product-ad
```

In Antigravity, type `/product-video-ad` instead. The rest is the same in both.

On its own, the command offers the lamp shot above. To make yours, add a description or a link to a product photo:

```text
/wondercraft:product-ad a stoneware mug on a marble counter, soft morning light
```

1. The assistant picks a model and shows you the price. Nothing has started yet.
2. You say yes, or change something first. A yes starts one job, and it can't be stopped after that.
3. It waits for that job, which can take a few minutes, and gives you a link to the clip.

The link works for 24 hours, and anyone who has it can open the clip. Finished clips are also in your Library in [Studio](https://www.wondercraft.ai/studio).

The lamp brief:

> One continuous vertical studio shot. A matte cobalt ceramic desk lamp sits unlit on a pale oak table against warm plaster. At first the shade fills the top of frame. Glide back slowly as the lamp switches on and a clean cone of amber light meets the grain of the wood. Hold the final second still. No people, logos, captions or visible lettering.

## Change it before you pay

If you don't say yes, the clip doesn't start and you aren't charged for it. You can change anything and get a new price, as often as you like.

* **Pick the model.** Ask "which models can I use?" for a short list with the price of this shot on each one.
* **See a still first.** You get a picture to approve before the clip. Each picture has its own price. When you like one, the clip starts from it.
* **Try a draft.** You get the same shot at a lower resolution. The full quality clip is a new take with its own price, so it won't match the draft exactly.
* **Change the length, shape or quality.** The defaults are 5 seconds, vertical and 720p.

You can also ask for all of it up front:

```text
/wondercraft:product-ad our stoneware mug, 8 seconds, square, with Kling 4.0
```

## Change it afterwards

* **Edit the clip.** Say "keep it, but make it evening". Some models can edit a finished clip, though other details may shift a little.
* **Make another take.** Say "try again", or ask for another model, length or shape.

Each one is a new charge, so you see a new price first, unless you have told the assistant to approve all spending. Your first clip stays in your Library.

The plugin doesn't join shots, add captions or put a voice over the clip yet. You can do that in [Studio](https://www.wondercraft.ai/studio).

## What it costs

You see the price before anything starts, unless you have told the assistant to approve all spending. If you signed in through the Wondercraft page, that choice covers only this app and ends after 24 hours. If your API key is in the app's own settings, it covers every app using that key until you ask to see prices again. The price is an estimate: the final charge depends on the length of the finished clip.

Every new clip or picture is a new charge, including a retry, an edit or a second version.

If something fails before you get a job ID, don't run it again straight away. Wait a few minutes and check your Library in Studio, because the clip may still be on its way.

## What gets installed

A connection to `https://mcp.wondercraft.ai/mcp`, one skill, one command for Claude Code and, for Antigravity, a short set of spending rules. The plugin runs no scripts on your computer. If your photo is on your computer, your assistant may upload it with a single `curl` command.

The plugin doesn't collect anything itself. Your prompts and images go to Wondercraft to make the clip: [privacy policy](https://www.wondercraft.ai/privacy).

## Help

Guides: https://docs.wondercraft.ai

A charge you don't recognize, or a clip that never arrived: https://support.wondercraft.ai

MIT license.
