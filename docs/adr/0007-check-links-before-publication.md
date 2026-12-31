# Check links before publication

A post can link to another post due out the same day. It can't count on one due out a week later. Our `relref` shortcode checks that in the first pass of [the build](0005-run-the-same-build-everywhere.md), while Hugo can still see both posts. A link from any non-draft page to a draft fails there too.

Without the check, both passes succeed today. The first sees both ends of the link and the second sees neither. Next Monday the second sees just the first post and the whole site fails to build.

The check goes only as far as the shortcode. A plain Markdown link gets no such test. The [vault](0009-write-posts-in-the-vault.md) handles its own wikilinks before Hugo sees them.

## Considered Options

- **Leave it to Hugo's relref.** It catches a missing page, but only when the linking page is in the build and its destination is out.
- **Forbid every link to a later post.** Our first check did. It also kept us from going back to an old piece to link its sequel after both were live.
