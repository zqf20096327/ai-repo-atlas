# matheusmongarde/pagecraft

⭐ 67 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/matheusmongarde/pagecraft) · 个人维护 · 中文 README

**Claude Code/Codex 内的落地页可视化编辑器，鼠标编辑不耗 token**

运行在 Claude Code 或 Codex 环境内的落地页可视化编辑器：输入 /pagecraft 命令后在浏览器打开页面，以 Canva/Figma 式的鼠标操作直接编辑文本、布局、对齐与撤销，编辑过程不调用模型。内置 248 个预设区块、194 套配色与 61 组字体、42 种动效、9,161 个图标，以及 32 条识别「AI 味」文本的修正规则。仅当用户主动请求时才调用 AI，在独立进程中只接收单个元素的上下文与页面设计 DNA；保存的 HTML 无外部库依赖，每次保存写入历史备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 鼠标直接编辑页面，编辑操作不消耗 token
- 248 个预设区块、194 套配色、61 组字体、42 种动效
- AI 请求在独立进程运行，仅接收单个元素上下文
- 32 条规则一键清理「AI 生成感」文本与样式

## 适用场景

- 在 Claude Code 工作流里可视化搭建落地页
- 反复微调页面文案与布局而不消耗模型额度
- 批量套用配色、字体与动效到已有 HTML 页面
- 检查并修正页面上明显的 AI 生成痕迹

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Editor visual de landing page dentro do Claude Code e do Codex. Editar é de graça; a IA só entra quando você pede.
> L18: estilo Canva/Figma/Elementor. **Editar não gasta token nenhum.** A IA só entra quando você pede
> L20: (nunca a sua conversa).

## 星数曲线

```mermaid
xychart-beta
    title "matheusmongarde/pagecraft 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 7 --> 72
    line [12, 34, 41, 46, 53, 60, 67]
```

2026-11-29 12 → 2026-12-06 67（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9fbd6fc11125` · [字段定义](../../DATASET.md)*
