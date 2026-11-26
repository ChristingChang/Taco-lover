# 🌮 ¡Buen Provecho! — 墨西哥料理西班牙文練習

用 25 道經典墨西哥料理學西班牙文：先看圖鑑，再練發音，最後到墨西哥的五家店實戰點餐，練到全部記住為止。

**👉 線上試玩：<https://christingchang.github.io/Taco-lover/>**

> 手機建議用 Safari / Chrome「加入主畫面」，用起來就像一般 app。

## 功能

### 📖 料理圖鑑
- 25 道料理，分成塔可、主菜、早餐、小吃、甜點和飲料
- 每道菜都有中文、西班牙文、插圖、產地、特色介紹和參考價格
- 可以用正常速度或慢速聽發音，音節會拆開，重音以粉紅色標示
- 附上台灣人常唸錯的地方（例如 *jamaica* 的 j 唸 h、*quesadilla* 的 ll 唸 y）

### 🗣️ 發音練習
- 每回合 8 道菜，會優先出還不熟的
- 4 種題型：聽音辨菜、看中文選西文、跟讀後自我評分、聽音拼字
- 每道菜有 5 格熟練度，到 4 格就算「記住了」

### 🍽️ 實戰點餐
拿著任務卡，依序挑戰五家店：

| 關卡 | 店家 | 地點 |
| --- | --- | --- |
| 1 | Taquería La Esquina 街角塔可店 | 墨西哥城 · 晚上十點 |
| 2 | Mercado de Coyoacán 科悠阿坎市場早餐 | 墨西哥城 · 早上八點 |
| 3 | Puestos del Zócalo 憲法廣場小吃攤 | 墨西哥城 · 傍晚 |
| 4 | Fonda Doña Lupe 露佩阿姨家庭食堂 | 普埃布拉 · 中午 |
| 5 | Restaurante La Guelaguetza 瓦哈卡傳統餐廳 | 瓦哈卡 · 晚上 |

- 服務生會用西班牙文問你幾位、要喝什麼、要吃什麼、要不要辣醬，你要在時間內選對答案
- 🌶️ 辣椒代表服務生的耐心：答錯或超時就少一根，三根用完會被請出去
- 招牌菜可能賣完，這時要改點備案；結帳金額只用語音念出來
- 連續答對可以累積 combo，集到星星就能解鎖下一家店
- 越後面的店，任務卡越少直接寫菜名，例如只寫「頂端插鳳梨的紅色烤肉」

### 🛂 我的護照
- 記住的料理會變成彩色貼紙
- 記錄連續練習天數、披索和成就

## 收錄料理

| 西班牙文 | 中文 | 西班牙文 | 中文 |
| --- | --- | --- | --- |
| Tacos al pastor | 鳳梨烤肉塔可 | Elote | 墨式烤玉米 |
| Tacos de carnitas | 慢燉豬肉塔可 | Esquites | 杯裝玉米粒 |
| Tacos de birria | 紅燉肉沾湯塔可 | Guacamole | 酪梨醬 |
| Barbacoa | 坑烤羊肉 | Sopes | 厚邊玉米餅 |
| Quesadilla | 起司薄餅 | Tlayuda | 瓦哈卡大薄餅 |
| Enchiladas | 辣醬捲餅 | Cochinita pibil | 猶加敦慢烤豬 |
| Tamales | 玉米粽 | Torta | 墨西哥三明治 |
| Pozole | 大玉米肉湯 | Churros | 吉拿棒 |
| Mole poblano | 普埃布拉巧克力醬雞 | Flan | 焦糖布丁 |
| Chiles en nogada | 核桃醬鑲辣椒 | Agua de jamaica | 洛神花冰飲 |
| Chilaquiles | 辣醬玉米脆片 | Horchata | 肉桂米漿 |
| Huevos rancheros | 牧場風煎蛋 | Café de olla | 陶鍋肉桂咖啡 |
| | | Michelada | 辣味啤酒 |

## 使用須知

- **發音**：用的是裝置內建的語音。如果聽起來不像西班牙文，可以到系統設定加裝「Español (México)」語音。
- **沒有錄音評分**：發音練習的方式是聽標準音、跟著唸，再自己評分。
- **進度**：存在目前瀏覽器的 localStorage。換裝置或清除瀏覽資料後，進度會從頭開始。
- **圖片**：都是手繪風插圖，不是實景照片。

## 在本機執行

整個 app 只有一個檔案 `index.html`，不需要安裝任何東西：

```bash
git clone https://github.com/ChristingChang/Taco-lover.git
cd Taco-lover
python3 -m http.server 8080   # 打開 http://localhost:8080
```

也可以直接用瀏覽器打開 `index.html`。

## 部署

這個 repo 已經開啟 GitHub Pages（從 `main` 分支的根目錄部署）。改好 `index.html` 並 push 到 `main` 之後，大約一分鐘網站就會更新。

---

¡Buen provecho! 祝你吃得開心、學得開心 🇲🇽
