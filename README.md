# A single-app browser for LinkedIn

This kit runs Chromium and Codex together in a Docker Sandbox. You get a dedicated browser profile for LinkedIn and an AI assistant in your terminal to help draft follow-ups. Your everyday browser and its logins stay separate. Codex can access files in the sandbox, including the new browser profile. Only run agents you trust with that session.

Both sign-in options below turn browser automation off (`automation=off`). You browse and send messages yourself, in line with [LinkedIn's rules on automated activity](https://www.linkedin.com/help/linkedin/answer/a1341543). If you want help remembering who you promised an introduction, give Codex a few notes in the terminal.

## Before you start

You'll need the [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) command-line tool (`sbx`) with Display support, Git and a [Codex login](https://developers.openai.com/codex/auth/). Check that `sbx create --help` lists `--display`, the experimental option that shows sandbox windows on your desktop. We tested on macOS with sbx 0.56. Download the kit and choose one sign-in method below.

```sh
git clone https://github.com/shelajev/linkedin-sbx-kit.git
cd linkedin-sbx-kit
```

The first time you run either sign-in command below, `sbx` shows the sandbox configuration for approval. Once you approve, Codex starts in that terminal. If prompted, sign in to Codex there. Sign in to LinkedIn in the Chromium window that opens on your desktop. Keep passwords and verification codes out of chat. To return to the same sandbox later, run the same command from this directory.

## Email and LinkedIn password

```sh
sbx env run .
```

This creates a sandbox called `linkedin-email`. Open https://www.linkedin.com/login in its Chromium window and enter your email address and LinkedIn password. Use this option even with a Gmail address if you normally enter a separate LinkedIn password.

## Continue with Google

If you use the [Continue with Google button](https://www.linkedin.com/help/linkedin/answer/a1341762), run this command instead.

```sh
sbx env run . google.yaml
```

This creates a sandbox called `linkedin-google`. The command automatically adds the Google Sign-in kit so Chromium can reach Google Accounts. Open https://www.linkedin.com/login in the sandbox browser and choose Continue with Google. Google and LinkedIn use the same Chromium profile in `linkedin-google`. Codex can access session data for both accounts there.

## Try a follow-up

Use this fictional example in Codex, even without signing in.

> I promised to introduce Alex to Sam on Friday. I already sent Jo the slides. I also owe Pat a link to the recording. What do I still owe people? Suggest a short message for each open item. Leave everything in chat.

For real follow-ups, summarize the commitments in your own words. Leave out private conversations and identifying details. Anything you paste into chat may reach your model provider. Review the drafts and send them yourself.

## Why does the configuration specify `automation=off`?

The [Chromium kit](https://github.com/shelajev/chromium-display-sbx-kit) defaults to `agent`. That mode and `advanced` both give Codex tools to read and interact with pages. Keep the explicit `off` setting in `sbxenv.yaml` for LinkedIn. Removing it would enable those tools.

With `off`, the kit skips browser tools and starts Chromium without a remote debugging port. Codex still has shell access inside the sandbox, so you can ask it to reopen the window if you close it.

## Network access

By default, Docker Sandboxes blocks connections unless a rule allows them. This kit keeps existing permissions, including access to the Codex model provider. It adds `linkedin.com`, `www.linkedin.com`, `static.licdn.com`, `media.licdn.com` and `dms.licdn.com` on port 443. Every process in that sandbox shares these permissions.

If sign-in stalls, run `sbx policy log linkedin-email --type network` in another terminal to see which connections were blocked. Use `linkedin-google` in place of `linkedin-email` if you ran the command with `google.yaml`. If a required site is missing, [report the blocked hostname](https://github.com/shelajev/linkedin-sbx-kit/issues) without including URLs, logs or account details.
