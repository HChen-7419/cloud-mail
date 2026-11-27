<p align="center">
  <img src="doc/demo/logo.png" width="64" alt="Cloud Mail 图标">
</p>

<h1 align="center">Cloud Mail</h1>

<p align="center">基于 Cloudflare 的自托管 Web 邮箱。绑定自己的域名，在同一个工作区管理多个邮箱。</p>

<p align="center">
  <a href="#界面预览">界面预览</a> ·
  <a href="#本地开发">本地开发</a> ·
  <a href="https://docs.skymail.ink">上游部署文档</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  原作者：<a href="https://github.com/aslost">aslost</a> ·
  上游项目：<a href="https://github.com/maillab/cloud-mail">maillab/cloud-mail</a>
</p>

## 界面预览

![Cloud Mail 桌面收件箱：左侧是邮件夹和邮箱列表，右侧是邮件列表](doc/demo/app-desktop.jpg)

<details>
  <summary>查看手机端深色界面</summary>
  <p align="center">
    <img src="doc/demo/app-mobile.jpg" width="350" alt="Cloud Mail 手机收件箱：顶部可切换邮箱，底部导航直达常用邮件夹和写信">
  </p>
</details>

<sub>截图来自当前版本，展示的是模拟邮箱和邮件。</sub>

## 功能概览

- **多邮箱工作区**：切换邮箱，搜索、加星或批量管理邮件；支持草稿和附件。
- **手机端**：底部导航可直达收件箱、星标、草稿和写信。读信独占一屏，返回时保留列表位置。
- **主题**：支持浅色、深色和跟随系统。导航、抽屉和弹窗采用轻薄玻璃效果，邮件列表和正文保持实色。
- **邮件服务**：通过 Cloudflare 接收入站邮件，附件存储在 R2；可按配置使用 Cloudflare Email 或 Resend 发信，以及将来信转发到其他邮箱或 Telegram。
- **管理**：支持用户、角色、邮箱和邮件管理；注册与登录可按配置启用 Turnstile。

## 本地开发

仓库分为 [`mail-vue`](mail-vue/) 前端和 [`mail-worker`](mail-worker/) 后端。使用 Node.js 24 和 pnpm，在仓库根目录运行：

```sh
# 前端构建
pnpm --dir mail-vue install --frozen-lockfile
pnpm --dir mail-vue build

# 收信集成测试（使用本机临时 D1 和 R2）
pnpm --dir mail-worker install --frozen-lockfile
pnpm --dir mail-worker test
```

前端开发服务器使用 `pnpm --dir mail-vue dev`，默认连接 `http://127.0.0.1:8787/api`。需要完整登录和邮件功能时，请先准备本地 Worker；前端开发服务器本身不提供邮件 API。

## 部署与署名

应用运行在 Cloudflare Workers 上，使用 D1、KV 和 R2。正式部署请参阅[上游部署文档](https://docs.skymail.ink)，并按自己的环境配置域名、资源绑定和密钥。不要把生产密钥提交到仓库。

本仓库由 [HChen-7419](https://github.com/HChen-7419) 维护，基于 [aslost](https://github.com/aslost) 的 [Cloud Mail](https://github.com/maillab/cloud-mail) 修改。项目沿用 [MIT 许可证](LICENSE)。
