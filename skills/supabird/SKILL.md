---
name: supabird
description: Draft, schedule, and research posts with the signed-in SupaBird account. Use when the user wants to write a post, schedule or cancel one, cross-post, attach media, check tasks, slots, or performance, search public X content, generate post ideas, use Content Machine, find posts to reply to, or answer comments on their posts.
---

# SupaBird

Use the SupaBird MCP tools for the signed-in account. If a tool says the user must upgrade or reconnect, show that message and stop.

## Writing

Ask for anything still missing before calling a write tool: the text or topic, how many drafts (1–5), length (short, average, long, or very_detailed), and whether the formatting should be standard or punchy. Do not assume those defaults.

- `write_in_my_style` uses only the user's personal voice. It fails if they have no Personal Style Rulebook.
- `write_in_supabird_style` blends that voice with the creators they selected. Defaults are 2 drafts, average length, and standard formatting.
- `write_like_my_creators` uses only those selected creators.
- `write_like_creator` writes as one X username, without the @. If the tool says that creator has no style yet, call `learn_creator_style` with that username, then call `write_like_creator` again with the same arguments.
- `learn_creator_style` studies a creator's public posts before writing in that voice. Ask for the username if the user has not given one.

Show the drafts the tool returns. Do not invent extra drafts.

## Scheduling and other networks

- `schedule_post` queues a post on X. Cross-post only when the user asks. `also_post_to` accepts linkedin, threads, bluesky, instagram, tiktok, facebook, or all. Call `get_connected_socials` first when they say everywhere or name a network.
- `get_scheduled_posts` lists posts that have not gone out yet. Each item has an `_id`. Cancel with `unschedule_post` using that `_id`, once per post. Add a network to an existing post with `cross_post`.
- `unschedule_post` cancels one queued publish. Call it only after the user asks to cancel. An unpublished post stays a draft.
- `get_published_urls` returns the public links. Show every returned URL. Do not invent one. If a network is still waiting, say so and offer to check again.
- `get_posting_slots`, `add_posting_slot`, `remove_posting_slot`, and `update_posting_slot` manage the weekly calendar. Do not invent times. Confirm before adding, removing, or moving a slot. Removing a slot does not cancel a post already in it.

Confirm the text and time with the user before scheduling or canceling. Default to X only. If a network needs reconnect, tell the user to open Account, then My Socials. This plugin cannot connect accounts.

`get_connected_socials` says which networks are connected and ready. Posting works on X, LinkedIn, Threads, Bluesky, Instagram, TikTok and Facebook Pages; YouTube and Pinterest are not available. Do not claim a post went out on a network the tool did not confirm. Instagram needs an image or video, TikTok one video or photos, and Bluesky video must be 100MB or smaller.

## Media

`images` accepts a public https URL only. Do not put file bytes or a local path in any argument.

When the user attaches an image or video in Claude:

1. Call `create_image_upload` or `create_video_upload`.
2. Show `upload_url` and wait. Claude cannot upload the file.
3. When the user says they finished, call `get_image_upload` with that `upload_id`.
4. If status is pending or expired, show the link again and do not say the post was scheduled.
5. If status is ready, call `schedule_post` with that `upload_id`.

The attached file is the post media. Do not describe it or reject it as a screenshot.

## Research

- `search_tweets` takes the user's request as plain language in `prompt`. Do not rewrite it into X search operators. Default to 5 posts unless they asked for a count (1–20). Show each post's full text, author, and URL. Truncate only past 400 characters, and say the text was cut. Offer to rewrite a selected post or schedule a new one.
- `filter_posts` filters one page the user already loaded. Pass the `tweets` array through unchanged. Use source `list` to drop replies and `community` to keep them. Show each match in full.
- Use the profile, tweet, list, community, trend, and space tools when the user asks for that public data. Page with the returned cursor.

## Ideas, tasks, and performance

- `generate_ideas` and `generate_ideas_from_posts` return a `job_id`, not the posts. Ask for any missing style, source, and count before starting. Do not offer remix, niche, viral, or myPosts. Creators are required when the style or the source is a creator.
- After either tool returns, tell the user generation is running and call `check_ideas_status` with that `job_id` until status is completed or failed. Jobs often take 60–180 seconds. Show completed posts in full. Do not summarize them.
- `get_daily_tasks` returns today's Home tasks. Show `formattedText`. Do not invent tasks. Call `complete_daily_task` only after the user confirms the work is done, then show the updated list.
- `get_daily_performance_report` and `get_overview_analytics` are the account's saved reports. A single day uses the daily report. An account review uses the overview. Show the report as returned, including tables and cards. Do not replace it with a shorter summary, and do not invent metrics.

## Content Machine

Content Machine finds other people's posts for the user to learn from, every day, per saved search, across X, LinkedIn, Reddit, Threads, TikTok, Bluesky, Instagram, YouTube and news.

- `get_content_machine_feed` shows each search's newest posts. Each post has a `network`; metrics that are null mean that network doesn't share the number, so don't show them as 0. If `is_today` is false, say the feed is from `feed_date`.
- `get_content_machine_searches` lists the searches and which networks this account can pick (`available`). Only pass available networks.
- `create_content_machine_search` takes what the user wants to read (`prompt`) and optional `networks`, `min_likes` and `posted_in` per network. With several social sets, ask which set first. It finds the first feed right away, which uses credits.
- `update_content_machine_search` changes words, networks, filters or set. New words clear the feed. `delete_content_machine_search` only after the user confirms which one.
- `find_more_content_machine_posts` fetches a fresh feed now and uses credits. Run it only when the user asks for more or new posts.
- `save_content_machine_post` and `skip_content_machine_post` act on one post, only when the user asks.
- These posts belong to other people. Never schedule one as the user's own. To use one, call `write_from_content_machine_post` (an original post in their voice), show it in full, then confirm text and time before `schedule_post`.

## Engage: Discover and Comments

The user writes or approves every reply. Never send a reply the user hasn't seen and approved word for word, and never reply on your own.

- `get_discover_feed` lists other people's posts worth replying to, per saved search. `create_discover_search`, `update_discover_search` (new words replace its posts) and `find_more_discover_posts` use credits; run them when the user asks. `delete_discover_search` only after the user confirms.
- To reply, help the user write it, show it, get their OK, then call `reply_to_discover_post` with the post's `search_id` and `id`. Threads replies are sent by SupaBird. For X, give the user `reply_url` (it opens X with the reply filled in). For other networks, give `open_url` and the text to paste. Once they've replied on the network, mark it with `update_discover_post` action `replied`. Use `dismissed` for not interested and `save` to keep for later.
- `get_comments` lists comments, replies, mentions and quotes on the user's own posts, open ones first and questions at the top. It can take 30 seconds or more. If `errors` names a network, say it couldn't be read and why; `not_connected` networks are connected in SupaBird → My Socials.
- `reply_to_comment` sends the approved reply on the comment's network and marks it answered. Only where `can_reply` is true.
- `update_comment` marks a comment done, open or answered, hides or unhides it (where `can_hide`), or likes it (where `can_like`). Act only on comments the user named.
- `set_comment_rules` turns on auto-liking new comments or auto-hiding spam. Change it only when the user asks.
- If a tool says the new Engage isn't on for the account yet, show that message and stop.
