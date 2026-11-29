---
name: plan-posts
description: Plan several social media posts at once in Postrooster, for example a week or a month of content from a topic, a campaign or a list of ideas, as drafts on the board or scheduled over days and times. Use when the user asks for a content plan, a content calendar, a batch of posts, or "posts for next week".
---

# Plan a batch of posts in Postrooster

Postrooster is the user's social media scheduler. Its connector gives you the tools named below (your app may show them with a prefix). Work in the user's language.

## Steps

1. **Find the place.** Call `list_workspaces` (more than one: ask which, never pick), then `list_accounts`. Note the workspace's time zone.
2. **Ask for what is missing, in one question.** You need: the period, how many posts, which accounts, what they are about, and whether they become drafts on the board or are scheduled at set times. Do not ask for what the user already said.
3. **Check the rules once per platform** with `get_platform_rules`: the text length and whether an image or video is needed.
4. **Show the plan first.** A table in the chat: day and time, accounts, and the full text of each post. Spread the posts over the period and vary how they open. Use only facts the user gave. Save nothing yet.
5. **Wait for a yes.** Change what the user wants changed. A plan is many posts: saving them is their decision.
6. **Save each post** with `create_post`, one call per post, each with its own `request_id`:
   - as drafts: `mode` `draft`. If the user named a board column, call `get_board` for its id and send it as `column_id`;
   - scheduled: `mode` `schedule` with `publish_at` in ISO 8601 with an offset, in the workspace's time zone.
7. **Report back** with the same table, now with each post's link (`open_in_postrooster`), and say plainly how many were saved and which were not.

## Rules

- Schedule only when the user asked for dates and times. "Plan" alone means: show the plan, then save drafts.
- Never publish from a plan. Posting right away is a request the user makes for one post, in their own words.
- When a platform needs media and a post has none, save it as a draft and say that it still needs an image or video. Do not offer to make one.
- When a tool says the plan's limit of posts is reached, or a plan or credits are missing, stop, pass that on as it is, and say which posts were already saved.
- Use real ids from the tools. Never make one up.
