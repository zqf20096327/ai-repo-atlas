# zeikar/iki

⭐ 62 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/zeikar/iki) · [官网](https://zeikar.dev/iki/) · 个人维护

**给网页开发者的自绑定 2D 皮套引擎：图片/图层一键生成可动角色**

MIT 许可的 WebGL2 2D 角色引擎，在浏览器中播放可眨眼、视线移动、口型同步、点头转身的 2D 皮套角色，定位为 Live2D 与 Inochi2D 的开源替代。三条制作路径：图片模型逐件绘制部件、从一张成品立绘自动切割分层、或已有图层（PNG/PSD）在编辑器中无 AI 绑定；产物为纯 JSON 的 .iki 格式。通过 Claude Code/Codex 插件（MCP server）驱动 AI 流程，需 Node 22 与 Chromium 类浏览器。0.x 阶段格式可能变更，不支持加载 Live2D 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动绑定器：图层/成品立绘生成带眨眼、视线、口型、头发物理的 .iki 模型
- 提供 Claude Code 与 Codex 插件及 @ikijs/mcp MCP server
- .iki 为纯 JSON 开放格式，MIT 许可免费商用
- @ikijs/engine WebGL2 运行时可在浏览器/Electron/OBS 中播放

## 适用场景

- 把一张立绘变成网页里可交互的动态角色
- 为对话型 AI 角色框架提供渲染与口型同步
- 在 OBS 直播场景中驱动 2D 角色
- 将已有 PSD 分层稿件自动绑定成可动模型

## 场景标签

 · 领域:图形/动画工具

## 证据(README 行号)

> L28: **Iki** is a free, MIT-licensed engine that plays animated 2D characters in a
> L38: |Ask for a character and an image model draws every part; the plugin rigs them.|The plugin cuts a front-facing bust
> L127: Art already separated into layers needs no AI and no install. Open the

## 星数曲线

```mermaid
xychart-beta
    title "zeikar/iki 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 18 --> 66
    line [28, 22, 36, 38, 39, 41, 43, 45, 47, 48, 49, 51, 53, 55, 56, 57, 58, 61, 62, 62]
```

2026-11-02 28 → 2026-12-05 62（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6748f2651407` · [字段定义](../../DATASET.md)*
