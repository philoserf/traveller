# Rebuild the site on Mondays

Every Monday the Cloudflare Worker calls its own deploy hook. Workers Builds runs Hugo again, even in a week when nobody has pushed a thing. That's all the Worker script is for. The files in `public/` answer requests, down to Hugo's own page for a missing file.

A post dated Monday is eligible at midnight in Detroit. It appears with the first build after that, usually the scheduled rebuild, which starts at five in winter and six in summer. A Tuesday post can wait nearly a week. If the hook fails, the old site stays up.

## Considered Options

- **Serve the files alone.** Our first Worker had no script and needed no secret. With only pushes and hand deploys to start a build, a post already on main could wait indefinitely for its turn.
