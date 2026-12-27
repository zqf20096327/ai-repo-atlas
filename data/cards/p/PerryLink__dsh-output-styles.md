# PerryLink/dsh-output-styles

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-output-styles) · [官网](https://www.npmjs.com/package/dsh-output-styles) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供运行时可切换的模型输出风格插件**

DeepSeek Harness 的社区插件，将模型输出风格定义为 Markdown 文件：内置 6 种风格（concise/explanatory/formal 等），通过 /style 命令或 Web 选择器按会话切换，选择写入 output_style 存储域并在每轮提示词组装时经 systemPrompt.section() 注入。支持 stylesDir 自定义风格热更新、output.render.* 呈现注册表、/transcript 会话导出（落盘需审批）、超长风格截断。要求 DSH 0.4.x 与 Node 24.x，Apache-2.0 许可，与 DeepSeek 官方无关。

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

- 6 种内置输出风格，Markdown 文件自定义并支持热更新
- /style 按会话持久化切换，经 systemPrompt 注入不影响其他会话
- /transcript 导出 Markdown/HTML 会话记录，落盘走审批门禁
- 声明 fs/storage/settings 六项权限与字符上限截断机制

## 适用场景

- 在 DSH 会话中用 /style concise 让后续回复保持简洁
- 团队编写统一风格的 Markdown 模板热加载到选择器
- 导出会话记录为 Markdown/HTML 存档

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L23: `dsh-output-styles` 是 DeepSeek Harness 的 Claude Code `outputStyles` 等价实现。它将模型输出风格定义为普通 Markdown 文件，内置 6 种开箱即用的风格，通过
> L39: - **按会话持久化与系统提示注入**：风格选择写入 `output_style` 存储域，通过 `systemPrompt.section()`（默认排序 `90`）在每次请求组装时注入，不影响其他会话。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-output-styles 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `29e6ec15fc03` · [字段定义](../../DATASET.md)*
