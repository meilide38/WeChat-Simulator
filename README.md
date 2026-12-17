<div align="center">
  <img src="https://api.dicebear.com/9.x/icons/svg?seed=WeChat&backgroundColor=07C160" width="120" height="120" alt="Logo">

  <h1>📱 精装朋友圈 (WeChat Simulator)</h1>

  <p>
    <b>基于 Vue 3 + Tailwind CSS 的高保真微信模拟器（单文件 HTML 版 · V10.1.0）</b>
  </p>
  <p>
    内置上帝模式控制台 · 转账/红包 · 朋友圈九宫格 · 深色模式 · 一键导出高清截图
  </p>

  <p>
    <img src="https://img.shields.io/badge/Vue.js-3.0-4FC08D?style=flat-square&logo=vue.js" alt="Vue 3">
    <img src="https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwindcss" alt="Tailwind CSS">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square&logo=license" alt="License">
    <img src="https://img.shields.io/badge/Single_File-HTML-orange?style=flat-square&logo=html5" alt="Single File">
  </p>
</div>

## 📖 项目简介 (Introduction)

Demo: https://meilide38.github.io/WeChat-Simulator/

基于 **Vue 3** 和 **Tailwind CSS** 构建的单文件微信 8.0+ 模拟器（**零构建、下载双击即用**），内置 **上帝模式 (God Mode)** 控制台，适合 UI 研究、剧本演示与前端学习。

> [!WARNING]
> **免责声明**：本项目仅供编程学习、UI 研究及测试使用。**严禁用于任何非法用途（如伪造财产证明、诈骗等）**，使用者需自行承担因不当使用产生的一切法律责任。

## ✨ 核心特性 (V10.1.0)

- **完整页面与状态栏保真**：微信列表、通讯录、发现（朋友圈 / 扫一扫 / 搜一搜 / 视频号 / 小程序）、我（服务与钱包），所有子页面均完整保留顶部状态栏（修复 Issue #1）。
- **微信特色消息全套**：文字、图片、自定义秒数语音、**转账气泡**、**红包气泡**（点击确认收款并联动钱包余额）、**时间分割线**、**撤回提示**、**拍一拍**，以及单条消息悬停编辑/删除。
- **朋友圈导演模式**：支持一次上传最多 **9 张图片**（自动按微信 1/4/9 宫格排版）、自定义封面、伪造任意身份发动态、批量伪造点赞与评论。
- **本地二维码识别与模拟支付**：可用摄像头扫描、上传二维码图片或粘贴原始内容；二维码在浏览器本地解码，输入金额后只显示“模拟支付成功”，不调用微信/支付宝支付接口、不扣款、不通知商户。二维码为动态码、加密码或特殊格式时，商户名称可能无法识别。
- **上帝控制台（响应式居中面板）**：桌面与手机均居中显示，面板内容独立滚动，底部“完成 / 关闭控制台”操作固定可见；支持深色模式、高清截图、自动本地保存和剧本 JSON 导入/导出。
- **网页全屏**：左下角按钮尝试调用浏览器全屏 API；是否能隐藏浏览器系统栏取决于浏览器支持。

## 🚀 快速开始 (Quick Start)

1. 直接下载本仓库的 `index.html`，双击用 Chrome / Edge / Safari 打开即可运行。
2. 部署到 GitHub Pages：在仓库 `Settings → Pages` 中选择 `main` 分支根目录，无需重命名即可直接上线。
3. 摄像头扫描需要 HTTPS（例如 GitHub Pages）和浏览器摄像头授权；也可以直接上传二维码图片或粘贴二维码原始内容。

## 🏷️ 版本与发布

- 当前版本以根目录 `VERSION` 文件为唯一来源，使用 `MAJOR.MINOR.PATCH` 格式。
- 发布时创建同版本 Tag（例如 `v10.1.0`），GitHub Release 标题与网页 ZIP 发布包均使用同一版本号。
- 普通代码提交和 PR 不会触发构建或发布。
- 只有在默认分支合并发布配置后，进入 **Actions → Manual Web Release → Run workflow**，勾选确认后手动发布。
- 本项目是静态网页，Release 附件是网页 ZIP 包，不是 APK。

## 📄 License

MIT License © 2025 | Made with ❤️ by Creole
