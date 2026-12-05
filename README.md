# Mining Dashboard

A one-page dashboard for a SupportXMR (Monero) mining account. It shows hashrate, pending balance, payout progress, shares and payments. It runs fully in the browser and fetches stats straight from the SupportXMR API every 60 seconds.

- No wallet address is stored in this repo. You enter it once per device and it's saved in that browser's localStorage.
- To set up a new device, open the page with `#addr=YOUR_ADDRESS` on the end of the URL.
- Add `?demo` to the URL to see the page with sample data.

## Mac stats

The "This Mac (XMRig)" section reads `stats.json` from the `stats` branch. A launchd job on the miner (`push_stats.py`) force-pushes that file every 5 minutes. It holds only an approved list of XMRig fields (hashrate, shares, uptime, threads, ping, power source) and a 24 h hashrate history: no worker id, IP address or wallet.
