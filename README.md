# ProjectAss_website（工程助手）

工程助手 App 的 GitHub Pages 项目站：落地页、隐私政策、服务条款、技术支持（中英双语）。
模式与 `Filingo_website` 等站点一致——纯 HTML + CSS，无构建步骤。

## 部署

1. 新建**公开**仓库 `ProjectAss_website`，把本目录内容推到 `main`
2. Settings → Pages → Source 选 `main` / `/ (root)`
3. 等一两分钟，确认以下链接均能打开（不带尾斜杠也可）：
   - `https://wangjin2013.github.io/ProjectAss_website/`
   - `…/privacy.html`、`…/privacy-zh.html`
   - `…/terms.html`、`…/terms-zh.html`
   - `…/support.html`、`…/support-zh.html`

## App Store Connect 填写

| 字段 | 值 |
|---|---|
| 隐私政策 URL | `https://wangjin2013.github.io/ProjectAss_website/privacy-zh.html`（或英文 `privacy.html`） |
| 支持 URL | `https://wangjin2013.github.io/ProjectAss_website/support-zh.html`（或英文 `support.html`） |
| 营销 URL（可选） | `https://wangjin2013.github.io/ProjectAss_website/` |

## 注意

- 本 App 无广告，**不需要** `app-ads.txt`。
- 页面文件名与 App 内链接（如有 `policyURL` 拼接）一一对应，改文件名要同步改 App。
- 中英两个版本要同时改。
- 联系邮箱 `michael.wangjin2012@gmail.com` 需与 App Store Connect 保持一致。
