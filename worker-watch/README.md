# Worker Watch — XMZ CPU Mining Worker Monitor

Worker Watch is a small, free web app for CPU miners in the Monzero (XMZ)
ecosystem. Paste your XMZ wallet address and see:

- workers online / offline (online = 5-minute hashrate above zero)
- hashrate over 5 minutes and 1 hour
- pending balance and total already paid
- distance to the next payout
- a warning from Bram, the mine guard, when a worker goes quiet

No sign-up, no password, no seed phrase, no deposit. The address stays in
your browser; the page only reads public pool statistics.

## Run it

Open `index.html` in any browser, or visit the live GitHub Pages site.
Use **Try demo data** to see the layout without an address.

## Honest limits

- Numbers come from the public pool API. If that API is unreachable from your
  browser, the page says so and demo data still works.
- The payout figure is an estimate based on the pool minimum and your pending
  balance. Network difficulty and hashrate change, so it is not a promise.

## Monzero corner

- Community: https://t.me/MonzeroOfficial
- Monzero (XMZ): https://monzero.org — RandomX CPU mining on ordinary hardware

## Hero

Meet Bram, an original Monzero Multiverse hero: see [character.md](character.md).

Built step by step in Monzero Learn & Earn: idea, GitHub repo, free hosting,
character profile, SEO, then small upgrades.
