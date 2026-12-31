# bcrra.xyz

Static site. Cloudflare publishes every change to `main` automatically.

## Tech debt

- **Aporia's marketing page exists at two addresses.** `/aporia` (`aporia.html`) and `/aporia/marketing` (`aporia/marketing.html`) hold the same page, because it isn't confirmed which one App Store Connect uses. Both name `/aporia` as the main address for search engines. Until it is resolved, change both files together. To resolve it, set the Marketing URL in App Store Connect to `https://bcrra.xyz/aporia`, then remove the copy or turn it into a redirect. Recorded 2026-12-30.
