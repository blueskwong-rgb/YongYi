# 永益吹塑官网（Yongyi Blow Molding）

专业吹塑加工企业官网 —— 纯静态多语言站点（中文 / English / Español）。

- 线上地址：https://yy-hz.com
- 技术栈：原生 HTML + CSS + JavaScript（无构建工具）
- 运行环境：Apache / LiteSpeed（由 `.htaccess` 控制重写、缓存与安全头）

## 目录结构

```
├── index.html            # 首页
├── hardware.html         # 硬件实力
├── team.html             # 领导团队
├── 404.html              # 自定义 404 页（ErrorDocument）
├── products/             # 产品页（index + 12 个产品详情）
├── faq/                  # 常见问题
├── contact-us/           # 联系我们
├── thank-you/            # 表单提交成功页（robots 屏蔽）
├── assets/
│   ├── css/main.css      # 全站样式
│   ├── js/main.js        # 交互 + i18n 词典
│   └── images/           # WebP 图片、favicon
├── docs/                 # 设计规格与实施计划
├── scripts/
│   └── check-links.js    # 链接检查工具脚本
├── robots.txt            # 允许全站抓取（含 ?hl= 与 /assets/）
├── sitemap.xml           # 站点地图（含 hreflang 组）
└── .htaccess             # 重写规则、缓存、安全头
```

## 多语言机制

- **路径前缀**：`/zh/`、`/en/`、`/es/`（`.htaccess` 内部重写到对应 HTML）
- **查询参数**：`?hl=zh|en|es`，前端 JS 按参数切换 `data-i18n` 文案，允许抓取与收录
- **hreflang**：每页 `<link rel="alternate">` 声明 zh / en / es / x-default
- i18n 词典集中在 `assets/js/main.js`

## SEO 配置要点

| 配置 | 位置 | 说明 |
|---|---|---|
| robots.txt | 根目录 | 全站允许，仅屏蔽 `/thank-you/` |
| sitemap.xml | 根目录 | 全部索引页 + hreflang 组 |
| canonical | 各页面 head | 指向干净 URL |
| 301 规则 | `.htaccess` | `.html` → 干净 URL、强制 HTTPS、补尾斜杠 |
| 结构化数据 | 各页面 head | JSON-LD（Organization / Product 等） |

## 部署

将整个目录上传至虚拟主机站点根目录（public_html）即可，无需构建。
`.htaccess` 中已禁用 LiteSpeed Cache 与 mod_pagespeed（会破坏内联脚本）。

## 常用维护

```bash
# 检查站内链接（需 Node.js）
node scripts/check-links.js
```
