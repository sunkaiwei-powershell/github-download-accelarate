# 🚀 GitHub 下载加速器

<div align="center">

![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)
![Release](https://img.shields.io/badge/release-v4.1-brightgreen.svg)

**🇨🇳 专为国内开发者设计的 GitHub 文件下载加速工具**

[功能特性](#-功能特性) • [快速开始](#-快速开始) • [使用指南](#-使用指南) • [工作原理](#-工作原理) • [贡献指南](#-贡献指南) • [许可证](#-许可证)

</div>

---

## 📖 项目概述

`GitHub 下载加速器` 是一款基于 Python + tkinter 的图形化桌面工具，旨在解决国内用户从 GitHub 下载 Release 附件、Raw 文件、源码压缩包时遇到的 **速度极慢** 和 **频繁中断** 问题。

与市面上其他加速工具不同，它内置了 **75+ 个镜像站**，并采用 **多线程并发测速 + 后台动态切换** 策略，始终自动选择当前网络环境下最快的镜像节点，确保下载任务稳定、高效完成。

### ✨ 功能特性

| 特性 | 说明 |
|------|------|
| 🚀 **一键智能下载** | 输入 GitHub 链接，点击按钮即可自动测速并选择最快镜像下载 |
| 📊 **实时测速表格** | 以表格形式直观展示所有镜像站的延迟和速度，支持鼠标滚轮滚动 |
| 🔄 **后台动态切换** | 下载过程中每 12 秒自动后台测速，发现更快镜像时无缝切换（断点续传） |
| 🔁 **指数退避重连** | 网络异常时自动重试，最多 5 次，延迟逐渐增加，避免无效请求 |
| 💾 **断点续传** | 支持从上次中断的位置继续下载，节省时间和流量 |
| 🖥️ **Windows 高 DPI 适配** | 完美适配高分屏显示，界面清晰不模糊 |
| 📈 **实时下载统计** | 显示已下载大小、当前速度、剩余大小、进度百分比 |
| 📋 **智能 URL 解析** | 自动识别 Release / Archive / Raw / Blob / 仓库 链接 |

## 特别说明
镜像站的速度很不稳定，一会可能是20mb/s，一会可能是30kb/s，请大家使用的时候耐心一点，谢谢！
---

## ⚡ 快速开始

### 前提条件

- **操作系统**：Windows 7+ / macOS / Linux（支持 tkinter 的 Python 环境）
- **Python 版本**：Python 3.8 或更高版本

### 安装与运行

#### 方式一：直接运行源码（推荐开发者）

```bash
# 克隆仓库
git clone https://github.com/sunkaiwei-powershell/github-download-accelerator.git
cd github-download-accelerator



# 运行程序
python github_downloader.py
