# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

单文件番茄钟应用（`pomodoro.html`），纯 HTML/CSS/JS，零依赖，直接在浏览器中打开即可使用。

## 开发

- 没有构建步骤、包管理器或测试框架
- 直接编辑 `pomodoro.html`，在浏览器中打开即可预览
- 所有代码（HTML/CSS/JS）都在单一文件中

## 代码架构

核心是一个 `PomodoroApp` 类，掌管整个应用：

- **状态管理** — 通过 `this.state` （`STATE` 常量：`IDLE` / `WORKING` / `SHORT_BREAK` / `LONG_BREAK` / `PAUSED`）驱动 UI 更新。`updateUI()` 方法用状态→配置的映射对象派生出按钮状态、标签等，避免了 if/else 链
- **持久化** — 设置和统计数据通过 `localStorage` 分别存储在 `pomodoro_settings` 和 `pomodoro_stats` 两个 key 下
- **计时器** — `setInterval`（1 秒粒度），通过 `tick()` 驱动。`switchPhase()` 在工作/休息之间交替，长休息由 `longBreakInterval` 控制节奏
- **环形进度条** — SVG circle，`stroke-dasharray` 固定为 `2*PI*118 ≈ 741.4`，通过 `stroke-dashoffset` 控制进度
- **音效** — Web Audio API 生成合成音调（正弦波振荡器 + gain envelope），不依赖音频文件
- **桌面通知** — 标准 Notification API

## 键盘快捷键

| 按键 | 功能 |
|------|------|
| 空格 | 开始 / 暂停 |
| R | 重置 |
| S | 跳过当前阶段（仅在非空闲/暂停时有效） |

焦点在输入框内时不触发快捷键。
