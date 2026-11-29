---
name: repurpose-content
description: Turn one longer piece of the user's own writing (an article, a newsletter, a product page, a transcript or notes they paste or attach) into social media posts for several platforms, and save them in Postrooster. Use when the user asks to turn something into posts, make posts from a text, or reuse content for their social media.
---

# Turn a longer text into posts in Postrooster

Postrooster is the user's social media scheduler. Its connector gives you the tools named below (your app may show them with a prefix). Work in the user's language.

## Steps

1. **Read the source.** Take the points worth a post from it: a result, a tip, a number, a quote, a question it answers. If the user gave only a link you cannot read, ask them to paste the text.
2. **Find the place.** Call `list_workspaces` (more than one: ask which, never pick), then `list_accounts`.
3. **Check the rules** with `get_platform_rules` for each platform the posts go to: the text length and whether an image or video is needed.
4. **Write the posts.** One point per post. Fit each platform: short where the limit is short, more room where there is room. Keep the source's facts and wording for names, numbers and quotes. Add nothing that is not in the source.
5. **Show them in the chat first**, grouped per post with the accounts it is for. Save nothing yet, unless the user already said how to save them.
6. **Save after a yes.**
   - One idea for several platforms: one `create_post` with the main text and, for accounts that need another text, their own in `captions`.
   - Different ideas: one `create_post` per post, each with its own `request_id`.
   - `mode` is `draft` unless the user gave days and times (`schedule` with `publish_at`, ISO 8601 with an offset, in the workspace's time zone).
7. **Report back** with each post's link (`open_in_postrooster`).

## Rules

- The source is the user's own. Do not copy someone else's text into posts as if it were theirs: ask when it is unclear whose it is.
- No invented numbers, quotes or claims. When the source does not say it, the post does not say it.
- When a platform needs media and there is none, save the post as a draft and say what it still needs.
- Never publish right away from this skill unless the user asks for that in their own words.
