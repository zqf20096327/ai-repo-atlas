# trash-boy/phone-use

⭐ 3 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/trash-boy/phone-use) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 或浏览器控制真实 iPhone/Android/鸿蒙设备**

基于 Rust、WebUSB 与 WASM 的真机控制工具：通过 MCP 工具（phone_* 命名）或浏览器控制台读取设备屏幕、UI 树与截图，执行点击、输入、批量步骤等操作，覆盖 iOS、Android 8+ 与 HarmonyOS NEXT。提供本地 daemon、standalone gateway 与 WebUSB 三种路由，支持 phone_request_human_takeover 人工接管。iOS 17–26 需签名 WDA，Android 需 platform-tools 与 USB 调试授权；Windows 仅浏览器路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- phone_* MCP 工具跨 iOS/Android/HarmonyOS 三平台统一命名
- 三种连接路由：本地 daemon、standalone gateway、浏览器 WebUSB
- then=elements/then=screenshot 同调用回读操作结果，交付状态显式化
- phone_batch 支持最多 20 步、失败即停的批量验证

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端操作真机测试 App 流程
- 在浏览器控制台手动检查屏幕并在需要的步骤人工接管
- 跨构建版本复用同一组冒烟测试步骤并截图报告失败点

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Control real iPhone, iPad, Android, and HarmonyOS NEXT devices from AI tools over MCP or by hand in one browser co
> L19: - **Choose your own AI client and stay in control.** Claude Code, Codex, Cursor and other MCP clients use the same 
> L112: The `phone_*` tool names work across all three platforms. Available tools depend on the backend and connection rou

## 星数曲线

```mermaid
xychart-beta
    title "trash-boy/phone-use 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `77532f99ad39` · [字段定义](../../DATASET.md)*
