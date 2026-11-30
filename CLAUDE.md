# 咪咪 & 家田蒙特梭利幼兒園 — 專案說明

## 專案結構

```
mimicasa-website/
├── index.html          ← 首頁（已從 /zh/ 遷移至根目錄，無英文版）
├── about.html           關於我們
├── philosophy.html       辦學理念
├── campus.html          校園環境
├── faq.html             常見問答（獨立頁，首頁同步顯示精簡版）
├── 404.html
├── zh/                 ← 舊網址 stub 轉址頁（index/about/philosophy/campus.html），保留供舊連結／SEO 銜接，不再維護內容
├── assets/
│   ├── images/          網站圖片（JPG/PNG/SVG）
│   ├── fonts/           自架字體（GenYoMin2TW、DFPLiShu 隸書體）
│   ├── css/
│   │   └── style.css    所有頁面共用
│   └── js/
│       ├── main.js      所有頁面共用
│       └── lqip.js      圖片低解析度佔位載入
├── contents/            ← 參考素材（師資陣容、標準字、維護文件等），不被網站引用
├── docs/
│   ├── tokens.json      Figma Variables 同步輸出
│   └── SKILL-CC.md      Claude Code 開發交接文件
├── tools/
│   ├── gen-logo-font.sh
│   └── gen-lqip.sh
├── CNAME
├── sitemap.xml
└── CLAUDE.md
```

> 注意：favicon.ico / favicon.svg / og-image.jpg / robots.txt / README.md 目前實際未建立，上線前待補。

**網址規則**
```
全站無副檔名（extensionless）：/about、/philosophy、/campus、/faq
GitHub Pages 會自動對應到同名 .html 檔案
canonical 與 sitemap.xml 一律使用無副檔名網址
```

**圖片規範**
```
照片         JPG，品質 80–90，1x
Logo / icon  SVG
去背素材      PNG
og-image     JPG，品質 90，1200x630px
命名規則      全部小寫 kebab-case：hero-bg.jpg、philosophy-classroom.jpg
```

**圖片來源**
```
所有圖片已放在 assets/images/，直接引用本地路徑。
路徑寫法：assets/images/檔名.jpg（根目錄頁面直接引用，無需 ../）
不使用 Figma MCP URL。
檔案命名全部小寫，HTML 引用大小寫必須完全一致。
```

---

## 品牌調性

**定位**：精品幼兒園、國際學校、高端早教品牌
**目標用戶**：30 歲左右都市雙薪家庭，重視美感與品質

**視覺方向**
```
參考座標    精品嬰兒用品品牌、北歐系幼兒雜誌、高端早教機構官網
避免        傳統幼稚園的彩色可愛風格、過多圓角、卡通元素
```

**設計原則**
```
大量留白    呼吸感強，不堆砌資訊
色彩克制    主色綠只用在 CTA 和重點，不大面積塗色
字體輕盈    細字重為主，標題用有質感的明體
圖片優先    大圖、佔版面、真實校園照片
互動細膩    動畫 subtle，過渡時間 200–300ms
```

**文案語氣（中文）**
```
不用         快樂、可愛、寶貝、萌
使用         成長、探索、啟發、尊重、美感、國際視野
```

**文案語氣（英文）**
```
Avoid        cute, fun, adorable, cozy, playful
Use          growth, exploration, inspire, respect, aesthetics, global perspective
Tone         calm, confident, editorial — like a premium lifestyle brand, not a daycare
```

---

## 專案概覽

- **專案名稱**：mimicasa-website
- **品牌名稱**：咪咪 & 家田蒙特梭利幼兒園
- **技術棧**：Vanilla HTML / CSS / JavaScript，無任何框架
- **部署**：GitHub Pages（自訂網域 mimicasa.org，已綁定 HTTPS）
- **語言版本**：僅中文版，已確認不需要英文版
- **外部依賴**：
  - Google Fonts（Noto Serif TC、Noto Sans TC）+ 自架字體（GenYoMin2TW、DFPLiShu 隸書體）
  - Google Apps Script（表單資料寫入 Google Sheet + 寄送通知信，咪咪/家田各一組獨立部署）
  - Google Maps Embed API（校區地圖 iframe）
  - GA4（Measurement ID: G-77L0DV3L8Y）

---

## 網站架構

單層 IA（無子目錄），全站 extensionless 網址。

```
/              首頁（Landing Page）
/about         關於我們
/philosophy    辦學理念
/campus        校園環境
/faq           常見問答
```

無語言切換（僅中文版）。`/zh/*.html` 為舊網址保留的轉址 stub，不出現在導覽中。

---

## 設計系統

### 色彩（直接從 Figma Variables 同步）

**Semantic 層（開發使用這層）**
```
color/text/primary           #292929
color/text/secondary         #525252
color/text/muted             #bdbdbd
color/text/accent            #857765   卡片標題
color/text/inverse-primary   #ffffff
color/text/inverse-secondary #bdbdbd
color/text/inverse-tertiary  #989898
color/text/inverse-accent    #e0cfb9   footer 校區名稱

color/bg/default             #ffffff
color/bg/section             #fdfcf9
color/bg/dark                #232d11   footer / navbar scroll
color/bg/overlay             #29292980 modal 遮罩

color/border/default         #dcdcdc
color/border/brand           #59702f
color/border/accent          #857765
color/border/secondary       #989898

color/action/primary/bg              #59702f
color/action/primary/bg-hover        #40521f
color/action/primary/label           #ffffff
color/action/link/label/dark/default  #525252
color/action/link/label/dark/hover    #292929
color/action/link/label/light/default #ffffff
color/action/link/label/light/hover   #59702f
color/action/nav-link/default         #ffffff   hover 用 CSS opacity:0.7
```

### 字體系統（直接從 Figma Variables 同步）

**中文版（ZH）**

| Style | 桌機 | 平板 | 手機 |
|-------|------|------|------|
| logo-nav | DFPLiShuW5-B5 400，24px | 20px | 18px |
| logo-page | DFPLiShuW5-B5 400，32px | 28px | 24px |
| h1 | Noto Serif TC 600，60px | 44px | 32px |
| h2 | Noto Serif TC 600，48px | 36px | 28px |
| h3 | Noto Serif TC 600，30px | 24px | 22px |
| h4 | Noto Serif TC 600，24px | 20px | 18px |
| body | Noto Sans TC 400，18px | 17px | 16px |
| body-small | Noto Sans TC 400，15px | 14px | 13px |
| label | Noto Sans TC 500，16px | 15px | 14px |

line-height：logo 100%，h1–h4 120%，body 以下 150%

**英文版（EN）**

| Style | 桌機 | 平板 | 手機 |
|-------|------|------|------|
| logo-nav | Cormorant Garamond 300，13px | 11px | 10px |
| logo-page | Cormorant Garamond 300，16px | 14px | 13px |
| h1 | Cormorant Garamond 400，72px | 52px | 36px |
| h2 | Cormorant Garamond 400，60px | 44px | 32px |
| h3 | Cormorant Garamond 600，36px | 28px | 24px |
| h4 | Cormorant Garamond 600，28px | 22px | 20px |
| body | DM Sans 400，16px | 16px | 15px |
| body-small | DM Sans 300，14px | 13px | 13px |
| label | DM Sans 500，16px | 15px | 14px |

**CSS 實作用 clamp()**
```css
.text-zh-h1 { font-size: clamp(32px, 4.2vw, 60px); }
.text-zh-h2 { font-size: clamp(28px, 3.3vw, 48px); }
.text-zh-h3 { font-size: clamp(22px, 2.1vw, 30px); }
.text-zh-h4 { font-size: clamp(18px, 1.7vw, 24px); }
.text-en-h1 { font-size: clamp(36px, 5vw, 72px); }
.text-en-h2 { font-size: clamp(32px, 4.2vw, 60px); }
```

### 斷點
```
phone    0px      預設（mobile first）
tablet   768px    @media (min-width: 768px)
desktop  1280px   @media (min-width: 1280px)
```

**Content max-width**
```
max-width: 1200px
margin: 0 auto
```

**桌機 padding-x（clamp 動態調整）**
```css
@media (min-width: 1280px) {
  .container {
    padding-left:  clamp(80px, 8.33vw, 120px);
    padding-right: clamp(80px, 8.33vw, 120px);
  }
}
```

```
1280px 螢幕   padding ≈ 80px    內容寬度 1120px
1440px 螢幕   padding = 120px   內容寬度 1200px（設計稿理想值）
1920px 螢幕   padding = 120px   上限，不超過
```

### Spacing（從 Figma Variables 同步）
```
size/spacing/inset/xs    4px
size/spacing/inset/sm    8px
size/spacing/inset/md    12px
size/spacing/inset/lg    16px
size/spacing/inset/xl    24px

size/spacing/stack/xs    4px
size/spacing/stack/sm    8px
size/spacing/stack/md    12px
size/spacing/stack/lg    16px
size/spacing/stack/2xl   24px
size/spacing/stack/3xl   48px
size/spacing/stack/4xl   64px

size/spacing/layout/md   40px
size/spacing/layout/xl   80px
size/spacing/layout/2xl  120px
```

### Radius（從 Figma Variables 同步）
```
size/radius/xs    4px
size/radius/sm    8px
size/radius/lg    16px
size/radius/pill  1000px
```

---

## 開發方式

**Mobile First**
```
網站主場景為手機，採用 mobile first 開發方式。
先完成手機版，再用 media query 擴展到桌機。

手機版    375px    主要開發目標，精確還原 mobile mockup
平板版    768px    media query 擴展
桌機版    1024px+  media query 擴展，依照 desktop wireframe 排版
```

**Grid System**
```
桌機（1280px+）
  Columns   6
  Margin    clamp(80px, 8.33vw, 120px)
  Gutter    size/spacing/inline/2xl   24px

平板（768px）
  Columns   4
  Margin    size/spacing/layout/sm    24px
  Gutter    size/spacing/inline/lg    16px

手機（375px）
  Columns   4
  Margin    size/spacing/layout/xs    20px
  Gutter    size/spacing/inline/md    12px
```

**Section Padding-Y**
```
手機    48px   size/spacing/stack/3xl
平板    64px   size/spacing/stack/4xl
桌機    80px   size/spacing/layout/xl
```


```
請依照以下方式開發，採用 mobile first：

設計稿參考：
- Mobile：[Figma 連結或截圖]（主要開發目標，請精確還原）
- Desktop：[Wireframe 截圖]（只需要符合排版結構，樣式沿用 mobile）

開發順序：
1. 先完成手機版（375px）
2. 再用 media query 擴展到桌機（≥1024px）

桌機版規則：
- padding-x 改為 size/spacing/layout/2xl（120px）
- 字級改用 tokens.json 的 desktop 數值
- 單欄改多欄依照 wireframe

其他規格請參考 CLAUDE.md 和 tokens.json。
```

**桌機版排版規則（≥1024px）**
```
單欄 → 雙欄或三欄
字級  使用 tokens.json 的 desktop 數值
padding-x  使用 size/spacing/layout/2xl（120px）

具體 Section：
  理念區塊    手機上下排列 → 桌機左右排列
  Features   手機 1 欄 → 桌機 3 欄
  Location   手機上下排列 → 桌機左右排列
  Footer     手機 1 欄 → 桌機 3 欄
```

**圖片顯示規則**
```
Hero 背景圖
  三個裝置使用不同圖片，用 <picture> 元素實作

  <picture>
    <source media="(max-width: 767px)"  srcset="../assets/images/hero-mobile.jpg">
    <source media="(max-width: 1023px)" srcset="../assets/images/hero-tablet.jpg">
    <img src="../assets/images/hero-desktop.jpg" alt="校園環境">
  </picture>

  object-position 設定：
    桌機    object-position: center
    平板    object-position: 80% center（保留右側人物臉部）
    手機    object-position: center top（保留上方人物）

理念區塊圖片
  手機    上下排列，圖片在上
          width: 100%，height: auto，完整顯示不裁切
  桌機    左右排列，圖片在左
          固定高度，object-fit: cover
```

---



```
1. Navbar          固定置頂，Smart Navbar 捲動行為
2. Hero            全幅背景圖
3. Philosophy      教育理念
4. Features        特色與優勢（6 宮格卡片）
5. Map             我們的位置
6. CTA Banner      預約參觀
7. Footer
```

---

## 主要功能規格

### Navbar

**尺寸**
```
padding-y    size/spacing/inset/lg    16px
padding-x    size/spacing/layout/2xl  120px
實際高度      約 132px（內容撐開）
```

**連結**
```
關於我們  →  /about
辦學理念  →  /philosophy
校園環境  →  /campus
常見問答  →  /faq
預約參觀  →  開啟 Modal（綠色按鈕）
```

**Wordmark + Brandmark**：點擊前往首頁（`/`）

**捲動行為（Smart Navbar）**
```
scrollY = 0（頁面頂端）
  背景：透明
  版型：兩欄 Grid — Wordmark | 導覽連結 + CTA
  Wordmark 顯示

往下捲動
  Navbar 收起 — transform: translateY(-100%)，transition: 0.3s ease

往上捲動（scrollY > 0）
  Navbar 展開
  背景：color/bg/dark（#232d11）
  版型：兩欄 Grid — Wordmark | 導覽連結 + CTA
```

```js
let lastScrollY = 0;
window.addEventListener('scroll', () => {
  const currentScrollY = window.scrollY;
  if (currentScrollY === 0) {
    navbar.classList.remove('has-bg');
    navbar.classList.add('visible');
  } else if (currentScrollY < lastScrollY) {
    navbar.classList.add('visible', 'has-bg');
  } else {
    navbar.classList.remove('visible');
  }
  lastScrollY = currentScrollY;
});
```

**Nav link 互動**
```
default    color/action/nav-link/default（白色）
hover      CSS opacity: 0.7
active     白色底線 1px，標示當前頁面
```

**≤1024px**：Nav-right 隱藏，顯示漢堡按鈕，全螢幕 Drawer

---

### Hero Section

```
全幅背景圖 + 深色 overlay（rgba(0,0,0,0.35)）
左側大標題：「這裡是孩子白天的家」
右對齊副標：「孩子成長的秘密花園」
CTA 按鈕置底置中：「立即預約參觀」→ 點擊開啟報名參觀 Modal

高度：
  height: 100vh;   /* fallback */
  height: 100svh;  /* 現代瀏覽器，避免手機網址列跳動 */
```

---

### Features 卡片互動規格

每張卡片點擊後跳到 `/philosophy` 對應的 section（anchor link）。

**視覺**
```
箭頭 →   靜止狀態顯示在標題右側，color/text/muted
整張卡片可點擊，cursor: pointer
```

**互動狀態（三個裝置統一）**
```css
.card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover {
  transform: scale(1.02);
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
}
.card:active {
  transform: scale(0.97);
  box-shadow: none;
}
```

---

### 常見問答（FAQ）

**實際架構**：獨立頁 `/faq`（全部 6 題），首頁 `/#faq` 同步顯示精簡版（前 3 題），兩處都用 Accordion 呈現。

```
/faq（完整頁）
  6 題全部列出，Accordion 預設收合，id 為 q1–q6，供外部 anchor 連結（如 /faq#q3）

首頁 FAQ section（#faq）
  僅顯示前 3 題精簡版（home-faq-panel-1~3）
  每題 Accordion 展開後，內文下方有「查看完整資訊」連結 → /faq#q[N]
  目的：不打斷首頁 conversion flow（hero－理念－特色－FAQ摘要－地理位置－CTA），
       讓使用者在首頁初步解惑，有需要再點進完整頁
```

**內容（6 題）**

Q1　蒙氏教育的孩子銜接小學會適應困難嗎？為什麼？
A：
1. 在「心性上」——蒙氏教育著重培養孩子內在核心實力，如獨立自主、負責尊重、紀律自律、問題解決、秩序感，孩子已奠定良好品德基礎。進入小學後心性能很快融入新環境的人文規則，因為已內化學齡前具備的尊重、自律、獨立自主，這些都是小學生非常重要的核心軟實力。
2. 在「學習模式與環境上」——蒙氏孩子的學習模式通常是自發性的，如自己選擇教具、依自己節奏、長時間專注等自主管理；傳統小學則以「大家一起」的團體學習為主，這些模式上的差距需要藉銜接活動來熱身及心理準備。
3. 我們會在畢業前一年陸續安排「幼小銜接」，活動大綱如下：
   a. 自主→團體規範活動
   b. 自主→接受共同指令活動
   c. 尊重不同制度與調整
   d. 尊重團體學習規則與態度
   e. 校園安全、危機意識
   以上是我們兩校三十年來的經驗，孩子們進入小學的適應及學習受到小學教師們的肯定且讚譽有加（校友們的真實回饋）。

Q2　孩子能自由選擇工作，會不會只選自己喜歡的造成學習上的失衡？老師如何引導？
A：
1. 受過完整訓練的蒙特梭利老師最大本領在於「觀察孩子」，並藉由學習紀錄發現孩子學習是否有偏好，或不常接觸哪些工作。
2. 老師必先了解孩子只做某些工作的原因（沒興趣？不會使用？挫折？沒自信？），再依原因給予引導，如再次示範、陪伴完成、更變操作等。
3. 針對不足的部分，班導師亦會安排時間進行個別補強。

Q3　擔心蒙氏教育活動量不足？
A：
1. 蒙氏教育的核心是「透過動作感官來學習」，常見活動如日常生活教育中的搬運教具/物品、整理花草、刷洗桌椅，這些都運用大量的身體動作、手眼協調、平衡、空間覺察，是有目的的動態操作，而非長時間坐在桌前的靜態學習，因此蒙氏學習被喻為有意義之運動。
2. 蒙氏教室是開放式空間，孩子整天都可以自由自在地移動選教具、如廁、飲水、同儕交流。
3. 兩校庭院皆有半戶外空間之設計，即便小雨亦可進行每日至少 30 分鐘的戶外大肌肉運動。若天氣好，每週會安排到公園進行 1–2 次大肢體活動。

Q4　學校戶外教學頻率？家長可以隨行嗎？交通工具？去哪裡？
A：
1. 每個月都有安排戶外教學，家長不隨行（僅親子旅遊才隨行）。
2. 學校與符合政府安全規定之合格遊覽車公司長期合作，活動前皆會檢查車況及安全性。
3. 戶外教學活動的設計會結合季節、節慶、時事等進行安排，地點大多選在台北市，並善用社會公共資源（如博物館、教育/展覽館區、動/植物園、市立公園等）。

Q5　老師會協助戒尿布嗎？
A：
1. 老師會階段性協助孩子戒尿布，但需要等待孩子適應環境後為宜。
2. 開始訓練時會告知家長，並請家長配合相關預備與練習，家園同心能大幅提升成功率。

Q6　若孩子挑食，老師如何處理？
A：
1. 孩子在 2–4 歲階段正逢感官發展高峰期，已能敏銳覺察氣味、味道、口感，容易對新奇食物產生防衛性的焦慮反應，過了此階段（中大班之後）通常會較為改善。
2. 身體在愉快氛圍下進食所吸收的營養量，遠遠大於被迫吃下所吸收的量。
3. 老師通常以溫和引導、由少量漸增的方式鼓勵，同時運用繪本故事、團體討論引導。

---

### 辦學理念 圖片 Lightbox 規格

**Fullscreen 按鈕**
```
手機 / 平板   顯示於圖片組右上角
桌機          隱藏，圖片 hover 時 cursor: pointer，點擊開啟 lightbox

尺寸          44×44px
icon          20×20px
背景          rgba(255,255,255,0.75)
border-radius size/radius/sm（8px）
位置          右上角，margin 8px
```

**Lightbox 樣式**
```
背景          rgba(0,0,0,0.92)
圖片          置中，object-fit: contain，完整顯示不裁切

左上角        1/N 計數器（白色，body-small）
右上角        × 關閉按鈕，白色，44×44px

左右控制箭頭
  位置        圖片兩側垂直置中
  尺寸        44×44px
  樣式        白色箭頭

底部 dots
  可點擊      點擊跳到對應圖片
  active      白色實心
  inactive    白色半透明

關閉方式
  × 按鈕
  點擊圖片外黑色區域
  ESC 鍵
  左右滑動（觸控裝置）
```

**Icon Btn Token（從 Figma Variables 同步）**
```
transparent
  hover       color/grey/50    #ffffff
  icon        color/grey/950   #292929

filled
  default     color/grey/50    #ffffff
  hover       color/grey/200   #dcdcdc
  icon-light  color/grey/50    #ffffff
  icon-brand  color/green/900  #59702f
```

---

### 師資陣容 Drawer 規格

**觸發**
```
整列可點擊，cursor: pointer
點擊後展開 Drawer，顯示該老師的完整學經歷
```

**Drawer 尺寸**
```
桌機 / 平板   右側滑入，寬度 480px，高度 100vh
手機          全螢幕，width: 100vw，height: 100svh
```

**關閉方式**
```
點擊左側遮罩
按 ESC 鍵
Drawer 內的關閉按鈕
```

**遮罩**
```
color/bg/overlay（rgba(41,41,41,0.5)）
點擊遮罩關閉 Drawer
```

**Tab 切換**
```
咪咪幼兒園 / 家田幼兒園
Active tab：底線 3px color/action/btn/primary/bg，文字 color/text/primary
Inactive tab：文字 color/text/muted，無底線
```

---

### 師資資料

**咪咪幼兒園**

```
邱韻凌  執行長
  教育部園長證照及合格教保員
  美國AMS蒙特梭利台灣區師資培訓講師及評估老師
  前台灣台北家田學前人文教育學會理事長
  前台灣蒙特梭利基金會講師
  美國AMS蒙特梭利3-6歲國際合格師資證照
  前新竹明新科技大學幼保系講師
  1997年獲內政部幼教良師獎
  2000年獲世紀幼教貢獻副總統獎
  2001年接受總統召見
  2002年獲內政部幼教金鐸獎
  2003年獲台北市婦女創業楷模獎
  2006年內政部續優園所創辦人幼鐸獎
  2007年接受副總統接見
  2009 Montessori in and Asia大會秘書長
  2018年獲教育部幼鐸獎-優良創辦人
  PHOENIX INTERNATIONAL UNIVERSITY 幼教管理研究所畢
  前長庚醫院資深護理長
  高考及格護理師

張洛怜  園長
  蒙特梭利教學年資22年
  教育部園長證照、合格教保員資格及褓母證照
  前臺灣台北家田學前人文教育學會監事與專任講師
  美國AMS蒙特梭利3-6歲國際合格師資證照
  台灣蒙特梭利教育機構儲備講師
  中華民國蒙特梭利3-6合格師資證照
  中華民國第27屆幼鐸獎-優良教保員
  崑山科技大學幼兒保育系畢業

周妏蒨  老師（教保員）
  幼兒園年資18年
  蒙特梭利教學年資6年
  教育部合格教保員及園長證照
  美國AMS蒙特梭利3-6歲國際合格師資證照
  慈濟大學幼兒發展與家庭教育學系
  中華民國第31屆幼鐸獎-優良教保員
  NIFA新國際花藝交流學會花藝認證檢定A、B、C級

邱妍霏  老師（教保員）
  蒙特梭利教學年資9年
  教育部合格教保員
  美國AMS蒙特梭利3-6歲國際合格師資證照
  中華民國蒙特梭利3-6歲合格師資證照
  中台科大幼兒保育學系畢業

張婷琬  老師（教師）
  幼兒園年資7年
  蒙特梭利教學年資1年
  兒童青少年發展中心7年
  生命教育協會3年
  教育部合格教師及教保人員
  中華民國3-6歲蒙特梭利合格師資證照
  實踐大學生活應用學系

梁君萍  老師（教保員）
  教育部合格教保人員
  幼兒教育年資5年
  蒙特梭利教學年資1年
  中台科大幼兒保育系畢業
  中華民國蒙特梭利3-6歲合格師資證明

周平    老師（代理教保員）
  教育部合格保育人員
  幼兒園年資19年
  康寧大學嬰幼兒保育學系畢
  輔仁大學外國語文學院德國語文學系畢業

楊宥菁  老師（行政人員）
  教育部合格保育人員
  幼兒園年資9年
  醫療行政年資共16年
  康寧大學嬰幼兒保育學系畢

李芷萾  老師（特教助理老師）
  幼兒園年資3年
  幼兒保育經驗5年
  南台應用科技大學畢業

李宗翰  廚師
  國內知名餐飲業年資28年
  丙級廚師證照
  台北復興美工科系畢業
```

**家田幼兒園**

```
邱韻凌  執行長（同咪咪版本）

楊雅雯  園長
  蒙特梭利教學年資26年（含國內外）
  教育部園長證照及合格教保人員
  前台灣台北家田學前人文教育學會教務長與專任講師
  美國M.A.C.T.E蒙特梭利3-6歲合格師資證照
  中華民國蒙特梭利0-3歲合格師資證照
  American TESOL Institute 兒童美語國際合格師資證照
  中華民國蒙特梭利美語教學3-6歲合格師資證照
  美國加州大學幼兒發展系畢（California State University-Child Development）
  2019年獲第27屆幼鐸獎-傑出園長

吳榿蕾  代理教保員
  幼兒園年資9年（蒙特梭利教學4年）
  中華民國蒙特梭利0-3歲合格師資證照
  中華民國蒙特梭利3-6歲合格師資證照
  SEL初階教師（社會情緒學習/Social Emotional Learning）
  TCSOL國際漢語教師資格証照
  PEARSON EDI國際中文教師證照
  德國、日本國際花藝設計師資證照
  臺北教育大學教育經營與管理學系研究所

張慧賢  教保員
  蒙特梭利教學年資29年
  教育部園長證照及合格保育員資格
  美國AMS蒙特梭利3-6歲合格師資證照
  社會局保母證照
  2008年獲第16屆幼鐸獎-優良教保員
  2000年獲中華民國幼兒教育獎
  育達管理學院幼兒保育學系

謝清樺  老師（教師）
  幼教年資12年（蒙特梭利教學3年）
  教育部合格幼教師
  教育部合格特教師資證照
  中華民國蒙特梭利3-6歲合格師資證照
  臺北教育大學幼兒教育系畢業

周宜萍  老師（教師）
  蒙特梭利教學年資6年
  教育部合格幼教老師及教保人員
  台東大學師範學院幼兒教育系畢
  美國AMI 3-6歲國際蒙特梭利認證

王宜婷  老師（教保員）
  蒙特梭利教學年資4年
  教育部合格教保人員
  中華民國蒙特梭利3-6歲合格師資認證
  臺北護理健康大學嬰幼兒保育學系畢

林碧蓮  廚師
  餐飲工作年資32年
  丙級廚師證照
```



**Tab 切換**
```
點擊 Tab 切換學校（咪咪幼兒園 / 家田幼兒園）
Active tab：底線 3px color/action/primary/bg，文字 color/text/primary
Inactive tab：文字 color/text/muted，無底線
切換時 iframe src 同步更換，右側資訊同步更新
```

**左側 iframe**
```
桌機：600×600px，border-radius: size/radius/lg（16px）
loading="lazy"，referrerpolicy="no-referrer-when-downgrade"
設計稿左側為示意圖，上線前替換為真實 Google Maps Embed URL
```

**右側資訊互動**
```
地址   點擊開啟 Google Maps（target="_blank"）
       <a href="https://maps.google.com/?q=114臺北市內湖區瑞陽里文德路66巷69弄30號" target="_blank">

電話   點擊直接撥打
       <a href="tel:+886226576881">

信箱   點擊開啟郵件客戶端
       <a href="mailto:m470502@ms47.hinet.net">

可點擊 link 樣式：
  default   文字 + 底線 1px（color/action/link/label/dark/default）
  hover     底線加深（color/action/link/label/dark/hover）
  active    scale 0.98
```

**咪咪幼兒園**
```
全名    臺北市私立咪咪蒙特梭利幼兒園
地址    114臺北市內湖區瑞陽里文德路66巷69弄30號
電話    (02) 2657-6881
傳真    (02) 2657-8368
Email   m470502@ms47.hinet.net
服務時間 週一至週五 07:30-18:00
```

**家田幼兒園**
```
全名    臺北市私立家田蒙特梭利幼兒園
地址    臺北市內湖區大湖街158巷2-3號
電話    (02) 8791-8587
傳真    (02) 8791-2625
Email   casa.m470502@msa.hinet.net
服務時間 TBD（待業主確認）
```

---

### 預約參觀 Modal

**觸發點**
```
Navbar「預約參觀」按鈕
Hero CTA「立即預約參觀」按鈕
Location Section「預約參觀」按鈕
```

**實作**
```
使用原生 <dialog> 元素（內建無障礙支援）
背景遮罩：color/bg/overlay（rgba(41,41,41,0.5)）
```

**關閉方式**
```
點擊右上角 × 按鈕
點擊背景遮罩
按 ESC 鍵
```

**表單欄位**
```
參觀學校      select（咪咪幼兒園 / 家田幼兒園）
幼生姓名      text input
出生日期      date picker（見下方規格，年份西元，三裝置統一）
幼生性別      select（男 / 女）
預計入學學年  單一 select，動態產生當期起未來三年的 2月/8月時間點（民國顯示與 value）
家長姓名      text input
聯絡 Email    text input，必填，檢查格式
聯絡電話      單一 input，動態判斷格式（見下方規格）
方便聯絡時段  單一 select，非必填（早上09:00~12:00 / 中午12:00~13:00 / 下午13:00~18:00）
```

**聯絡電話動態格式規格**
```
單一輸入欄位，根據輸入值自動切換格式

空白狀態       placeholder: 請輸入手機或市話
輸入 09 開頭   手機格式   placeholder: 09XX-XXX-XXX
輸入 0 開頭    市話格式   placeholder: (0X) XXXX-XXXX
錯誤訊息       請輸入有效的電話號碼（手機與市話通用）
```

```javascript
const phoneInput = document.querySelector('input[name="phone"]');

phoneInput.addEventListener('input', (e) => {
  const value = e.target.value.replace(/\D/g, '');

  if (value.startsWith('09')) {
    e.target.placeholder = '09XX-XXX-XXX';
  } else if (value.startsWith('0')) {
    e.target.placeholder = '(0X) XXXX-XXXX';
  }
});
```
```
樣式參考   shadcn Date Picker
           https://ui.shadcn.com/docs/components/date-picker

預設值     空白（不預設日期）
可選範圍   動態計算，每次頁面載入時執行
  最早     今天往前 6 年（min）
  最晚     今天（max，不能選未來）

範例：
  2026年開啟   min = 2020/01/01，max = 2026/05/26
  2032年開啟   min = 2026/01/01，max = 2032/xx/xx
```

```javascript
const today = new Date();
const minDate = new Date();
minDate.setFullYear(today.getFullYear() - 6);

const input = document.querySelector('input[name="birthday"]');
input.max = today.toISOString().split('T')[0];
input.min = minDate.toISOString().split('T')[0];
// 不設 value，預設空白
```

**Modal 尺寸規格**

```
桌機（≥1024px）
  寬度        560px
  最大寬度    90vw
  最大高度    90vh
  位置        margin: 5vh auto auto（偏上置中）
  圓角        size/radius/2xl（24px）四邊
  overflow    auto

平板（768–1023px）
  寬度        90vw
  最大高度    90vh
  位置        margin: 5vh auto auto
  圓角        size/radius/2xl（24px）四邊

手機（<768px）
  寬度        100vw
  最大高度    95vh
  位置        margin: auto auto 0（貼底，bottom sheet）
  圓角        上方 size/radius/2xl，下方 0
```

```css
dialog {
  width: 560px;
  max-width: 90vw;
  max-height: 90vh;
  margin: 5vh auto auto;
  border-radius: var(--size-radius-2xl);
  border: none;
  padding: 0;
  overflow-y: auto;
}

@media (max-width: 767px) {
  dialog {
    width: 100vw;
    max-width: 100vw;
    max-height: 95vh;
    margin: auto auto 0;
    border-radius: var(--size-radius-2xl) var(--size-radius-2xl) 0 0;
  }
}
```
```
1. 資料寫入 Google Sheet（Google Apps Script Web App）
2. Google Apps Script 同時寄送通知信至業主信箱
3. Google Sheet 支援日期過濾，最小單位為日
4. 顯示成功畫面
```

---

### Google Sheet 規格
```
欄位順序見下方「Google Sheet 欄位順序」（A–L）
時間戳記格式：YYYY/MM/DD HH:MM:SS
咪咪／家田各自獨立一組 GAS 部署 + Google Sheet（SHEET_ID 不同，見下方）
```

---

### Google Apps Script 設定

**Web App URL**
```
咪咪幼兒園   https://script.google.com/macros/s/AKfycbxXYqsZmUg-i9e-fa3nFHEhWFyeBlqFxDnW3J-DDaXXbbs4kvQ9TncqIWWDE5itMYxB/exec
家田幼兒園   https://script.google.com/macros/s/AKfycbw3hlDkz6-NzQiWu7121nrgnl5Sqv31LFOIf33_1K8RGiY2mlUTpQHRPEOxKvsLKNqIMA/exec
```

**網站端實作**
```javascript
const GAS_URLS = {
  '咪咪幼兒園': 'https://script.google.com/macros/s/AKfycbxXYqsZmUg-i9e-fa3nFHEhWFyeBlqFxDnW3J-DDaXXbbs4kvQ9TncqIWWDE5itMYxB/exec',
  '家田幼兒園': 'https://script.google.com/macros/s/AKfycbw3hlDkz6-NzQiWu7121nrgnl5Sqv31LFOIf33_1K8RGiY2mlUTpQHRPEOxKvsLKNqIMA/exec'
};

const url = GAS_URLS[selectedCampus];
fetch(url, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(formData)
});
```

**表單資料欄位對應**
```javascript
{
  timestamp:   new Date().toLocaleString('zh-TW'),
  childName:   // 幼生姓名
  birthday:    // 出生日期（西元 YYYY-MM-DD）
  gender:      // 幼生性別
  campus:      // 參觀學校（咪咪幼兒園 / 家田幼兒園）
  enrollYear:  // 預計入學學年－年（民國，例 115）
  enrollMonth: // 預計入學學年－月（例 08）
  parentName:  // 家長姓名
  email:       // 聯絡 Email
  phone:       // 聯絡電話
  contactTime: // 方便聯絡時段（可空白，非必填）
}
```

**Google Sheet 欄位順序**
```
A  時間戳記
B  幼生姓名
C  出生日期
D  幼生性別
E  參觀學校
F  預計入學學年    ← enrollYear 年 + enrollMonth 月（民國，例 115年8月）
G  家長姓名
H  聯絡 Email
I  聯絡電話
J  方便聯絡時段
K  狀態          ← 預設「未處理」，老師手動改
L  備註          ← 空白，老師聯絡後手動填
```

---

### Footer 互動

```
電話    <a href="tel:+886XXXXXXXXX">   直接撥打
信箱    <a href="mailto:xxx@xxx">      開啟郵件客戶端
地址    <a href="https://maps.google.com/?q=..." target="_blank">  開啟地圖
hover   CSS opacity: 0.7
```

---

### Scroll Reveal
```
IntersectionObserver，threshold: 0.1
進場：opacity 0→1，translateY 20px→0，transition 0.65s ease
```

---

## 注意事項

- 圖片全部在 assets/images/，使用本地路徑，不使用 Figma MCP URL
- Google Maps 左側目前為示意圖，上線前替換為真實 Embed URL
- color/bg/overlay 為 #29292980，工程師使用 rgba(41,41,41,0.5)
- 已確認僅中文版，不需要英文版；`/en/` 不存在，`/zh/` 僅保留 4 個轉址 stub
- 全站網址 extensionless（/about、/philosophy、/campus、/faq），canonical 與 sitemap 皆用無副檔名網址
- 兩個校區共用同一個網站，不分開部署，但各自獨立一組 GAS + Google Sheet
- 家田幼兒園服務時間待業主確認
- favicon.ico / favicon.svg / og-image.jpg / robots.txt 尚未建立，上線前待補
- GA4 Measurement ID：G-77L0DV3L8Y（已安裝於所有頁面 `<head>`）
