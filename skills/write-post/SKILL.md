---
name: write-post
description: Write one social media post with the user and put it in Postrooster as a draft, a scheduled post or a post that goes out now, for one or several of their connected accounts. Use when the user asks to write, draft, schedule or publish a post, a caption, an announcement or an update for their social media.
---

# Write a post and put it in Postrooster

Postrooster is the user's social media scheduler. Its connector gives you the tools named below (your app may show them with a prefix). Work in the user's language.

## Steps

1. **Find the place.** Call `list_workspaces`. One workspace: use it. More than one: ask the user which one this is for, and do not pick one yourself. Then call `list_accounts` for that workspace.
2. **Settle what is being made.**
   - Which accounts: the ones the user names, or all connected ones when they say "all" or "everywhere". A draft may have none yet.
   - What happens to it, from the user's own words: `draft` unless they gave a day or time (`schedule`) or clearly asked to post right away (`now`). When in doubt, save a draft and ask.
3. **Check the rules.** Before scheduling or publishing, call `get_platform_rules` for each platform involved: the text length, whether it needs an image or video, and its extra options. For a draft, check when the text is long or the platform needs media.
4. **Write the text.** Use the user's facts and voice. Add nothing they did not tell you, and leave no placeholders. When one text does not fit every platform, write the main text and give the accounts that need another one their own text in `captions`.
5. **Media, when there is any.**
   - A direct, public link to an image file: `add_media_from_url`.
   - An image the user attached, when your app hands you a file object for it: `add_media_from_chat`.
   - Anything else (a video, a file on their device, an image you made): call `request_upload_link` and put its link in the same answer. When they say they are done, call `list_media` and take the newest files that are not on a post.
   - Put the ids in `media_ids`. When a platform needs media and the post has none, say so and ask which file or link to use.
6. **Save it** with `create_post`: the `mode`, the `account_ids`, and for `schedule` a `publish_at` in ISO 8601 with an offset, in the workspace's time zone. For `now`, send a unique `request_id`, and the same one if you retry.
7. **Report back** in a few lines: what was saved, for which accounts, and when it goes out. Give the link from the answer (`open_in_postrooster`) so the user can open the post.

## Rules

- A draft stays a draft. Never schedule or publish something the user only asked you to write.
- Use real ids from the tools. Never make one up.
- To change a post that has not gone out, use `update_post` with only what changes. Published posts cannot be changed.
- When a tool answers with an error, it says what to fix: fix that and try once more. When it says a plan or credits are missing, pass that on as it is.
- Your app may ask the user to allow a step that saves, schedules or publishes. That is expected.
