# 陌生壬 · strange2000 —— 个人落地页

<p align="center">
  <img src="assets/og-image.png" alt="陌生壬 · strange2000 的十二张项目卡" width="100%">
</p>

<p align="center">
  <a href="README.md"><img alt="用中文阅读" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-30363d?style=for-the-badge&logo=googletranslate&logoColor=white"></a>
  <a href="README.en.md"><img alt="Read in English" src="https://img.shields.io/badge/ENGLISH-2f81f7?style=for-the-badge&logo=googletranslate&logoColor=white"></a>
</p>

一个纯静态的单页站点，也是我在 GitHub 上的门面：**撞到 bug 就查到底** —— 从日志、数据库、二进制里取证，把能跑的证据写清楚，再报给上游。

在线地址：<https://strange2000.github.io/>

---

## 这是什么

`index.html` 就是整个站点，没有构建步骤、没有后端、没有依赖。推到 `main` 后由 GitHub Pages 自动发布。页面包含：

- 一段自我介绍与「报 issue 的三条纪律」（只读取证 / 对照实验 / 给最小修法）；
- 「在做的东西」——12 张项目卡，每张配一张缩略图，链到对应仓库；
- 跟随系统的浅色 / 深色主题（`prefers-color-scheme`）。

## 本地预览

双击 `index.html` 即可，或用任意静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 结构

| 路径 | 作用 |
|---|---|
| `index.html` | 页面本体（含 og/twitter 分享标签） |
| `assets/*.png` | 12 张项目卡缩略图 + `og-image.png`（分享时显示的门面图） |
| `README.md` / `README.en.md` | 本说明 |

## 收录的项目

awesome-dsh · dsh-repro · mneme-dual-boot · dsh-tight-sidebar · resource-search-lite · link-tidy · reading-density · bark-icons · bob-mimo-tts · pot-mimo-tts · sayit-workbuddy2api-asr · koe-tts-panel

每个项目的正文都在它自己的仓库里，本页只做索引。

## 许可证

MIT — 见 [LICENSE](LICENSE)。
