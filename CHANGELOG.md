# 🌙 MeridiMoon CHANGELOG

## v1.0.2 — 2027-01-01
- 追加：トップページの「つながり」に ☀️ MeridiSun への入口（Added a link to ☀️ MeridiSun）

## v1.0.1 — 2026-12-29
- 追加：ブラウザのタブに 🌙 のファビコン（Added a 🌙 favicon to the browser tab）

## v1.0.0 — 2026-12-24（初公開・クリスマス・イブ＝2026年いちばん近い満月の日）
### 🧩 全体
- 追加：7つの場面を上のタブで切りかえる1ページ（moon/index.html・約202KB）。開いた場面だけ読みこむので、スマホでも軽い
- 追加：URL の # で場面を直接開ける（#tonight #calendar #phases #size #eclipse #journey #tides）
- 追加：トップページ（Just Moon.・7枚のカード・⭐ Stars／☁️ Skies／🌊 Depths へのつながり・No Ads. No Subscriptions. Just Moon.・実体験を基に AIさんと…）
- 月の表面は全場面で共通の手描き（つながった海・小さなクレーター約4,000個・ティコの光条）。外の地図データは読みこまない
- フラッシュなし・🪶 Lite（スマホ用の軽い版）・ボタン48px以上・🌐 日本語／English
- 見つけてもらう工夫：題名・説明文（日123字／英153字）・canonical・og（og:image 1200×630）・JSON-LD（無料のアプリ）

### 🌙 今夜の月
- 月齢・光っている割合・次の満月／新月まで（Meeus の式。国立天文台と一致）
- 呼び名は旧暦の日にち（新月の日＝1日目）で決める（月齢で決めるとずれるため）

### 🗓 月齢カレンダー
- 1か月の形と呼び名、月ごとの満月の名前（北アメリカの言い伝えなどが元と「言われる」）、ブルームーン

### 🔄 満ち欠けのしくみ
- 上から見た図と地球から見た形をならべて回す・地球照・29.5日（満ち欠け）と27.3日（ひと回り）のちがい

### 🔭 大きな満月・小さな満月
- 2026年：いちばん近い満月 12/24 10:28（約35万7千km・33′29″）、いちばん遠い満月 5/31 17:45（約40万6千km・29′25″）。直径約14%・面積約30% 大きい
- 2027年：いちばん近い満月 1/22 21:17（約35万8千km・33′24″）、いちばん遠い満月 7/19（時刻は計算の目安）。面積約29%
- 年は自動で切りかわる＋🗓 ボタン。「スーパームーン」は正式な言葉ではないことも

### 🌑 月食・☀️ 日食
- 半影 → 部分 → 皆既の赤い月（夕焼けと同じ理由）・🌋 空気のちりのつまみ・皆既日食と金環日食
- ⚠️ 日食を見るときの安全の注意
- 日本で見られる日食・月食 11件（2028/7/7 部分月食〜2035/9/2 皆既日食。2027年はなし）＋ 🌍 世界の大きな日食 4件（2027/2/6 金環・2027/8/2 皆既・2028/1/26 金環・2028/7/22 皆既）

### 🎬 しずかの海への旅
- 地球から約38万km、アポロ11号が降りた しずかの海（1969/7/20）へ。月の顔は本物の海の位置、降りるところは真上から見下ろしてつなぐ
- WebGL の月面と地球（大陸の手描き海岸線・雲・海の光・街明かり）。WebGL が使えないときは自動で軽い描き方に
- 🌍「地球は青かった」＝地球の出モード（1968/12/24 アポロ8号）

### 🌊 潮の満ち引き
- ふくらんだ海と、自転で動く日本。1日の見方（満潮・干潮が1日に2回・毎日約50分おそく）と1か月の見方（大潮・小潮）
- 太陽の潮を起こす力は月の約0.46倍

### 数字の出どころ（2026-12-21〜22 にネットで確認）
- 満月・新月・近い／遠い満月・日本で見られる日食月食：国立天文台
- 月の半径 約1,737km・近地点／遠地点・アポロ11号・地球の出・世界の日食：NASA（Moon Fact Sheet・NSSDC）・USGS・ブリタニカ
- 潮：気象庁・NOAA
- 「目安」：2027/7/19 の時刻、満月の名前の由来（「言われる」）

---

## v1.0.0 — 2026-12-24 (first release · Christmas Eve, the night of 2026’s nearest full moon)
- 🧩 One page with 7 scenes in tabs; only the open scene is loaded. Direct links with #tonight #calendar #phases #size #eclipse #journey #tides
- 🌙 **Tonight**: moon age, how much is lit, days to the next full and new moon (Meeus; matches NAOJ). Japanese names follow the lunar-calendar day
- 🗓 **Calendar**: a month of phases, Japanese names, full-moon names and blue moons
- 🔄 **Phases**: view from above next to the view from Earth, earthshine, 29.5 vs 27.3 days
- 🔭 **Big & small**: nearest and farthest full moons for 2026 and 2027 (~14% wider, ~30% more area); switches year automatically
- 🌑 **Eclipses**: penumbral → partial → total red Moon, a dust slider, total and annular solar eclipses, safety tips, 11 eclipses seen from Japan and 4 major ones worldwide
- 🎬 **Journey**: fly to Apollo 11’s Sea of Tranquility; WebGL Moon and Earth; 🌍 Earthrise mode
- 🌊 **Tides**: the bulging oceans as Japan turns; daily and monthly views (spring and neap tides)
- Hand-drawn lunar surface (no external map data) · no flashing · 🪶 Lite · 48 px buttons · 日本語 / English
