# atmosphere-login

A shared, open source front-end login package for apps built on [ATProto](https://atproto.com). The goal is to make logging in across the Atmosphere quick, seamless, and consistent.

> **Status:** Early development. APIs, components, and branding will change.

## Why

Nobody has ever said, "What a delightful login screen, I'll stay forever." Plenty of people have said, "I don't know my ATProto handle," and closed the tab.

Login is a user's first impression of an app, and it happens every session. Corporate platforms invest heavily in signup and login because confused or frustrated users often never come back. Across the Atmosphere, login is inconsistent today: every app does it a little differently, and most don't have typeahead lookup for handles. New users drop out of the signup funnel when logging in is hard.

Authentication is stubbornly hard, but we can make it simpler together, once, for the whole Atmosphere.

## What we're building

- **Standardized login widgets.** A package of login UI components and design patterns, similar to what Google provides for its sign-in, that works with your existing ATProto OAuth implementation.
- **Typeahead handle lookup.** Best-in-class typeahead search for handles and IDs, so users don't need to remember their exact handle.
- **FedCM coordination.** Integration with ongoing [FedCM](https://developer.mozilla.org/en-US/docs/Web/API/FedCM_API) work for ATProto, so browsers can know you're already signed in to a PDS and skip steps.
- **Browser autofill support.** Standardized HTML field names, so browsers offer to fill in your handle the way they fill in your email address.
- **Login with Atmosphere support.** This package is being developed alongside the Atmosphere Co-op's **Login with Atmosphere (LwA)** branding effort. For now it uses placeholder images and branding. When the final LwA brand assets are ready, they can be swapped in once and appear in every app that uses the package at the same time.

## Ambitions

- **One distribution channel for consistent login.** Any app can adopt the same well-tested login experience instead of building its own.
- **Adoption across the ecosystem.** We plan to open pull requests to many ATProto apps to help them switch to the shared package.
- **Work with existing projects.** Early work is standalone so it can move fast. We'd like to explore integrating with existing packages and services such as [`atcute`](https://github.com/mary-ext/atcute) or the [ATmosphere Authentication, Identity, and Permission Proxy (AIP)](https://github.com/graze-social/aip).
- **Open source and community-driven.** We want feedback, real adoption stories, and contributions from developers across the Atmosphere.

## Contributing

The project is early, and input is very welcome. Open an issue to share login pain points from your app, ideas for the components, or interest in adopting the package.

Follow along on Bluesky! [@simplercoop.bsky.social](https://bsky.app/profile/simplercoop.bsky.social)
