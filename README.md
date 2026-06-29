# 中国古代画家

一个介绍中国古代画家的单页网站，以中国画水墨古韵的审美风格呈现。

## 本地运行

直接用浏览器打开 `index.html` 即可。

## 配置作品图片

作品图片使用本地文件，存放在 `images/artworks/` 目录下。

1. 从以下来源下载高清作品图：
   - [故宫博物院数字文物库](https://www.dpm.org.cn/explore/collections)
   - [中华珍宝馆](https://www.ltfc.net/)
   - [书格](https://www.shuge.org/)

2. 按照 `images/artworks/README.md` 中的文件命名表，将图片重命名后放入该目录

3. 未配置图片时，页面会显示水墨风格的占位符，不影响浏览

## 部署到 GitHub Pages

1. 在 GitHub 创建仓库，推送代码到 `main` 分支
2. Settings → Pages → Source 选择 `main` 分支，根目录
3. 保存后等待部署完成

> 注意：GitHub 对仓库大小有限制（1GB），如果放入大量高清图片，建议使用 Git LFS。

## 技术

- 纯 HTML/CSS/JS，零依赖
- 字体：Noto Serif SC (Google Fonts)
- 头像：CSS 水墨印章（无外部图片依赖）
