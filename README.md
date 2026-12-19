# 闹钟与生辰钟 — 桌面程序及单文件网页版

本仓库包含两个 Windows 桌面程序的原程序，以及对应的零依赖单文件网页版。

## 最新版下载（按编程语言分类）

下表为本仓库各产品的最新版下载直链。每个发布页都保留了历史版本，点击「发布页」可下载旧版。

### C++（原生 Win32）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| 闹钟 C++ v1.0.0 | alarm-cpp-v1.0.0 | [alarm_cpp_v1.0.0.exe](https://github.com/xuanhhx/alarms-clock-web/releases/download/alarm-cpp-v1.0.0/alarm_cpp_v1.0.0.exe) | [releases](https://github.com/xuanhhx/alarms-clock-web/releases) |
| 生辰钟 C++ v1.0.0 | ageclock-cpp-v1.0.0 | [ageclock_cpp_v1.0.0.exe](https://github.com/xuanhhx/alarms-clock-web/releases/download/ageclock-cpp-v1.0.0/ageclock_cpp_v1.0.0.exe) | [releases](https://github.com/xuanhhx/alarms-clock-web/releases) |

### Python（PyInstaller 单文件）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| 闹钟 v2.1.0 | alarm-v2.1.0 | [alarm_v2.1.0.exe](https://github.com/xuanhhx/alarms-clock-web/releases/download/alarm-v2.1.0/alarm_v2.1.0.exe) | [releases](https://github.com/xuanhhx/alarms-clock-web/releases) |
| 生辰钟 v1.1.0 | ageclock-v1.1.0 | [ageclock_v1.1.0_final.exe](https://github.com/xuanhhx/alarms-clock-web/releases/download/ageclock-v1.1.0/ageclock_v1.1.0_final.exe) | [releases](https://github.com/xuanhhx/alarms-clock-web/releases) |

### Web（单文件 HTML）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| 闹钟网页版 v2.0.0 | alarm-v2.0.0 | [alarm_v2_web.html](https://github.com/xuanhhx/alarms-clock-web/releases/download/alarm-v2.0.0/alarm_v2_web.html) | [releases](https://github.com/xuanhhx/alarms-clock-web/releases) |
| 生辰钟网页版 v1.1.0 | ageclock-v1.1.0 | [ageclock_web.html](https://github.com/xuanhhx/alarms-clock-web/releases/download/ageclock-v1.1.0/ageclock_web.html) | [releases](https://github.com/xuanhhx/alarms-clock-web/releases) |

> 全仓库、全语言的最新版汇总见 [weo 仓库 README](https://github.com/xuanhhx/weo#最新版下载按编程语言分类)。

## 文件说明

| 文件 | 说明 |
|---|---|
| `闹钟_v2.exe` | 闹钟桌面程序原文件（倒计时 / 闹钟双标签页、任务管理、开机自启动） |
| `生辰钟.exe` | 生辰钟桌面程序原文件（年龄精确显示、天数统计、生日祝福） |
| `闹钟_v2_网页版.html` | 闹钟的独立网页版，双击即可在浏览器中运行 |
| `生辰钟_网页版.html` | 生辰钟的独立网页版，双击即可在浏览器中运行 |

## 网页版特性

- **完全单文件**：HTML 内嵌全部结构、样式与脚本，不依赖任何外部框架、库、CDN 或后端服务。
- **数据本地持久化**：原程序的 JSON / INI 配置改为浏览器 `localStorage`。
- **声音提示**：使用 Web Audio API 合成，替代原程序的 `winsound`。
- **桌面专属功能**：如注册表开机自启动，在网页环境中保留开关交互并给出限制提示。

## 使用方式

直接用浏览器打开对应的 `.html` 文件即可，无需安装或构建。
