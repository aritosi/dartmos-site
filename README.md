# Dartmos 官方网站

Dartmos 的官网源码，随主仓库维护。纯静态 HTML/CSS，无构建步骤、无后端、无 Cookie。公开部署镜像位于 `aritosi/dartmos-site` 的 `main` 分支。

## 线上地址

- 首页：https://aritosi.github.io/dartmos-site/
- 技术支持：https://aritosi.github.io/dartmos-site/support/
- 隐私政策（v2.0）：https://aritosi.github.io/dartmos-site/privacy/
- 用户协议（v2.0）：https://aritosi.github.io/dartmos-site/terms/
- 内容与 AI 说明（v2.0）：https://aritosi.github.io/dartmos-site/content/

## 部署

仓库 `aritosi/dartmos-site` 的 `main` 分支根目录直接作为 GitHub Pages 源。推送 `main` 后由 Pages 自动构建。

```bash
git add .
git commit -m "site: publish official Dartmos website"
git push origin main
```

## 维护约定

- 页面为静态 HTML，样式集中在 `assets/site.css`，不使用 JavaScript。
- 联系邮箱与法律主体：`breezeka@qq.com` / `Dartmos 个人开发者`。
- 隐私政策与用户协议的事实边界以主项目代码为准；涉及数据流、会员权益或第三方服务的改动，先核对代码再更新文案。
- 不展示具体会员价格；价格以 App Store 结算页为准。
