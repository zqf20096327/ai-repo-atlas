# matheusmongarde/pagecraft

⭐ 87 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/matheusmongarde/pagecraft) · 个人维护

**在 Claude Code/Codex 内运行的可视化落地页编辑器，鼠标编辑不耗 token**

以 /pagecraft 技能形式装载到 Claude Code 或 Codex 的落地页可视化编辑器：页面在浏览器中打开后可鼠标直接编辑（文本、拉伸、旋转、对齐、撤销等），编辑操作不消耗 token；仅当用户主动请求时代替其改写元素，AI 在独立进程中运行且只看到该元素。内置 248 个现成区块、194 组配色、42 种效果与 9161 个图标。保存输出为无外部库依赖的原生 HTML。要求 Node 18+ 且已安装 Claude Code 或 Codex；不接受 Pull Request。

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

- 鼠标直接编辑落地页，编辑操作不消耗 token，AI 仅按需介入
- 248 个现成区块（18 个分类）、194 组配色、61 组字体对
- 42 种效果与动效引擎、滚动视频（本地 ffmpeg 转码）
- 32 条"去除 AI 感"规则与一键修正

## 适用场景

- 用鼠标可视化搭建和调整落地页而不写代码
- 在 Claude Code/Codex 工作流中按需让 AI 改写单个页面元素
- 为落地页套用配色与字体并添加动效
- 检查并修正页面中"看起来像 AI 生成"的痕迹

## 场景标签

 · 领域:网页开发工具

## 证据(README 行号)

> L5:  Editor visual de landing page dentro do Claude Code e do Codex. Editar é de graça; a IA só entra quando você pede.
> L20: estilo Canva/Figma/Elementor. **Editar não gasta token nenhum.** A IA só entra quando você pede
> L53: Precisa de Node 18+ e do Claude Code ou do Codex instalado. O `dist/` já vem pronto.

## 星数曲线

```mermaid
xychart-beta
    title "matheusmongarde/pagecraft 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5 --> 94
    line [12, 34, 41, 46, 53, 60, 67, 69, 72, 75, 76, 81, 82, 84, 85, 86, 87, 87]
```

2026-11-29 12 → 2026-12-28 87（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7c546716ef9c` · [字段定义](../../DATASET.md)*
