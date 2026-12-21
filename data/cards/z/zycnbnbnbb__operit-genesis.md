# zycnbnbnbb/operit-genesis

⭐ 4 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/zycnbnbnbb/operit-genesis) · [官网](https://github.com/zycnbnbnbb/operit-genesis/releases/latest) · 个人维护 · 中文 README

**Operit 客户端插件：注入可自定义系统提示词并做拒答检测重试**

以 ToolPkg 形式装进 Operit 客户端的插件，通过 8 类钩子接管对话链路：每轮在 system prompt 位置注入一份约 3.3K 字符的固定九段正文，正文可在 UI、工具或代码三个入口整体替换并一键恢复内置；对模型输出做拒答分级检测（score/artifacts/soft），满足硬门槛（分数 5、长度 600、180s 锁）时可补发一次指令重答，v1.0.1 起默认关闭自动重答。设置自动持久化，附 230 条断言的自检脚本、持久化回归与打包脚本，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 hooks 在 system prompt 注入固定九段正文（约 3.3K 字符），靠标记幂等
- 提示词可整体替换：UI 编辑区、genesis_set_prompt 等工具、config.resolvePrompt() 三入口
- 拒答分级检测与硬门槛重试（分数 5/长度 600/180s 自触发锁）
- node verify.js 端到端自校验，230 条断言；python3 pack.py 打包 ToolPkg

## 适用场景

- 为 Operit 客户端导入并启用自定义系统提示词插件
- 检测模型拒答类输出并按门槛触发一次重答
- 通过 13 个暴露给模型的工具读写与重置插件提示词配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: Operit Genesis 是一个 **ToolPkg 插件**，装进 Operit 客户端后接管对话链路，干四件事：
> L11: 1. **注入系统提示词** —— 每轮对话在 system prompt 位置压一份破甲正文，覆盖默认保守姿态。
> L72: |`dist/packages/genesis_tools.js`|暴露给模型的 13 个工具|

## 星数曲线

```mermaid
xychart-beta
    title "zycnbnbnbb/operit-genesis 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3232b4104c93` · [字段定义](../../DATASET.md)*
