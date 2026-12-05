# Mining Dashboard

A one-page dashboard for a SupportXMR (Monero) mining account. It shows hashrate, pending balance, payout progress, shares and payments. It runs fully in the browser and fetches stats straight from the SupportXMR API every 60 seconds.

- No wallet address is stored in this repo. You enter it once per device and it's saved in that browser's localStorage.
- To set up a new device, open the page with `#addr=YOUR_ADDRESS` on the end of the URL.
- Add `?demo` to the URL to see the page with sample data.
