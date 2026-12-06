<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-06-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Make it work, make it right, make it fast. "*  
> — **Kent Beck**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-06`)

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
- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 503,160**)
  > A collective list of free APIs

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 490,672**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 459,964**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 403,286**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 395,715**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**MAI Transcribe 2.5: The new frontier of speech recognition**](https://microsoft.ai/news/mai-transcribe-2-5/) · `84 pts` · *by gmays*
- [**Joint statement from Anthropic and OpenAI on recent advances in cryptography**](https://www.anthropic.com/news/joint-statement-cryptography) · `1029 pts` · *by aghuang*
- [**Gaia unveils two-billion-star map of our galaxy and beyond**](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond) · `62 pts` · *by rexbee*
- [**The bitter lesson for agent memory**](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · `213 pts` · *by tosh*

#### ✍️ Dev.to Trending Community Reads
- [**I Built a Programming Language with Inline Assembly in 5 Hours (On a $150 Phone). Here’s How H-Code Works.**](https://dev.to/hynaweb/i-built-a-programming-language-with-inline-assembly-in-5-hours-on-a-150-phone-heres-how-h-code-54i8) `#c` `#opensource` `#buildinpublic` · *by Harun - solo dev *
- [**I Wanted to Build Something Using AI... So I Made a Ninja Game That Learns From You**](https://dev.to/necoz/i-wanted-to-build-something-using-ai-so-i-made-a-ninja-game-that-learns-from-you-2dpn) `#ai` `#buildinpublic` `#opensource` · *by Puneet Kumar Mishra*
- [**Monuments of India, Part 5: 24 Courts and Colleges, an Anatomy View and Camera Angles for Every Monument**](https://dev.to/amananandrai/monuments-of-india-part-5-24-courts-and-colleges-an-anatomy-view-and-camera-angles-for-every-i9c) `#javascript` `#threejs` `#webdev` · *by amananandrai*
- [**Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction**](https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4) `#ai` `#programming` `#architecture` · *by Randal L. Schwartz*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $43,903.00 | 🔴 `-1.34%` |
| **Ethereum** | `ETH` | $1,386.28 | 🔴 `-1.29%` |
| **Solana** | `SOL` | $58.69 | 🟢 `+2.18%` |
| **BNB** | `BNB` | $437.14 | 🔴 `-0.56%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

- 📄 [2026-12-06](digest/2026/12/2026-12-06.md)
- 📄 [2026-12-05](digest/2026/12/2026-12-05.md)
- 📄 [2026-12-04](digest/2026/12/2026-12-04.md)
- 📄 [2026-12-03](digest/2026/12/2026-12-03.md)
- 📄 [2026-12-02](digest/2026/12/2026-12-02.md)
- 📄 [2026-12-01](digest/2026/12/2026-12-01.md)
- 📄 [2026-11-30](digest/2026/11/2026-11-30.md)
- 📄 [2026-11-29](digest/2026/11/2026-11-29.md)
- 📄 [2026-11-28](digest/2026/11/2026-11-28.md)
- 📄 [2026-11-27](digest/2026/11/2026-11-27.md)
- 📄 [2026-11-26](digest/2026/11/2026-11-26.md)
- 📄 [2026-11-25](digest/2026/11/2026-11-25.md)
- 📄 [2026-11-24](digest/2026/11/2026-11-24.md)
- 📄 [2026-11-23](digest/2026/11/2026-11-23.md)
- 📄 [2026-11-22](digest/2026/11/2026-11-22.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
