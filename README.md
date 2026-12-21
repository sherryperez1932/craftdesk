# 简造工坊 CraftDesk — 项目结构与免费上线指南

## 文件结构
- `index.html`：X Bio 唯一承接落地页（工具货架 + L2 工具箱展示 + L3 48h 定制与私信需求单生成器）
- `threadcraft.html`：第 1 号免费引流爆款工具（X 权重字符精准切分 + 2026.12 风控体检雷达 + 4:5/16:9 金句卡片 PNG 导出）
- `styles.css`：瑞士工业纸感设计系统（纯原生 CSS，零构建步骤、秒开）
- `assets/avatar.jpg`：X 头像（1:1）
- `assets/banner.jpg`：X 主页 Banner（左下角已留白避开头像遮挡）

## 零成本免费上线方式（任选其一）
1. **GitHub Pages（最推荐，已连接 GitHub 插件）**：新建公开仓库并推送本目录所有文件，在仓库 Settings → Pages 开启 `main` 分支根目录托管，几分钟即可获得 `https://<username>.github.io/<repo>/` 免费 HTTPS 线上链接。
2. **Cloudflare Pages**：将本目录直接拖拽上传到 Cloudflare Pages，即可获得极速全球 CDN 分发与免费 HTTPS 域名。

## 个性化配置状态
1. X Handle 已统一配置为 `@CraftDeskLab`（含 `threadcraft.html` 默认署名与 `index.html` 私信跳转链接 `https://x.com/CraftDeskLab`）。
2. 待第 2–4 周上架 L2 付费工具箱后，将 `index.html` 中的 `#btnBuyKit` 替换为你的 Gumroad / Lemon Squeezy 购买链接即可。
