# Run the same build everywhere

`task check`, `task build` and Wrangler all run `build.sh`. Hugo first renders everything in memory, drafts and future posts included. Then it renders just what can go live. A warning stops either pass. Checking keeps the second pass in memory too, so it leaves the last build in `public/` alone.

Git history is part of the build. A post usually takes its last modification from Git. In a shallow checkout every post can look as though it changed with the last commit, so the script fetches the missing history. That can cost a network trip even for a check.

## Considered Options

- **Give each command its own build.** We did. By the time we brought them together, `task build` did neither the Git preparation nor the first pass. It could succeed on a checkout that wouldn't deploy.
