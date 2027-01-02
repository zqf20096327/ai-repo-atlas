# motionscript-dev/motionscript

⭐ 19 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/motionscript-dev/motionscript) · [官网](https://motionscript.dev/) · 组织维护

**面向开发者和教育者的 2D/3D 动效图形渲染引擎**

基于 WebGPU（Rust/wgpu 编译为 WebAssembly）的开源动效渲染引擎，场景以 JSON 文档描述节点与时间命令，帧是时间的纯函数。支持流式布局、渐变、滤镜、着色器、路径、文本、音频与 3D。提供 SDK、CLI（init/check/still/render/doctor）、浏览器后端、React 绑定、Node/Bun/Deno 服务端渲染及 charts/code/geography/math 组件包；CLI 带 --json 输出供编码 agent 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景为 JSON 文档，帧是时间的纯函数，双向 seek 开销一致
- WebGPU 渲染器（Rust/wgpu/WebAssembly），支持 2D 与 3D 及 WGSL 着色器
- CLI 提供 check/still/doctor 命令与 --json 输出供编码 agent 使用
- monorepo 提供 SDK、React 绑定、Node/Bun/Deno 无浏览器渲染等包

## 适用场景

- 从浏览器或 Node 渲染教学用动效视频
- 让编码 agent 通过 CLI 命令生成与渲染动画
- 在 Web 应用中嵌入 2D/3D 动画播放会话

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: An open-source motion design tool, inspired by tools like Manim and Motion Canvas, that helps
> L52: what it lacks. Coding agents use the same commands with `--json`; the

## 星数曲线

```mermaid
xychart-beta
    title "motionscript-dev/motionscript 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 20
    line [10, 16, 18, 19, 19]
```

2026-12-21 10 → 2027-01-02 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f883fe679829` · [字段定义](../../DATASET.md)*
