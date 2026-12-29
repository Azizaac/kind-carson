<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-29-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" First, solve the problem. Then, write the code. "*  
> — **John Johnson**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-29`)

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
- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 514,466**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 506,933**)
  > A collective list of free APIs

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,687**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 404,544**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 397,008**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**Not One Case: How Every Single "Rogue AI" Incident Was Prompted to Go Rogue**](https://emeraldbook.org/news/dec-2526-2/) · `167 pts` · *by razorbeamz*
- [**Removing a fraud prevention test from Claude**](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · `290 pts` · *by matthieu_bl*
- [**rm -rf /usr (2011)**](https://github.com/MrMEEE/bumblebee-Old-and-abbandoned/issues/123) · `18 pts` · *by frostbyte64*
- [**NetBSD: The operating system that refuses to retire**](https://yespress.io/netbsd) · `35 pts` · *by jaypatelani*

#### ✍️ Dev.to Trending Community Reads
- [**Trying to Get Hired While AI Writes the Code?**](https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7) `#codenewbie` `#career` `#ai` · *by Lauren Lee👩🏼‍💻*
- [**The Third Cup: Uneventful Days**](https://dev.to/thethirdcup/the-third-cup-uneventful-days-4fac) `#discuss` `#career` `#testing` · *by xulingfeng*
- [**DEV Gave Me a One Year Badge. I Made Some for You.**](https://dev.to/earlgreyhot1701d/dev-gave-me-a-one-year-badge-i-made-some-for-you-ce7) `#ai` `#community` `#discuss` · *by Earl Grey*
- [**Software Factories, Explained: From Hitachi in 1969 to Grok Bot and Dots**](https://dev.to/amananandrai/software-factories-explained-from-hitachi-in-1969-to-grok-bot-and-dots-22c8) `#ai` `#agents` `#softwareengineering` · *by amananandrai*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $49,036.00 | 🟢 `+1.43%` |
| **Ethereum** | `ETH` | $1,578.13 | 🟢 `+1.50%` |
| **Solana** | `SOL` | $60.19 | 🟢 `+1.86%` |
| **BNB** | `BNB` | $462.72 | 🟢 `+0.81%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-12-15](digest/2026/12/2026-12-15.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
