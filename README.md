# V1 Wallet Check

V1 Wallet Check (the `v1-wallet-check` repository) is a static browser tool whose **Connect wallet** button connects the first Wallet Standard wallet the page can find and labels the button `v1` or `no v1`, according to the `supportedTransactionVersions` that wallet reports for its `solana:signAndSendTransaction` feature. The rest of the page wraps transaction resource numbers you type in a SHA-256 hashed JSON envelope and sizes it against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/v1-wallet-check/. Everything runs in your browser: no server, no account, no analytics, no key custody.

The check reads what the wallet says about itself, so it cannot tell whether a wallet "honestly" advertises v1: nothing is signed, sent or simulated, and a wallet that lists version 1 but fails on a real v1 transaction would still show `v1`. It looks at one feature (`solana:signAndSendTransaction`, not `solana:signTransaction`) and at one wallet (the first registered one that can connect, with no picker). The result appears only on the button. It is not written into the JSON, and the numbers you type (such as `payloadBytes=2800`) are echoed there as text and never used in a calculation.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   payloadBytes=2800
   accounts=18
   instructions=7
   computeUnits=220000
   loadedAccountBytes=48000
   priorityFeeLamports=5000
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`tooling`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as an `inputs` object, your trimmed text as `source`, and a fixed `transactionConfig` block (`computeUnitLimit` and `loadedAccountsDataSizeLimit` set to the string "simulate", `priorityFeeLamports` 5000). The block does not change with your input.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `v1-wallet-check-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not sign or send a test transaction, verify that a wallet really handles v1, check `solana:signTransaction`, let you choose between several wallets, report the wallet result in the JSON, simulate, or send anything. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/v1-wallet-check
cd v1-wallet-check
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is V1 Wallet Check?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) with a Wallet Standard connect button that reports `v1` or `no v1`, next to a generator that turns a few resource numbers into a hashed JSON envelope sized against the v1 and legacy limits.

### How does it decide a wallet supports v1?

It connects through the wallet's `standard:connect` feature, then reads `supportedTransactionVersions` from the `solana:signAndSendTransaction` feature and checks whether it contains `1` (an array or a Set both work). The button then ends in `v1` or `no v1`. That list is the wallet's own claim.

### Does it prove a wallet really signs v1 transactions?

No. The tool never asks for a signature and builds no transaction, so it cannot confirm that signing works. The tagline's word "honestly" is not something the code can establish. Treat `v1` as a hint to test with a real transaction, and `no v1` as the wallet saying it does not advertise it.

### Why does it say "No Wallet Standard wallet detected"?

The page listens for Wallet Standard registrations and picks the first registered wallet that exposes `standard:connect`. If no wallet extension has registered by the time you click, or the wallet only injects its own legacy provider, that message appears under the output. It does not use `window.solana` or any other provider.

### Is the wallet result part of the generated JSON?

No. The button label is the only place it appears. The JSON is built from the text box alone, and its `transactionConfig` block is constant (`computeUnitLimit` and `loadedAccountsDataSizeLimit` are the string "simulate", `priorityFeeLamports` is 5000).

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `inputs` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/v1-wallet-check&type=Date)](https://www.star-history.com/#nirholas/v1-wallet-check&Date)

<!-- three.ws:growth -->
## Support the project

If v1-wallet-check saves you time, **[star it on GitHub](https://github.com/nirholas/v1-wallet-check)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=v1-wallet-check%3A%20Check%20whether%20a%20Wallet%20Standard%20wallet%20advertises%20Solana%20transaction%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fv1-wallet-check) · [Share on Bluesky](https://bsky.app/intent/compose?text=v1-wallet-check%3A%20Check%20whether%20a%20Wallet%20Standard%20wallet%20advertises%20Solana%20transaction%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fv1-wallet-check) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fv1-wallet-check) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fv1-wallet-check&t=v1-wallet-check%3A%20Check%20whether%20a%20Wallet%20Standard%20wallet%20advertises%20Solana%20transaction%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fv1-wallet-check&title=v1-wallet-check%3A%20Check%20whether%20a%20Wallet%20Standard%20wallet%20advertises%20Solana%20transaction%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/v1-wallet-check` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/v1-wallet-check/issues) or [start a discussion](https://github.com/nirholas/v1-wallet-check/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/v1-wallet-check)](https://github.com/nirholas/v1-wallet-check/graphs/contributors)

<!-- /three.ws:growth -->
