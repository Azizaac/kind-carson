<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-30-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Make it work, make it right, make it fast. "*  
> — **Kent Beck**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-30`)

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
- ⭐ [**codecrafters-io/build-your-own-x**](https://github.com/codecrafters-io/build-your-own-x) (`Markdown` | **★ 572,136**)
  > Master programming by recreating your favorite technologies from scratch.

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 515,946**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 507,188**)
  > A collective list of free APIs

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,715**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 404,582**)
  > :books: Freely available programming books


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**A 26-year-old glibc bug that gives you root without a password**](https://wakefield.co/research/glibc-local-privilege-escalation) · `893 pts` · *by MrFinch*
- [**I Can't Afford to Quit Facebook**](https://nickafter60.bearblog.dev/i-cant-afford-to-quit-facebook/) · `19 pts` · *by HermanMartinus*
- [**Ask HN: Best short but information dense books?**](https://news.ycombinator.com/item?id=51109767) · `415 pts` · *by ex-aws-dude*
- [**Unauthorized exfiltration from a testing environment**](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) · `1591 pts` · *by acossta*

#### ✍️ Dev.to Trending Community Reads
- [**CI/CD is underrated**](https://dev.to/thomasbnt/cicd-is-underrated-40j9) `#devops` `#github` `#cicd` · *by Thomas Bonnet*
- [**An Open-Source Rust GPU Driver in Early Alpha Runs Gemma 4 Within 5% of NVIDIA's**](https://dev.to/gde/an-open-source-rust-gpu-driver-in-early-alpha-runs-gemma-4-within-5-of-nvidias-2e74) `#gemma` `#nvidia` `#rust` · *by xbill*
- [**My AI agent said it cleared two queues. It never made the call.**](https://dev.to/aws-builders/my-ai-agent-said-it-cleared-two-queues-it-never-made-the-call-5bg) `#ai` `#aws` `#devops` · *by Sarvar Nadaf*
- [**OpenAI's researchers couldn't say what their own AI agents decided**](https://dev.to/ndcodes/openais-researchers-couldnt-say-what-their-own-ai-agents-decided-116g) `#discuss` `#ai` `#devops` · *by Nnamdi Felix Ibe*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $47,878.00 | 🔴 `-2.71%` |
| **Ethereum** | `ETH` | $1,541.72 | 🔴 `-2.56%` |
| **Solana** | `SOL` | $59.05 | 🔴 `-1.94%` |
| **BNB** | `BNB` | $454.80 | 🔴 `-1.85%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-12-16](digest/2026/12/2026-12-16.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
