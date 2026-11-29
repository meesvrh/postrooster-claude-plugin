---
name: tidy-board
description: Read the user's Postrooster board and keep it in order by showing its columns and the drafts in each, moving a draft to another column or to the top of its column, and adding a new idea as a draft. Use when the user asks about their board, their ideas or drafts, or to move a post to a column such as Ideas, Drafting or Ready.
---

# Keep the Postrooster board in order

The board is where drafts live in Postrooster: columns the user named for their own steps, for example Ideas, Drafting and Ready. Its connector gives you the tools named below (your app may show them with a prefix). Work in the user's language.

## Steps

1. Call `list_workspaces` (more than one: ask which, never pick).
2. Call `get_board`. It gives the columns in order, each with its drafts from top to bottom.
3. **Show it** as a short list per column: the draft's name or the start of its text. Say when a column is empty.
4. **Move a draft** with `move_post`: the post, the column's id from `get_board`, and `top` or `bottom`. Match the user's words to a column by name. When two drafts fit what they said, ask which one.
5. **Add an idea** with `create_post`, `mode` `draft`, and the `column_id` of the column the user named. Without a column it lands in the first one.
6. Say what moved and where it is now.

## Rules

- Only drafts sit in a column. A scheduled post is in the schedule: to bring it back to the board, the user has to ask for it to be unscheduled (`update_post` with `mode` `draft`), then it can be moved.
- Moving changes nothing else about a post. Do not rewrite, schedule or delete while tidying unless the user asks.
- Use the column ids from `get_board`. Never make one up.
- Your app may ask the user to allow a move. That is expected.
