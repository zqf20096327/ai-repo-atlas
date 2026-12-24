# null3d-engine/null3d

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/null3d-engine/null3d) · [官网](https://null3d.dev) · 个人维护

**浏览器 3D 引擎：Rust+WASM worker 线程渲染，面向编程 agent**

以 Rust 编译为 WebAssembly、运行在 worker 线程的浏览器 3D 引擎，主线程保持空闲；场景用 TypeScript 编写，渲染走 WebGPU 并在不支持时回退 WebGL2。附带两个 agent 技能（null3d-develop、null3d-port-threejs）、CLI 工具（create/shot/test）与 MCP 服务器，错误信息带代码与修复说明页面。项目创建与安装依赖 Bun 1.4.3+，部署需两个 HTTP 响应头与 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust/WASM 核心在 worker 线程并行处理扁平数组，SIMD 加速变换/动画/剔除
- WebGPU 优先、WebGL2 回退，四档画质预设与动态分辨率适配设备
- 附 agent 技能、MCP 服务器与 CLI（创建项目/截图/测试）
- 提供 three.js 到 null3D 的移植技能与扫描器

## 适用场景

- 在浏览器中运行跨电脑/平板/手机的 3D 场景
- 让 Claude Code/Cursor 等 agent 按提示词生成或移植 3D 场景
- 将现有 three.js 或 React Three Fiber 项目迁移到本引擎
- 无头跑帧做图像测试与基准测试

## 场景标签

 · 领域:游戏/图形引擎

## 证据(README 行号)

> L3:  High-performance 3D engine for browsers, powered by Rust.
> L33: - **Made for coding agents.** Two agent skills come with the engine, and the prompt below starts a scene or a port.

## 星数曲线

```mermaid
xychart-beta
    title "null3d-engine/null3d 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-10-18 3 → 2026-12-24 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b6a385c2167` · [字段定义](../../DATASET.md)*
