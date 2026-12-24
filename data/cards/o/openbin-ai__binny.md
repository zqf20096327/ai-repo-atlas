# openbin-ai/binny

⭐ 268 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/openbin-ai/binny) · [官网](https://openbin.ai/#binny) · 组织维护

**逆向工程多智能体框架：接入任意模型分析二进制并产出报告**

面向逆向工程与恶意软件分析的开源 agent harness：本地运行 Ghidra/JADX 反编译，8 个专职 agent（分诊、字符串/IOC、调用路径、密码学、Android、动态验证、复核）协作产出带证据引用的分析报告。模型可插拔，九家服务商预配置并支持任意 OpenAI 兼容端点或本地模型。提供 TUI 与浏览器桌面界面，动态分析（QEMU/Renode/Frida）需按会话手动开启。许可证为 AGPL-3.0-or-later。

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

- 8 个专职 agent 协作，发现必须附证据引用，Parity 复核后才入报告
- 本地反编译（Ghidra/JADX），样本不上传；沙箱脚本执行无网络、只读根
- 九家模型服务商预配置，支持任意 OpenAI 兼容端点与本地模型
- Missions 保存可复用流水线，支持每步不同模型、检查点与并行步骤

## 适用场景

- 对二进制或固件做恶意软件分析并生成可审查报告
- 对 APK 做组件、权限与调用路径的静态调查
- 通过 QEMU/Frida 动态验证静态推断的路径或解密行为

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open source agent harness for reverse engineering.
> L25: BINNY is the harness, not the model. It brings the tools (decompiled functions, strings, imports, data, a sealed sa
> L33: - **Any model.** Nine providers preconfigured, plus any OpenAI-compatible endpoint. Local models need no key.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `15d96369ea31` · [字段定义](../../DATASET.md)*
