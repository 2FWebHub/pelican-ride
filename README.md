# 🚲 海岸公路・塘鵝單車物語 (Pelican Coastal Ride)

<p align="center">
  <a href="https://2fwebhub.github.io/pelican-ride/">
    <img src="./og-preview.png" alt="海岸公路・塘鵝單車物語 Banner" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://2fwebhub.github.io/pelican-ride/">
    <img src="https://img.shields.io/badge/🚲_立即線上試玩-Play_Now-14b8a6?style=for-the-badge" alt="Play Now" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dependencies-Zero_(100%25_Vanilla_JS)-f59e0b?style=flat-square" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Graphics-60fps_HTML5_Canvas_2D-38bdf8?style=flat-square" alt="HTML5 Canvas" />
  <img src="https://img.shields.io/badge/Audio-Procedural_Web_Audio_API-a855f7?style=flat-square" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/Built_with-Google_Antigravity-4285F4?style=flat-square" alt="Built with Google Antigravity" />
</p>

---

## 🌊 專案簡介

**《海岸公路・塘鵝單車物語》** 靈感源自 AI 開發者社群著名的非正式基準測試——**「Pelican Riding a Bicycle（用程式碼畫一隻鵜鶘／塘鵝騎腳踏車）」**。

我們將這道題目從單純的靜態圖形，推向**日系清新繪本風的海岸公路互動小遊戲**：全程僅用**單一 `index.html` 檔案**、**零外部框架與零音檔／圖片素材**，完全以純手寫 Canvas 2D 幾何繪圖與 Web Audio API 即時合成器打造，手機與電腦點開即可流暢遊玩。

👉 **線上試玩網址**：**[https://2fwebhub.github.io/pelican-ride/](https://2fwebhub.github.io/pelican-ride/)**

---

## ✨ 遊戲特色與互動亮點

- 🐟 **跳躍抓飛魚（物理拋物線 ＆ 連擊系統）**
  - 海面會躍出銀色飛魚（也可點擊右側海面主動召喚），看準時機跳躍即可讓塘鵝張開巨大的橘色喉囊在空中攔截。
  - 吞下飛魚時喉囊會真實鼓起並跳出連擊加成（`x2`、`x3`...），成功抓到魚後，**車頭的藤籃裡還會露出銀色魚尾**！
- 🚲 **真實物理翹孤輪（Wheelie）＆ 渦輪衝刺（Turbo Boost）**
  - **翹孤輪**：以「後輪接地點」為真實物理軸心搭配彈簧阻尼抬起車頭，塘鵝還會揮動翅膀保持平衡。
  - **渦輪衝刺**：啟動瞬間，塘鵝額頭上的**復古飛行員護目鏡會自動拉下戴好**，壓低身姿高速破風。
- 🔔 **黃銅車鈴 ＆ 海鷗互動**
  - 按下車鈴會發出清脆雙音鈴聲與塘鵝叫聲，車把手上的黃銅鈴會高頻震動並震飛天上的海鷗。
- 🌅 **四段日夜光影 ＆ 三種動態天氣**
  - 支援 **晨曦 ／ 晴空 ／ 夕陽 ／ 月夜** 即時平滑過渡（亦可開啟「🔄 自動日夜循環」）。
  - 入夜後會自動點亮**復古單車頭燈光束**、**遠方海岬燈塔旋轉探照燈**以及**海岸小屋的溫暖窗光**，搭配海面波光倒影與星空閃爍。
  - 可隨時切換 **☀️ 晴朗 ／ 🌸 微風落花 ／ 🌧️ 海風細雨** 三種天氣粒子效果。
- 🔊 **100% 純程式即時合成音效（Procedural Web Audio）**
  - 不依賴任何外部 `.mp3` 或 `.wav` 檔案，直接使用瀏覽器原生 `AudioContext` 即時運算合成：
    - 🌊 海浪拍岸環境音（低通濾波棕噪音 ＋ 慢速 LFO 潮汐調變）
    - ⚙️ 隨車速變化的單車棘輪聲（Freehub Click）
    - 🔔 多泛音疊加的金屬黃銅車鈴（FM / Harmonic Synthesis）
    - 🦢 共振峰濾波（Formant Filter）模擬的塘鵝叫聲與抓魚和弦音效
- 📱 **社群與手機端最佳化**
  - 針對 Facebook / Threads 內建瀏覽器（In-App Browser）進行零外連秒開與直式螢幕動態構圖最佳化。
  - 內建 `localStorage` 最高分紀錄與 **「📋 複製戰績去留言」** 按鈕，一鍵複製成績與好友 PK。

---

## 🎮 操作方式

| 動作 | 💻 電腦鍵盤 / 滑鼠 | 📱 手機 / 平板觸控 |
| :--- | :--- | :--- |
| **跳躍抓飛魚** | `空白鍵 (Space)` 或 點擊畫面左側 | 點擊 **「⬆️ 跳躍抓飛魚」** 或 點擊畫面左側 |
| **召喚飛魚** | `F` 鍵 或 點擊右側海面 | 點擊 **「🐟 召喚飛魚」** 或 點擊右側海面 |
| **翹孤輪 (Wheelie)** | 按住 `W` 或 `↑` 方向鍵 | 按住 **「🚲 按住翹孤輪」** |
| **渦輪衝刺 (Boost)** | 按住 `Shift` 或 `→` 方向鍵 | 點擊 **「⚡ 渦輪衝刺」** |
| **按黃銅車鈴** | `B` 鍵 | 點擊 **「🔔 按黃銅鈴」** |
| **塘鵝視線追蹤** | 移動滑鼠游標（會自動優先盯著靠近的飛魚） | 觸控滑動畫面 |

---

## 🛠️ 技術架構（Under the Hood）

1. **二段解析逆向運動學（2-Bone Analytical Inverse Kinematics）**
   - 透過餘弦定理即時求解塘鵝左右大腿、膝蓋與蹼足座標，確保雙腳嚴格鎖定在前後兩片旋轉踏板上（遠側腳繪製於車架後、近側腳繪製於車架前），徹底解決傳統 AI 生成動畫常見的「腳懸空」或「關節反折」問題。
2. **14 節點 Verlet 物理積分紅圍巾**
   - 脖子上的紅白條紋圍巾與流蘇採用 Verlet Integration 加上 6 次距離約束迭代（Distance Constraints），能根據當下車速、渦輪風阻與跳躍垂直速度自然飄動。
3. **6 層視差捲動（Parallax Scrolling）與色彩插值引擎**
   - 遠山海岬燈塔、手繪感立體雲層、波光海面與帆船、海岸棕櫚／柏樹／紅瓦小屋、石造護欄公路與前景搖曳草葉分層捲動，切換日夜時對所有圖層進行平滑 RGB 插值（Smoothstep Interpolation）。

---

## 🚀 本機執行

本專案為 **100% 零依賴單檔架構**，不需要 `npm install` 或任何打包工具：

```bash
# 直接在瀏覽器開啟 index.html 即可遊玩
open index.html
```

---

## 🤖 關於開發流程（Built with Google Antigravity）

本專案從**遊戲互動程式撰寫、物理彈道調校、社群預覽封面繪製（`og-preview.png`）、60fps 實機操作影片自動化錄製，到 GitHub Pages 線上部署**，全程皆由 **[Google Antigravity](https://antigravity.google)** AI Agent 協作完成。
