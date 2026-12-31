# refine-sh/refine.nvim

⭐ 10 · Lua · MIT · 推送 2026-12-24 · [GitHub](https://github.com/refine-sh/refine.nvim) · [官网](https://refine.sh) · 组织维护

**Neovim 本地 AI 语法检查插件，由 Refine 提供离线改写建议**

为 Neovim 提供语法与流畅度检查的插件，依赖 macOS 上的 Refine 应用：插件通过同 UID 的 Unix-domain socket 将缓冲区快照发送给本地 Refine 应用，由其下载的本地模型生成语法和流畅度建议，模型下载后可离线运行。功能包括浮动卡片审阅、逐条建议解释、状态栏检查进度组件、支持 Markdown/纯文本/TeX 等格式。基础语法检查免费，完整功能需一次性付费许可（$38/$68）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型驱动的语法与流畅度检查，模型下载后可离线运行
- 浮动卡片与原生高亮在上下文中审阅修改，附带建议解释
- 状态栏组件显示检查进度（连接中/进行中/完成/暂停）
- 默认支持 Markdown、纯文本、Git commit、TeX/LaTeX 等格式

## 适用场景

- 在 Neovim 中写 Markdown 或 LaTeX 文档时检查语法
- 离线或隐私敏感环境下对写作做流畅度润色
- 审阅 Git 提交信息与邮件文本的措辞

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: Refine is an AI grammar checker for Mac. It checks your writing with a local
> L15: plugin brings its grammar and fluency suggestions into Neovim.

## 星数曲线

```mermaid
xychart-beta
    title "refine-sh/refine.nvim 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `049d7ba5bfc8` · [字段定义](../../DATASET.md)*
