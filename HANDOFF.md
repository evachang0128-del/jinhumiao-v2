# 金虎廟 v2（tgs032 前端）交接文件

> 給接手的 Claude Code。打包日期：2026-12-17。
> Chou 已確認目前這版演出「可以了」，剩下的由本機接手處理。
> 本文件記錄定版規格、後端串接現況與未驗證事項。改任何東西之前，先讀「勿修壞清單」。

---

## 0. 勿修壞清單（Chou 已確認定版，改版時逐項回歸檢查）

Chou 的原話重點：「修一個 bug 其他 bug 又打開」——每批修改交付前要跑回歸檢查。
以下都是他實機看過、明確肯定或定版的，不要順手改掉：

1. **FG 轉場手感**：「這版 fg 轉場很好」「現在 fg 很舒服，不要把 fg 修壞了」。
   格序與節奏見 §4.5，不要重排。
2. **Wild 眨眼**：待機老虎照常律動、只疊眼睛小圖眨眼（眨眼次數＝Wild 數）。
   **不要**出現舉手／戴墨鏡（那是 char3／dance 的圖，曾經誤疊進眨眼，Chou 連續糾正多次）。
   Chou 08:31 確認「這一版 wild 眨眼確實是好的」，勿再動。
3. **FG 吉祥物**：FG 全程播跳舞圖集（`mascotDance()`），結算接 `char3.webp` 雙手舉起＋cheer 左右晃。
   （曾一度改成待機左右晃，Chou 要求退回跳舞版。）
4. **回紋環光暈定版**：兩個金白色圓圈（外圈＋內圈），各帶順時針刷光、錯相位閃爍，
   四支拉桿分開調。預設：外圈大小 60%／強度 72%（`outSize:60, outK:0.72`），
   內圈大小 76%／強度 60%（`inSize:76, inK:0.6`）。環大小 125%、環本身半透明、環 X 軸 `scaleX(0.96)`。
   不要退回舊的貼環細光帶或大光暈版本（Chou 試過多版，這組是他手調定版的）。
5. **中獎線**：一條實心發光金線，**不要虛線跑**；所有中獎線全亮、不逐線輪播。
6. **Wild 圖層**：停輪後 Wild win／miss 動畫圖層在轉輪框**上面**（z46），停輪立刻播、一直 loop 到下一局。
7. **沒有「虛晃進 FG」**：虛晃只有假的（`tiger_angry` 播到第 35 格失望收尾）；
   真 FG 直接播 `tiger_watch` 轉場，不演 angry 期待段。「虛晃→FG」測試按鈕已拿掉，不要加回來。
8. **中獎獎圖晃動**：優雅版 `winwobble` 1.05s、±2.5°、上浮 2px、scale 1.05–1.065，不要改回劇烈版，也不要拿掉。
   （曾因 CSS 註解漏寫 `/*` 把整段 keyframes 吞掉導致不晃——改 CSS 註解時小心。）
9. **跑馬燈**：base game 三句英文靜態輪流顯示（每 3 秒，不捲動）；
   FG 一進去先靜態秀 `ticker-fg-en1.png` 停滿 3 秒，接著只秀該場計獎圖對應的 en2／en3 兩句，
   這兩句要**跑馬燈捲動**（右進左出捲一趟、捲完換句、首句隨機之後交替不連秀同一句）。
   en2／en3 是獎圖加大版原圖（1023×108／1748×108），原尺寸勿壓縮。
10. **版面參數**：§5 的手調定版值是正式預設，「重設」回這組，不要回 h5 座標。
11. **已拿掉的東西不要加回來**：BGM（太吵）、大獎敲鑼打鼓合成（太陽春）、`banner_bigwin`（已丟棄，
    大獎備援用程式繪製）、繞圈白球光點、舞台遊戲名稱牌匾、舞台自加文字（生氣／FG 字／剩餘次數）、
    測試按鈕下 pickem 說明文字、版面編輯小字補充、FG 滿盤大獎圖的回紋環（位置不對，已拿掉）、
    滑鼠拖曳選取（已關：`user-select:none`＋攔截圖片拖曳，input/textarea 除外）。
12. **素材畫質**：原尺寸 lossless 優先，不要過度壓縮（Chou 指過 WIN_low 壓到 38KB 畫質差；
    背景 `bg_base_aligned_center.png`／`bg_feature.png` 是原圖 PNG）。

---

## 1. 專案說明

- **是什麼**：slotlab **tgs032** 的前端原型「金虎廟 v2」。3×3、5 線老虎機，
  結果先抽定（本機模擬或後端回傳）、前端只負責演出。
- **玩法來源**：`h5.md` 完整前端規格（影片時間軸、1080×1920 圖層座標、狀態機、賠率）；
  後端串接照 `HANDOFF_tgs032.md`＋`FRONTEND_INTEGRATION.md`（這三份文件不在本 zip 內，Chou 本機有）。
- **舊版**：另有凍結的舊版「金虎廟」（玩法相同、美術演出不同），不要動它；所有修改都在 v2。
- **技術形態**：單一 `index.html`（約 5,798 行、307KB）＋ `assets/` 圖片。
  無 build、無框架、classic script（非 module）。CSS＋JS 全在同一檔，註解寫得很細，改之前先讀該段註解。
  - 字體：Google Fonts CDN（Noto Sans TC／Noto Serif TC），離線時退回系統字體，不影響功能。
  - 動畫：CSS animation＋WAAPI（`element.animate`）＋canvas 逐格切 sprite sheet。
  - 音效：WebAudio 合成（`Sound` 物件），無音檔。虛晃期待音效保留；無 BGM、無鑼鼓（見勿修壞清單）。
  - 狀態：全域 `S` 物件；演出主流程 `presentRound()`；急停 `pressSkip()`（加速演完、不跳段，防重入已做徹底）。
- **版面形態**：主畫面 9:16 直角滿高置左，控制面板整組在主畫面右邊自己捲動
  （順序：測試按鈕 → 版面（可收合）→ 交接 JSON → 賠付表 → 模式（可收合，在最下面））。
  頁面背景用底圖霧化鋪底（blur 7px）。直式手機主畫面滿寬滿高、面板接下方。
  所有特效只在 9:16 舞台內裁切、不外溢。

## 2. 檔案結構

```
jin-hu-miao-v2-local/
├── index.html      # 全部程式（HTML+CSS+JS，單檔）
├── HANDOFF.md      # 本文件
└── assets/         # 110 個檔案，約 92.9 MB（原尺寸 lossless 為主）
```

assets 分類（主要檔案）：

| 類別 | 檔案 |
|---|---|
| 背景 | `bg_base_aligned_center.png`（主遊戲）、`bg_feature.png`（FG） |
| 轉輪 | `reel-assembled.png`（轉輪框整張）、`sym-*.webp`（7 個符號）、`line-normal-1..5.png`／`line-active-1..5.png`（兩側線號白／金） |
| 吉祥物 | `tiger-idle-0..2.webp`（待機圖集）、`tiger-blink-0..2.webp`（眨眼眼睛帶）、`tiger-dance-sheet.webp`（FG 跳舞）、`tiger-angry.png`（虛晃，60 格）、`fg-tiger-watch.png`（FG 轉場，45 格）、`char3.webp`（FG 結算雙手舉起） |
| Wild 動畫 | `wild_win_0..1.webp`、`wild_miss_0..1.webp`（各 36 格） |
| FG 轉場 | `fg-envelope-fly.png`（12 格）、`fg-envelope-open.png`（27 格） |
| 大獎 | `bw-big-tiger-0..1.webp`、`bw-mega-tiger-0..1.webp`、`bw-super-tiger-0..2.webp`、`bw-super-arm.webp` |
| UI | `panel.webp`、`banner-winbar.webp`（跑馬燈紅條）、`btn-spin.webp`、`x10.webp`、`collect.webp`、`coin.webp`（coin_3d，已重新去背、方孔透底）、`win-ring.svg`（回紋環）、`green-frame.webp`／`green-panel.webp` |
| 跑馬燈 | `ticker-base-en1..3.png`、`ticker-fg-en1.png`、`ticker-fg-en2-{h1..l3}-*.png`、`ticker-fg-en3-{h1..l3}-*.png` |

**未被 index.html 直接引用的檔案（41 個、約 4.1MB）**：本次依 Chou 要求全包未刪。
包含舊虛晃拆格 `angry-00..09.webp`（現行用 `tiger-angry.png` 整張）、`char4..9.webp`、
`reel-frame.webp`、`bg_base.png`、其他語言跑馬燈（cn/es/pt/ru）與舊版 `ticker-en1..3.*`、
`tiger-loop.webp`、`tiger-blink-poster.webp`、`tiger-twist-poster.webp` 等。
要清掉之前先 `grep` 確認無動態引用並實機跑一輪，不要直接刪。

最大檔案是序列圖集：`tiger-angry.png` 7.7MB、`tiger-dance-sheet.webp` 5.7MB、
`tiger-idle-*`／`tiger-blink-*` 各約 5.1–5.4MB、`fg-tiger-watch.png` 4.4MB。
要瘦身先從圖集下手，但遵守 lossless 優先（見勿修壞清單 12）。

## 3. 玩法規格（定版）

- **盤面**：3 條 reel 各是一條上下連續捲動帶（中間不能有空格、不要拆九宮格感），
  整欄單一裁切窗；盤面底全程米黃不閃白。兩側線號左 4/2/1/3/5、右 5/2/1/3/4，
  平常白色、中獎金色圓徽。轉輪框用 `reel-assembled.png` 整張，框頂壓住老虎底遮半身切口。
- **符號 id**：0 Wild 金虎、1 H1 金元寶、2 H2 玉如意、3 H3 福袋、4 L1 紅包、5 L2 鞭炮、6 L3 橘子、255 空格。
- **5 條線**（`LINES`，path 對照後端）：0 中排 [3,4,5]、1 上排 [0,1,2]、2 下排 [6,7,8]、
  3 左上→右下 [0,4,8]、4 左下→右上 [6,4,2]。三連計獎，Wild 替代任何符號；
  首格 Wild 時以該線第一個非 Wild 計獎（全 Wild 線以 Wild 計）。
- **賠率**（照 h5，本機模擬用 `PAY`）：Wild 250／H1 100／H2 25／H3 10／L1 8／L2 5／L3 3（倍，總投注倍數）。
- **滿盤 ×10**：九格都參與中獎時該段贏分 ×10。**九格全 Wild＝最大獎 2500 倍**。
- **Free Game**：觸發約 1/107。指定一個計獎圖，盤面只出現計獎圖與 Wild（其餘 255 空格），
  逐步停輪填格、最多 5 次，已中格黏住，最後一步才結算。FG 沒說一定跑幾次，
  不要顯示剩餘次數。FG 轉時 ×10 在轉輪框底色下面只露上半；結算計獎圖巨大佔滿 3×3（無回紋環），
  ×10 浮上後砸向贏分紅條（見 §4.6）。
- **假虛晃**：主遊戲每轉約 1/70（`FAKE_FEINT_P`），只有假的，見 §4.4。
- **投注**：本機 `BET_OPTIONS=[100,200,500,1000]`（最小單位）；後端模式用 `/v1/games` 回的 `bet_options`。
- **大獎階梯**：BIG／MEGA／SUPER MEGA WIN，門檻 15／35／50 倍（`TIERS`，h5 三階段；
  pickem 測試鈕後端區間 BIGWIN 25–35／MEGAWIN 35–50／SUPERWIN 50 起，本機固定盤面 25／35／50 倍）。
  階梯輪流播（例：MEGA 先播 BIG 再播 MEGA）、金額連續累計、切階直接換不閃白、不停頓。
  先看完整中獎呈現再進大獎；可點跳過；急停加速演完（3×、再按 6×）不跳段。
  大獎畫面照 bigwin-pack `wins.html` 參考實作：老虎逐格圖集嵌金環＋程式繪製翅膀緞帶標題、金額動態 count-up；
  圖集載入失敗退回程式繪製備援。金幣雨 `coin.webp` 掉落半徑已加大（直徑約 28–64px）。

## 4. 演出定版規格

### 4.1 轉輪與停輪
- 左／中／右約 0.65／0.85／1.05s 依序停輪（轉輪速度滑桿 0.5×–2×，預設 1×，下一局生效）。
- Spin 鈕無 SPIN/STOP 字，捲動時綠色內盤順時針旋轉、停輪緩停歸位；光暈為原強度約一半。
- 功能鈕五顆半透明灰底米白 icon、銳利圓形邊緣、無文字無綠點；自動轉為播放鍵加環形箭頭。

### 4.2 Wild 流星＋眨眼
- base game 每個 Wild 一顆金色流星粒子（大顆領頭、漸淡長尾）從 Wild 獎圖飛到吉祥物手中問號，
  飛行基準約 420ms、多顆近乎同時出發（小間隔、時長依路徑長度等比）。
- 眨眼次數＝Wild 數；待機照常律動、只疊眼睛小圖（勿修壞清單 2）。FG 不眨眼、跳舞 loop。
- 順序：先 Wild 流星＋眨眼，再中獎線；有贏分時最後一輪眨眼約 60% 就重疊接上中獎呈現。

### 4.3 中獎呈現
- 中獎線全部一起亮、不逐線輪播（贏線、兩側線號、中獎格聯集同時亮到下一局）。
  贏線是實心發光金線（勿修壞清單 5），圖層在回紋環上面。
- 中獎整盤連續半透明灰罩無分界線；中獎獎圖浮框上優雅輕晃（`winwobble`，勿修壞清單 8），
  未中 Wild 放大 1.1×。
- 中獎 Wild 換 `wild_win` 圖集循環播、不晃；未中獎 Wild 停輪立刻播 `wild_miss` 一直 loop；
  兩者圖層都在轉輪框上面（勿修壞清單 6）。
- 回紋環墊在中獎獎圖下緩慢旋轉（16s 一圈），半透明、scaleX 0.96、大小 125%；
  光暈雙金白圓圈＋順時針刷光＋錯相位閃爍（勿修壞清單 4）。Wild 中獎同樣用環。
- 贏分：沒贏分不寫 WIN 0.00；有贏分跑馬燈消失、紅條直接寫金額。
  有 ×10 時贏分兩段：先顯示未乘原贏分不滾分，×10 砸下才滾分到總額（見 §4.6）。
- 吉祥物中獎時保持待機，墨鏡老虎不是 win 用。

### 4.4 假虛晃（只有假的）
- `tiger_angry` 序列播到第 35 格（15fps）失望收尾，右上問號旗已修圖移除、老虎不整隻晃；
  轉輪框呼吸縮放同步：縮盤面時轉輪加速狂轉（期待感），慢慢縮回。
- 有期待爬升音效（WebAudio 合成）。
- 真 FG **不演**虛晃，直接進 §4.5 轉場。

### 4.5 FG 轉場（定版格序，勿重排）
1. 起轉後直接播 `tiger_watch` 一條到底：**跳過第 1–2 格笑臉**、從第 3 格 O 臉驚訝段播起
   （程式 index 2 起），驚訝段停 O 臉等信封開，不回頭、不交叉淡化。
   （素材本身：第 1–2 格開心笑臉、第 3–27 格 O 臉、第 28–45 格大笑。）
2. 縮盤面期間轉輪加速狂轉、不停輪，露出山水底圖（延後切 `bg_feature`，同虛晃的縮法）；
   信封從老虎旗子／口袋附近小尺寸出現、些微往上、弧線飛到畫面中上方放大定格
   （`fg-envelope-fly.png` 12 格，與 tiger_watch 同步）。
3. 信封打開（`fg-envelope-open.png`）：信封停原地定格，特色獎圖從信封口連續軌跡抽出
   （露一角探出→整張滑出放大→輕微旋轉回正→overshoot 落定），一路往上收在老虎位置變小淡出，
   之後信封才淡出。無問號、無金光底色、無綠色遮罩。
   老虎同步進大笑段（第 28–45 格），圖層在轉輪框與轉輪底色下面（框頂遮下半身）。
4. 轉場停輪那盤就是 **FG 第一轉結果**，不另外再轉。
5. FG 全程吉祥物跳舞圖集 loop（速度滑桿預設 0.75×，0.25×–2× 即時生效）；
   結算 `char3.webp` 雙手舉起＋cheer 左右晃，coin 雨加大版。
- 跑馬燈：進 FG 先靜態秀 en1 停滿 3 秒，再捲計獎圖對應 en2／en3（勿修壞清單 9）。
  後端逐步模式開場還不知計獎圖時先停在 en1，認出後下一次切換接上。

### 4.6 ×10 砸落與大獎接續
- ×10 飛贏分紅條：懸停蓄勢放大→重力加速墜落拉長→落地壓扁 overshoot＋震屏閃光＋回彈
  （不要改回均速，Chou 指過太溫柔）。起訖位置皆可版面編輯（`x10`／`x10end`）。
- 砸下瞬間單一炸裂點粗粒子大範圍煙花（炸地感：貼地火花彈跳＋衝擊波），
  **先演煙花約 0.6 秒**再接 BIGWIN count-up；贏分看板先停在未乘金額，
  等大獎金額轉到看板金額才兩邊一起往總額轉。×10 砸下後約 0.43–0.5 秒消失，盤面不留一顆。
- FULL 與 FG 結算皆同此流程。

### 4.7 急停
- 呈現／大獎／FG 中按急停＝加速演完（3×、再按 6×）不跳段。
- 已做徹底防重入（合併過密點擊、殘留點擊不累積、×10 飛行只算一次急停倍率）；
  probe 在 BIGWIN／FG／FULL 狂按皆乾淨結算。Chou 實機狂按確認仍待回報（見 §8）。

## 5. 版面參數定版（2026-12-17 08:57 Chou 手調，stageWidth 761 基準）

「複製版面參數」輸出的定版 JSON，已套成程式預設（`ED_DEFAULTS`＋各滑桿預設），
版面編輯「重設」回這組：

```json
{
  "game": "金虎廟 v2",
  "stageWidth": 761,
  "danceSpeed": 0.75,
  "spinSpeed": 1,
  "ringScale": 1.25,
  "halo": { "outSize": 60, "outK": 0.72, "inSize": 76, "inK": 0.6 },
  "layout": {
    "mascot":     { "x": 0,   "y": -44, "scaleX": 1,     "scaleY": 1 },
    "board":      { "x": 0,   "y": -59, "scaleX": 1.082, "scaleY": 1 },
    "x10":        { "x": 0,   "y": 6,   "scaleX": 1,     "scaleY": 1 },
    "x10end":     { "x": 0,   "y": 0,   "scaleX": 0.82,  "scaleY": 0.82 },
    "banner":     { "x": 0,   "y": -37, "scaleX": 1.19,  "scaleY": 1.81 },
    "tickertext": { "x": 0,   "y": -33, "scaleX": 1.07,  "scaleY": 1.043 },
    "panel":      { "x": 0,   "y": -27, "scaleX": 1.01,  "scaleY": 0.4 },
    "meters":     { "x": 0,   "y": -18, "scaleX": 1,     "scaleY": 1 },
    "ctlrow":     { "x": -11, "y": 0,   "scaleX": 1,     "scaleY": 1 },
    "spin":       { "x": 0,   "y": 6,   "scaleX": 1.148, "scaleY": 1.148 },
    "ctlrow2":    { "x": 0,   "y": 0,   "scaleX": 1,     "scaleY": 1 },
    "symbols":    { "x": 2,   "y": -3,  "scaleX": 1.01,  "scaleY": 1.1 }
  }
}
```

補充：
- 回紋環 X 軸 `scaleX(0.96)` 是寫死在 CSS（不在上面 JSON 內），Chou 指定環寬窄一點。
- 跑馬燈條（`banner`）與跑馬燈字（`tickertext`）分開調、互不牽動；贏分金額跟字一起調。
- 版面編輯可拖曳移動、拉右下角金圈等比縮放、滑桿微調位移與寬 X／高 Y
  （預設 XY 鎖定同步，有開關可分開拉伸）。編輯時鎖捲動、遊戲不轉、跑馬燈暫停切換方便對位。
- 調整值存 localStorage（絕對值、覆蓋預設不疊加）。換預設時務必換 key 版本並清舊 key，
  否則舊存值會與新預設雙倍位移。現行 key：
  - 版面 `jinhumiao-v2-layout-20261217h`、XY 鎖 `jinhumiao-v2-layout-xylock-20261217`
  - 跳舞速度 `jinhumiao-v2-dance-speed-20261217c`、轉輪速度 `jinhumiao-v2-spin-speed-20261217`
  - 環大小 `jinhumiao-v2-ring-scale-20261217d`、光暈 `jinhumiao-v2-halo-circles-20261217b`

## 6. 後端串接（slotlab/backend，Go，127.0.0.1:8080）

模式切換在右側面板最下面「模式」：本機模擬／後端模式。後端位址預設 `http://127.0.0.1:8080`（可改輸入框）。

### 6.1 連線流程（`connectBackend()`）
1. `POST /v1/dev/login` body `{player:"dev-proto"}` → 取 `token`（或 `access_token`），之後帶 `Authorization: Bearer <token>`。
2. `GET /v1/games` → 找 `game==="tgs032"`，取 `bet_options`、`decimals`。
3. `GET /v1/balance` → 餘額權威值（最小單位）。
4. `GET /v1/rounds/open` → 若有未完局，接續播放（`resumeRound()`）。
- 直接按 Spin 也會先自動連線。API timeout 8 秒（AbortController）。

### 6.2 開局（`spinBackend()`）
- `POST /v1/rounds` body `{request_id:<UUID>, game:"tgs032", mode:"normal", bet:<最小單位>}`；
  測試按鈕另帶 `pickem:["case", <代碼>]`。
- 網路逾時重送沿用同一 `request_id`（後端保證只扣一次）。
- `ROUND_IN_PROGRESS` 錯誤帶 `round_id` 時，改 `GET /v1/rounds/<id>` 接續未完局。
- FG 逐步形狀時用 `POST /v1/rounds/<id>/next` body `{step:<next_step>}` 逐段取。
- 錯誤碼對照表在 `ERR_MSG`（UNAUTHORIZED 會清連線狀態；演出後會再查一次 `/v1/balance` 對齊）。

### 6.3 回傳雙格式相容（FRONTEND_INTEGRATION 重點，解析器已寫好）
- **A) 核心 logs 形狀**：`{status, total_bet, total_win, multiplier（十進位字串）,
  logs:{"0":{state, stages, symbols[15 個字串 ID], multiplier, points,
  Detail:{wins, totalWin, totalBet}, extras[0]=wins 的 JSON 字串}, ...}}`
  ——一次回傳完整一局，FG 所有盤面都在 logs 內，數字鍵由小到大逐段播、不打 `/next`。
  盤面取 `symbols[3..11]`（15 格的中間 9 格）；備援 `Detail._.Reelstrip`（每軸五格、可見第 1–3 格）。
- **B) 外層 step payload**：`{total_win（最小單位）, balance, next_action,
  step:{core_state, payload:<同上單段 log>}}`——FG 逐步 `/next`。
- 單段 log 共用 `normalizeLog()`：
  - `status`／`state` 位元：`&1`＝贏分、`&32`＝FG（FG 有贏分為 33）。
  - `Detail.totalWin`＝該段乘倍前線獎合計（十進位字串），是 ×10 兩段贏分的第一段顯示值；
    缺席時退回 wins amount 加總。
  - `Detail.wins` 缺席時退 `extras[0]` 解析。`wins[].amount` 是主單位十進位字串，
    換算倍數除以主單位投注；`wins[].symbol` 首軸 Wild 時以該線第一個非 Wild 判定計獎圖。
  - FG 計獎圖從最後段 `Detail.wins[0].symbol` 取（信封開獎圖開場就知道）；
    逐步形狀開場未知時跑馬燈先停 en1、信封先飛問號的限制仍在（見 §8）。
  - 滿盤判定：`multiplier>=10`，或九格全在贏線上且 points 約為乘倍前 ≥9.5 倍。
- 金額單位：外層 `total_win`／`balance`／`bet` 是最小單位；核心 `total_bet`／`total_win`／
  `points`／`Detail.*` 是主單位十進位字串，用 `decimals` 換算（`decToMinor()`）。
- 右側面板「交接對照 · 最近一局 JSON」會顯示最近一局原始回應，方便對欄位；
  本機模擬的回應刻意做成與 `tgs032_samples.json` 同形狀（`mockRaw()`）。

### 6.4 pickem 測試代碼（dev 環境才有作用，各 5 個種子輪替）
後端模式按測試按鈕＝送 `pickem:["case",代碼]`；本機模擬模式按同一顆＝播固定盤面。

| 代碼 | 內容 |
|---|---|
| `FULL` | 滿盤 ×10 |
| `FG` | 免費遊戲 |
| `FULLS` | 九格同圖 |
| `MAX` | 九格全 Wild 2500x |
| `WILD` | Wild 連線 |
| `WILD1`–`WILD5` | 恰好 1–5 個 Wild 且都在贏線上（總贏分壓在 BIG WIN 門檻下，單看流星／眨眼／中獎節奏） |
| `WILDMISS` | 2 個 Wild 未中獎（播 wild_miss loop） |
| `FGLONG` | FG 五步 |
| `BIGWIN` | 25–35 倍 |
| `MEGAWIN` | 35–50 倍 |
| `SUPERWIN` | 50 倍起 |

例外：**「虛晃」按鈕是前端演出、後端模式停用**（`data-local-only`），不要送 pickem。
另有「全 WILD 靜止」暫時測試鈕（九格全 Wild 靜止無演出、按 Spin 回正常），
是當初給 Chou 看盤面用的，確認不需要後可移除。

## 7. 本機模擬機率警告（重要）

**本機模擬模式的機率是毛毛（前一位 AI）自編的，不是 Chou 的真實機率，不要拿去算 RTP。**
只有賠率照 h5 規格、FG 觸發約 1/107、假虛晃 1/70 是照交接文件；
其餘全是為了演出測試隨手定的權重（在 `mockRound()`／`mockFG()`／`CELL_W`）：

- 每格符號權重 `CELL_W`：Wild 5、H1 6、H2 9、H3 12、L1 20、L2 24、L3 24（九格獨立抽，非 reel strip）。
- FG 計獎圖權重：H1 1、H2 3、H3 7、L1 18、L2 32、L3 39。
- FG 填格數：6 格 20%、7 格 35%、8 格 30%、9 格 15%；填入格 15% 是 Wild。
- FG 步數：2 步 25%、3 步 35%、4 步 25%、5 步 15%。
- 測試按鈕是固定盤面（`WILD_COUNT_BOARDS`／`WILD_MISS_BOARD`／`BIGWIN_BOARDS` 等），每次按都一樣。
- 本機餘額是假錢（起始 100000 最小單位），投注選項也是本機自訂。

真實機率以 slotlab 後端為準；後端模式的贏分以回傳 `Detail.wins[].amount` 為準，不用前端 `PAY` 重算。

## 8. 已知未驗證／待辦

1. **真後端從未實連驗證**：之前頁面在 https 環境，瀏覽器擋 `http://127.0.0.1:8080`（mixed content），
   所以後端模式只用 FRONTEND_INTEGRATION 規格範例做過解析器單元測試（全過），
   沒連過真實 slotlab dev 後端。**接手第一件事**：本機起前端（§9）＋後端開著，
   後端模式按一輪新 pickem 代碼（尤其 WILD1–5／WILDMISS／BIGWIN／MEGAWIN／SUPERWIN）驗 round-trip，
   對照右側「最近一局 JSON」。
2. **CORS**：後端需允許 `http://localhost:5173` 來源，否則連線會失敗（前端錯誤訊息會提示查 CORS）。
3. **FG 計獎圖開場未知**：後端若是逐步 `/next` 形狀，轉場信封開獎圖與跑馬燈 en2/en3
   要等認出計獎圖才接上；核心 logs 形狀沒這問題（最後段 wins 直接帶）。
4. **急停狂按**：probe 驗過乾淨，Chou 實機狂按確認待回報。
5. **音效**：WebAudio 合成音（虛晃期待音等）只驗過程式邏輯，沒人實聽確認過音量／音色。
6. **版面編輯直接拖曳**：滑桿與複製參數驗過，直接拖曳未實拖驗證。
7. **「全 WILD 靜止」暫時鈕**：待 Chou 看完可移除（見 §6.4）。
8. **未引用素材 41 個**（§2）：要清先 grep＋實測。
9. 素材來源（§10）：部分圖集是 Chou 提供的素材包，授權範圍接手前跟 Chou 確認，
   尤其不要直接拿原參考遊戲的圖（當初規格明訂素材須用自己的）。

## 9. 啟動方式

解壓後在該資料夾起靜態伺服器（不要用 `file://` 直接開，fetch 與 localStorage 行為會不同）：

```bash
cd jin-hu-miao-v2-local
python3 -m http.server 5173
# 或：npx --yes serve . -l 5173
```

瀏覽器開 <http://localhost:5173/>。

- 本機模擬：預設模式，直接 Spin／按測試按鈕即可，不需要後端。
- 後端模式：先啟動 slotlab/backend（127.0.0.1:8080），
  右側面板「模式」→「後端模式」→ 確認位址 `http://127.0.0.1:8080` →「連線」（或直接 Spin 自動連）。
  前端在 http://localhost:5173、後端 http://127.0.0.1:8080，同為 http 不會有 mixed content 問題；
  後端 CORS 需允許 `http://localhost:5173`。

## 10. 素材來源

- Chou 提供的六包素材：`cny-slot-assets` 主素材包（依 HANDOFF 生成），
  其餘 `add_by_myself`、`tiger-happy_dancing`、`tiger-angry`、`Character`、`ticker` 為自選補充；
  HANDOFF 只當基礎參考。後續又補：`jackpot_sheets`（信封飛入／打開／tiger_watch 真透明序列圖）、
  `muse-ring`（回紋環）、`bigwin-pack`（大獎老虎圖／動畫＋wins.html 參考實作）、
  `numbers-v3`（兩側線號）、`bg_base_aligned`（背景）、`wild_miss_steady`、新 `tiger_angry`、
  `coin_3d`（現 `coin.webp`，已重新去背）、英文跑馬燈圖（ticker-en，含獎圖加大版 en2/en3）。
- 未使用：第一包 `reel_frame`、`char1`／`char2`、mp4 版動畫（webm 版信封／老虎無 alpha 通道，已改用序列圖）。
- 部分圖由原圖 lossless 轉 webp（如 `char3.webp`）；背景與跑馬燈 en 圖保留原圖 PNG 原尺寸。
- 原參考遊戲美術不直接擷取使用（規格明訂）；本包素材為上述素材包與生成圖。

## 11. 程式地圖（index.html 內主要函式）

| 區塊 | 位置（約） | 說明 |
|---|---|---|
| 規則與 mock engine | `PAY`／`LINES`／`evaluate()`／`mockRound()`／`mockFG()` | 賠付判定、本機模擬（機率自編，見 §7） |
| 狀態與急停 | `S`／`pressSkip()`／`wait()` | 全域狀態、加速演完、防重入 |
| Wild 動畫 | `startWildSymbolAnimations()`／`wildParticlesBlink()` | win/miss loop、流星＋眨眼 |
| 中獎呈現 | `showWins()`／`settleWin()` | 贏線、回紋環、兩段贏分 |
| 吉祥物 | `mascotDance()`／眨眼眼睛帶 | 待機／跳舞／結算 char3 |
| 大獎 | `bigWinShow()` | 階梯、count-up、coin 雨 |
| FG | `fgIntroShow()`／`fgFinale()` | 轉場格序、結算 ×10 砸落 |
| 虛晃 | `feintAnim()` | tiger_angry 到第 35 格 |
| 主流程 | `presentRound()`／`spinMock()` | 一局演出串接 |
| 後端 | `api()`／`normalizeLog()`／`normalizeCoreRound()`／`connectBackend()`／`spinBackend()`／`resumeRound()` | §6 全部 |
| 版面編輯 | `ED_DEFAULTS`／`ED_ITEMS`／editor 區 | §5 參數、拖曳縮放、複製 JSON |
| 跑馬燈 | `tickerBase()`／`tickerFG()`／`tickerAdvance()` | base 靜態輪流、FG en1→en2/en3 捲動 |

改版流程建議：小批修改 → 對照 §0 勿修壞清單逐項回歸（至少跑 WILD×3、WILD MISS、虛晃、FG、FULL、
BIG/MEGA/SUPER 各一輪）→ 交付附變更清單（改了哪些檔案／函式、關鍵數值改前→改後、刪了什麼）。
Chou 看不到雲端 diff 的經驗讓他很辛苦，本機接手後請維持附變更清單的習慣。
