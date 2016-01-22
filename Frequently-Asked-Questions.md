## Asked? Answered.

This page is a collection of links to common questions that have been answered in an issue. Feel free to add a link here when closing out a "question" issue that has been answered.

* [How To & Troubleshooting](#how-to--troubleshooting)
  * [How to implement searching within a connection?](#how-to-implement-searching-within-a-connection)
  * [Error running `npm test`](#error-running-npm-test)
  * [Can I Use WebSockets Instead of XHR/fetch?](#can-i-use-websockets-instead-of-xhrfetch)
  * [How can I create or manipulate `Relay.QL`-queries during runtime?](#how-can-i-create-or-manipulate-relayql-queries-during-runtime)
* [Future Features](#future-features)
  * [Cache Eviction](#memory-management--cache-eviction-apis)
  * [Does Relay Support Real-Time Updates?](#does-relay-support-real-time-updates)

---

### How To & Troubleshooting

#### How to implement searching within a connection?

> Let's say I want to get all widgets starting with "A", either paginated or not.

Answered in [#59](https://github.com/facebook/relay/issues/59).

#### Can I Use WebSockets Instead of XHR/fetch?

Relay doesn't yet support real-time updates (see below), but you can [customize the network layer used by Relay](http://facebook.github.io/relay/docs/guides-network-layer.html#content).

See related discussion at [#51](https://github.com/facebook/relay/issues/51).

#### How can I create or manipulate `Relay.QL`-queries during runtime?
Unfortunately it is not possible to create or manipulate `Relay.QL`-queries during runtime. The queries are transformed during compile time using `babel-relay-plugin`. This step annotates each field with metadata from the schema without which Relay can't process the query.

---

### Future Features

#### Memory Management & Cache Eviction APIs

See [this discussion](https://github.com/facebook/relay/issues/720#issuecomment-174050321) for more on Relay's approach to cache/memory management.

#### Does Relay Support Real-Time Updates?

Please see [this blog post](http://graphql.org/blog/subscriptions-in-graphql-and-relay/) - work on the Subscriptions is being tracked in [#541](https://github.com/facebook/relay/issues/541).