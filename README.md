# 寶可夢待機圖鑑（Pokémon Standby）

充電待機時全螢幕輪播寶可夢官方立繪 ＋ 中／英／日名稱 ＋ 屬性的網頁。

## 資料夾
```
pokemon-standby/
├── public/              ← 部署到 GitHub Pages 的內容（上傳這裡面的東西到 repo 根目錄）
│   ├── index.html       待機頁面
│   └── pokemon.json     1025 隻（第一～九世代）中/英/日名稱 + 屬性
└── scripts/
    ├── build_pokemon.py 第1~7代：從 fanzeyi/pokemon.json 產生、中文簡轉繁(台灣)
    └── fetch_gen89.py   第8~9代：從 PokéAPI 補抓(官方繁中/片假名/屬性)並合併
```

## 功能
大時鐘＋日期、官方立繪輪播、圖鑑編號、中文（官方繁中）／英文／日文名稱、屬性色塊、日文名發音、**世代篩選（第一～九代）**、**屬性篩選（18 屬性）**（兩者可疊加）、洗牌、保持螢幕恆亮、每次打開隨機開始。

## 圖片來源
前端依圖鑑編號組官方立繪網址（PokéAPI sprites，經 jsDelivr CDN）：
`https://cdn.jsdelivr.net/gh/PokeAPI/sprites@master/sprites/pokemon/other/official-artwork/<id>.png`
圖片走遠端 CDN 不打包進 repo（GitHub Pages 可正常載入遠端圖）。

## 部署（GitHub Pages）
把 `public/` 裡的 `index.html` 與 `pokemon.json` 上傳到 repo 根目錄，Settings → Pages → Branch `main` / root。
網址：`https://<帳號>.github.io/<repo>/`

## 資料來源與備註
- 名稱／屬性（第1~7代）：**fanzeyi/pokemon.json**（中文原為簡體，已用 OpenCC 轉台灣繁體）。
- 名稱／屬性（第8~9代）：**PokéAPI**（直接取官方繁中 zh-hant 與片假名）。
- 立繪：**PokéAPI/sprites**（官方 artwork）。
- 目前涵蓋第一～九世代共 1025 隻。
- 原需求來源 52poke（神奇寶貝百科）無穩定資料 API、圖片不便外連，故改用上述等效之官方公開來源。
