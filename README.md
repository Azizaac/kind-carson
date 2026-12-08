<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-12-08-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Software is a great combination between artistry and engineering. "*  
> — **Bill Gates**

</div>

---

## 📌 Latest Digest Snapshot (`2026-12-08`)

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
- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 503,627**)
  > A collective list of free APIs

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 493,028**)
  > Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 460,048**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 403,451**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 395,843**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**Thank You HN: Six Years of Mathematics**](https://news.ycombinator.com/item?id=50798828) · `1028 pts` · *by susam*
- [**Unprivileged users can hijack TCP ports on Linux kernels since 4.11**](https://www.openwall.com/lists/oss-security/2026/12/07/3) · `620 pts` · *by acossta*
- [**Ten years ago I asked HN for help**](https://news.ycombinator.com/item?id=50805617) · `65 pts` · *by throwAwayXYZ69*
- [**Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally'**](https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/) · `253 pts` · *by wglb*

#### ✍️ Dev.to Trending Community Reads
- [**DEVengers Pushing to the Theoretical Limits with Exclusive Early Access Organization Features on DEV!**](https://dev.to/devengers/devengers-pushing-to-the-theoretical-limits-with-exclusive-early-access-organization-features-on-m55) `#discuss` `#community` `#css` · *by FrancisTRᴅᴇᴠ*
- [**The latent heat of developer tools**](https://blog.mlh.com/the-latent-heat-of-developer-tools-529b) `#devtools` `#devrel` `#productivity` · *by Matthew Revell*
- [**Be Honest: How Much of Your Code Did AI Write in 2026? (I Asked a Room Full of Developers First)**](https://dev.to/maame-codes/be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1) `#discuss` `#ai` `#career` · *by Maame Afua A. P. Fordjour *
- [**I built a Necoz-inspired website to see who doesn't follow you back on GitHub 🙈🙉**](https://dev.to/necoz/i-built-a-necoz-inspired-website-to-see-who-doesnt-follow-you-back-on-github-570g) `#opensource` `#github` `#showdev` · *by EffessDev*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $47,785.00 | 🔴 `-0.82%` |
| **Ethereum** | `ETH` | $1,450.85 | 🔴 `-3.59%` |
| **Solana** | `SOL` | $60.25 | 🔴 `-4.02%` |
| **BNB** | `BNB` | $449.76 | 🔴 `-3.11%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

- 📄 [2026-12-08](digest/2026/12/2026-12-08.md)
- 📄 [2026-12-07](digest/2026/12/2026-12-07.md)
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

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
