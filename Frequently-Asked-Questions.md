## Asked? Answered.

This page is a collection of links to common questions that have been answered in an issue. Feel free to add a link here when closing out a "question" issue that has been answered.

* [How To & Troubleshooting](#how-to-and-troubleshooting)
  * [How to implement searching within a connection?](#how-to-implement-searching-within-a-connection)
  * [Error running `npm test`](#error-running-npm-test)
  * [Can I Use WebSockets Instead of XHR/fetch?](#can-i-use-websockets-instead-of-xhrfetch)
* [Future Features](#future-features)
  * [Does Relay Support Real-Time Updates](#does-relay-support-real-time-updates)

---

### How To & Troubleshooting

#### How to implement searching within a connection?

> Let's say I want to get all widgets starting with "A", either paginated or not.

Answered in [#59](https://github.com/facebook/relay/issues/59).

#### Error running `npm test`

Asked in [#55](https://github.com/facebook/relay/issues/55) - Relay uses `jest` for testing, and the current version relies on node 0.10. The next version of `jest` will be compatible with recent versions and iojs, but for now you'll have to use `0.10.40` (when you install it, you may want to upgrade the version of `npm`).

#### Can I Use WebSockets Instead of XHR/fetch?

Relay doesn't yet support real-time updates (see below), but you can [customize the network layer used by Relay](http://facebook.github.io/relay/docs/guides-network-layer.html#content).

---

### Future Features

#### Does Relay Support Real-Time Updates?

As described in the [blog post](http://facebook.github.io/react/blog/2015/08/11/relay-technical-preview.html), 

> In collaboration with the GraphQL community, we're working to define a specification for subscriptions and provide support for them in Relay.

See related discussion at [#51](https://github.com/facebook/relay/issues/51).