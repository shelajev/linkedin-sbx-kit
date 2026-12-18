# A single-app browser for LinkedIn

This kit runs Chromium and Codex together in a Docker Sandbox. You get a dedicated browser profile for LinkedIn and an AI assistant in your terminal to help draft follow-ups. Your everyday browser and its logins stay separate. Codex can access files in the sandbox, including the new browser profile. Only run agents you trust with that session.

Both sign-in options below turn browser automation off (`automation=off`). You browse and send messages yourself, in line with [LinkedIn's rules on automated activity](https://www.linkedin.com/help/linkedin/answer/a1341543). If you want help remembering who you promised an introduction, give Codex a few notes in the terminal.

## Start LinkedIn

You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) and a [Codex login](https://developers.openai.com/codex/auth/). Check that `sbx create --help` lists `--display`. We tested on macOS with sbx 0.56.

Paste one block into your terminal. It creates a sandbox without mounting your current directory, then starts Codex and opens Chromium. Sign in at [linkedin.com/login](https://www.linkedin.com/login) in the sandbox window. Keep passwords and verification codes out of chat.

### Email and LinkedIn password

Use this even with a Gmail address if you enter a separate LinkedIn password.

```sh
sbx create codex --name linkedin-email --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 \
  --kit docker.io/olegselajev241/sbx-linkedin:0.1.0 && sbx run --name linkedin-email
```

### Continue with Google

The Google Sign-in kit allows the sandbox to reach Google Accounts for sign-in. Choose **Continue with Google** in Chromium. Codex can access session data for both Google and LinkedIn in this sandbox.

```sh
sbx create codex --name linkedin-google --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 --kit docker.io/olegselajev241/sbx-google-signin:0.2.2 \
  --kit docker.io/olegselajev241/sbx-linkedin:0.1.0 && sbx run --name linkedin-google
```

To return later, run just `sbx run --name linkedin-email` or `sbx run --name linkedin-google`.

## Try a follow-up

Use this fictional example in Codex, even without signing in to LinkedIn.

> I promised to introduce Alex to Sam on Friday. I already sent Jo the slides. I also owe Pat a link to the recording. What do I still owe people? Suggest a short message for each open item. Leave everything in chat.

For real follow-ups, summarize the commitments in your own words. Leave out private conversations and identifying details. Anything you paste into chat may reach your model provider. Review the drafts and send them yourself.

## Why does the configuration specify `automation=off`?

The [Chromium kit](https://github.com/shelajev/chromium-display-sbx-kit) defaults to `agent`. That mode and `advanced` both give Codex tools to read and interact with pages. Keep the explicit `off` setting in the command for LinkedIn. Removing it would enable those tools.

Running Codex in the same sandbox lets you ask it to reopen the Chromium window if you close it. It can do that from the sandbox shell. With `off`, the kit skips browser tools and starts Chromium without a remote debugging port. The separate `--skills off` flag keeps your shared agent skills out of this sandbox.

## Network access

By default, Docker Sandboxes blocks connections unless a rule allows them. This kit keeps existing permissions, including access to the Codex model provider. It adds `linkedin.com`, `www.linkedin.com`, `static.licdn.com`, `media.licdn.com` and `dms.licdn.com` on port 443. These permissions apply to Chromium and to any commands Codex runs in the sandbox.

If sign-in stalls, run `sbx policy log linkedin-email --type network` in another terminal to see which connections were blocked. Use `linkedin-google` in place of `linkedin-email` for Google sign-in. If a required site is missing, [report the blocked hostname](https://github.com/shelajev/linkedin-sbx-kit/issues) without including URLs, logs or account details.
