# wavect/semaprax

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/wavect/semaprax) · [官网](https://wavect.io/semaprax/) · 组织维护

**面向 LLM 与编码 agent 的开源编程语言及编译器**

由 Wavect GmbH 开发的开源系统编程语言，源文件以 `.spx` 形式存于 Git。编译器生成语义程序图，供编码 agent 追踪调用方、检查契约并针对特定 revision 提出修改；语义补丁会校验基础 revision 与语义约束，过期补丁被拒绝。语言本体支持契约、效果、所有权检查，可在无 AI 模型或 API key 的情况下编写、检查和运行普通程序；支持的程序可编译为原生代码或 WebAssembly，另提供解释器、LSP、MCP 服务与 Rust 嵌入 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译器生成语义程序图，支持 agent 追踪调用方与检查契约
- 语义补丁绑定 revision 校验，拒绝过期修改
- 提供 MCP 服务、LSP、VS Code 扩展与 Rust 嵌入 API
- 无 AI 模型或 API key 亦可编写、检查、运行普通程序

## 适用场景

- 让编码 agent 在重命名等修改前预览影响范围
- 以带类型授权的生命周期运行模型提案的 agent 程序
- 将支持的语言配置文件编译为原生代码或 WebAssembly

## 场景标签

 · 领域:开发工具/编程语言

## 证据(README 行号)

> L3: ## An AI-native programming language for LLMs and AI coding agents
> L50: You can write, check, and run ordinary Semaprax programs without an AI model or API key.
> L48: |**Native code and WebAssembly**|Run ordinary programs with the interpreter or compile supported programs for a spe

## 星数曲线

```mermaid
xychart-beta
    title "wavect/semaprax 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-21 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7487df6c1e8a` · [字段定义](../../DATASET.md)*
