## Asked? Answered.

This page is a collection of links to common questions that have been answered in an issue. Feel free to add a link here when closing out a "question" issue that has been answered.

### How to implement searching within a connection?

> Let's say I want to get all widgets starting with "A", either paginated or not.

Answered in [#59](https://github.com/facebook/relay/issues/59).

### Error running `npm test`

Asked in [#55](https://github.com/facebook/relay/issues/55) - Relay uses `jest` for testing, and the current version relies on node 0.10. The next version of `jest` will be compatible with recent versions and iojs, but for now you'll have to use `0.10.40` (when you install it, you may want to upgrade the version of `npm`).