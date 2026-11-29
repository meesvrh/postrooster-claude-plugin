# Postrooster for Claude

Write, plan and publish your social media posts from a chat with Claude. Ask for a post, read it, and say when and where it goes. Everything Claude makes is also in your Postrooster board, calendar and queue, where you can change it.

[Postrooster](https://postrooster.com) is a social media scheduler. This plugin bundles its connector with five skills that teach Claude how to work in it.

## What is in it

**The Postrooster connector.** You sign in with your own Postrooster account and allow Claude on Postrooster's own page. You can remove it again in Postrooster under Settings, AI apps.

**Five skills:**

| Skill | Use it for | Try |
| --- | --- | --- |
| `write-post` | One post, for one account or several at once: a draft, a scheduled post, or one that goes out now. | "Write a post about our new opening hours and save it as a draft." |
| `plan-posts` | A week or a month of posts from a topic or a list of ideas. Claude shows the plan first and saves it after your yes. | "Plan three posts for next week about our autumn menu." |
| `repurpose-content` | One longer text (an article, a newsletter, notes) turned into posts for several platforms. | "Turn this newsletter into posts for LinkedIn and Bluesky." |
| `check-schedule` | What is scheduled, what went out, what failed and why, and moving a post to another time. | "What do I have scheduled this week?" |
| `tidy-board` | Your board: the columns, the drafts in them, moving a draft from one step to the next. | "Show my board and move the draft about opening hours to Ready." |

## What you need

- A Postrooster account, on a plan or in its trial.
- At least one social account connected in Postrooster. You connect accounts in Postrooster itself, not in Claude.

## How Claude works with it

- Claude follows what you ask. Ask for a draft and you get a draft. Ask to schedule or publish and it does that.
- It checks each platform's rules (length, images, video) before a post is scheduled or published.
- With more than one workspace, it asks which one you mean.
- Postrooster is its own scheduler: it publishes through each platform's official API, with the permission you gave that platform.

Platforms: X, Bluesky, LinkedIn (profiles and pages), Threads, Facebook Pages, Instagram, TikTok, YouTube, Pinterest, Discord, Telegram, Tumblr and Mastodon.

This plugin does not make images or video, and it does not read or answer comments and messages.

## Help and privacy

- How to connect, step by step: https://postrooster.com/integrations/claude
- Support: https://postrooster.com/support
- Privacy policy: https://postrooster.com/legal/privacy
- Terms: https://postrooster.com/legal/terms

## License

MIT. See [LICENSE](LICENSE).
