# brainfish-ai/motion

⭐ 32 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/brainfish-ai/motion) · [官网](https://motionsdk.dev) · 组织维护

**供 AI agent 编写 3D 场景的 Rust + wgpu 渲染引擎**

Rust + wgpu 编写的 3D 引擎，agent 用类型化 TypeScript 场景文档（defineScene）描述内容，而非编写渲染程序；tsc 与校验器在渲染前报错并给出 suggested_fix，RFC 6902 patch 流式更新场景。同一渲染器输出到浏览器 WebGPU（WebGL2 回退）、原生运行，或无头导出 MP4/GIF/PNG；固定种子与固定步长保证像素确定性。功能覆盖 PBR 材质、光照、地形、粒子、glTF、WebXR 与物理，并提供 21 个 Agent Skills 供 Claude Code、Cursor 等读取。当前处于 beta。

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

- 类型化 TypeScript 场景 + 校验器返回带 suggested_fix 的错误
- 流式 RFC 6902 patch，每个补丁后场景仍可渲染
- 种子化确定性渲染，支持 golden-image 测试与导出
- 21 个 Agent Skills 与 /llms.txt 文档供 agent 直接读取

## 适用场景

- 让编码 agent 生成 3D 产品展示、数据可视化与开屏动画
- 确定性导出 MP4/GIF/PNG 用于社交媒体与幻灯片
- 在浏览器中嵌入可交互的 WebGPU/WebXR 场景

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: A 3D engine for agents, written in Rust on WebGPU. An alternative to Three.js.
> L22: Agents write a scene as typed TypeScript with `@motion-sdk/scene`, not a renderer program. The types catch mistakes
> L154: The `skills/` folder holds Agent Skills that teach an agent to use Motion SDK. They work with Claude Code, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "brainfish-ai/motion 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 34
    line [6, 24, 29, 30, 32, 31, 32]
```

2026-12-12 6 → 2026-12-19 32（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b5a767bad69a` · [字段定义](../../DATASET.md)*
