<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-05-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" First, solve the problem. Then, write the code. "*  
> — **John Johnson**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-05`)

### 💡 Today I Learned: Database & SQL
#### Avoid `OFFSET` for Large Pagination (Keyset / Cursor Pagination)

`LIMIT 20 OFFSET 100000` forces the database engine to scan 100,020 rows and discard the first 100,000, causing severe I/O bottlenecks.
Instead, use **Keyset Pagination (Seek method)**:
```sql
SELECT id, title, created_at 
FROM posts 
WHERE id > 100000 
ORDER BY id ASC 
LIMIT 20;
```
This utilizes the B-Tree primary index directly in O(log N) lookup time.

---

### 🔥 GitHub Trending Spotlight
- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 502,997**)
  > A collective list of free APIs

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 489,755**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/GkcryMnJDM

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 459,928**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 403,228**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 395,661**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**My OpenAI Dot made a discovery without me asking**](https://echo.ls/dots-cwc/) · `407 pts` · *by maplet*
- [**OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]**](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) · `144 pts` · *by xhevahir*
- [**What broke when I enabled PQC for Git and SSH**](https://nordlenord.github.io/my-shared-notes/?id=f86ed9e6f4ac17225617717a5a14255f) · `22 pts` · *by tukHelix*
- [**Did AI rediscover a cryptographic attack NSA had known since 2015?**](https://an.dywa.ng/ecc.html) · `841 pts` · *by cbeuw*

#### ✍️ Dev.to Trending Community Reads
- [**Her AI Studio's year-end fundraiser is live, and we'd love your help!**](https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha) `#ai` `#womenintech` `#arduino` · *by Jess Lee*
- [**What was your win this week?**](https://dev.to/devteam/what-was-your-win-this-week-2j2k) `#weeklyretro` · *by Jess Lee*
- [**Congrats to November's MLH x DEV Writing Challenge Winner!**](https://dev.to/devteam/congrats-to-novembers-mlh-x-dev-writing-challenge-winner-293e) `#devchallenge` `#mlhacks` `#hackathon` · *by Jem*
- [**Dev Opportunity Radar #28: $1M Equity-Free Startup Grants, OpenAI Foundation Fellowship, and Free Google Play x Unity Game Developer Program**](https://dev.to/devengers/dev-opportunity-radar-28-1m-equity-free-startup-grants-openai-foundation-fellowship-and-free-3h3e) `#discuss` `#community` `#opportunities` · *by Hemapriya Kanagala*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $44,223.00 | 🔴 `-13.96%` |
| **Ethereum** | `ETH` | $1,397.30 | 🔴 `-9.56%` |
| **Solana** | `SOL` | $56.99 | 🔴 `-14.62%` |
| **BNB** | `BNB` | $435.24 | 🔴 `-13.85%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-11-21](digest/2026/11/2026-11-21.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
