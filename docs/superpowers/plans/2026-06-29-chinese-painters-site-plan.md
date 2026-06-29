# 中国古代画家介绍网站 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个单页静态网站，以中国画水墨古韵风格展示6位中国古代代表画家，支持点击头像查看作品与生平。

**Architecture:** 单文件 HTML（内嵌 CSS + JS），零依赖。采用 CSS Grid 实现横轴画廊式头像排列，模态框用 JS 动态创建/销毁。作品图片引用 Wikimedia Commons 公有领域高清图。Google Fonts 加载 Noto Serif SC 宋体。

**Tech Stack:** HTML5, CSS3 (Grid, Flexbox, CSS Variables, Transitions), Vanilla JS (ES6)

---

### Task 1: 项目骨架与 HTML 结构

**Files:**
- Create: `chinese-painters-site/index.html`

- [ ] **Step 1: 创建 HTML 骨架**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>中国古代画家</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700&display=swap" rel="stylesheet">
  <style>
    /* CSS 将在 Task 2 中填充 */
  </style>
</head>
<body>
  <!-- 页面结构将在下一步填充 -->
  <script>
    // JS 将在 Task 3 中填充
  </script>
</body>
</html>
```

- [ ] **Step 2: 写入页面 HTML 结构**

在 `<body>` 标签内写入：

```html
<main class="container">
  <header class="header">
    <h1 class="title-vertical">中国古代画家</h1>
  </header>

  <section class="painters-grid" id="paintersGrid">
    <!-- JS 动态渲染 -->
  </section>

  <footer class="footer">
    <div class="footer-line"></div>
    <p class="footer-text">跨越千年的笔墨精神</p>
  </footer>
</main>

<div class="modal-overlay" id="modalOverlay">
  <div class="modal" id="modal">
    <button class="modal-close" id="modalClose">&times;</button>
    <button class="modal-nav modal-prev" id="modalPrev">&lsaquo;</button>
    <button class="modal-nav modal-next" id="modalNext">&rsaquo;</button>
    <div class="modal-artworks" id="modalArtworks"></div>
    <div class="modal-body">
      <h2 class="modal-name" id="modalName"></h2>
      <p class="modal-meta" id="modalMeta"></p>
      <p class="modal-bio" id="modalBio"></p>
      <div class="modal-masterpieces" id="modalMasterpieces"></div>
    </div>
  </div>
</div>
```

- [ ] **Step 3: Commit**

```bash
git add index.html && git commit -m "feat: add HTML skeleton and structure"
```

---

### Task 2: 画家数据与渲染逻辑

**Files:**
- Modify: `chinese-painters-site/index.html`

- [ ] **Step 1: 在 `<script>` 开头定义画家数据数组**

```javascript
const painters = [
  {
    id: 'gukaizhi',
    name: '顾恺之',
    dynasty: '东晋',
    years: '344-406',
    birthplace: '无锡人',
    bio: '东晋杰出画家、绘画理论家。博学多才，工诗赋、书法，尤精绘画。提出"以形写神""迁想妙得"的绘画理论，开创了中国画"传神"传统的先河，被后世尊为"画祖"。其画风线条连绵流畅，如"春蚕吐丝"。',
    masterpieces: ['《洛神赋图》', '《女史箴图》', '《列女仁智图》'],
    artworks: [
      'https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Gu_Kaizhi_001.jpg/800px-Gu_Kaizhi_001.jpg',
      'https://upload.wikimedia.org/wikipedia/commons/thumb/b/b9/Admonitions_Scene_1.jpg/800px-Admonitions_Scene_1.jpg'
    ],
    symbol: '翩' // 代表字符，用于头像印章
  },
  {
    id: 'wudaozi',
    name: '吴道子',
    dynasty: '唐代',
    years: '约680-759',
    birthplace: '阳翟人',
    bio: '唐代宫廷画家，被尊为"画圣"。擅佛道人物、山水，尤精于壁画。笔法豪放洒脱，线条圆转飘逸，创"吴带当风"的艺术风格。苏东坡评其"画至吴道子，古今之变、天下之能事毕矣"。',
    masterpieces: ['《送子天王图》', '《八十七神仙卷》', '《地狱变相图》'],
    artworks: [
      'https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Wu_Daozi.jpg/800px-Wu_Daozi.jpg',
      'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/EightySeven_Immortals.jpg/800px-EightySeven_Immortals.jpg'
    ],
    symbol: '圣'
  },
  {
    id: 'zhangzeduan',
    name: '张择端',
    dynasty: '北宋',
    years: '约1085-1145',
    birthplace: '诸城人',
    bio: '北宋末年宫廷画家，以风俗画闻名于世。其传世巨作《清明上河图》以长卷形式描绘汴京清明时节的繁华景象，共绘814个人物，堪称中国古代社会生活的百科全书，是中国最广为人知的传世名画。',
    masterpieces: ['《清明上河图》', '《金明池争标图》'],
    artworks: [
      'https://upload.wikimedia.org/wikipedia/commons/thumb/a/ac/Along_the_River_During_the_Qingming_Festival_%28detail%29.jpg/800px-Along_the_River_During_the_Qingming_Festival_%28detail%29.jpg',
      'https://upload.wikimedia.org/wikipedia/commons/thumb/d/db/Qingming_Scroll_Detail_1.jpg/800px-Qingming_Scroll_Detail_1.jpg'
    ],
    symbol: '卷'
  },
  {
    id: 'huanggongwang',
    name: '黄公望',
    dynasty: '元代',
    years: '1269-1354',
    birthplace: '常熟人',
    bio: '元四家之首，文人山水画的巅峰代表。五十岁始学画，大器晚成。晚年隐居富春江畔，历时三年创作《富春山居图》，以"披麻皴"技法写出江南山水神韵，被誉为"画中兰亭"，影响了明清六百年山水画走向。',
    masterpieces: ['《富春山居图》', '《天池石壁图》', '《九峰雪霁图》'],
    artworks: [
      'https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Dwelling_in_the_Fuchun_Mountains_%28The_Remaining_Mountain%29.jpg/800px-Dwelling_in_the_Fuchun_Mountains_%28The_Remaining_Mountain%29.jpg',
      'https://upload.wikimedia.org/wikipedia/commons/thumb/1/1e/Huang_Gongwang_-_Dwelling_in_the_Fuchun_Mountains_%28detail%29.jpg/800px-Huang_Gongwang_-_Dwelling_in_the_Fuchun_Mountains_%28detail%29.jpg'
    ],
    symbol: '隐'
  },
  {
    id: 'shenzhou',
    name: '沈周',
    dynasty: '明代',
    years: '1427-1509',
    birthplace: '长洲人',
    bio: '明代吴门画派创始人，"明四家"之首。一生不仕，隐居田园，以诗书画自娱。其画艺融宋元诸家之长，笔墨沉厚苍润，晚年愈见雄浑。他开创的吴门画派是明代影响最大的文人画流派，弟子文徵明、唐寅皆成大家。',
    masterpieces: ['《庐山高图》', '《东庄图册》', '《夜坐图》'],
    artworks: [
      'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6c/Shen_Zhou_-_Poet_on_a_Mountaintop.jpg/800px-Shen_Zhou_-_Poet_on_a_Mountaintop.jpg',
      'https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Shen_Zhou_Lofty_Mount_Lu.jpg/800px-Shen_Zhou_Lofty_Mount_Lu.jpg'
    ],
    symbol: '吴'
  },
  {
    id: 'badashanren',
    name: '八大山人',
    dynasty: '明末清初',
    years: '1626-1705',
    birthplace: '南昌人',
    bio: '本名朱耷，明宗室后裔。明亡后出家为僧，后改信道教。其画风极具个性和表现力，笔下的鱼鸟皆"白眼向天"，一笔一墨皆是亡国之痛与孤愤之情。构图极简，笔墨极精，是中国画史上最独特的表现主义先驱。',
    masterpieces: ['《荷花水鸟图》', '《鱼石图》', '《眠鸭图》'],
    artworks: [
      'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6c/Bada_Shanren_-_Two_Birds.jpg/800px-Bada_Shanren_-_Two_Birds.jpg',
      'https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Bada_Shanren_-_Lotus_and_Ducks.jpg/800px-Bada_Shanren_-_Lotus_and_Ducks.jpg'
    ],
    symbol: '孤'
  }
];
```

- [ ] **Step 2: 编写渲染画家网格函数**

```javascript
function renderPainters() {
  const grid = document.getElementById('paintersGrid');
  painters.forEach((painter, index) => {
    const card = document.createElement('div');
    card.className = 'painter-card';
    card.setAttribute('data-index', index);
    card.innerHTML = `
      <div class="painter-avatar">
        <span class="painter-symbol">${painter.symbol}</span>
      </div>
      <span class="painter-name">${painter.name}</span>
    `;
    card.addEventListener('click', () => openModal(index));
    grid.appendChild(card);
  });
}

document.addEventListener('DOMContentLoaded', renderPainters);
```

- [ ] **Step 3: 验证结构**

在浏览器中打开 `index.html`，确认6个画家卡片渲染正常（此时样式尚未完善）。

---

### Task 3: CSS 样式 — 水墨古韵风格

**Files:**
- Modify: `chinese-painters-site/index.html`（填充 `<style>` 块）

- [ ] **Step 1: CSS 变量与全局样式**

```css
:root {
  --bg: #f5f0e8;
  --text: #2c2c2c;
  --accent: #8b7355;
  --line: #c8b89a;
  --modal-bg: #faf7f0;
  --seal: #b8a080;
  --overlay: rgba(44, 44, 44, 0.6);
  --font: 'Noto Serif SC', 'Songti SC', 'SimSun', 'STSong', serif;
}

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--font);
  font-size: 16px;
  line-height: 1.8;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}
```

- [ ] **Step 2: 主容器与标题样式**

```css
.container {
  width: 100%;
  max-width: 960px;
  padding: 80px 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.header {
  margin-bottom: 64px;
}

.title-vertical {
  writing-mode: vertical-rl;
  font-size: 32px;
  font-weight: 700;
  letter-spacing: 12px;
  color: var(--text);
  text-orientation: upright;
}
```

- [ ] **Step 3: 画家网格样式**

```css
.painters-grid {
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
  margin-bottom: 64px;
}

.painter-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  transition: transform 0.4s ease;
}

.painter-card:hover {
  transform: translateY(-6px);
}

.painter-avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 2px solid var(--seal);
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg);
  transition: box-shadow 0.4s ease, border-color 0.4s ease;
}

.painter-card:hover .painter-avatar {
  box-shadow: 0 4px 16px rgba(139, 115, 85, 0.2);
  border-color: var(--accent);
}

.painter-symbol {
  font-size: 28px;
  color: var(--accent);
  font-weight: 700;
  user-select: none;
}

.painter-name {
  margin-top: 12px;
  font-size: 14px;
  color: var(--accent);
  letter-spacing: 4px;
}
```

- [ ] **Step 4: 页脚样式**

```css
.footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.footer-line {
  width: 120px;
  height: 1px;
  background: var(--line);
}

.footer-text {
  font-size: 13px;
  color: var(--line);
  letter-spacing: 6px;
}
```

- [ ] **Step 5: Commit**

```bash
git add index.html && git commit -m "style: add water-ink ancient rhythm CSS styles"
```

---

### Task 4: 模态框样式

**Files:**
- Modify: `chinese-painters-site/index.html`（在 `<style>` 中追加）

- [ ] **Step 1: 遮罩与模态框容器样式**

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: var(--overlay);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.4s ease;
  z-index: 1000;
}

.modal-overlay.active {
  opacity: 1;
  pointer-events: auto;
}

.modal {
  background: var(--modal-bg);
  border: 1px solid var(--line);
  border-radius: 2px;
  width: 90%;
  max-width: 640px;
  max-height: 85vh;
  overflow-y: auto;
  padding: 40px 36px;
  position: relative;
  transform: translateY(12px);
  transition: transform 0.4s ease;
}

.modal-overlay.active .modal {
  transform: translateY(0);
}
```

- [ ] **Step 2: 关闭按钮与导航箭头样式**

```css
.modal-close {
  position: absolute;
  top: 12px;
  right: 16px;
  background: none;
  border: none;
  font-size: 28px;
  color: var(--line);
  cursor: pointer;
  padding: 4px 8px;
  line-height: 1;
  transition: color 0.2s;
  font-family: var(--font);
}

.modal-close:hover {
  color: var(--text);
}

.modal-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  font-size: 40px;
  color: var(--line);
  cursor: pointer;
  padding: 8px 12px;
  line-height: 1;
  transition: color 0.2s;
  font-family: var(--font);
}

.modal-nav:hover {
  color: var(--text);
}

.modal-prev { left: 0; }
.modal-next { right: 0; }
```

- [ ] **Step 3: 作品展示区域样式**

```css
.modal-artworks {
  display: flex;
  gap: 12px;
  overflow-x: auto;
  margin-bottom: 28px;
  padding-bottom: 8px;
}

.modal-artworks img {
  height: 200px;
  border-radius: 2px;
  flex-shrink: 0;
  object-fit: cover;
  opacity: 0.92;
  transition: opacity 0.3s;
}

.modal-artworks img:hover {
  opacity: 1;
}
```

- [ ] **Step 4: 画家信息文字样式**

```css
.modal-name {
  font-size: 24px;
  font-weight: 700;
  color: var(--text);
  letter-spacing: 4px;
  margin-bottom: 4px;
}

.modal-meta {
  font-size: 14px;
  color: var(--accent);
  margin-bottom: 16px;
  letter-spacing: 2px;
}

.modal-bio {
  font-size: 15px;
  color: #4a4a4a;
  line-height: 2;
  margin-bottom: 20px;
  text-align: justify;
}

.modal-masterpieces {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 16px;
}

.modal-masterpieces span {
  font-size: 14px;
  color: var(--accent);
  letter-spacing: 2px;
}

.modal-masterpieces span::before {
  content: '— ';
}
```

- [ ] **Step 5: 响应式样式**

```css
@media (max-width: 768px) {
  .container {
    padding: 48px 20px;
  }

  .title-vertical {
    font-size: 24px;
    letter-spacing: 8px;
  }

  .painters-grid {
    gap: 24px;
  }

  .painter-avatar {
    width: 64px;
    height: 64px;
  }

  .painter-symbol {
    font-size: 22px;
  }

  .modal {
    padding: 28px 20px;
    width: 94%;
    max-height: 90vh;
  }

  .modal-artworks img {
    height: 140px;
  }

  .modal-nav {
    font-size: 32px;
  }
}
```

- [ ] **Step 6: Commit**

```bash
git add index.html && git commit -m "style: add modal and responsive styles"
```

---

### Task 5: 模态框交互逻辑

**Files:**
- Modify: `chinese-painters-site/index.html`（在 `<script>` 中追加）

- [ ] **Step 1: 模态框打开逻辑**

```javascript
let currentIndex = 0;

function openModal(index) {
  currentIndex = index;
  const p = painters[index];
  const overlay = document.getElementById('modalOverlay');

  document.getElementById('modalName').textContent = `${p.name} (${p.years})`;
  document.getElementById('modalMeta').textContent = `${p.dynasty} · ${p.birthplace}`;
  document.getElementById('modalBio').textContent = p.bio;

  const artworksDiv = document.getElementById('modalArtworks');
  artworksDiv.innerHTML = p.artworks.map(url =>
    `<img src="${url}" alt="${p.name} 作品" loading="lazy">`
  ).join('');

  const masterpiecesDiv = document.getElementById('modalMasterpieces');
  masterpiecesDiv.innerHTML = p.masterpieces.map(m =>
    `<span>${m}</span>`
  ).join('');

  overlay.classList.add('active');
  document.body.style.overflow = 'hidden';
}
```

- [ ] **Step 2: 模态框关闭逻辑**

```javascript
function closeModal() {
  const overlay = document.getElementById('modalOverlay');
  overlay.classList.remove('active');
  document.body.style.overflow = '';
}

document.getElementById('modalClose').addEventListener('click', closeModal);
document.getElementById('modalOverlay').addEventListener('click', (e) => {
  if (e.target === e.currentTarget) closeModal();
});
```

- [ ] **Step 3: 前后切换逻辑**

```javascript
function navigateModal(direction) {
  let nextIndex = currentIndex + direction;
  if (nextIndex < 0) nextIndex = painters.length - 1;
  if (nextIndex >= painters.length) nextIndex = 0;
  openModal(nextIndex);
}

document.getElementById('modalPrev').addEventListener('click', () => navigateModal(-1));
document.getElementById('modalNext').addEventListener('click', () => navigateModal(1));
```

- [ ] **Step 4: 键盘快捷键**

```javascript
document.addEventListener('keydown', (e) => {
  const overlay = document.getElementById('modalOverlay');
  if (!overlay.classList.contains('active')) return;
  if (e.key === 'Escape') closeModal();
  if (e.key === 'ArrowLeft') navigateModal(-1);
  if (e.key === 'ArrowRight') navigateModal(1);
});
```

- [ ] **Step 5: 在浏览器中验证** — 点击头像弹出模态框，左右箭头和键盘均可切换，Esc 和点击遮罩可关闭。

- [ ] **Step 6: Commit**

```bash
git add index.html && git commit -m "feat: add modal interaction logic with keyboard support"
```

---

### Task 6: 隐藏滚动条 + 细节打磨

**Files:**
- Modify: `chinese-painters-site/index.html`

- [ ] **Step 1: 作品图片区域自定义滚动条样式**

在 `<style>` 中追加：

```css
.modal-artworks::-webkit-scrollbar {
  height: 4px;
}

.modal-artworks::-webkit-scrollbar-track {
  background: transparent;
}

.modal-artworks::-webkit-scrollbar-thumb {
  background: var(--line);
  border-radius: 2px;
}

.modal::-webkit-scrollbar {
  width: 4px;
}

.modal::-webkit-scrollbar-track {
  background: transparent;
}

.modal::-webkit-scrollbar-thumb {
  background: var(--line);
  border-radius: 2px;
}
```

- [ ] **Step 2: 头像悬浮时显示名字提示**

在 `<style>` 中追加：

```css
.painter-name {
  opacity: 0.6;
  transition: opacity 0.4s ease, color 0.4s ease;
}

.painter-card:hover .painter-name {
  opacity: 1;
  color: var(--text);
}
```

- [ ] **Step 3: 在浏览器中最终验证** — 检查所有交互、响应式断点、动画流畅度。

- [ ] **Step 4: Commit**

```bash
git add index.html && git commit -m "polish: scrollbar styling and hover refinements"
```

---

### Task 7: README + 部署

**Files:**
- Create: `chinese-painters-site/README.md`

- [ ] **Step 1: 写 README**

```markdown
# 中国古代画家

一个介绍中国古代画家的单页网站，以中国画水墨古韵的审美风格呈现。

## 本地运行

直接用浏览器打开 `index.html` 即可。

## 部署到 GitHub Pages

1. 在 GitHub 创建仓库，推送代码到 `main` 分支
2. Settings → Pages → Source 选择 `main` 分支，根目录
3. 保存后等待部署完成

## 技术

- 纯 HTML/CSS/JS，零依赖
- 字体：Noto Serif SC (Google Fonts)
- 作品图片来自 Wikimedia Commons 公有领域
```
```

- [ ] **Step 2: 初始化 Git 仓库并提交所有文件**

```bash
cd chinese-painters-site && git init && git add -A && git commit -m "feat: complete ancient Chinese painters website"
```

---

### Task 8: 最终验收

- [ ] 在浏览器中打开 `index.html`，确认：
  - 6位画家头像水平排列，竖排标题在上方
  - 宣纸暖米色背景，宋体文字
  - 点击头像弹出模态框，展示作品图和生平
  - 左右箭头和键盘 ← → 切换画家
  - Esc / 点击遮罩 / ✕ 关闭模态框
  - 手机宽度下自动转为多行网格
  - 悬停时头像上浮动画流畅
- [ ] 如有问题，修复后重新验证
