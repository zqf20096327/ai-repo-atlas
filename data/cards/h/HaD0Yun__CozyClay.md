# HaD0Yun/CozyClay

⭐ 1,855 · JavaScript · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**浏览器 3D 预演工具：先定调度与机位，再导出给 AI 视频模型**

在浏览器中运行的 3D 预演（previs）软件：用几何体搭建场景、摆放角色、设计镜头运动与剪辑，然后将首末帧、灰盒参考片段与提示词导出给 AI 视频模型。动作部分由 motion writer 模型生成动作规格，确定性引擎逐帧计算脚滑、接触与平衡；支持 Agent 面板、MCP 服务器与终端三种 AI 驱动方式。通过 npx 运行，需 Node.js 22.19+ 与 Chromium 浏览器，无需 GPU、Python 或模型下载。采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 搭景、摆角色、镜头轨道与剪辑，导出关键帧包与 AI 视频参考 zip
- Agent 面板描述动作，motion writer 写规格，确定性引擎生成逐帧动画并测量脚滑/接触/平衡
- 三种 AI 驱动入口：Agent 面板、MCP 服务器（Claude Desktop/Cursor 等）、cclay live 终端协议
- 导出 mp4、深度与法线通道、contact sheet、OTIO 剪辑列表

## 适用场景

- 在调用付费 AI 视频模型前先低成本确定调度与机位
- 为 AI 视频生成提供首帧、灰盒参考片段与真实取景的提示词
- 通过 MCP 让编码代理驱动运行中的预演工作台

## 场景标签

 · 领域:创作/3D 动画预演

## 证据(README 行号)

> L15:  Open source previs in a browser tab: block the set, move the cast, cut the camera, hand the shot to an AI video mo
> L42: model gets the shot as a first frame, a greybox reference clip and a prompt that describes the
> L98: |**Agent panel**|`Cmd/Ctrl+B` in the studio|Chat with the agent inside the studio. Sign in with ChatGPT or use your

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1522 --> 2154
    line [1574, 1716, 1721, 1749, 1766, 1822, 1844, 1848, 1951, 2016, 2023, 2065, 2089, 2102, 2037, 2070, 2074, 1904, 1855, 1855]
```

2026-11-08 1,574 → 2026-12-01 1,855（+281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `52b2e70ac5a1` · [字段定义](../../DATASET.md)*
