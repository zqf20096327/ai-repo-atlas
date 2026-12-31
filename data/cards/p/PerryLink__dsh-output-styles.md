# PerryLink/dsh-output-styles

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/PerryLink/dsh-output-styles) · [官网](https://www.npmjs.com/package/dsh-output-styles) · 个人维护 · 中文 README

**DeepSeek Harness 插件：按会话切换模型输出风格**

面向 DeepSeek Harness（DSH）的社区插件，将模型输出风格定义为 Markdown 文件管理：内置 6 种风格（concise、explanatory 等），支持 stylesDir 目录下自定义风格热更新；通过 /style 命令或 Web 选择器按会话持久化切换，写入 output_style 存储域并在每次系统提示词组装时注入。另提供 output.render.* 呈现注册表与 /transcript 会话导出。声明 fs/storage/settings 六项权限，落盘写入需审批门禁。要求 DSH 0.4.x 与 Node 24/26，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种内置风格 + Markdown 文件自定义扩展，stylesDir 热更新
- /style 按会话持久化切换，systemPrompt.section 注入提示词
- /transcript 导出 Markdown/HTML 会话记录，--save 需审批
- output.render.* 呈现注册表与条件规则匹配

## 适用场景

- 为不同工作场景切换模型回复的详略与语气风格
- 团队在 stylesDir 下维护统一风格模板并热加载
- 导出会话记录为 Markdown/HTML 存档

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-output-styles（Gitee 镜像）。
> L27: `dsh-output-styles` 是 DeepSeek Harness 的 Claude Code `outputStyles` 等价实现。它将模型输出风格定义为普通 Markdown 文件，内置 6 种开箱即用的风格，通过

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-output-styles 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-31"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-01 17 → 2026-12-31 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cc5ccc5e0ca1` · [字段定义](../../DATASET.md)*
