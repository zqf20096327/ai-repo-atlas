# openbin-ai/binny

⭐ 268 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/openbin-ai/binny) · [官网](https://openbin.ai/#binny) · 组织维护

**给逆向工程人员的多模型 agent 工具：自动分析二进制并产出报告**

以 Go 编写的 agent harness，围绕逆向工程组织八个专职 agent（分诊、字符串/IOC、调用路径、加密、Android、动态执行、复核），驱动 Ghidra/JADX 本地反编译、密封沙箱脚本执行与 QEMU/Renode/Frida 动态分析，产出带证据引用的报告草稿供人工复核。模型可插拔：九家预配置 provider、任意 OpenAI 兼容端点或 Ollama/LM Studio 本地模型。提供 TUI、浏览器图形界面与 Electron 桌面应用，AGPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个具名专职 agent 组成的 crew 机制，含 handoff 与共享 findings
- 发现必须指向证据，Parity 复核确认/降级/拒绝
- 本地 Ghidra/JADX 反编译与 Docker 无网络沙箱执行
- 可复用 SKILL.md 格式的既有 agent 技能

## 适用场景

- 对二进制或 APK 做自动化的恶意软件分析与报告撰写
- 在本地模型上离线分析敏感样本
- 按漏洞研究方向（内存/认证/加密）做定向审计

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open source agent harness for reverse engineering.
> L25: BINNY is the harness, not the model. It brings the tools (decompiled functions, strings, imports, data, a sealed sa
> L34: - **A crew, not one agent.** Eight named specialists with their own tools, arranged into missions you can save, edi

## 星数曲线

```mermaid
xychart-beta
    title "openbin-ai/binny 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 257 --> 269
    line [258, 260, 261, 260, 261, 264, 265, 266, 265, 266, 267, 268]
```

2026-11-25 258 → 2026-12-24 268（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d3559ccf685d` · [字段定义](../../DATASET.md)*
