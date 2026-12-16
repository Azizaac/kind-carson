<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-16-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Software is a great combination between artistry and engineering. "*  
> — **Bill Gates**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-16`)

### 💡 Today I Learned: Security Engineering
#### Timing Attacks & Safe String Comparison

Comparing secret hashes or API tokens using standard `==` is vulnerable to timing attacks (it exits early on the first mismatched byte).
In Python, always use `hmac.compare_digest`:
```python
import hmac
is_valid = hmac.compare_digest(user_token, secret_token)
```
This runs in constant time, preventing attackers from measuring response latency to deduce tokens.

---

### 🔥 GitHub Trending Spotlight
- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 505,073**)
  > A collective list of free APIs

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 501,173**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,313**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 403,857**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 396,290**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**Rtings discovers TV firmware mentioning their name, used to cheat during testing [video]**](https://www.youtube.com/watch?v=1Lka-hNXP74) · `713 pts` · *by zdw*
- [**Fiat EV for €9990**](https://www.autonext.co/news/fiat-topolino-dolcevita-vilebrequin-cheap-ev-we-ignore) · `59 pts` · *by tosh*
- [**Researcher releases iOS zero-day after no response from Apple**](https://github.com/lostfnm/hotd0g) · `2226 pts` · *by edent*
- [**AI attack tools are making margin calls on tech debt**](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) · `241 pts` · *by notfried*

#### ✍️ Dev.to Trending Community Reads
- [**📚 Year-End Book Exchange: Share the Books You Love!**](https://dev.to/hemapriya_kanagala/year-end-book-exchange-share-the-books-you-love-c4d) `#discuss` `#community` `#watercooler` · *by Hemapriya Kanagala*
- [**Top 7 Featured DEV Posts of the Week**](https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91) `#top7` `#discuss` · *by Jem*
- [**The Third Cup Has a New Door: Now on GitHub ☕**](https://dev.to/thethirdcup/the-third-cup-has-a-new-door-now-on-github-30he) `#discuss` `#programming` `#community` · *by xulingfeng*
- [**I ask this question 1 year ago and still no one is able to answer it: "We Automated Writing Code. But WHO Is Going to Understand the System?"**](https://dev.to/marcosomma/i-ask-this-question-1-year-ago-and-still-no-one-is-able-to-answer-it-we-automated-writing-code-4cgb)  · *by marcosomma*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $43,687.00 | 🔴 `-3.53%` |
| **Ethereum** | `ETH` | $1,366.34 | 🔴 `-1.33%` |
| **Solana** | `SOL` | $55.22 | 🔴 `-0.86%` |
| **BNB** | `BNB` | $425.81 | 🔴 `-0.64%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-12-06](digest/2026/12/2026-12-06.md)
- 📄 [2026-12-05](digest/2026/12/2026-12-05.md)
- 📄 [2026-12-04](digest/2026/12/2026-12-04.md)
- 📄 [2026-12-03](digest/2026/12/2026-12-03.md)
- 📄 [2026-12-02](digest/2026/12/2026-12-02.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
