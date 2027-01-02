# tonis2/kiln

⭐ 7 · C3 · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/tonis2/kiln) · [官网](https://www.3d-mcp.com) · 个人维护

**给 AI Agent 用的纯 CPU 无头 3D 游戏资产生成器**

用 C3 语言编写的无头 3D 建模工具：读取 .kiln 脚本，编译生成二进制 glTF 2.0 (.glb) 游戏资产，并内置程序化 PBR 贴图烘焙（1024–4096px，Albedo/ORM/法线/Emissive），全程在 CPU 上运行，无 GPU 与 Python/Blender 依赖。提供内建脚本 DSL、107 个公共宏的标准库、自动 UV 展开与 KTX2 导出，并暴露 4 个工具（eval/inspect/export/tx）的 MCP server（stdio 或 HTTP），供 AI agent 调用。提供 macOS arm64、Linux x64、Windows x64 预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 .kiln 脚本生成带自动 UV 与 PBR 烘焙的 .glb 资产，纯 CPU 运行
- 内建 4 工具沙箱 MCP server（eval/inspect/export/tx），供 AI agent 调用
- 9 个 std/ 模块共 107 个公共宏，覆盖建筑、角色、硬件、动画、VFX、材质
- 输出游戏就绪格式：碰撞体、LOD、量化、GPU 实例化扩展

## 适用场景

- 让 AI agent 通过 MCP 工具生成游戏用的 3D 资产
- 在无 GPU 的 CI 或服务器环境批量烘焙 PBR 贴图
- 用脚本化 DSL 程序化生成建筑、角色、道具模型

## 场景标签

 · 领域:游戏开发/3D 资产工具

## 证据(README 行号)

> L3: Pure-CPU, headless 3D game-asset modeler, procedural PBR texture baker, and MCP server written in C3.
> L83: - **Standard library & MCP server**: **107 public macros** across **9 `std/` modules**, plus a 4-tool sandboxed MCP
> L140: `kiln` exposes four tools (`eval`, `inspect`, `export`, `tx`) over stdio or loopback HTTP (`127.0.0.1:<port>/mcp`)

## 星数曲线

```mermaid
xychart-beta
    title "tonis2/kiln 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-19 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `05e76388d336` · [字段定义](../../DATASET.md)*
