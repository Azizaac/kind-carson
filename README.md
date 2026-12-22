<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-22-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Make it work, make it right, make it fast. "*  
> — **Kent Beck**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-22`)

### 💡 Today I Learned: Docker Best Practices
#### Use Multi-Stage Builds to Minimize Image Attack Surface

Never ship compilers, build tools, or source code caches into production containers:
```dockerfile
# Stage 1: Build
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -ldflags="-s -w" -o server .

# Stage 2: Minimal Runtime
FROM scratch
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```
Result: Image shrinks from 800MB+ to under 15MB with minimal CVE vulnerabilities.

---

### 🔥 GitHub Trending Spotlight
- ⭐ [**codecrafters-io/build-your-own-x**](https://github.com/codecrafters-io/build-your-own-x) (`Markdown` | **★ 570,425**)
  > Master programming by recreating your favorite technologies from scratch.

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 506,995**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 505,860**)
  > A collective list of free APIs

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,465**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 404,132**)
  > :books: Freely available programming books


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**"I can't give you that tokenizer"**](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) · `1411 pts` · *by ubutler*
- [**Kimi K3.2 Flash**](https://www.kimi.ai/blog/kimi-k3-2-flash) · `339 pts` · *by tocariimaa*
- [**Sitting Congress members have ties to Anthropic**](https://kevinnbass.github.io/anthropic-network-money-congress/) · `166 pts` · *by Lockal*
- [**DeepSeek prices may be causing Anthropic to influence government regulations**](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) · `296 pts` · *by 0xbadcafebee*

#### ✍️ Dev.to Trending Community Reads
- [**I'm going on parental leave**](https://dev.to/ben/im-going-on-parental-leave-41kg) `#devjournal` `#news` `#watercooler` · *by Ben Halpern*
- [**The worst advice juniors get is "just build something"**](https://dev.to/maame-codes/the-worst-advice-juniors-get-is-just-build-something-465m) `#discuss` `#beginners` `#career` · *by Maame Afua A. P. Fordjour *
- [**12,000 Reactions to Deleting It: What Went Wrong With Anthropic's New Language**](https://dev.to/varshithvhegde/12000-reactions-to-deleting-it-what-went-wrong-with-anthropics-new-language-54h) `#ai` `#webdev` `#programming` · *by Varshith V Hegde*
- [**music monday**](https://dev.to/star123/music-monday-7be) `#music` `#necoz` · *by Sᴛᴀʀ⭐*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $44,893.00 | 🔴 `-1.48%` |
| **Ethereum** | `ETH` | $1,466.05 | 🔴 `-2.70%` |
| **Solana** | `SOL` | $56.95 | 🔴 `-3.46%` |
| **BNB** | `BNB` | $438.84 | 🔴 `-1.18%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-12-08](digest/2026/12/2026-12-08.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
