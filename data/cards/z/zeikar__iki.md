# zeikar/iki

⭐ 62 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zeikar/iki) · [官网](https://zeikar.dev/iki/) · 个人维护

**网页端 2D 角色引擎：自动绑定生成可动 .iki 模型**

MIT 许可的 Web 2D 木偶引擎，在网页中播放可动的 2D 角色（眨眼、视线、口型、转头、头发摆动），定位为 Live2D 与 Inochi2D 的替代格式。三条入口：AI 插件让图像模型逐部件绘制、从一张成品图切割分层、或浏览器编辑器直接导入已有分层（无需 AI）。产出统一为纯 JSON 的 .iki 格式，由 WebGL2 运行时 @ikijs/engine 播放，应用通过标准参数 ID 驱动嘴部、视线与表情。限制：仅正面角色约 30° 转头，无摄像头面捕，0.x 阶段格式可能变动。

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

- 自动绑定器：分层 PNG/PSD 在浏览器中数秒生成 .iki 模型，文件不出本地
- Claude Code / Codex 插件（MCP 服务器）支持图像模型逐部件绘制并绑定
- .iki 为纯 JSON 开放格式，纹理内嵌，MIT 免费商用
- WebGL2 运行时统一标准参数，支持浏览器/Electron/OBS 浏览器源

## 适用场景

- 让一张立绘或分层稿件变成网页里可动会说话的角色
- 为 AI 对话角色框架（如 Charivo）提供可驱动的形象
- 商业项目中替代许可受限的 Live2D 格式

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L28: **Iki** is a free, MIT-licensed engine that plays animated 2D characters in a
> L30: auto-rigger takes a character split into parts (face, eyes, mouth, hair…) and
> L235: - **Characters an AI agent can build.** Part images in, a rigged model out,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `188c8eb35a06` · [字段定义](../../DATASET.md)*
