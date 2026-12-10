# Rooted 🌱

**Depth before the image.** A dating app for people who are healing and growing. Built at Supabase Builder Day, NYC, Dec 10 2026.

- Profiles open with honest answers to reflective prompts. Photos stay hidden.
- You **Resonate** with a specific answer. When it's mutual, a database trigger creates the match.
- Chat is live through Supabase Realtime.
- Photos unblur only when **both** people tap **Reveal**. A storage policy enforces this, so it isn't just a CSS blur.
- **Demo mode** lets you try it without signing up.

## Built with Supabase
- **Auth**: email and password
- **Postgres + Row Level Security**: profiles, answers, resonances, matches, messages
- **Triggers / functions**: auto-match on mutual resonance, consent-only reveal guard, atomic onboarding RPC
- **Realtime**: messages and matches
- **Storage**: the `photos` bucket, readable only by the owner or after a mutual reveal

It's a single `index.html` using `@supabase/supabase-js`, hosted on GitHub Pages.
