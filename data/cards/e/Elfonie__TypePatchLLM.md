# Elfonie/TypePatchLLM

⭐ 158 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Elfonie/TypePatchLLM) · [官网](https://huggingface.co/Elfonie/typepatch-lfm3-1.7b-v1) · 个人维护

**Ghidra 本地 LLM 类型恢复插件，agent 可经 MCP 查询结构体**

面向逆向工程工作流的 Ghidra 插件与 CLI：本地运行 1.7B 模型（经 llama.cpp/llama-server），从剥离符号的二进制反编译代码中恢复 C/C++ 类型，将结构体应用回 Ghidra，并跨函数拼接共享布局（stitch）。恢复的类型可保存为计划，编码 agent 通过 MCP 的四工具接口查询结构体信息。类型恢复步骤无需 API key 或云端令牌；模型权重首次启动时下载并校验 SHA-256。类型结果为预测，README 要求人工核对；32 位 x86 上置信度估计可靠性较低，Rust/Go 二进制有特殊处理逻辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 1.7B 模型做类型恢复，该步骤无需 API key 或云端令牌
- MCP server 提供 4 个工具，供编码 agent 查询已保存的结构体
- Ghidra 插件 + headless CLI（sweep）两种使用方式，跨函数拼接共享结构
- 首次下载模型权重并校验 SHA-256，支持离线运行

## 适用场景

- 逆向剥离符号的二进制时恢复函数参数与结构体字段
- 在编码 agent 对话中查询已恢复类型并让 agent 解释字段用途
- 对二进制做批量 headless 类型分析并输出 JSON 结果

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: TypePatch turns stripped binaries into C structs you can inspect in Ghidra or query from your coding agent over MCP.
> L115: The Ghidra plugin extracts decompiled code, memory accesses and call relationships. The model proposes a JSON patc

## 星数曲线

```mermaid
xychart-beta
    title "Elfonie/TypePatchLLM 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 173
    line [6, 76, 122, 154, 158]
```

2026-12-13 6 → 2026-12-17 158（+152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c3960d290524` · [字段定义](../../DATASET.md)*
