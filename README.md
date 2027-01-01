<p align="center">
  <img src="assets/icon.png" width="120" height="120" alt="烂笔生花应用图标">
</p>

<h1 align="center">烂笔生花</h1>

<p align="center">一个安静的中文写作工具：本地优先、自动保存、设备内校对，AI 作为可选的一支笔。</p>

<p align="center">
  <a href="https://github.com/Bobnb25/lanbishenghua/releases/download/v1.0.35/lanbishenghua-1.0.35.apk"><strong>下载 Android 版（1.0.35 · 仅几百 KB）</strong></a>
  &nbsp;·&nbsp;
  <a href="https://bobnb25.github.io/lanbishenghua/">应用主页</a>
  &nbsp;·&nbsp;
  <a href="https://bobnb25.github.io/lanbishenghua/privacy.html">隐私政策</a>
</p>

## 界面

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/screenshots/writing.jpg" alt="正文写作" width="100%"><br><sub>正文写作</sub></td>
    <td align="center" width="50%"><img src="assets/screenshots/outline-map.jpg" alt="大纲与思维导图" width="100%"><br><sub>大纲 · 思维导图</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="assets/screenshots/ai-assistant.jpg" alt="AI 写作助手" width="100%"><br><sub>AI 写作助手</sub></td>
    <td align="center" width="50%"><img src="assets/screenshots/ai-settings.jpg" alt="连接 AI 写作助手" width="100%"><br><sub>连接自己的 AI</sub></td>
  </tr>
</table>

## 下载

前往 [Releases](https://github.com/Bobnb25/lanbishenghua/releases) 下载最新 APK，或直接下载当前版本：

- 版本：**1.0.35**（versionCode 36，2027-01-01）
- 更新：新增本地字体导入与切换；修复 WebView 字体加载异常并支持自动恢复；包含外观与字号、六步新手教程
- 安装包：`lanbishenghua-1.0.35.apk`
- 大小：仅几百 KB（169,095 字节）
- 系统要求：Android 6.0 及以上
- SHA-256：`64ccd960db4543212b84b29ccc915df76e3505336738b40ec9813982db86360e`

应用包名为 `com.perhaps.mowen`，可覆盖安装旧版本，作品与设置会保留。

## 应用主页

可以在浏览器中打开 GitHub Pages 主页，查看功能简介与下载入口：

<https://bobnb25.github.io/lanbishenghua/>

## 可以做什么

- 作品与草稿保存在本机，离线也能写作
- 自动保存，不需要反复手动保存
- 标点、错别字与常见语病在设备内校对
- 大纲模式与思维导图
- AI 续写、润色、提纲、看文风，可接自己的 OpenAI 兼容接口
- TXT 导入与分享导出
- 横竖屏自由切换，横屏时菜单栏移到左侧

## 隐私

- 无需账号，没有广告、统计与第三方 SDK
- 作品、设置与校对结果保存在这台设备上
- 只有主动使用 AI 时，文本才会发送到你自己填写的接口地址，不经过开发者服务器
- API 密钥由 Android Keystore 加密保存，不进入作品数据和系统云备份
- 仅使用网络相关权限（INTERNET、ACCESS_NETWORK_STATE）；导入导出由系统文件选择器授权，不扫描其他文件

首次启动会显示隐私同意弹窗，同意后才能进入应用。完整说明见 [隐私政策](https://bobnb25.github.io/lanbishenghua/privacy.html)。

## 使用 AI

在应用内进入「设置」→「连接 AI 写作助手」，填写接口地址、模型名和 API 密钥，支持自定义请求头与额外 JSON 参数。应用不内置任何 API 密钥，也不提供代理服务器。

## 说明

本仓库当前用于发布安装包、应用主页与隐私政策，**不包含完整源码**。APK 由开发者自有签名密钥签名，后续更新需要保持同一签名。

## 反馈

- 邮件：[Bobnb25@outlook.com](mailto:Bobnb25@outlook.com)
- Issue：<https://github.com/Bobnb25/lanbishenghua/issues>
