# lkimuk/ReArk

⭐ 1,072 · C++ · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/lkimuk/ReArk) · 个人维护 · 中文 README

**面向鸿蒙/安卓/iOS 应用的桌面逆向与 AI 辅助分析工具**

桌面端逆向工程工具，支持打开 HarmonyOS NEXT（hap/app/abc）、Android（apk/aab）、iOS（ipa）包及 PE/ELF/Mach-O 原生二进制，查看代码、资源、签名与元数据，提供反汇编与反编译输出。可通过 HDC/ADB 连接设备进行安装、截屏、日志读取与实时投屏。内置 ReArk Agent，可就当前包进行上下文问答并按需取用分析证据，支持 OpenAI 兼容接口与本地 Ollama 模型。提供 Windows/macOS/Linux 安装包，使用范围限定于合法授权的逆向与安全研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 HarmonyOS NEXT、Android、iOS 包与原生 PE/ELF/Mach-O 二进制的统一查看与反编译
- ReArk Agent 上下文问答，检索包文件、反汇编与反编译证据，支持本地 Ollama 模型
- HDC/ADB 设备连接：安装、日志、UI 检查、实时投屏与键鼠控制
- HarmonyOS 签名材料配置、重签名与重打包

## 适用场景

- 分析鸿蒙/安卓/iOS 应用的结构、权限与签名
- 配合 Agent 阅读 反汇编与反编译输出研究应用逻辑
- CTF 题目与授权范围内的安全研究
- 通过投屏与日志在真机上调试应用行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: ReArk is a desktop reverse engineering and AI-assisted analysis tool for HarmonyOS NEXT, Android, and iOS applicatio
> L44: **ReArk Agent**
> L49: - Use supported model providers, including OpenAI-compatible endpoints and local Ollama models

## 星数曲线

```mermaid
xychart-beta
    title "lkimuk/ReArk 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 965 --> 1073
    line [974, 977, 982, 987, 988, 990, 992, 995, 996, 999, 1000, 999, 1007, 1020, 1024, 1027, 1029, 1048, 1051, 1050, 1051, 1054, 1064, 1064]
```

2026-11-18 974 → 2026-12-17 1,064（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7431283b5eda` · [字段定义](../../DATASET.md)*
