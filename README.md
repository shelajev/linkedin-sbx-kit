# LinkedIn follow-ups in Docker Sandboxes

Who did I promise to introduce last week? I can check my conversations in LinkedIn and give Codex a few notes to turn into a follow-up list.

You use Chromium yourself. Codex works from your notes in chat. The sandbox configurations set `automation=off`, so the Chromium kit skips browser tool registration and starts without a remote debugging port. [LinkedIn's rules](https://www.linkedin.com/help/linkedin/answer/a1341543) prohibit third-party tools that automate activity on the site.

## Before you start

You'll need Docker Sandboxes with Display support and access to Codex. Choose one sign-in method below. From the directory containing this README, run the matching command and review the plan.

SBX starts Codex in your terminal and opens Chromium on your desktop. The kit supplies follow-up instructions to Codex automatically. Complete sign-in yourself in the sandbox browser. Keep passwords and verification codes out of chat.

## Email and LinkedIn password

```sh
sbx env run .
```

In `linkedin-email`, open https://www.linkedin.com/login and enter your email address and LinkedIn password. Use this option even with a Gmail address if you normally enter a separate LinkedIn password.

## Continue with Google

If you use the [Continue with Google button](https://www.linkedin.com/help/linkedin/answer/a1341762), run this command instead.

```sh
sbx env run . google.yaml
```

This creates a separate sandbox called `linkedin-google` and adds the Google Sign-in kit. Open https://www.linkedin.com/login, choose Continue with Google and complete sign-in yourself. The Google kit allows connections to Google Accounts. It does not grant access to your Gmail inbox.

## Try a follow-up

Use this fictional example in Codex, even without signing in.

> I promised to introduce Alex to Sam on Friday. I already sent Jo the slides. I also owe Pat a link to the recording. What do I still owe people? Suggest a short message for each open item. Leave everything in chat.

For real follow-ups, summarize the commitments in your own words. Leave out private conversations and identifying details. Anything you paste into chat may reach your model provider. Review the drafts and send them yourself.

## Network access

The LinkedIn kit adds `linkedin.com`, `www.linkedin.com`, `static.licdn.com`, `media.licdn.com` and `dms.licdn.com` on port 443. Every process in that sandbox shares these permissions. If a sign-in or verification step stalls, check `sbx policy log linkedin-email --type network` in another terminal. Use `linkedin-google` in place of `linkedin-email` if you ran the command with `google.yaml`.
