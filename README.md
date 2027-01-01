<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" alt="Wondercraft" width="240">
</picture>

# Product video in Claude Code and Antigravity

Ask for a five-second shot of your product and a credit estimate. Change the brief before you say yes.

![Four frames from one five second clip: a blue ceramic desk lamp switches on as the camera pulls back](assets/lamp-frames.webp)

*Four frames from one AI-generated clip, made through Wondercraft's API with the lamp brief below. It used 40.272 credits on 20 December 2026.*

**You need a paid Wondercraft plan.** Check that it includes API access. Each clip spends workspace credits. [See the plans](https://www.wondercraft.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=video_plugin_readme&ref=video_plugin_readme).

## Connect your workspace

Choose your app below. Already have the Wondercraft server in that app? Keep it. Use just the `npx skills add` command under [Codex and other coding agents](#codex-and-other-coding-agents) if you need the skill.

In your browser, check the app name and address. The app can spend credits from the workspace you connect.

* **If offered sign-in** on `www.wondercraft.ai`, sign in, select a workspace you own or administer and press **Connect**. Wondercraft creates a key for the app. You don't need to copy it.
* **If asked for a key instead**, get it from Studio under **Workspace Settings > API keys**. Enter it only on Wondercraft's connection page at `mcp.wondercraft.ai` or `www.wondercraft.ai`. Never paste a key into chat or a project file.

To stop access, delete the matching key in Studio. If you reused a key, that also disconnects other apps using it.

## Claude Code

Run these one at a time in Claude Code:

```text
/plugin marketplace add wondercraft-ai/wondercraft-video-plugin
```

```text
/plugin install wondercraft@wondercraft
```

The plugin includes the server. Restart Claude Code if prompted. Run `/mcp` and open `plugin:wondercraft:wondercraft`.

* **disabled**: choose **Enable** first if you want to use it in this project.
* **needs sign-in**: choose **Authenticate** and finish in the browser.
* **Missing from the list?** Check that Wondercraft is enabled in `/plugin`, then restart. Don't add another server.

## Antigravity CLI

```sh
agy plugin install https://github.com/wondercraft-ai/wondercraft-video-plugin
```

Start `agy` and open `/plugin`. Under **Installed**, expand **wondercraft** and choose **Sign in**. If the browser gives you a sign-in code at the end, paste it only into Antigravity's sign-in prompt, never into chat. It isn't your API key.

## Codex and other coding agents

```sh
npx skills add wondercraft-ai/wondercraft-video-plugin
```

Choose **Project** to install the skill in the current folder. You can skip the optional `find-skills` install.

For **Codex**, check `codex mcp list` in your terminal. Look for `https://mcp.wondercraft.ai/mcp` under any name.

* **disabled**: enable the existing entry in your Codex settings if you want to use it.
* **Not logged in**: for the default name, run `codex mcp login wondercraft`. If you named it differently, use your own server name.

**Only if the server is missing** and the name `wondercraft` is unused, run:

```sh
codex mcp add wondercraft --url https://mcp.wondercraft.ai/mcp
```

Finish in your browser. If Codex prints a link, open it. Only run the login command if sign-in didn't start.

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

## Make a shot

With the Claude Code plugin, try this. In Antigravity, replace `/wondercraft:product-ad` with `/product-video-ad`. With just the skill, ask in plain words.

```text
/wondercraft:product-ad Show me the price first. A stoneware mug on a marble counter, soft morning light.
```

1. Check the model and estimated credits before you agree. The final charge can vary with the finished length.
2. You say yes, or change something first. A yes starts one job, and it can't be stopped after that.
3. Your assistant waits for the job and gives you a link to the clip. This can take a few minutes.

The link works for 24 hours, and anyone who has it can open the clip. Finished clips are also in your Library in [Studio](https://www.wondercraft.ai/studio).

To try the lamp shot, ask for the price first and use this brief:

> One continuous vertical studio shot. A matte cobalt ceramic desk lamp sits unlit on a pale oak table against warm plaster. At first the shade fills the top of frame. Glide back slowly as the lamp switches on and a clean cone of amber light meets the grain of the wood. Hold the final second still. No people, logos, captions or visible lettering.

## Change it before you pay

Ask for the price first, as in the example. If you previously approved all spending, a request without that instruction can start a paid job immediately.

* **Pick the model.** Ask "which models can I use?" for a short list with the price of this shot on each one.
* **See a still first.** You get a picture to approve before the clip. Each picture has its own price. When you like one, the clip starts from it.
* **Try a draft.** You get the same shot at a lower resolution. The full quality clip is a new take with its own price, so it won't match the draft exactly.
* **Change the length, shape or quality.** The defaults are 5 seconds, vertical and 720p.

You can also ask for all of it up front:

```text
/wondercraft:product-ad Show me the price first. Our stoneware mug, 8 seconds, square, with Kling 4.0.
```

## Change it afterwards

* **Edit the clip.** Say "keep it, but make it evening". Some models can edit a finished clip, though other details may shift a little.
* **Make another take.** Say "try again", or ask for another model, length or shape.

Each one is a new charge, so you see a new price first, unless you have told the assistant to approve all spending. Your first clip stays in your Library.

The plugin doesn't join shots, add captions or put a voice over the clip yet. You can do that in [Studio](https://www.wondercraft.ai/studio).

## What it costs

You see the price before anything starts, unless you have told the assistant to approve all spending. If you signed in through the Wondercraft page, that choice covers only that connection and ends after 24 hours. If your API key is in the app's own settings, it covers every app using that key and can last longer than 24 hours. For an estimate, ask "Show me the price first." The final charge depends on the length of the finished clip.

Every new clip or picture is a new charge, including a retry, an edit or a second version.

If something fails before you get a job ID, don't run it again straight away. Wait a few minutes and check your Library in Studio, because the clip may still be on its way.

## What gets installed

The Claude Code and Antigravity plugins include a connection to `https://mcp.wondercraft.ai/mcp` and one skill. Claude Code also gets a command, and Antigravity gets spending rules. `npx skills add` installs only the skill. The plugin runs no scripts on your computer. If your photo is on your computer, your assistant may upload it with a single `curl` command.

The plugin doesn't collect anything itself. Your prompts and images go to Wondercraft to make the clip: [privacy policy](https://www.wondercraft.ai/privacy).

## Help

Guides: https://docs.wondercraft.ai

A charge you don't recognize, or a clip that never arrived: https://support.wondercraft.ai

MIT license.
