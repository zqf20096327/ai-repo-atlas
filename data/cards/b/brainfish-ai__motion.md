# brainfish-ai/motion

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/brainfish-ai/motion) · [官网](https://motionsdk.dev) · 组织维护

**给 AI agent 用的 3D 引擎：用 TypeScript 场景生成动画**

以 Rust + wgpu 编写、运行于 WebGPU（WebGL2 回退）的 3D 引擎，定位为 Three.js 的替代品。Agent 通过 @motion-sdk/scene 编写带类型的 TypeScript 场景文档，tsc 类型检查与校验器返回带 suggested_fix 的错误；渲染确定性可复现，可在浏览器、原生或 headless 导出 MP4/GIF/PNG。能力覆盖物理、材质、灯光、相机、粒子、glTF 导入、WebXR 与 Gaussian splats。提供 npm SDK、CLI 与 21 个 Agent Skills，配套 Claude Code、Cursor、Codex 等 agent 使用。当前处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 写类型化 TypeScript 场景，校验错误带 suggested_fix
- RFC 6902 流式补丁，agent 写作过程可实时渲染
- 种子化确定性渲染，支持 golden-image 测试与导出
- 21 个 Agent Skills，兼容读 SKILL.md 的 agent

## 适用场景

- 让 agent 生成 3D 产品展示、数据可视化和幻灯片动画
- 从一张照片重建 3D 道具（img2scene 插件）
- 导出适配 X/LinkedIn/TikTok 等平台的 MP4/GIF 视频
- 将 three.js 或 Remotion 项目迁移到类型化场景

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L6: A 3D engine for agents, written in Rust on WebGPU. An alternative to Three.js.
> L22: Agents write a scene as typed TypeScript with `@motion-sdk/scene`, not a renderer program. The types catch mistakes
> L154: The `skills/` folder holds Agent Skills that teach an agent to use Motion SDK. They work with Claude Code, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "brainfish-ai/motion 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 35
    line [6, 24, 29, 30, 32, 31, 32, 33, 33]
```

2026-12-12 6 → 2026-12-31 33（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `af68acb1f5ad` · [字段定义](../../DATASET.md)*
