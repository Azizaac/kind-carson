<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-14-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Make it work, make it right, make it fast. "*  
> — **Kent Beck**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-14`)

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
- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 504,759**)
  > A collective list of free APIs

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 499,012**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,243**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 403,769**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 396,146**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**GitHub Sponsors is still not paying thousands of dollars to open source devs**](https://tadhglewis.dev/github-sponsors-not-paid/) · `108 pts` · *by tadhglewis*
- [**Google Antigravity CLI: 287 GB written in ~3.5h for a 25 MB background task log**](https://github.com/google-antigravity/antigravity-cli/issues/1641) · `63 pts` · *by paulgdp*
- [**Advent of NT4**](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html) · `21 pts` · *by PortableCode*
- [**I’m leaving Canonical and planning to support open source software in Namibia**](https://vurt.org/articles/leaving-canonical/) · `514 pts` · *by lumpa*

#### ✍️ Dev.to Trending Community Reads
- [**OSS Potluck Party Winner Is... 🏆🐈**](https://dev.to/necoz/oss-potluck-party-winner-is-2i91) `#necoz` `#opensource` `#community` · *by nyaomaru*
- [**🐾 DEV Pet Corner #10: Show Us Your Pets!**](https://dev.to/hemapriya_kanagala/dev-pet-corner-10-show-us-your-pets-2l1g) `#discuss` `#community` `#watercooler` · *by Hemapriya Kanagala*
- [**I Just Wanted a Browser Translator That Felt Right ☕**](https://dev.to/thethirdcup/i-just-wanted-a-browser-translator-that-felt-right-4dki) `#discuss` `#ai` `#programming` · *by xulingfeng*
- [**Our Product Hunt Demo Took Blender, Claude, Four Laptops and a Farm of Strangers**](https://dev.to/lovestaco/our-product-hunt-demo-took-blender-claude-four-laptops-and-a-farm-of-strangers-2j30) `#blender` `#ai` `#devops` · *by Athreya aka Maneshwar*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $46,785.00 | 🔴 `-1.78%` |
| **Ethereum** | `ETH` | $1,450.76 | 🔴 `-1.23%` |
| **Solana** | `SOL` | $57.12 | 🔴 `-0.21%` |
| **BNB** | `BNB` | $445.81 | 🔴 `-0.83%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

- 📄 [2026-12-14](digest/2026/12/2026-12-14.md)
- 📄 [2026-12-13](digest/2026/12/2026-12-13.md)
- 📄 [2026-12-12](digest/2026/12/2026-12-12.md)
- 📄 [2026-12-11](digest/2026/12/2026-12-11.md)
- 📄 [2026-12-10](digest/2026/12/2026-12-10.md)
- 📄 [2026-12-09](digest/2026/12/2026-12-09.md)
- 📄 [2026-12-08](digest/2026/12/2026-12-08.md)
- 📄 [2026-12-07](digest/2026/12/2026-12-07.md)
- 📄 [2026-12-06](digest/2026/12/2026-12-06.md)
- 📄 [2026-12-05](digest/2026/12/2026-12-05.md)
- 📄 [2026-12-04](digest/2026/12/2026-12-04.md)
- 📄 [2026-12-03](digest/2026/12/2026-12-03.md)
- 📄 [2026-12-02](digest/2026/12/2026-12-02.md)
- 📄 [2026-12-01](digest/2026/12/2026-12-01.md)
- 📄 [2026-11-30](digest/2026/11/2026-11-30.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
