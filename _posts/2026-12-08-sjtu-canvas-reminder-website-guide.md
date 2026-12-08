---
layout: post
title: "SJTU Canvas 签到提醒：官网与交互式教程上线"
subtitle: "从屏幕扫码到自动签到、课程监控与课前提醒"
description: "整理 SJTU Canvas 签到提醒的最新进展：项目官网、交互式教程、可视化 ZBar 扫码、可选自动签到、直播追帧与手机推送，以及明确的隐私边界。"
date: 2026-12-08 13:00:00 +0800
author: determine
tags: [项目, 开源, 浏览器扩展, 上海交大]
---

把 [SJTU Canvas 签到提醒](https://github.com/determine123/sjtu-canvas-reminder) 的入口整理好了：现在有单独的[项目官网](https://determine123.github.io/sjtu-canvas-reminder/)介绍功能与工作流，也有可直接浏览的[交互式教程](https://determine123.github.io/sjtu-canvas-reminder/guide/)——侧边目录、章节搜索、代码复制、明暗主题和移动端适配都在里面。官网链接已设为 GitHub 仓库 About 中的 Website。

这个项目最初是 Canvas 签到表格监控和桌面提醒。这一轮把旧项目 `SJTU_SignIn_Monitor` 的能力并了进来，扩展升级到 **2.8.0**，不再只是“看到签到活动提醒你”，而是把从发现签到码到完成签到的整条链路串起来。

## 现在能做什么

- **可视化扫码**：用系统共享选择器捕获课堂标签页、窗口或屏幕，ZBar + jsQR 本地识别多个二维码，支持框选放大和原始截图诊断；截图只在本机解码，不上传。
- **自动签到（可选）**：读取当前 Edge 的学校登录状态，向固定学校签到接口提交，严格检查返回结果；没有有效签到码不会提交。
- **直播追帧**：在交大直播页以 1.25× 追近直播边缘，接近边缘、暂停、缓冲或超过 25 秒后自动恢复原倍速。
- **识别后刷新直播**：从直播页打开扫描器时，可勾选“发现签到码后刷新原直播并追帧”，一次共享只自动刷新一次，先保留签到链接。
- **课程监控与课前提醒**：读取 Canvas 签到表格，按页面文字区分雷达、数字、二维码或未知类型；按北京时间提前提醒，分钟数可在 0–120 之间调整，支持单双周、起止日期与临时停课。
- **手机推送（可选）**：可填 PushPlus、Server酱、Telegram 密钥，只发签到变化、上课提醒和测试消息，失败不重试。

独立的 `qiandao.sjtu.edu.cn/qd.php` 签到码会单独提示并给出手动打开入口，不会自动提交。数字码也只做分类提示，不生成或伪造定位坐标。

## 安装与文档

在 Edge 打开 `edge://extensions`，开启开发人员模式，选择“加载解压缩的扩展”，选中**直接包含 manifest.json 的文件夹**即可。不要直接选 ZIP；更新同一目录后点“重新加载”可以保留浏览器设置。

完整的安装、扫码、追帧、语音字幕、自动签到、表格监控、推送配置、隐私边界与排错说明，都写在[交互式教程](https://determine123.github.io/sjtu-canvas-reminder/guide/)里；源码中还保留 [Markdown 源文档](https://github.com/determine123/sjtu-canvas-reminder/blob/main/docs/%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B.md)，修改后运行 `python docs/build.py` 可重新生成网页。

这个项目由个人维护，与上海交通大学官方无隶属关系。
