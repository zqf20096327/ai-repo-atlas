# RealAlexandreAI/json-repair

⭐ 385 · Go · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/RealAlexandreAI/json-repair) · [官网](https://pkg.go.dev/github.com/RealAlexandreAI/json-repair) · 个人维护 · 中文 README

**给开发者的 Go 库：修复 LLM 输出的畸形 JSON**

Go 语言库与 CLI 工具，将 LLM 输出中的畸形 JSON 修复为紧凑合法 JSON。提供 RepairJSON、RepairWithOptions 等多个 API，支持修复日志、严格模式、流式稳定部分字符串与 JSON Schema 引导修复；normalize 阶段剥离代码围栏与注释并转换全角符号。零第三方依赖，Go 1.21。限制：修复后对象键顺序不保证稳定；无 stdin 管道模式；不含 Python Pydantic 相关 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Schema 引导修复，支持 required/enum/anyOf/oneOf/$ref 等
- 修复日志（Log）记录修复动作，可回溯处理过程
- 流式稳定模式保持未完成字符串闭合
- 单二进制 CLI，支持 linux/darwin/windows（CGO_ENABLED=0）

## 适用场景

- 解析 LLM 输出前先修复带围栏/注释/全角符号的 JSON
- 按 JSON Schema 修复结构不符的模型输出
- 流式接收场景下稳定处理未闭合的部分 JSON 字符串
- CI 或脚本中用 CLI 批量修复 JSON 文件

## 场景标签

 · 领域:LLM 基础设施/工具

## 证据(README 行号)

> L5: Repair malformed JSON from LLM output into compact, valid JSON.
> L14: A Go library and a small CLI. The module is `github.com/RealAlexandreAI/json-repair`, Go 1.21, with no third-party 
> L16: `RepairJSON` and `MustRepairJSON` always return a compact JSON string. `RepairWithOptions` is the entry point when 

## 星数曲线

```mermaid
xychart-beta
    title "RealAlexandreAI/json-repair 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-03", "2026-12-17"]
    y-axis "stars" 382 --> 386
    line [385, 384, 383, 384, 385, 385]
```

2026-11-18 385 → 2026-12-17 385（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `cd2eb74ab033` · [字段定义](../../DATASET.md)*
