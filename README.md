# 高爾夫 AB 測距

高爾夫球場 A/B 兩點測距、高低差、81 點地形剖面、地形阻擋判斷、個人球桿選桿建議與距離圈。

正式網址：<https://edc920.github.io/guanyinshan-golf/>

## 支援球場

可由地圖左上角切換球場，並會記住上次選擇的球場，也支援網址參數（`?course=guanyinshan`、`?course=cck`、`?course=shanhu`）；直接開啟主網址預設為觀音山。

| 球場 | 地址 | 內建高程 | 記分卡資料 |
|---|---|---|---|
| 觀音山高爾夫球場 | 高雄市大樹區三和路140號 | 內政部 2026 年版 20 m 裸地 DTM（`data/dtm-guanyinshan.json`） | 藍梯 18 洞，Par 72，7,030 碼 |
| 清泉崗高爾夫球場 | 臺中市清水區和睦路二段305號 | 內政部 2026 年版 20 m 裸地 DTM（`data/dtm-cck.json`） | 白梯 18 洞，Par 72，7,068 碼（公開資料無藍梯各洞碼數，採用白梯；來源：環球高爾夫、交通部觀光署） |
| 山湖觀高爾夫球場 | 屏東縣高樹鄉廣興村中正路190號 | 內政部 2026 年版 20 m 裸地 DTM（`data/dtm-shanhu.json`） | 藍梯 27 洞（翠林區 1–9、碧湖區 10–18、御苑區 19–27），標準桿合計 108，三區藍梯 3,512／3,508／3,503 碼（來源：環球高爾夫、GolfPass、交通部觀光署） |

## 地形高程資料與精度

- **球場及周邊**：採用[內政部地政司「2026年版全臺灣20公尺網格數值地形模型DTM資料」](https://data.gov.tw/dataset/178729)（內政部國土測繪中心空載光達測製之裸地高程，依**政府資料開放授權條款-第1版**使用）。資料以原生 TWD97 TM2 20 公尺網格儲存並採雙線性內插，排除樹冠與建築物高度，相較舊版 Copernicus DEM GLO-30 DSM（平均高估 +5.35 公尺、RMSE 7.81 公尺）顯著減少樹林造成的高低差誤差。
- **樹冠高度（僅供阻擋判斷選用）**：樹冠高度 = max(0, DSM − DTM)。DSM 為 Copernicus DEM GLO-30（約 30 公尺解析度的衛星表面模型，取自 AWS 公開資料 `copernicus-dem-30m`），在 DTM 的 TWD97 20 公尺網格點上以雙線性內插取樣後相減。小於 2 公尺視為雜訊歸零，上限 30 公尺，以 0.5 公尺為單位存成整數。觀音山 `data/canopy-guanyinshan.json`（112 × 95，約 27 KB，gzip 約 8 KB），清泉崗 `data/canopy-cck.json`（134 × 134，約 38 KB，gzip 約 5 KB），山湖觀 `data/canopy-shanhu.json`（73 × 140，約 23 KB），範圍與各自的 DTM 相同。此 DSM 年代較早，可能和現在的樹木狀況不同，30 公尺解析度也無法判斷單獨一棵樹，且可能包含建物；觀音山部分球道上 DSM 也比裸地高數公尺，因此只能當參考。資料來源：Copernicus DEM GLO-30 © DLR/Airbus，依 Copernicus 授權使用。
- **範圍以外備援**：若測距點超出球場 20 公尺 DTM 涵蓋範圍，自動改用 [Open-Meteo Elevation API](https://open-meteo.com/)（約 90 公尺解析度 Copernicus DEM GLO-90）。

## 功能設定

- **個人球桿選桿建議**（預設開啟，可關閉）：依建議出桿距離推薦最接近的球桿，並顯示上下一支球桿差距；球桿與平均飛行距離儲存在瀏覽器。
- **距離圈**（預設開啟，可關閉）：以 A 點為圓心畫出 50–250 碼（或改用個人球桿距離）的同心圓。
- **球場天氣與風向**（預設關閉，可於「功能設定」開啟）：來源為 Open-Meteo，關閉時不會發出天氣請求；僅供參考，永遠不計入建議出桿距離或選桿。
- **阻擋判斷含樹冠**（預設關閉，可於「功能設定」開啟，狀態儲存在瀏覽器）：開啟後，地形阻擋判斷的沿線障礙高度改為裸地 DTM 加樹冠高度，判斷規則不變（A 點離地 1.5 公尺連到 B 點地面，障礙高出視線超過 1 公尺才算阻擋）。地形本身擋住時仍顯示「中間有山／地形阻擋」；地形沒擋住、加上樹冠才擋住時顯示「樹冠阻擋」。A、B 端點及兩端各 30 公尺內不計樹冠。剖面圖以綠色疊上樹冠高度。高低差、建議出桿距離與選桿仍只用裸地 DTM，不受此開關影響；天氣與風力也維持不計入。

## 建議出桿距離

建議出桿距離 = 水平距離 + 高低差 × 比例。高低差為 B 點高度減 A 點高度；上坡使用上坡比例，下坡使用下坡比例。兩個比例預設皆為 1，可分別調整為 0.5–1.5，並會儲存在瀏覽器。手動坡度換算為高低差：水平距離 × 坡度 %。天氣與風力不計入。

### 公開資料調查

下表比例為每 1 碼高低差對應的調整碼數（或依原文換算）。

| 來源 | 上坡 | 下坡 | 條件 | 網址 |
|---|---|---|---|---|
| Golf Digest（引用 TrackMan） | 1 | 1 | 通用經驗法則；原文依高低差加減相同距離 | [連結](https://www.golfdigest.com/story/pebble-beach-uphill-downhill-shots-1-to-1-rule-golf-digest) |
| TrackMan University | 依落地角 | 1.75／1／高彈道未給數值 | 落地角 30° 為 1.75（以下坡說明），45° 為 1:1；60° 高彈道未口述數值；上坡損失略大於下坡增加 | [連結](https://www.youtube.com/watch?v=te24Dh26nck) |
| ゴルフ総研 | 1 | 1 | 短距離挖起桿可能不用修正；下坡扣減通常最多約 10 碼 | [連結](https://www.hm-golf.com/lesson/trouble_solve/uphill-downhill.htm) |
| Golf Surfer | 1 | 1 | 通用近似；較陡彈道影響較小，且高低差越大不一定線性 | [連結](https://www.golfsurfer.com/knowledge/elevation-effects-golf-ball-flight.html) |
| Free Golf Simulator | 1 | 1 | 通用經驗法則 | [連結](https://www.freegolfsimulator.com/guides/how-elevation-affects-golf-shots) |
| Golf Info Guide | 1 | 1 | 通用經驗法則 | [連結](https://golf-info-guide.com/quiz/golf-question-how-can-i-adjust-for-elevation-changes/) |
| Swingman Golf | 約 1 | 約 1 | 每升高 3 呎約加 1 碼，下降時約減相同距離 | [連結](https://www.swingman.golf/blogs/journal/how-to-read-slope-adjusted-yardage-and-when-to-ignore-it) |
| The Daily Fairway | 1 | 1 | 轉述 Golf Digest 與 TrackMan | [連結](https://thedailyfairway.com/tips/adjust-your-yardage-for-uphill-and-downhill-shots/) |
| Golfing for All | 1 | 1 | 另列每 15 呎換一支球桿；不換算成固定碼數 | [連結](https://golfingforeall.com/glossary/elevation-change/) |
| BirdiLens | 約 1 | 約 1 | 每 15 呎高低差約改變 5 碼，未分上下坡 | [連結](https://birdilens.com/blogs/news/how-slope-affects-golf-distance) |
| CaddieHQ | 1 | 2/3（約 0.67） | 另提供下坡減一半的簡算；另篇建議長鐵桿、混合桿下坡 0.8 | [連結](https://www.caddiehq.com/resources/how-to-calculate-elevation-change-in-golf) |
| Blue Tees Golf | 約 1 | 約 0.71–1 | 下降 7 碼時減 5–7 碼，較接近較小值；稱短鐵桿與挖起桿受上坡影響較大 | [連結](https://blueteesgolf.com/blogs/news/how-much-distance-do-you-lose-on-uphill-and-downhill-shots-in-golf) |
| あらチャン（note 教練） | 約 1 | 約 0.5–1 | 上坡：一號木 0.5、7 號鐵 1、PW 1.5；下坡：一號木 0.3–0.5、7 號鐵 0.7–1、PW 1–1.5 | [連結](https://note.com/aratani/n/n4cefc8afcd44) |
| Myゴルフダイジェスト（鳥海博文） | 1–1.5 | 0.5–1 | 10 碼高低差：上坡 PW +10、6 號鐵 +15；下坡 PW −5、6 號鐵 −10；低彈道影響較大 | [連結](https://my-golfdigest.jp/lesson/p1726/) |
| みんなのゴルフダイジェスト | 僅球桿數 | 僅球桿數 | 上坡 10 碼加 1.5–2 支；下坡 10 碼減 1 支、20 碼減 2 支；低 loft 球桿影響較大 | [連結](https://www.golfdigest-minna.jp/_ct/17363896) |
| ゴルプラ比較 | 約 0.73（換算） | 約 0.73（換算） | 原文：高低差（公尺）× 0.8 ＝ 調整碼數；10 公尺換算為約 8 碼 ÷ 10.94 碼 | [連結](https://golf-plat.com/blog/golf-elevation-distance-guide) |
| 新浪體育（中文） | 每高 10 碼加大一號球桿 | 未提及 | 只給球桿數 | [連結](http://sports.sina.com.cn/golf/instruction/2016-02-15/doc-ifxpmpqt1226623.shtml) |
| DNA of Sports | 每 15 呎一支球桿 | 每 15 呎一支球桿 | 未給每支球桿的固定碼數 | [連結](https://www.dnaofsports.com/golf/how-to-hit-uphill-and-downhill-golf-shots/) |
| Probable Golf（彈道模擬） | 模擬約 1.05（換算） | 模擬約 0.75–1（換算） | 6 號鐵：上坡 20 碼，飛行距離少 21 碼；下坡 20 碼，多 18 碼。一號木下坡 20 碼多 15 碼，下坡 40 碼多 30–40 碼 | [連結](https://probablegolfinstruction.com/golf-elevation-altitude.html) |
| Garmin（台灣範例） | 範例約 0.5（換算） | 未公布比例 | 直線距離 106 碼、上坡 12 呎，建議 108 碼；單一範例且另考量氣壓，不能視為固定比例 | [連結](https://www.garmin.com/zh-TW/blog/golf/golf-rangefinder-faq/) |
| Bushnell | 未公布 | 未公布 | 專利 Slope 演算法，手冊搜尋摘要提到內部演算法採用平均球桿使用與彈道 | [連結](https://www.bushnellgolf.com/products/pro-x3) |
| Precision Pro | 未公布 | 未公布 | MYSLOPE 綜合天氣、坡度與個人球路資料 | [連結](https://mygolfspy.com/news-opinion/precision-pro-r1-the-deep-data-driven-myslope-algorithm/) |
| Nikon COOLSHOT | 未公布 | 未公布 | 顯示坡度修正距離，未找到公開公式 | [連結](https://www.nikon.com/company/news/2021/0805_coolshot_proii_01/) |
| Arccos | 未公布 | 未公布 | Plays Like 納入高低差，未找到公開比例 | [連結](https://www.arccosgolf.com/blogs/community/arccos-caddie-faqs) |
| 18Birdies | 未公布 | 未公布 | 依高低差等條件計算，未找到公開比例 | [連結](https://help.18birdies.com/article/645-plays-like) |

CaddieHQ 長鐵桿下坡 0.8 的來源：[How to Calculate a Downhill Golf Shot](https://www.caddiehq.com/resources/how-to-calculate-downhill-golf-shot)。Bushnell 手冊：[Bushnell Pro X3](https://www.manualslib.com/guide/3098883/bushnell-golf-pro-x3-laser-rangefinder-manual.html)。

在有提供一般比例或範圍的來源中，上坡最常見的是 1（12 個來源）；下坡最常見的單一數值也是 1（9 個來源）。另有數個來源建議下坡調整較小，但數值不一致（0.5、2/3 或範圍）。多個來源指出調整量取決於落地角與球桿。這是有限的公開文章調查，並非實際擊球大數據；部分文章互相引用，測距儀與球員資料平台多未公開其演算法。Voice Caddie 也未找到公開的固定比例。

## 選桿建議與距離圈

兩個功能都可以在下方「選桿建議與距離圈」區塊開關，預設皆為開啟，開關狀態會儲存在瀏覽器。

- 個人球桿選桿建議：設定 A、B 兩點並取得高度後，依目前的「建議出桿距離」（水平距離＋高低差 × 比例）顯示最接近的球桿，以及較長的上一支、較短的下一支，並說明建議距離比該球桿長或短幾碼。兩支同樣接近時選較長的一支。可在同一區塊新增、刪除、修改球桿名稱與平均飛行距離（碼），設定儲存在瀏覽器。預設球桿組為常見業餘距離，請自行修改：一號木桿 220、三號木桿 200、五號木桿 185、混合桿 175、五號鐵 160、六號鐵 150、七號鐵 140、八號鐵 130、九號鐵 120、劈起桿 105、挖起桿 90、沙坑桿 75、高拋挖起桿 60（碼）。
- 距離圈：以 A 點為圓心畫出 50、100、150、200、250 碼的同心距離圈，每圈附小標籤。A 點經點地圖、拖曳或定位移動時會即時更新；圓圈與標籤不會攔截點地圖的操作。可選擇「距離圈改用我的球桿距離」，改以球桿清單的距離畫圈並標示球桿名稱。

天氣與風力僅供參考，不計入建議出桿距離，也不計入選桿建議。

## 天氣與風

球場天氣預報來自 [Open-Meteo](https://open-meteo.com/)。天氣與風力僅供參考，不計入建議出桿距離。
