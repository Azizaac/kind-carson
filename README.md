<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-23-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Premature optimization is the root of all evil. "*  
> — **Donald Knuth**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-23`)

### 💡 Today I Learned: Architecture & API
#### Design Idempotent APIs with `Idempotency-Key`

Payment gateways and state-mutating POST endpoints must prevent duplicate execution due to client retries or network drops.
Accept a client-generated UUID in the `Idempotency-Key` header:
1. Cache the request status in Redis: `SET key uuid NX EX 86400`.
2. If key exists, return the cached previous response immediately.
3. If new, process the request, store the response in Redis, and return.

---

### 🔥 GitHub Trending Spotlight
- ⭐ [**codecrafters-io/build-your-own-x**](https://github.com/codecrafters-io/build-your-own-x) (`Markdown` | **★ 570,614**)
  > Master programming by recreating your favorite technologies from scratch.

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 508,084**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 505,981**)
  > A collective list of free APIs

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,507**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 404,208**)
  > :books: Freely available programming books


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**Starship Caught**](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) · `1231 pts` · *by iamronaldo*
- [**Tell HN: Upvote interesting stories on /newest**](https://news.ycombinator.com/item?id=51008888) · `621 pts` · *by surprisetalk*
- [**Mistral Discovery: Frontier AI in the hands of scientists**](https://mistral.ai/news/mistral-discovery/) · `1385 pts` · *by notfried*
- [**OpenRouter Introduces "Verified ZDR"**](https://openrouter.ai/blog/announcements/verified-zdr/) · `404 pts` · *by Seattle3503*

#### ✍️ Dev.to Trending Community Reads
- [**What's Your Chinese Zodiac Animal? Join The Third Cup's New Year Postcard Event**](https://dev.to/thethirdcup/whats-your-chinese-zodiac-animal-join-the-third-cups-new-year-postcard-event-1o94) `#community` `#discuss` `#showdev` · *by xulingfeng*
- [**DEVengers Weekly #2 | 6 Top 7 Wins, Early Access Pro Org & 200-Star Open Source**](https://dev.to/devengers/devengers-weekly-2-6-top-7-wins-early-access-pro-org-200-star-open-source-1md1) `#devengers` `#opensource` `#discuss` · *by Dhruv Jani*
- [**Why Are We Rewriting Everything in Rust?**](https://dev.to/necoz/why-are-we-rewriting-everything-in-rust-2g72) `#rust` `#development` · *by gulnur*
- [**I gave an AI agent delete rights in my AWS account. It went for prod 6 times.**](https://dev.to/sarvar_04/i-gave-an-ai-agent-delete-rights-in-my-aws-account-it-went-for-prod-6-times-15d0) `#devchallenge` `#sentrychallenge` `#ai` · *by Sarvar Nadaf*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $47,296.00 | 🟢 `+3.58%` |
| **Ethereum** | `ETH` | $1,526.15 | 🟢 `+2.08%` |
| **Solana** | `SOL` | $58.72 | 🟢 `+1.26%` |
| **BNB** | `BNB` | $451.74 | 🟢 `+1.60%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

- 📄 [2026-12-23](digest/2026/12/2026-12-23.md)
- 📄 [2026-12-22](digest/2026/12/2026-12-22.md)
- 📄 [2026-12-21](digest/2026/12/2026-12-21.md)
- 📄 [2026-12-20](digest/2026/12/2026-12-20.md)
- 📄 [2026-12-19](digest/2026/12/2026-12-19.md)
- 📄 [2026-12-18](digest/2026/12/2026-12-18.md)
- 📄 [2026-12-17](digest/2026/12/2026-12-17.md)
- 📄 [2026-12-16](digest/2026/12/2026-12-16.md)
- 📄 [2026-12-15](digest/2026/12/2026-12-15.md)
- 📄 [2026-12-14](digest/2026/12/2026-12-14.md)
- 📄 [2026-12-13](digest/2026/12/2026-12-13.md)
- 📄 [2026-12-12](digest/2026/12/2026-12-12.md)
- 📄 [2026-12-11](digest/2026/12/2026-12-11.md)
- 📄 [2026-12-10](digest/2026/12/2026-12-10.md)
- 📄 [2026-12-09](digest/2026/12/2026-12-09.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
