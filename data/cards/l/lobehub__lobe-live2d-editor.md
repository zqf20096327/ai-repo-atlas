# lobehub/lobe-live2d-editor

⭐ 94 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lobehub/lobe-live2d-editor) · [官网](https://live2d.lobehub.com/) · 组织维护 · 中文 README

**把一张角色立绘在浏览器里变成可动的 Live2D 风格模型**

浏览器端工具：上传单张角色插画后，自动拆分为部件、为每个部件建网格并绑定变形器与物理链，使角色实现呼吸、眨眼、头部转动、头发摆动与口型等效果。渲染仅用 WebGL2（有 Canvas2D 回退），不依赖 Cubism SDK、后端或 API key，全部处理在本地浏览器完成。支持分层 PNG/ZIP 导入、JSON 与 PNG 部件包导出，也可作为 npm 包嵌入应用；可选接入图像模型做更细的分层。README 明确其不输出 Cubism 格式，无网格编辑器、音频口型同步与面部追踪。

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

- 单图到绑定：上传 PNG/JPG，本地拆分部件、建网格并绑定
- 分层眼睛/嘴型/眉毛变形与弹簧链物理（发梢滞后、裙摆/丝带等）
- WebGL2 渲染，无 Cubism SDK、无后端、无 API key
- 可选 AI 分层工作流（图像模型/编码 agent 技能），或浏览器内填 Gemini key 调用

## 适用场景

- 为虚拟形象/角色立绘生成可动的 Live2D 风格模型
- 在浏览器中调整部件拆分框与物理参数进行绑定调试
- 把编辑器作为组件嵌入自己的应用（通过 setPlatform 接入账号/存储）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: WebGL2 only. No Cubism SDK, no backend, no API key.
> L32: - **Split with Nano Banana 3** (optional): a workflow and skill for turning one illustration into transparent layer
> L136: ## 🤖 AI-Powered Layer Splitting

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/lobe-live2d-editor 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 95
    line [77, 80, 82, 87, 88, 89, 91, 94]
```

2026-12-14 77 → 2026-12-23 94（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `b967e0e194fa` · [字段定义](../../DATASET.md)*
