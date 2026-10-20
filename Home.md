<div align="center">

# @vskstudio/takt-react

**Idiomatic React wrapper for [Takt](https://github.com/taktlytics/takt-core) privacy-friendly analytics.**

[![npm version](https://img.shields.io/npm/v/@vskstudio/takt-react?color=61dafb&logo=npm)](https://www.npmjs.com/package/@vskstudio/takt-react)
[![react 18 | 19](https://img.shields.io/badge/react-18%20%7C%2019-61dafb?logo=react&logoColor=000)](https://react.dev)
[![license](https://img.shields.io/npm/l/@vskstudio/takt-react?color=61dafb)](./LICENSE)

</div>

---

A thin, SSR-safe React layer over [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core). It never changes the wire payload or the privacy guarantees — it just makes Takt feel native in a React app.

- **`<Takt>` component** — drop it once near the root; it boots analytics in a mount effect and provides the instance to the tree.
- **`useTakt()` hook** — grab the live instance anywhere; returns a never-throwing no-op before mount or during SSR.
- **`useTaktEvent()` hook & `<TaktEvent>` component** — declarative click tracking.
- **`<takt-analytics>` custom element** — framework-agnostic, React-free embed for non-React pages.

## Install

```bash
pnpm add @vskstudio/takt-react @vskstudio/takt-core
```

`react` (`^18 || ^19`) and `@vskstudio/takt-core` are peer dependencies. Since 0.8.0 (route redaction), the core peer is `>=0.10.0`. Since 0.10.0, the core peer is `>=0.12.1`.

## Quick start — provider + hook

Mount `<Takt>` once near your root. It fires an initial pageview, wires SPA navigation, and provides the instance to every descendant:

```tsx
import { Takt } from '@vskstudio/takt-react'

export function App() {
  return (
    <Takt domain="example.com" outbound files={['pdf', 'zip']}>
      <Routes />
    </Takt>
  )
}
```

Then track custom events from any descendant:

```tsx
import { useTakt } from '@vskstudio/takt-react'

export function SignupButton() {
  const takt = useTakt()
  return (
    <button
      onClick={() =>
        takt.track('Signup', {
          props: { plan: 'pro' },
          revenue: { amount: '29.00', currency: 'EUR' },
        })
      }
    >
      Sign up
    </button>
  )
}
```

`useTakt()` always returns a usable instance: before `<Takt>` mounts (or during SSR) it hands back a never-throwing no-op, so your handlers never crash.

## `<Takt>` props

| Prop               | Type                  | Default              | Description                                                     |
| ------------------ | --------------------- | -------------------- | -------------------------------------------------------------- |
| `domain`           | `string`              | `location.hostname`  | Site identifier sent with every event.                         |
| `endpoint`         | `string`              | `/api/event`         | Ingestion endpoint.                                            |
| `outbound`         | `boolean`             | `false`              | Auto-track outbound link clicks.                               |
| `files`            | `boolean \| string[]` | `false`              | Auto-track file downloads; pass extensions to restrict.        |
| `spa`              | `boolean`             | `true`               | Track SPA navigations (pushState/replaceState + popstate).     |
| `respectDnt`       | `boolean`             | `true`               | Suppress events when the browser's Do Not Track is enabled.    |
| `excludeLocalhost` | `boolean`             | `true`               | Suppress events on localhost and private IP ranges.            |
| `exclude`          | `string[]`                | —                    | Path prefixes never tracked, e.g. `['/app', '/account']` (segment-bounded, checked at send time). |
| `scrubUrl`         | `(url: string) => string` | —                | Transform URLs before they are sent: page, referrer, and the `url` prop of outbound-link and file-download events. Component prop only. |
| `debug`            | `boolean`             | `false`              | Log each payload to the console before sending.                |
| `redactRoutes`     | `string[]`            | none                 | Sensitive route patterns: a matching path is sent as the pattern, e.g. `['/verify/[token]', '/reset/:code']`. See [Route redaction](#route-redaction). |
| `routeTemplates`   | `boolean`             | `false`              | Send every page as its route template instead of the real path. Needs `routeTemplate`. |
| `routeTemplate`    | `() => string \| null` | none               | Returns the current route template, e.g. `reactRouterTemplate(router)`. Used when `routeTemplates` is on. Component prop only. |
| `redactUndecodablePaths` | `boolean` | `true` | Send an undecodable path as `/[redacted]`. `false` decodes it leniently. Since 0.10.0. |
| `track404` | `boolean` | `false` | Report 404 pages. |

> Config props are read once when `<Takt>` mounts. Changing them afterwards has no effect, so remount the component to reconfigure. The one exception is `routeTemplate`: `<Takt>` always calls the function from the latest render.

## Route redaction

Since 0.8.0 (with `@vskstudio/takt-core` 0.10.0). Query strings are stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. List the sensitive routes in `redactRoutes` and a matching path is sent as the pattern, while every other page keeps its real path. Patterns accept `[param]`, `[[optional]]`, `[...rest]`, `(group)`, `:param`, `:param?`, `*` and `**`. The rule covers the page URL, same-origin referrers, outbound and download links, and 404 paths.

```tsx
<Takt redactRoutes={['/verify/[token]', '/reset/:code', '/invoices/:id']}>
  <App />
</Takt>
```

This is the recommended setup for Next.js: the App Router exposes no route template on the client, so list the dynamic routes that carry secrets, using the same `[param]` names as your `app/` folders.

`routeTemplates` sends every page as its route template, so `/users/42` becomes `/users/:id`. It suits fully private apps; on a public site it merges every article into one row. Takt needs to know the matched route, which it reads from `routeTemplate`. With a React Router data router (`createBrowserRouter`), pass `reactRouterTemplate(router)`:

```tsx
import { RouterProvider, createBrowserRouter } from 'react-router'
import { Takt, reactRouterTemplate } from '@vskstudio/takt-react'

const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    children: [
      { index: true, element: <Home /> },
      { path: 'users/:id', element: <User /> },
      { path: 'docs/*', element: <Docs /> },
    ],
  },
])

export function App() {
  return (
    <Takt routeTemplates routeTemplate={() => reactRouterTemplate(router)}>
      <RouterProvider router={router} />
    </Takt>
  )
}
```

`reactRouterTemplate` joins the `path` of every matched route (`/users/:id`, `/docs/*`), skips index and layout routes without a `path`, and returns `null` when nothing matches. When the resolver returns nothing, `redactRoutes` still applies and the real path is sent otherwise. It reads `router.state.matches` only, so it adds no dependency on `react-router`.

The CDN snippet does not support these options. Details and pattern syntax: [core wiki, Privacy](https://github.com/taktlytics/takt-core/wiki/Privacy#route-redaction).


Since 0.10.0 (with `@vskstudio/takt-core` 0.12.1), a path that cannot be decoded, such as one with a malformed percent escape, is sent as `/[redacted]` by default, since the raw value may hide a secret. Pass `redactUndecodablePaths={false}` to decode it leniently instead.

## Declarative click tracking

Two equivalent ways to track a click without writing a handler.

**`useTaktEvent()`** returns an `{ onClick }` you spread onto any element:

```tsx
import { useTaktEvent } from '@vskstudio/takt-react'

export function BuyButton() {
  const onBuy = useTaktEvent({ name: 'Buy', revenue: { amount: '9.00', currency: 'EUR' } })
  return <button {...onBuy}>Buy</button>
}
```

**`<TaktEvent>`** wraps a single child and composes its existing `onClick`:

```tsx
import { TaktEvent } from '@vskstudio/takt-react'

export function SignupCta({ onClick }: { onClick: () => void }) {
  return (
    <TaktEvent name="Signup" props={{ plan: 'pro' }}>
      <button onClick={onClick}>Sign up</button>
    </TaktEvent>
  )
}
```

Both resolve the active instance at click time, so they work inside `<Takt>` or with an `init()`-driven core setup, falling back to core's default instance otherwise.

## Custom element (React-free)

For non-React pages, import the side-effecting `./element` entry to register `<takt-analytics>`. It bundles core and pulls in **no React runtime**:

```ts
import '@vskstudio/takt-react/element'
```

```html
<takt-analytics domain="example.com" outbound files></takt-analytics>
```

Privacy attributes (`respect-dnt`, `exclude-localhost`, `spa`) are on by default and only disabled by an explicit `"false"`/`"0"`. Presence flags (`outbound`, `files`) activate when the attribute is present.

`redact-routes` takes a comma-separated list of route patterns, e.g. `redact-routes="/verify/[token],/reset/:code"`. `scrubUrl`, `track404`, `routeTemplates` and `routeTemplate` have no attribute equivalent (the element has no router). `track-404` enables 404 reporting, `file-extensions` (comma-separated) restricts `files` downloads, and `redact-undecodable-paths="false"` decodes undecodable paths leniently.

## Widgets

Thin wrappers over Takt's server-rendered widgets. `<TaktBadge>` renders an `<img>` (the badge SVG); `<TaktEmbed>` renders an `<iframe>` (the embed dashboard). Both forward standard element attributes (`className`, `style`, …) while keeping `src` wrapper-controlled.

```tsx
import { TaktBadge, TaktEmbed } from '@vskstudio/takt-react'

export function Footer() {
  return (
    <>
      <TaktBadge domain="example.com" variant="d" glyph="dash" lang="en" />
      <TaktEmbed domain="example.com" theme="dark" />
    </>
  )
}
```

**`<TaktBadge>`** props: `domain`, `variant` (`'a' | 'b' | 'd'`), `glyph` (`'unplug' | 'dash' | 'off' | 'eyeoff'`), `lang` (`'fr' | 'en'`), `host`. It renders `loading="lazy" decoding="async"`. `alt` defaults to `"takt"` but is overridable.

**`<TaktEmbed>`** props: `domain`, `theme` (`'light' | 'dark' | 'auto'`), `lang`, `host`, `width` (404), `height` (264), `title` (`"takt"`). It renders `loading="lazy"` and is hardened: the iframe ships `sandbox="allow-scripts allow-same-origin"` and a fixed `referrerPolicy="strict-origin-when-cross-origin"`, both applied after your props so a consumer cannot weaken them.

The optional `host` prop must be an absolute `http(s)` URL (validated by core, which reduces it to its origin, dropping any path or query); an empty `host` serves the widget same-origin. `src` is always wrapper-controlled and cannot be overridden.

For dashboards you build yourself, `createStats` is re-exported from core:

```ts
import { createStats } from '@vskstudio/takt-react'

const stats = createStats({ domain: 'example.com' })
const summary = await stats.summary({ period: '7d' })
```

## SSR / Next.js

The main entry ships with a built-in `'use client'` banner, and `<Takt>` boots inside a mount effect, so nothing touches `window`/`document` on the server. In the Next.js App Router, render `<Takt>` from a client component (or the App Router root) and the rest of the API works unchanged. Importing `@vskstudio/takt-react/element` on the server is a no-op — registration is guarded behind a `customElements` check.

## Privacy

All privacy behavior lives in [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core): Do Not Track support, localhost exclusion, opt-in/opt-out consent, and a frozen wire payload. This wrapper never alters any of it.

### Consent before mount

`useTakt().optOut()`, `useTakt().optIn()` and `useTakt().isOptedOut()` work before `<Takt>` has mounted: they go straight to the stored choice, and so do the `optOut`, `optIn` and `isOptedOut` functions exported by the package. A consent banner can render first, and the instance created later honours the choice.

```tsx
import { useState } from 'react'
import { isOptedOut, optIn, optOut } from '@vskstudio/takt-react'

function AnalyticsToggle() {
  const [blocked, setBlocked] = useState(isOptedOut)
  const toggle = () => {
    blocked ? optIn() : optOut()
    setBlocked(isOptedOut())
  }
  return <button onClick={toggle}>{blocked ? 'Enable analytics' : 'Disable analytics'}</button>
}
```

## License

[MIT](./LICENSE)

---
Source: [github.com/taktlytics/takt-react](https://github.com/taktlytics/takt-react) · npm [`@vskstudio/takt-react`](https://www.npmjs.com/package/@vskstudio/takt-react) · core wiki: [Takt — Vanilla JS](https://github.com/taktlytics/takt-core/wiki)
