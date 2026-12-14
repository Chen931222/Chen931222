### 朱亞承 · CHU YA-CHENG

**把作品做到上線，再量它對不對。**  
<sub>I take projects all the way to production, then measure whether they actually work.</sub>

國立中興大學資訊管理學系，正在做畢業專題。後端寫 Python、FastAPI、PostgreSQL，前端用 Astro、GSAP、Three.js。  
<sub>Information Management @ National Chung Hsing University (NCHU), Taiwan — working on my graduation project. Python / FastAPI / PostgreSQL on the back end; Astro / GSAP / Three.js on the front.</sub>

完整作品集：**[personal-site-tan-alpha.vercel.app](https://personal-site-tan-alpha.vercel.app)**  
<sub>Full portfolio at the link above. The project sites themselves are in Chinese.</sub>

---

#### 三件精選 · Three to start with

**[政策沙盤 policy-sandbox](https://github.com/Chen931222/policy-sandbox)** · [live](https://policy-sandbox-ashen.vercel.app)  
在問：同一群外送員、同樣的稅率，只換平台的派單規則，所得分配會差多少？  
怎麼量：60 個各自盤算的模擬外送員，校準到台灣數據；49 條測試把站上寫的每個數字釘住。  
量出：吉尼係數從 0.188 升到 0.255。唯一的反例（0.146）也寫在方法頁。  
<sub>Same couriers, same tax rate, only the dispatch algorithm changes: the Gini coefficient goes from 0.188 to 0.255. 60 agents calibrated to Taiwanese data; 49 tests pin every number shown on the site. The one counter-example (0.146) is on the methods page.</sub>

**[OASIS 綠洲 Oasis-green](https://github.com/Chen931222/Oasis-green)** · [live](https://oasis-green.onrender.com) <sub>（免費主機，第一次打開約 30 秒 · free tier, ~30 s cold start）</sub>  
在問：想用練團室，但一個人租太貴。能不能讓平台幫忙揪人、分攤、排時間？  
怎麼量：FastAPI＋PostgreSQL 寫後端，65 個自動化測試；每次推上 main，CI 用 SQLite 重跑一遍。  
量出：大二期末專題，做到上線，不只是交作業。  
<sub>A space-sharing rental platform: start a co-rental, split the cost, schedule it. FastAPI + PostgreSQL back end; 65 automated tests, re-run by CI on SQLite on every push to main. A sophomore course project, taken to production.</sub>

**[Mi Español mi-espanol-web](https://github.com/Chen931222/mi-espanol-web)** · [miespanol.app](https://miespanol.app)  
在問：自學的人，能不能每天開口講五分鐘西班牙文？  
怎麼量：口說用瀏覽器語音辨識（es-MX）跟目標句逐字比對；站上有匿名計數，記下「開始」和「做完」各按了幾次。  
量出：還在量。人數夠了，再把數字寫上來。  
<sub>Five minutes of spoken Spanish a day: browser speech recognition (es-MX) compared word by word against the target sentence, with anonymous counts of how often "start" and "done" are pressed. Results pending — numbers go up here once there are enough users.</sub>

---

#### 其他作品 · More

| 專案 | 是什麼 | |
|---|---|---|
| [room-splat](https://github.com/Chen931222/room-splat) | 手機拍一段房間影片，做成 3D Gaussian splat；三次拍攝的量測，加上讓 COLMAP 從 2/353 到 351/353 張對上的兩行修正<br><sub>Phone video → 3D Gaussian splat of a real room; the two-line fix that took COLMAP from 2/353 to 351/353 registered images.</sub> | <sub>研究紀錄<br>write-up</sub> |
| [dream-car-garage](https://github.com/Chen931222/dream-car-garage) | 夢想車庫：九台車的 360° 配置器，一個 3D 模型取代兩萬多張預拍圖<br><sub>A 360° car configurator: one 3D model instead of 20,000+ pre-rendered shots.</sub> | [live](https://dream-car-garage.chenchen931222.workers.dev) |
| [parking-exhibit](https://github.com/Chen931222/parking-exhibit) | 資料結構期末的停車場系統，改造成 3D 夜間展覽（堆疊×2＋佇列＋BST）<br><sub>A data-structures final (2 stacks + queue + BST), rebuilt as a 3D night-time parking exhibit.</sub> | [live](https://parking-exhibit.vercel.app) |
| [it-knows-you](https://github.com/Chen931222/it-knows-you) | AI 被告知「這是你」之後，點子會繞回你的生活：實驗、對照組、原始資料與 Chrome 外掛<br><sub>Tell an AI "this is you" and its ideas drift back to your own life — experiment, control group, raw data and a Chrome extension.</sub> | <sub>實驗<br>experiment</sub> |
| [record-shelf](https://github.com/Chen931222/record-shelf) | 單曲牆模板：30 秒試聽、封面取色當背景，一行指令加一首歌<br><sub>A one-page record wall template: 30 s previews, cover-colored background, add a song with one command.</sub> | [live](https://record-shelf-nine.vercel.app) |
| [wardrobe-gallery](https://github.com/Chen931222/wardrobe-gallery) | 衣櫃站：每件衣服拍照建檔、去背、配一套。改造自 tandpfun/wardrobe<br><sub>My wardrobe as a catalogued gallery with cutouts and outfit suggestions. Forked from tandpfun/wardrobe.</sub> | [live](https://wardrobe-gallery.vercel.app) |
| [personal-site](https://github.com/Chen931222/personal-site) | 這份作品集本身。Astro＋GSAP<br><sub>This portfolio. Astro + GSAP.</sub> | [live](https://personal-site-tan-alpha.vercel.app) |

<details>
<summary>2026 秋天的比賽作品（結果多數還在等） · 2026 hackathon entries</summary>

| 專案 | 是什麼 |
|---|---|
| [handshake](https://github.com/Chen931222/handshake) | Send a short message phone to phone by sound when the network is gone. Kiroween 2026. · [live](https://handshake-azure-tau.vercel.app) |
| [ghost-census](https://github.com/Chen931222/ghost-census) | Species recorded near you before 2006 and never since, weighed by how hard people looked. Kiroween 2026. · [live](https://ghost-census-ashy.vercel.app) |
| [campus-lens](https://github.com/Chen931222/campus-lens) | English margin notes for Chinese-only university admin pages, on-device Gemini Nano. · [live](https://campus-lens-xi.vercel.app) |
| [recalled](https://github.com/Chen931222/recalled) | Check whether second-hand baby gear was recalled before you buy or list it. |
| [agent-receipts](https://github.com/Chen931222/agent-receipts) | Receipts for AI coding agent work on Jira work items. Atlassian Codegeist 2026. |
| [decision-ledger](https://github.com/Chen931222/decision-ledger) | Decisions from Jira comments in an append-only ledger. Atlassian Codegeist 2026. |
| [pairthis-youcam](https://github.com/Chen931222/pairthis-youcam) | Try a piece on with YouCam AI Clothes, then see what it goes with in your closet. · [live](https://pairthis-youcam.vercel.app) |
| [mi-espanol-paypal](https://github.com/Chen931222/mi-espanol-paypal) | Mi Español Plus with an AI conversation partner and PayPal sandbox payments. · [live](https://mi-espanol-paypal.vercel.app) |
| [closet-door](https://github.com/Chen931222/closet-door) | On-device closet camera — ASUS UGen AI League Stage I prototype. |

</details>

聯絡 · Contact：chenchen931222@gmail.com
