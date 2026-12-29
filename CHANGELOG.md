# Changelog

Every release of apogee-routing, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.4.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.4.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- The names written out, beside the forms that take an array: `middleware("auth",
  "throttle:60,1")` and `withoutMiddleware(...)` on routes and groups, `whereIn("sort",
  "name", "date")`, `middlewareGroup("web", "session", "csrf")`.
- `RateLimiter.size()`: how many windows it keeps.
- `RouteDef.names`: its parameters' names, in order.
- `bench/routing.grav`: benchmarks.

### Changed

- A route with parameters is matched about 10% faster, and a controller action is called
  with less work: names come from the route, not a new list per request.

### Fixed

- `RateLimiter` forgot every window after an hour, so a `Limit.perDay()` allowance started
  again early on a busy server; and it kept windows of a second or a minute for that hour.
  Each window is now dropped once it is over, and not before.
- What a request matched (`req.matched`) was made by the first request that asked, without
  a lock, so several first requests made it at once; it is made when the routes are
  compiled, and again when `name()` or `describe()` is called later.
- Two routes with a rest-of-path parameter of different names at one place
  (`GET /d/{path*}`, `POST /d/{file*}`) each get their value under their own name.

## 0.3.4 (2026-12-15)

- **Rate limits are counted per route.** Routes nobody named share their
  group's name prefix ("api."), and all counted against one allowance: ten
  sign-ins could use up another route's `throttle:10,1`. A route now counts by
  its methods and pattern, so other ids in the path are no fresh allowance
  either.
- A signed-in user has an allowance of their own, apart from others behind the
  same IP, once a guard has found them (`ThrottleRequests.userKey`, which
  apogee-framework sets). Limits with `.by(key)` are unchanged.

## 0.3.3 (2026-12-15)

- Route model binding finds grav-orbit models with no code on them, as
  Laravel's does: `resolveRouteBinding` and its siblings may be instance
  methods, run on a blank object (Orbit's `Model` has them all), as well as
  static ones (which still work, and win).
- `.withTrashed()` on a route: bound parameters find soft-deleted models too
  (`resolveSoftDeletableRouteBinding`, and the child version on scoped routes).
- `r.url()` fills a `{post:slug}` parameter with the model's `slug`, not its id.
- Each class's binding methods are looked up once, not on every request: a
  bound controller route takes 5 to 10% less time (route values bound per
  request, A/B against 0.3.2, alternating runs; unbound routes unchanged).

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
