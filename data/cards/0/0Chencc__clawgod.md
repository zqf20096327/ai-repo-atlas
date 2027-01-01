# 0Chencc/clawgod

⭐ 2,403 · JavaScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/0Chencc/clawgod) · [官网](http://clawgod.0chen.cc) · 个人维护 · 中文 README

**给官方 Claude Code 打运行时补丁：解锁功能并增强隐私防护**

对官方 Claude Code 的 Bun 独立二进制做运行时补丁，随版本更新自动重新提取和打补丁。功能上解锁隐藏命令、Agent Teams、auto-mode 等特性；移除部分内置限制指令；默认启用位置/代理信号中和与 Git origin 环境头阻断等隐私防护；并修复 Bun 运行时下的 Glob/Grep 工具与 TUI 渲染问题。支持通过 provider.json 配置任意 Anthropic 兼容端点或 OpenAI Chat Completions 网关。macOS/Linux 用脚本安装，Windows 提供 PowerShell 安装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时补丁随 Claude Code 升级自动重新打补丁
- 默认隐私防护：中和位置/代理检测信号、阻断 Git origin 环境头收集
- 解锁 24+ 隐藏命令、Agent Teams、auto-mode 等
- 内置回环代理支持 Anthropic Messages 与 OpenAI Chat Completions 双协议

## 适用场景

- 使用第三方 Anthropic 兼容端点运行 Claude Code
- 屏蔽客户端上传的地理位置与环境元数据
- 使用第三方 API 时启用 auto-mode 等受限功能

## 场景标签

 · 领域:LLM 基础设施/开发工具

## 证据(README 行号)

> L13: **This is NOT a third-party Claude Code client.** ClawGod is a runtime patch applied on top of the official Claude 
> L106: |**Third-Party Cache Fix**|Auto-disables `x-anthropic-billing-header` when `baseURL` is non-Anthropic. The header'

## 星数曲线

```mermaid
xychart-beta
    title "0Chencc/clawgod 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2353 --> 2407
    line [2357, 2360, 2361, 2363, 2365, 2366, 2368, 2372, 2373, 2374, 2375, 2380, 2382, 2386, 2388, 2387, 2386, 2385, 2386, 2385, 2387, 2389, 2388, 2397, 2402, 2403]
```

2026-12-03 2,357 → 2027-01-01 2,403（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `2cbc88884bc7` · [字段定义](../../DATASET.md)*
