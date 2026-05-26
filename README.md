# 网站缩略图生成工具

一个轻量级的多设备网站预览工具，可在桌面端、笔记本、平板和手机四种设备视图中同步预览任意网站。

演示地址：https://webpreview.937788.xyz/

## 功能特性

- **四设备同步预览**：同时展示桌面显示器、笔记本电脑、iPad 平板和 iPhone 手机的预览效果
- **实时切换网址**：输入目标网站地址，点击 GO 按钮即可即时更新所有设备视图
- **智能协议补全**：自动为缺少 `http://` 或 `https://` 的网址补全协议头
- **响应式布局**：支持桌面端堆叠展示和手机端横向滑动浏览
- **纯前端实现**：无需后端服务，直接部署到任意静态托管平台

## 快速开始

### 本地预览

直接双击 `index.html` 文件。

### 部署上线

将项目文件上传至任意静态托管服务即可：

## 文件结构

```
.
├── index.html          # 主页面
├── css/
│   └── ami.css         # 样式文件
├── images/
│   ├── background.jpg              # 背景图
│   ├── iphone-optimised.png        # 手机外壳
│   ├── ipad-optimised.png          # 平板外壳
│   ├── laptop-screen-optimised.png # 笔记本外壳
│   └── large-screen-optimised.png  # 显示器外壳
└── fonts/
    └── Roboto-Medium-webfont.*     # 字体文件
```

## 使用说明

1. 在输入框中填入目标网站地址（如 `www.937788.xyz`）
2. 点击 **GO** 按钮
3. 四个设备视图将同步加载并显示该网站

> **注意**：部分网站因安全策略（如 `X-Frame-Options: DENY`）限制，无法在 iframe 中加载预览，此时设备视图会显示空白。

## 技术栈

- HTML5
- CSS3（Transform、Media Queries）
- 原生 JavaScript（无框架依赖）

# 截图

![截图](截图.jpg)
