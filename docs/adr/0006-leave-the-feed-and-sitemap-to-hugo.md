# Leave the feed and sitemap to Hugo

Hugo makes the feed for the posts section at `/posts/index.xml`. That gives us just the posts. An edit to the disclaimer can give it a new date, but it can never make it the latest item in the feed.

We took out our copies of both XML templates so Hugo's fixes would reach us. That cost us the old feed address and one nicety in the sitemap. A post committed well ahead of its turn can now show a last modification earlier than the day it appeared.

## Considered Options

- **Filter the home feed.** Our copy kept the feed at `/index.xml` and the disclaimer out of it. We had to follow changes to Hugo's feed template ourselves.
- **Keep our sitemap.** It took the later of the publication and modification dates. That one comparison held us to a copy of the whole template.
