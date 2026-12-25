# newmean-ai/pii

⭐ 216 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/newmean-ai/pii) · [官网](https://pii.newmean.ai) · 组织维护

**在文本送入 LLM 前检测并遮蔽 PII 的多语言端侧 SDK**

提供 54 种语言、四种体积（2.6–15.5 MB）的 PII 检测模型，输出 11 类标签加 2 类二级标签的遮蔽文本与 span。SDK 覆盖 JavaScript/Python/Swift/Kotlin/Flutter/Rust 六种包，检测在浏览器 WebAssembly、移动端或服务器本地进程内运行，原始文本不出设备；模型文件从 Hugging Face 下载并经 SHA-256 校验，也可随应用打包。配合 vault 机制，模型回复中被允许的工具调用里可还原真实值。支持表格（CSV/TSV）遮蔽，并提供 Vercel AI SDK、LangChain、LiteLLM 等中间件集成。README 声明模型只降低外泄量，不保证匿名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 种语言、11+2 类标签的端侧 PII 检测模型（2.6–15.5 MB 四档）
- 浏览器 WebAssembly、iOS/Android 及服务器本地运行，文本不出设备
- vault 机制在模型回复与工具调用参数中还原占位符对应的真实值
- CSV/TSV 表格模式，保留分隔符与格式有效性

## 适用场景

- 在用户消息发给 OpenAI/Anthropic 等 LLM 前遮蔽个人隐私信息
- 在浏览器或移动 App 内离线检测表单、日志中的 PII
- 对调查问卷导出的 CSV/TSV 做整表隐私脱敏
- 通过 LiteLLM 代理为多个应用统一加 PII 护栏

## 场景标签

 · 领域:数据隐私/LLM 安全

## 证据(README 行号)

> L5: **Mask PII before it reaches OpenAI, Anthropic or any LLM.** Detect and mask personal information (names, emails, ph
> L10: - Runs in WebAssembly: the SDK's own built-in engine (default, about 13 KB) or onnxruntime-web
> L122: Detection runs in your own process: in a web page or Node.js through WebAssembly, and in Python, iOS, Android, Flu

## 星数曲线

```mermaid
xychart-beta
    title "newmean-ai/pii 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 192 --> 218
    line [194, 201, 202, 204, 205, 206, 207, 208, 209, 211, 213, 214, 215, 216, 216]
```

2026-11-26 194 → 2026-12-25 216（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `35a02d824b7c` · [字段定义](../../DATASET.md)*
