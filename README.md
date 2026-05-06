# bank-callback

OAuth relay page for Enable Banking — redirects the bank's OAuth callback to `localhost`.

**Registered once in Enable Banking dashboard, never needs to change.**

## How it works

1. Enable Banking redirects the browser to this GitHub Pages URL after bank login
2. This page detects the `state` parameter (present in web app flows) and redirects to `http://localhost:4242/auth/callback?...`
3. Your local server handles the code exchange

## Port configuration

Default port is `4242`. To change it, open the page directly and click "Modifier" under the port display — it saves to localStorage.
