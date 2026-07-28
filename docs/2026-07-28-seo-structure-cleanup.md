# 2026-07-28 SEO 与项目结构治理记录

本次会话按企业级标准对全站做了扫描与四级治理（P0/P1/P2），以下是完整变更记录。

## 提交时间线

| 提交 | 内容 |
|---|---|
| `236f714` | fix(seo): robots.txt 放开抓取限制 |
| `95c938d` | fix(seo): 统一 ?hl= 收录策略，合并重复联系页 |
| `55759e7` | chore(站点): P1 清理与基础文件补齐 |
| `b83bbe4` | refactor(资源): 图片文件名英文化，脚本归入 scripts/ |

## 1. robots.txt（`236f714`）

- 删除 `Disallow: /*?hl=` —— 允许 Googlebot 抓取 `?hl=zh/en/es` 多语言页
- 删除 `Disallow: /assets/`，显式 `Allow: /assets/`
- 保留 `Disallow: /thank-you/` 与 Sitemap 行

## 2. P0：SEO 一致性（`95c938d`）

- **`.htaccess`**：删除对 `?hl=` 发送 `X-Robots-Tag: noindex` 的规则段
  （原第 7 段）。此前 robots.txt 允许抓取但响应头 noindex，自相矛盾
- **删除孤儿页 `contact/`**：全站导航 0 处引用（40 处指向 `contact-us/`），
  "获取报价"功能由 `openQuote()` 弹窗承担
- **301 重定向**：`/contact/`、`/contact/index.html` → `/contact-us/`
- **语言前缀重写**：`/zh|en|es/contact/` 改指 `contact-us/index.html`（否则 404）
- **sitemap.xml**：移除 `contact/` 整组条目（含 hreflang）

## 3. P1：清理与基础文件（`55759e7`）

- **删除根目录 30 张零引用废弃原图**（jpg/png，共 42.8MB）
  全站已改用 `assets/images/*.webp`；git 历史中可回溯
  工作区体积 44.5MB → 1.7MB
- **新增 `404.html`**：中英双语、品牌样式、`noindex`；
  `.htaccess` 配置 `ErrorDocument 404 /404.html`
- **新增 `favicon.ico`**：由 `assets/images/favicon-32.png` 封装为 ICO 容器
- **新增 `README.md`**：目录结构、多语言机制、SEO 配置、部署说明

## 4. P2：可维护性（`b83bbe4`）

- **图片文件名英文化**：`assets/images/` 30 个中文名 WebP 改英文 slug，
  19 个 HTML/CSS/JS 文件引用同步替换。映射示例：
  `吹塑托盘.webp→pallet.webp`、`商标.webp→logo.webp`、
  `工厂全景1~5.webp→factory-1~5.webp`、`吹塑机器1~4.webp→machine-1~4.webp`、
  `蓝色保温箱使用场景.webp→cooler-box-scene.webp`、
  `市场总监图片.webp→marketing-director.webp` 等
- **删除 `assets/images/1212.webp`**（125KB，零引用孤儿文件）
- **`docs/check-links.js` → `scripts/check-links.js`**，
  README 与 `path-analysis.md` 路径同步更新
- **修复死链**：`contact-us/` 页 2 个指向已删除 `contact/` 的按钮
  （"填写询盘表单"/"前往询盘页面"）改为调起 `openQuote()` 弹窗

## 当前站点结构约定

```
index.html / hardware.html / team.html / 404.html   # 根级页面
products/ faq/ contact-us/ thank-you/               # 目录式页面
assets/{css,js,images}/                             # 静态资源（英文名 WebP）
scripts/check-links.js                              # 工具脚本
docs/                                               # 规格与记录
```

## 维护须知

1. **部署必须整站同步发布**（HTML 与图片文件名强绑定）
2. 图片缓存一年（immutable），HTML 缓存一小时 —— 老用户短暂引旧图属正常
3. 每次改动链接/文件结构后运行：`node scripts/check-links.js`
4. 上线后到 GSC 验证：`?hl=en` 页不再 noindex；`/contact/` 301 正确；
   `/favicon.ico` 与 404 页正常
5. 新增图片一律用英文 slug 命名，放 `assets/images/`
