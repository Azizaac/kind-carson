<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-31-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Premature optimization is the root of all evil. "*  
> — **Donald Knuth**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-31`)

### 💡 Today I Learned: Architecture & API
#### Design Idempotent APIs with `Idempotency-Key`

Payment gateways and state-mutating POST endpoints must prevent duplicate execution due to client retries or network drops.
Accept a client-generated UUID in the `Idempotency-Key` header:
1. Cache the request status in Redis: `SET key uuid NX EX 86400`.
2. If key exists, return the cached previous response immediately.
3. If new, process the request, store the response in Redis, and return.

---

### 🔥 GitHub Trending Spotlight
- ⭐ [**codecrafters-io/build-your-own-x**](https://github.com/codecrafters-io/build-your-own-x) (`Markdown` | **★ 572,406**)
  > Master programming by recreating your favorite technologies from scratch.

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 517,445**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 507,440**)
  > A collective list of free APIs

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,738**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 404,617**)
  > :books: Freely available programming books


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**NIST – Cryptographic Algorithm Transitions**](https://csrc.nist.gov/projects/crypto-transitions) · `437 pts` · *by jacobedawson*
- [**Ladybird is now available for Windows**](https://ladybird.org/posts/windows-alpha/) · `1021 pts` · *by frabjoused*
- [**Computer, Please**](https://computerplease.dev/) · `87 pts` · *by handfuloflight*
- [**How LLMs work, an intuitive and visual guide**](https://www.jonathanlhuang.com/llms/) · `870 pts` · *by jonathanhuang*

#### ✍️ Dev.to Trending Community Reads
- [**changelog-bot v1.0.0 Is Here!! 🎉🤖**](https://dev.to/necoz/changelog-bot-v100-is-here-1gcl) `#opensource` `#githubactions` `#cli` · *by nyaomaru*
- [**Who’s at Your Table? Come Sit for a While at The Third Cup**](https://dev.to/thethirdcup/whos-at-your-table-come-sit-for-a-while-at-the-third-cup-399c) `#discuss` `#community` `#showdev` · *by xulingfeng*
- [**A Rust GPU Driver Against NVIDIA's Own: Gemma 4 on an RTX 3050, Side by Side**](https://dev.to/gde/a-rust-gpu-driver-against-nvidias-own-gemma-4-on-an-rtx-3050-side-by-side-57lj) `#gemma` `#nvidia` `#rust` · *by xbill*
- [**Embracing the Delulu in 2027**](https://dev.to/heraistudio/embracing-the-delulu-in-2027-n7h) `#career` `#motivation` `#newyearchallenge` · *by Jen Looper*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $51,316.00 | 🟢 `+7.17%` |
| **Ethereum** | `ETH` | $1,646.65 | 🟢 `+6.74%` |
| **Solana** | `SOL` | $61.35 | 🟢 `+3.89%` |
| **BNB** | `BNB` | $477.92 | 🟢 `+5.04%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

- 📄 [2026-12-31](digest/2026/12/2026-12-31.md)
- 📄 [2026-12-30](digest/2026/12/2026-12-30.md)
- 📄 [2026-12-29](digest/2026/12/2026-12-29.md)
- 📄 [2026-12-28](digest/2026/12/2026-12-28.md)
- 📄 [2026-12-27](digest/2026/12/2026-12-27.md)
- 📄 [2026-12-26](digest/2026/12/2026-12-26.md)
- 📄 [2026-12-25](digest/2026/12/2026-12-25.md)
- 📄 [2026-12-24](digest/2026/12/2026-12-24.md)
- 📄 [2026-12-23](digest/2026/12/2026-12-23.md)
- 📄 [2026-12-22](digest/2026/12/2026-12-22.md)
- 📄 [2026-12-21](digest/2026/12/2026-12-21.md)
- 📄 [2026-12-20](digest/2026/12/2026-12-20.md)
- 📄 [2026-12-19](digest/2026/12/2026-12-19.md)
- 📄 [2026-12-18](digest/2026/12/2026-12-18.md)
- 📄 [2026-12-17](digest/2026/12/2026-12-17.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
