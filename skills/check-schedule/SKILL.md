---
name: check-schedule
description: Look at what is scheduled, published or failed in Postrooster, explain why a post did not go out, and move, change or remove posts that have not gone out yet. Use when the user asks what is planned or going out, what was posted, why a post failed, or to reschedule, unschedule or delete a post.
---

# Check and change the schedule in Postrooster

Postrooster is the user's social media scheduler. Its connector gives you the tools named below (your app may show them with a prefix). Work in the user's language.

## Looking

1. Call `list_workspaces` (more than one: ask which, never pick). Note the workspace's time zone.
2. Call `list_posts` with what the question needs:
   - "this week", "tomorrow", "in December": `from` and `to` in ISO 8601 with an offset, in the workspace's time zone. A week runs from Monday to Sunday unless the user says otherwise.
   - a state: `status` `scheduled`, `published`, `failed`, `partial_failed` (some accounts failed) or `draft`.
3. Answer with a short list or table: day and time, accounts, the start of the text. Say it plainly when there is nothing.
4. For the full text of one post, or the reason an account failed, call `get_post`.

## Why a post failed

Call `get_post` and give the reason per account in plain words, with what the user can do: connect the account again in Postrooster, shorten the text, add the image or video the platform needs. Offer to fix what you can fix from here.

## Changing

- Another time: `update_post` with `mode` `schedule` and the new `publish_at`.
- Another text, other accounts or other media: `update_post` with only what changes.
- Out of the schedule, back to a draft: `update_post` with `mode` `draft`.
- Gone for good: `delete_post`, only when the user asked to delete it.

After a change, say what the post is now: when it goes out and for which accounts.

## Rules

- Looking changes nothing. Change or delete only what the user asked for.
- Posts that are published or going out cannot be changed or deleted from here. Say so instead of trying.
- Use real ids from the tools. Never make one up.
- Your app may ask the user to allow a change. That is expected.
