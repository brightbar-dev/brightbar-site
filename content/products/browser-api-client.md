---
title: "Browser API Client"
summary: "A full API client in a browser tab: collections, environments, OAuth 2.0, tests and a collection runner. No account, no desktop app. Free."
weight: 2
ShowReadingTime: false
---

A REST client and API tester that opens in a full browser tab. Build a request, press Send, read the response — and nothing is lost when you click away. No desktop app to install, no account to create, no cloud sync you didn't ask for. Every feature is free.

## Build and send

- **Any HTTP request** — GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, to any API, without CORS in the way
- **Request tabs that keep your work** — drafts are saved as you type and survive a reload
- **Every body type** — JSON, URL-encoded form, multipart with file uploads, raw text, binary file, GraphQL
- **Authentication** — Bearer token, Basic, API key (header or query), and OAuth 2.0 client credentials

## Read responses clearly

- Status, timing and size; pretty JSON with a collapsible tree and find-in-body
- Image and sandboxed HTML preview; hex view and download for binary
- Server-Sent Events shown live as they arrive

## Test, chain and run

- **Tests without scripts** — check status, headers, JSON paths, body text and response time on every response
- **Request chaining** — copy a token or id from one response into `{{variables}}` for the next request
- **Collection runner** — run a collection or folder in order, see pass/fail per request, re-run only the failures

## Stay organized

- Collections with folders, history grouped by day, and environments for dev, staging and production with secret values masked
- **Import** a cURL command, an OpenAPI 3 / Swagger 2 spec, a Postman v2.1 collection or environment, or a HAR file
- **Export** collections to Postman v2.1, and code snippets for cURL, JavaScript fetch, Node.js axios, Python requests, Go, PHP, C# and HTTPie
- Keyboard first: Cmd/Ctrl+Enter sends, Cmd/Ctrl+S saves, `?` lists every shortcut. Light and dark themes.

## Private by design

No account, no sign-in and no pairing with a desktop app — ever. No tracking and no analytics. Your requests, tokens, collections and history are stored only in your browser, and requests go straight from your browser to the API you choose. Browsers stop page scripts from setting the Cookie, Origin, Referer and Host headers, so the extension uses one extra permission (`declarativeNetRequestWithHostAccess`) to set them on the single request you press Send on, only for sites it already has access to; it reads nothing, changes no other traffic and adds no new install warning. See the [privacy policy](/privacy/browser-api-client) for exactly what each permission is used for.

## Also from Brightbar

- **[Brightbar JSON Viewer](/products/json-viewer-pro/)** — Auto-format JSON responses in any tab. Great alongside API Client for inspecting endpoints.
- **[Brightbar DevTools](/products/devtools-pro/)** — CSS inspector, measurements, accessibility audit and more for frontend debugging.
- **[Cookie DevTools](/products/cookie-devtools/)** — Manage cookies while testing APIs. Export to curl headers for authenticated requests.

## Links

- [Install from Chrome Web Store](https://chromewebstore.google.com/detail/browser-api-client/gnfhfenegmjdjlfclcabfmajgaiaheij)
- [Source on GitHub](https://github.com/brightbar-dev/browser-api-client)
- [Release notes for every version](https://github.com/brightbar-dev/browser-api-client/releases)
- [Privacy Policy](/privacy/browser-api-client)
