# givsk983/MinHarness

⭐ 6 · Rust · 推送 2026-12-14 · [GitHub](https://github.com/givsk983/MinHarness) · 个人维护 · 中文 README

**Rooted Android 上的 Rust AI GUI 自动化与 Root/KernelSU 自动化 Harness**

以 Rust 编写、面向已 root（Android 11–16 / KernelSU）Android 设备的 AI 自动化 Harness，提供原生 APK、CLI 与内嵌 Web UI。核心机制包括：隔离后台 VirtualDisplay 上执行 GUI 自动化而不打扰物理屏；机内零 Gradle 编译 Android APK 与 LSPosed/Xposed 模块；标准 MCP Server（HTTP 与 stdio）暴露 10 个受策略管控的工具与 4 个只读资源；Root 功耗/热/FPS 取证采样；SKILL.md 技能体系与三级 HITL 安全策略引擎。需设备已 root 并授予 Superuser 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 VirtualDisplay 无感 GUI 自动化（DisplayManager + ImageReader + 多显示 UiAutomation）
- 标准 MCP Server（POST /mcp 与 stdio），10 个工具受 mh-policy 三级安全引擎管控
- 机内零 Gradle 编译并签名 APK 与 LSPosed/Xposed 模块（aapt2 + ecj + d8 + apksigner）
- 多模型接入与 mid-session 切换（Codex OAuth、Claude、Gemini、DeepSeek、Ollama 等）

## 适用场景

- 在已 root 的 Android 上让 AI Agent 代为执行 GUI 操作任务
- 通过 MCP Server 从外部客户端调用设备控制与取证工具
- 在手机本地编译打包 APK 与 LSPosed 模块
- 采样电池/温控/帧率数据做功耗与卡顿取证分析

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: - **Standard MCP Server (`POST /mcp` & `stdio`) + Root Power/Thermal/FPS Forensics**:
> L35: - **`crates/mh-model`**: Multi-protocol AI engine (`rustls`, zero OpenSSL) supporting `openai_chat`, `openai_respon
> L36: - **`crates/mh-core`**: Multi-turn Agent Loop (with automatic VirtualDisplay routing & cleanup), `SkillStore` & `Sk

## 星数曲线

```mermaid
xychart-beta
    title "givsk983/MinHarness 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-11-30 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aaf098013325` · [字段定义](../../DATASET.md)*
