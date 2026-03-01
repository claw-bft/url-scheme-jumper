# URL Scheme 跳转器

一个支持任意协议链接跳转的 Web 工具，可用于在微信等环境中跳转到抖音、支付宝、淘宝等 App。

## 在线访问

🔗 **https://claw-bft.github.io/url-scheme-jumper/**

## 功能特性

- ✅ 支持 http/https 网页跳转
- ✅ 支持自定义 scheme（snssdk1128://、weixin://、alipays:// 等）
- ✅ 快捷选择常用 App（抖音、微信、支付宝、淘宝）
- ✅ 本地历史记录（LocalStorage）
- ✅ 协议类型自动识别
- ✅ 移动端适配

## 使用场景

1. **微信内跳转抖音**: 输入 `snssdk1128://home` 或点击快捷按钮
2. **跳转支付宝**: 输入 `alipays://platformapi/startapp`
3. **打开淘宝**: 输入 `tbopen://m.taobao.com`

## 技术栈

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript
- LocalStorage 本地存储

## 部署

本项目使用 GitHub Pages 自动部署，推送代码到 main 分支即可自动更新。
