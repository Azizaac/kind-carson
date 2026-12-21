<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-21-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" First, solve the problem. Then, write the code. "*  
> — **John Johnson**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-21`)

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
- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 505,793**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 505,692**)
  > A collective list of free APIs

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,429**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 404,040**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 396,535**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**Goodbye, Anthropic**](https://verne.sh/goodbye-anthropic/) · `494 pts` · *by v_e_r_n_e*
- [**Anthropic's Endgame: AI Guardrails Enforced by Law, Verified by Cryptography**](https://danclark.org/blog/anthropic-verified-ai-guardrails) · `253 pts` · *by zanek*
- [**EY study: 58% employees say checking the output of AI agents takes more effort**](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned) · `64 pts` · *by nreece*
- [**Multiple Bangladeshi banks suspend digital services to address cyberattack risks**](https://www.tbsnews.net/economy/banking/multiple-banks-suspend-digital-services-address-cyberattack-risks-1638661) · `17 pts` · *by el_io*

#### ✍️ Dev.to Trending Community Reads
- [**🐾 DEV Pet Corner #11: Show Us Your Pets!**](https://dev.to/hemapriya_kanagala/dev-pet-corner-11-show-us-your-pets-1mn5) `#discuss` `#community` `#watercooler` · *by Hemapriya Kanagala*
- [**I got tired of my AI chatbot either knowing too much or too little about my project**](https://dev.to/necoz/i-got-tired-of-my-ai-chatbot-either-knowing-too-much-or-too-little-about-my-project-5djf) `#ai` `#productivity` `#programming` · *by EffessDev*
- [**5 tools that helped me stop reaching for my phone between builds**](https://dev.to/james_anderson_h/5-tools-that-helped-me-stop-reaching-for-my-phone-between-builds-fal) `#productivity` `#mentalhealth` `#career` · *by James Anderson*
- [**Why 90% of Side Projects Die in localhost:3000 (And How to Actually Ship)**](https://dev.to/necoz/why-90-of-side-projects-die-in-localhost3000-and-how-to-actually-ship-5b4h) `#productivity` `#programming` `#tutorial` · *by Pratyush Ranjan Roul*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $45,527.00 | 🔴 `-1.92%` |
| **Ethereum** | `ETH` | $1,503.91 | 🔴 `-2.75%` |
| **Solana** | `SOL` | $58.99 | 🔴 `-0.53%` |
| **BNB** | `BNB` | $444.72 | 🔴 `-1.08%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-12-07](digest/2026/12/2026-12-07.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
