# 0.0.11 (2026-11-18)

* [Technical] Upgrade minor and patch dependencies (`react-router` 8.5.2, `wrangler` 4.165.0, `@cloudflare/vite-plugin` 1.70.0, `vite` 8.3.8, `vitest` 5.1.1, `typescript-eslint` 8.73.0, `lucide-react` 1.75.0, `opening_hours` 3.16.0, …).
* [Technical] Remove `eslint-plugin-react-compiler`: its rules are provided by `eslint-plugin-react-hooks` 7.
* [Technical] Update vulnerable transitive dependencies (`zod`, `glob`) through npm overrides.
* [Technical] Require Node.js 26.13.0 or later (`engines`), aligned with `.nvmrc`.

# 0.0.10 (2026-03-25)

* [Technical] Upgrade `lucide-react` from 0.574.0 to 1.0.1.
* [Technical] Upgrade `eslint-plugin-better-tailwindcss` from 3.8.0 to 4.3.2.
* [Technical] Upgrade `jsdom` from 28.1.0 to 29.0.1.
* [Bug] Some image URLs return HTTP 403

# 0.0.9 (2026-02-12)

* [Feature] When looking for a restaurant in a close range, offer the capability to search within a mid-range area if there are not other candidates to provide.
* [Technical] Serve empty `apple-app-site-association` and `assetlinks.json` to reduce false-positive logs in Production.

# 0.0.8 (2026-02-09)

* [Feature] Blocklist of restaurants
* [Feature] Keep the latest search preferences in local storage
* [Feature] Preference filter to avoid low-rated restaurants

# 0.0.7 (2026-02-08)

* [Feature] Preference filter to avoid fast foods
* [Feature] Preference filter to avoid takeaways

# 0.0.6 (2026-02-06)

* [Technical] Move the circuit breakers' states from isolated workers to Cloudflare's KeyStore

# 0.0.5 (2026-02-05)

* [Technical] Add a rate limiter by IP to search addresses (use Cloudfare's KV)
* [Technical] Add a cache on the address searches to prevent too many calls to the underlying APIs.

# 0.0.4 (2026-02-03)

* [Feature] Use the device location (when available) as a bias when searching for addresses (via Photon and Nominatim)
* [Feature] During search, stream information to the user in realtime
* [Technical] Improve the retrieval of geolocation from the browser API (using cache and different accuracy modes)
* [Technical] First bunch of automated tests
* [Performance] Parallel calls to external APIs to enrich restaurants

# 0.0.3 (2026-01-09)

* [Feature] Reject restaurants without image url or without unknown opening hours, but try to return them as fallback if nothing else is returned.
* [Feature] Do not display redundant website urls. (e.g. if tripadvisor.com and tripadvisor.be)
* [Technical] Remove the `const` enums from Drizzle. Use `types` and literals only.
* [Technical] Reorganize folders: move everything to the root folder, and rename `app/` to `src`.
* [Technical] Remove compatibility flag to support nodejs
* [Bug] Remove error from serviceworker: `Uncaught (in promise) non-precached-url: non-precached-url :: [{"url":"index.html"}]`
