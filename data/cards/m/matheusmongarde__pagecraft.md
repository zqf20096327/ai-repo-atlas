# matheusmongarde/pagecraft

⭐ 84 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/matheusmongarde/pagecraft) · 个人维护 · 中文 README

**在 Claude Code/Codex 内运行的落地页可视化编辑器**

在 Claude Code 或 Codex 终端内以 /pagecraft 命令启动的落地页可视化编辑器，浏览器中用鼠标直接编辑文本、布局、248 个预制区块、194 组配色、42 种动效与滚动视频，编辑过程不消耗 token；仅在用户主动请求时才让模型改写单个元素，且模型只看到该元素上下文。产出为纯 HTML，无外部运行时库依赖。安装需 Node 18+ 与 Claude Code 或 Codex，通过 git clone 源码后执行安装脚本；不接受 Pull Request，仅接受 issue。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 248 个预制区块、194 配色、42 种动效与 9,161 个图标库
- 编辑不消耗 token，AI 按需介入且仅读取单个元素上下文
- 32 条规则批量去除 AI 生成痕迹
- 滚动视频转码在本机用 ffmpeg 完成，无需 AI

## 适用场景

- 在终端工作流中用鼠标可视化编辑落地页
- 为零依赖的静态落地页添加滚动视频与动效
- 检查并批量修正页面的 AI 生成痕迹

## 场景标签

 · 领域:开发工具/页面构建

## 证据(README 行号)

> L5:  Editor visual de landing page dentro do Claude Code e do Codex. Editar é de graça; a IA só entra quando você pede.
> L18: Editor visual de landing page que abre dentro do **Claude Code** ou do **Codex**.
> L20: estilo Canva/Figma/Elementor. **Editar não gasta token nenhum.** A IA só entra quando você pede

## 星数曲线

```mermaid
xychart-beta
    title "matheusmongarde/pagecraft 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5 --> 91
    line [12, 34, 41, 46, 53, 60, 67, 69, 72, 75, 76, 81, 82, 84]
```

2026-11-29 12 → 2026-12-18 84（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cb9d7561b1e5` · [字段定义](../../DATASET.md)*
