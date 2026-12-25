# SupaBird

Write, schedule, and research posts for X, LinkedIn, Threads, Bluesky, Instagram, TikTok and Facebook Pages from Claude, and find posts to learn from and reply to across networks. The SupaBird service runs on [supabird.io](https://supabird.io). This plugin only tells Claude how to connect to it.

## What it does

- Draft posts in your voice, in SupaBird's style, or like creators you follow.
- Generate post ideas and turn a YouTube video into posts.
- Schedule, cross-post and cancel posts on any network you've connected in SupaBird.
- Check today's growth tasks, posting slots, drafts and performance reports.
- Search public X posts and profiles.
- Content Machine: a daily feed of other people's posts to learn from, across X, LinkedIn, Reddit, Threads, TikTok, Bluesky, Instagram, YouTube and news. Create and edit searches, find more posts, save or skip them, and write your own post from one.
- Engage: find posts worth replying to (Discover) and answer the comments, replies and mentions on your own posts (Comments) across X, Threads, Instagram, Facebook Pages, Bluesky and LinkedIn Pages. You write or approve every reply; SupaBird never replies on its own.

## Another AI model writes some answers

Some SupaBird tools send your request to another AI model, and that model writes the answer that comes back to Claude. SupaBird's servers make these calls through each provider's API:

| Tools | Model that writes the answer | Who runs the model |
| --- | --- | --- |
| `write_in_my_style`, `write_in_supabird_style`, `write_like_creator`, `write_like_my_creators`, `learn_creator_style` | Claude Sonnet | Anthropic (Anthropic API) |
| `generate_ideas`, `generate_ideas_from_posts`, `generate_posts_from_video`, `write_from_content_machine_post` | Gemini | Google (Gemini API) |

When SupaBird builds your writing profile (style rules and post summaries), it uses Claude Sonnet first. Some steps, or a failed Claude call, use Gemini (run by Google) or Kimi K3, an open model from Moonshot AI that SupaBird runs on Modal.

Some tools also use a model to pick or sort, not to write: `create_content_machine_search` and `find_more_content_machine_posts` use Claude to plan the search, OpenAI embeddings to match topics, and Jev (run by TypeSafe AI) to rank the posts they find; `search_tweets` uses Claude to build the X search and Claude or Jev to rank the results; `create_discover_search`, `find_more_discover_posts` and `update_discover_search` use Claude to search X and to say why each post matches (Gemini answers if Claude fails); `get_comments` sorts new comments into questions, kind words, other and spam the same way.

All other tools (scheduling, drafts, slots, tasks, analytics, search, saving and replying) return data from your SupaBird account or public posts and do not use another model to write text. Replies go out only with the text you approved.

## Use it

Install the plugin, connect SupaBird when asked, and sign in with the account you want to post from. SupaBird Pro, or an active trial, is required. Some actions use account credits.

## Data

The plugin sends post text, search requests, replies you approved and account actions to your signed-in SupaBird account through `https://api.supabird.io/mcp`. For the tools listed above, SupaBird passes the request and the relevant posts to the model providers named above. The plugin stores nothing itself. SupaBird stores drafts, scheduled posts and task updates in your account. Sign-in is SupaBird OAuth, and SupaBird never asks for your X password. See the [privacy policy](https://supabird.io/privacy).

## Connect

Server URL: `https://api.supabird.io/mcp`

## Support

[supabird.io](https://supabird.io) · farid@supabird.io
