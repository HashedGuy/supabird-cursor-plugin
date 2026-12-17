# SupaBird

Write, schedule, and research posts for X, LinkedIn, Threads, Bluesky, Instagram and TikTok from Claude. The SupaBird service runs on [supabird.io](https://supabird.io). This plugin only tells Claude how to connect to it.

## What it does

- Draft posts in your voice, in SupaBird's style, or like creators you follow.
- Generate post ideas and turn a YouTube video into posts.
- Schedule, cross-post and cancel posts on any network you've connected in SupaBird.
- Check today's growth tasks, posting slots, drafts and performance reports.
- Search public X posts and profiles.

## Another AI model writes some answers

Some SupaBird tools send your request to another AI model, and that model writes the answer that comes back to Claude. SupaBird's servers make these calls through each provider's API:

| Tools | Model that writes the answer | Who runs the model |
| --- | --- | --- |
| `write_in_my_style`, `write_in_supabird_style`, `write_like_creator`, `write_like_my_creators`, `learn_creator_style` | Claude Sonnet | Anthropic (Anthropic API) |
| `generate_ideas`, `generate_ideas_from_posts`, `generate_posts_from_video` | Gemini | Google (Gemini API) |

When SupaBird builds your writing profile (style rules and post summaries), it uses Claude Sonnet first. If that call fails, it falls back to Gemini (run by Google) or to Kimi K3, an open model from Moonshot AI that SupaBird runs on Modal.

All other tools (scheduling, drafts, slots, tasks, analytics, search) return data from your SupaBird account or public X content and do not use another model to write text.

## Use it

Install the plugin, connect SupaBird when asked, and sign in with the account you want to post from. SupaBird Pro, or an active trial, is required. Some actions use account credits.

## Data

The plugin sends post text, search requests and account actions to your signed-in SupaBird account through `https://api.supabird.io/mcp`. For the tools listed above, SupaBird passes the request and the relevant posts to the model provider named in the table. The plugin stores nothing itself. SupaBird stores drafts, scheduled posts and task updates in your account. Sign-in is SupaBird OAuth, and SupaBird never asks for your X password. See the [privacy policy](https://supabird.io/privacy).

## Connect

Server URL: `https://api.supabird.io/mcp`

## Support

[supabird.io](https://supabird.io) · farid@supabird.io
