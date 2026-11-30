<div align="center">

# 🚀 Automated Dev Radar & Daily Digest

![Daily Updates](https://img.shields.io/badge/Daily_Update-Active-brightgreen?style=for-the-badge&logo=github-actions)
![Curated Content](https://img.shields.io/badge/Content-Tech_Radar_%26_TIL-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Last_Sync-2026-11-30-orange?style=for-the-badge)

<p align="center">
  <b>A curated daily engineering digest, open-source radar, and Today I Learned (TIL) knowledge base.</b><br>
  <i>Maintained automatically via aaPanel / VPS cron & local runner.</i>
</p>

> *" Software is a great combination between artistry and engineering. "*  
> — **Bill Gates**

</div>

---

## 📌 Latest Digest Snapshot (`2026-11-30`)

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
- ⭐ [**public-apis/public-apis**](https://github.com/public-apis/public-apis) (`Python` | **★ 502,132**)
  > A collective list of free APIs

- ⭐ [**morluto/rea**](https://github.com/morluto/rea) (`TypeScript` | **★ 483,685**)
  > Reverse engineer anything with agents, from app behavior down to native binaries.

- ⭐ [**freeCodeCamp/freeCodeCamp**](https://github.com/freeCodeCamp/freeCodeCamp) (`TypeScript` | **★ 459,751**)
  > freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- ⭐ [**EbookFoundation/free-programming-books**](https://github.com/EbookFoundation/free-programming-books) (`Python` | **★ 402,489**)
  > :books: Freely available programming books

- ⭐ [**openclaw/openclaw**](https://github.com/openclaw/openclaw) (`TypeScript` | **★ 395,453**)
  > The AI that really does things. Any OS. Any Platform. The lobster way. 🦞 


---

### 📰 Tech Radar Highlights
#### 🌐 Hacker News Top Discussions
- [**Sudoku's Hidden Rule**](https://cyrusjavan.com/posts/solving-with-uniqueness/) · `84 pts` · *by multifasciatus*
- [**Claude and I found a dwarf planet candidate**](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) · `261 pts` · *by nhatcher*
- [**Post-quantum encryption adoption**](https://radar.cloudflare.com/post-quantum) · `188 pts` · *by mfiguiere*
- [**Ozempic indirectly boosts fertility, causing surprise pregnancies**](https://health.clevelandclinic.org/ozempic-babies) · `105 pts` · *by illidan1000*

#### ✍️ Dev.to Trending Community Reads
- [**🍲 Welcome to the OSS Potluck Party! 🎉**](https://dev.to/necoz/welcome-to-the-oss-potluck-party-hcl) `#opensource` `#discuss` `#watercooler` · *by nyaomaru*
- [**🐾 DEV Pet Corner #8: Show Us Your Pets!**](https://dev.to/hemapriya_kanagala/dev-pet-corner-8-show-us-your-pets-2gf0) `#discuss` `#community` `#watercooler` · *by Hemapriya Kanagala*
- [**A Minimal WebMCP Demo in Chrome: Typed, Tested Headless, and Driven by an Agent**](https://dev.to/gde/a-minimal-webmcp-demo-in-chrome-typed-tested-headless-and-driven-by-an-agent-109e) `#webmcp` `#chrome` `#ai` · *by xbill*
- [**No model grades the model. Then who grades the gate?**](https://dev.to/nikolai_38/no-model-grades-the-model-then-who-grades-the-gate-i2c) `#ai` `#agents` `#testing` · *by Nikolai*

---

### 📊 Crypto & Market Pulse
| Asset | Symbol | Price (USD) | 24h Trend |
| :--- | :--- | :--- | :--- |
| **Bitcoin** | `BTC` | $60,004.00 | 🟢 `+0.84%` |
| **Ethereum** | `ETH` | $1,671.78 | 🟢 `+1.31%` |
| **Solana** | `SOL` | $71.78 | 🟢 `+1.27%` |
| **BNB** | `BNB` | $554.88 | 🟢 `+0.49%` |

---

## 📚 Archive History (Last 15 Days)

<details>
<summary><b>Click to expand past digests</b></summary>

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
- 📄 [2026-11-20](digest/2026/11/2026-11-20.md)
- 📄 [2026-11-19](digest/2026/11/2026-11-19.md)
- 📄 [2026-11-18](digest/2026/11/2026-11-18.md)
- 📄 [2026-11-17](digest/2026/11/2026-11-17.md)
- 📄 [2026-11-16](digest/2026/11/2026-11-16.md)

</details>

---

<div align="center">
<sub>Engineered with ❤️ by <b>Azizaac</b> · Automated Git Activity & Daily Tech Digest</sub>
</div>
