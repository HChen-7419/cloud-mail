<h1 align="center"><img src="doc/demo/readme-cover.png" width="100%" alt="Cloud Mail：用自己的域名收发邮件"></h1>

<p align="center">基于 Cloudflare 的自托管 Web 邮箱，在一个工作区管理多个邮箱。<br>
Apple Glass 界面，为手机重做收件箱、读信和写信。</p>

<p align="center">
  <a href="#这个-fork-改了什么">本版改动</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="#部署与升级">部署与升级</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/HChen-7419/cloud-mail">Henry 的优化版</a> ·
  <a href="https://github.com/maillab/cloud-mail">原作者的仓库</a>
</p>

## 这个 Fork 改了什么

本版基于 [maillab/cloud-mail](https://github.com/maillab/cloud-mail) `v3.6.0`。多邮箱、星标、附件、发信和转发是上游已有的能力；这个 Fork 改造的是**日常操作体验**和**带附件邮件的入库流程**。

| 场景 | 本版做的改动 |
| :--- | :--- |
| **手机收件箱** | 常用邮件夹与写信移到底栏，切换邮箱和「更多」从底部打开。邮件列表默认不显示复选框，点「选择」才进入批量操作。 |
| **手机读信与写信** | 读信独占一屏，返回时保留列表滚动位置。发送放在写信页顶部，窄屏格式工具收入菜单，编辑区随键盘造成的可视区域变化调整。 |
| **桌面与主题** | 整理导航、邮箱栏和内容区的层级；玻璃效果用于导航和浮层，列表与正文保持实色。主题可选浅色、深色或跟随系统，并记住偏好。 |
| **弹窗与项目入口** | 确认框和添加邮箱弹窗不再随桌面窗口拉宽；手机上表单纵向排列，删除使用醒目的危险按钮。「关于」只保留版本和 GitHub；移除的是 Telegram、捐助与帮助入口，邮件转发和 GitHub 登录能力不变。 |
| **带附件的来信** | 附件写入失败时重试一次；附件索引和邮件完成状态在同一批 D1 事务中提交。如果仍失败，邮件不会出现在收件箱里，也不会推送或转发。未完成的邮件不会被定时任务标为成功；本版未加入后台自动补投。 |

可查看[与上游基线的代码差异](https://github.com/HChen-7419/cloud-mail/compare/73678562ad2349c1e24935d0f8b8d3d303bfbdc5...9f2122f73f3ef06c59dba7c44584efa146fd21b1)。前端已用模拟邮件在 Chromium 验证手机与桌面的主要操作；收信流程通过了 5 项本地集成测试。这些验证不包含真机 Safari 或正式环境的端到端收发。

## 界面预览

以下均为项目在浏览器里的实际运行截图，使用本地演示账号和邮件，不含生产数据。点击图片可查看原图。

### 桌面

[![桌面收件箱：导航、邮箱列表和邮件列表并排显示](doc/demo/app-desktop.jpg)](doc/demo/app-desktop.jpg)

<p align="center">
  <a href="doc/demo/app-reader-desktop.jpg"><img src="doc/demo/app-reader-desktop.jpg" width="47%" alt="桌面读信：邮件正文与可下载附件"></a>
  <a href="doc/demo/app-login.jpg"><img src="doc/demo/app-login.jpg" width="47%" alt="桌面登录：邮箱和密码表单"></a>
  <br><sub>桌面读信与附件 · 登录页</sub>
</p>

### 手机

<p align="center">
  <a href="doc/demo/app-mobile.jpg"><img src="doc/demo/app-mobile.jpg" width="37%" alt="手机深色收件箱：顶部显示当前邮箱，底栏直达常用邮件夹和写信"></a>
  <a href="doc/demo/app-reader-mobile.jpg"><img src="doc/demo/app-reader-mobile.jpg" width="37%" alt="手机深色读信：邮件正文全屏显示，顶部可以返回收件箱"></a>
  <br><sub>深色收件箱 · 全屏读信</sub>
</p>

<p align="center">
  <a href="doc/demo/app-compose-mobile.jpg"><img src="doc/demo/app-compose-mobile.jpg" width="37%" alt="手机写信：发送操作置于顶部，编辑器工具栏适配窄屏"></a>
  <a href="doc/demo/app-mailboxes-mobile.jpg"><img src="doc/demo/app-mailboxes-mobile.jpg" width="37%" alt="手机邮箱切换：从底部弹出邮箱列表"></a>
  <br><sub>写信 · 底部切换邮箱</sub>
</p>

## 部署与升级

**新部署**：按[上游部署文档](https://docs.skymail.ink)配置 Cloudflare Worker、域名、邮件路由、数据存储和密钥。本仓库保留上游的部署架构。

**已有部署**：先备份 D1、KV 和实际使用的附件存储；升级时保留原有资源绑定、站点域名和收信路由。建议在隔离环境验证迁移，再用原账号检查登录、旧邮件、历史附件及新邮件收发。

> [!IMPORTANT]
> 本 Fork 相对 `v3.6.0` 没有新增数据库结构变更，但从 `v3.0.0` 等较旧版本升级仍需执行上游的增量迁移。切换前也要核对新版实时推送依赖的 `ws` / `MailHub` Durable Object 绑定，不能只替换前端文件。

## 本地开发

[`mail-vue`](mail-vue/) 是 Vue 前端，[`mail-worker`](mail-worker/) 是 Cloudflare Worker 后端。使用 Node.js 24 和 pnpm，在仓库根目录运行：

```sh
# 前端构建
pnpm --dir mail-vue install --frozen-lockfile
pnpm --dir mail-vue build

# 本地收信集成测试，使用临时 D1 和 R2
pnpm --dir mail-worker install --frozen-lockfile
pnpm --dir mail-worker test
```

运行 `pnpm --dir mail-vue dev` 启动前端预览。登录和邮件功能需要单独运行本地 Worker；前端默认连接 `http://127.0.0.1:8787/api`。

## 致谢

感谢原作者 @aslost 创建 Cloud Mail，并开放了自托管邮件服务的实现。[原作者主页](https://github.com/aslost) · [上游仓库](https://github.com/maillab/cloud-mail)

这个 Fork 由 [HChen-7419](https://github.com/HChen-7419) 维护，沿用上游的 [MIT 许可证](LICENSE)。

---

<p align="center">
  <strong>保持好奇 無限进步</strong><br>
  <sub>Built with intention. Refined through use.</sub>
</p>
