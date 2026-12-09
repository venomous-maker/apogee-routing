# Changelog

Every release of apogee-routing, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-09)

- `@Mounted` controllers and `router.mount::<C>()`: a controller whose routes
  belong inside a group (a module's prefix, its auth middleware) wears
  `@Mounted`; `discover()` skips it, and its route file mounts it in that group,
  where its decorated actions take the group's prefix, name prefix and
  middleware. A controller nobody mounts (a module that is switched off) has
  no routes, instead of being discovered at the root without the group's
  middleware.

## 0.3.1 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1.

## 0.3.0 (2026-11-25)

- The router tells each request the route it matched (`req.matched`,
  `req.routeUri()`); one `MatchedRoute` per route, shared by its requests.

### Dependencies

- Uses apogee-http 0.3.0 (from their GitHub tags).

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Routing for [Apogee](https://github.com/venomous-maker): routes, groups, controllers with injection, resource routes, routes declared with decorators, route model binding, URL generation and signed URLs, middleware aliases, groups and parameters, rate limiting, and the HTTP kernel that turns exceptions into responses and serves it all on the standard library's HTTP server.
