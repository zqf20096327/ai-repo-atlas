# Locotir/nexo

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Locotir/nexo) · 个人维护

**为开发者提供终端编码 agent，以 RACE 上下文引擎管理长会话**

用 Rust 编写的终端编码 agent，支持接入任意模型 provider。核心机制 RACE（Relation Algorithm Context Engine）将完整历史保存在磁盘上，向模型发送缓存友好的小型视图：压缩构建日志、用可按 id 召回的 stub 掩盖旧工具输出、追踪文件/事实/冲突，并仅在收益超过重写成本时更新缓存前缀。可运行全屏 TUI、headless 模式及编辑器内 ACP。提供 shell/PowerShell 安装脚本、AUR、brew、scoop、cargo 源码安装等途径，README 中含对比基准数据及局限说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RACE 引擎：历史留存磁盘、旧工具输出掩蔽为可召回 stub、冲突标记
- 缓存命中 90%+ 的字节稳定前缀与按步新鲜尾部的请求结构
- 支持 TUI、headless（脚本/CI）、经 ACP 嵌入编辑器三种运行形态
- 提供 4 种上下文策略（auto/plain/compact/race）可在 config.toml 选择

## 适用场景

- 在终端中让 agent 运行测试并修改代码
- 在 CI 或脚本中 headless 运行编码 agent
- 长会话下控制 API token 消耗与缓存命中

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: nexo is a terminal coding agent written in Rust, for any model provider. At its core is **RACE, the Relation Algori
> L30: It runs as a full-screen TUI, headless for scripts and CI, or inside editors over the Agent Client Protocol (ACP).

## 星数曲线

```mermaid
xychart-beta
    title "Locotir/nexo 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8 --> 14
    line [9, 10, 11, 12, 13, 13]
```

2026-11-30 9 → 2026-12-29 13（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `30dd9d3a2cfa` · [字段定义](../../DATASET.md)*
