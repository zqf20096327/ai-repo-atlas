# Buddy-Further/hachimia

⭐ 41 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Buddy-Further/hachimia) · [官网](https://github.com/Buddy-Further/hachimia/releases/latest) · 个人维护 · 中文 README

**把 Android 手机变成本地 AI 编程工作站的客户端**

Android 原生应用，在本机以无 root、无 proot 方式运行约 250 个 Termux 包（clang、Python、Node、OpenJDK 等），并搭载官方未修改的 Antigravity CLI（agy），可并行接入 DeepSeek、OpenAI 兼容 API、Gemini 或本地 llama.cpp，最多 16 路并发会话。支持在设备上构建签名 APK，可选 Chromium、Blender、Godot、LibreOffice、ffmpeg 等模块，含系统闹钟定时自主任务与可选 Device Tools MCP。通过本地回环 OpenAI 兼容桥接传递 API key（不落盘），零遥测、无后端服务器。核心认证与调度策略以 Lean 4 形式化验证（391 条定理）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 root 在设备上运行约 250 个原生 Linux 包并构建签名 APK
- 并行多模型会话：agy、DeepSeek/OpenAI 兼容 API、Gemini、本地 llama.cpp，最多 16 路并发
- RAM-only 127.0.0.1 OpenAI 兼容桥接，API key 不写盘，零遥测
- 391 条 Lean 4 形式化定理机器校验核心策略（0 sorry）

## 适用场景

- 在没有电脑的情况下在手机上编写、编译代码并构建 APK
- 让 AI 编程代理在本地工具链上执行任务而非云端沙箱
- 夜间定时执行自主代码审计任务
- 在离线环境下用 llama.cpp 配合本地工具链工作

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Turn your Android phone or tablet into a real local AI coding workstation: run the official unmodified Antigravity
> L39: |**Every model in parallel — zero middleman**|Mix & match **official unmodified Google `agy`** (Free / Pro / Ultra 
> L67: > hachimia is an independent, third-party project and is not affiliated with Google. It runs the **official, unmodi

## 星数曲线

```mermaid
xychart-beta
    title "Buddy-Further/hachimia 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 22 --> 42
    line [23, 32, 34, 40, 41]
```

2026-12-12 23 → 2026-12-16 41（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4dcafdc052cd` · [字段定义](../../DATASET.md)*
