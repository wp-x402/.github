<a href="https://wp-x402.com/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wp-x402/wp-x402/main/.github/assets/banner-dark.png">
  <img src="https://raw.githubusercontent.com/wp-x402/wp-x402/main/.github/assets/banner.png" alt="wp-x402. Get paid when AI bots and readers open your WordPress posts." width="1280">
</picture></a>

The web has had a status code for payments since the 1990s: `402 Payment Required`. It was set aside for the future, and hardly used. [x402](https://www.x402.org/) puts it to work, and **wp-x402 brings it to WordPress**.

Put a price on the posts you choose. Bots and readers pay in USDC, straight to your wallet.

[![Download free](https://img.shields.io/badge/Download_free-ffcd05?style=for-the-badge&logo=wordpress&logoColor=0a0500)](https://github.com/wp-x402/wp-x402/releases/latest/download/wp-x402.zip)
[![See pricing](https://img.shields.io/badge/See_pricing-ffcd05?style=for-the-badge)](https://wp-x402.com/pricing/)
[![Read the docs](https://img.shields.io/badge/Read_the_docs-ffcd05?style=for-the-badge)](https://github.com/wp-x402/wp-x402/blob/main/docs/README.md)

## A paywall bots understand

An AI bot asks for a post, gets a price, pays it and reads on:

```text
→ GET /your-post/
← 402 Payment Required
  0.01 USDC, to your wallet
→ GET /your-post/ + payment
← 200 OK, with the post
```

People get a page instead: a teaser, a price and a button to pay with MetaMask or Coinbase Wallet.

- **Paid straight to you.** wp-x402 never holds your money, and takes no cut.
- **You choose what's paywalled.** Set it by category, or post by post.
- **Free to try.** Testnet needs no license and no card. Real payments, on Mainnet, need a [license](https://wp-x402.com/pricing/).
- **Open source.** The plugin is MIT licensed.

## Find your way around

| Where | What's there |
| --- | --- |
| **[The plugin](https://github.com/wp-x402/wp-x402)** | The code, how it works, and how to set it up |
| **[Settings](https://github.com/wp-x402/wp-x402/blob/main/docs/settings.md)** | Your wallet, your price, and how the paywall looks |
| **[Releases](https://github.com/wp-x402/wp-x402/releases)** | What's new in each version |
| **[Issues](https://github.com/wp-x402/wp-x402/issues)** | Report a bug, or suggest an idea |
| **[wp-x402.com](https://wp-x402.com/)** | Plans, your account, and the [blog](https://wp-x402.com/blog/) |
