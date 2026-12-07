# zeikar/iki

⭐ 62 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zeikar/iki) · [官网](https://zeikar.dev/iki/) · 个人维护

**网页端 2D 角色动画引擎，AI 自动绑定的 Live2D 开源替代**

MIT 许可的 WebGL2 引擎，在网页中播放可眨眼、转头、说话、呼吸摆发的 2D 分层角色。三条制作路径：① 用 Claude Code/Codex 插件让图像模型逐部件绘制并自动绑定；② 插件将一张正面半身像切层补绘后绑定；③ 在浏览器编辑器中导入分层 PNG/PSD，无需 AI、不上传，几秒内自动绑定并导出 .iki 模型（纯 JSON 含贴图）。限制：无摄像头面捕、仅正面约 30° 转头、0.x 阶段格式可能不兼容。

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

- 三条输入路径：AI 逐部件绘制 / 单张切层 / 已有分层直接绑定
- 自动绑定输出眨眼、视线、口型同步、点头、头发物理等标准参数
- .iki 为纯 JSON 开放格式，WebGL2 运行时可在浏览器/Electron/OBS 播放
- 附带 Claude Code 与 Codex 插件（含 MCP 工具服务器）

## 适用场景

- 为对话式 AI 角色应用生成可驱动的人物模型
- 把一张正面立绘变成会眨眼说话的网页角色
- 在网页或 OBS 中播放松弛许可的 2D 皮套

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L28: **Iki** is a free, MIT-licensed engine that plays animated 2D characters in a
> L38: |Ask for a character and an image model draws every part; the plugin rigs them.|The plugin cuts a front-facing bust
> L127: Art already separated into layers needs no AI and no install. Open the

## 星数曲线

```mermaid
xychart-beta
    title "zeikar/iki 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 18 --> 66
    line [22, 36, 38, 39, 41, 43, 45, 47, 48, 49, 51, 53, 55, 56, 57, 58, 61, 62, 62]
```

2026-11-07 22 → 2026-12-07 62（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `82a1d297a532` · [字段定义](../../DATASET.md)*
