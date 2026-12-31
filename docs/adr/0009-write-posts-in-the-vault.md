# Write posts in the vault

The notes vault keeps the drafts, the plan and the canon lookups. Its `publish.py` opens a pull request here with the posts marked for publication. They go through the same check as a change to the templates. We still write About and the colophon here.

This replaces [ADR 0008](0008-keep-the-backlog-in-one-list.md). The first sync took _Death in Character Generation_ out of the site. It was still a draft. A later one brought it back as a post.

The vault accounts for the whole set on every sync. A correction made only here can disappear on the next one. That's why even the formatter leaves `content/posts/` alone, and why the task and archetype for starting a post are gone.

## Considered Options

- **Draft in the site.** We could start a post with `task new:post` and see the work in progress in Hugo. For _Traveller for the Mid-Twenty-First Century_ that meant copying a note out of the vault and working on the copy.
