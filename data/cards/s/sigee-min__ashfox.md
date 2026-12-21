# sigee-min/ashfox

⭐ 36 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**给游戏开发者与编码 Agent 的确定性资产即代码编译器**

Ashfox 是一个将 .ashfox 源文件编译为游戏资产的命令行编译器，覆盖五个领域：3D 模型（GLB/LOD、骨骼、PBR）、参数化建筑、精灵与地砖、VFX 与立体音效。输出对接 Three.js/Unity/Godot SDK 与 Minecraft 资源包。强调字节级稳定的确定性构建、几何与绑定完整性门控、FFT 频谱校验的音频合成，以及可复用的 std/ 标准库。CLI 基于 Node.js 24+，无需账号或 API key，源文件可纳入 Git 做差异审查。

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

- 五种资产领域（模型/建筑/精灵/VFX/音效）统一 DSL 编译
- 字节级确定性构建，源文件可 Git 版本管理与差异审查
- 输出 GLB、Three.js/Unity/Godot SDK 包与 Minecraft 资源
- 内置 std/ 标准库与 LOD0–2、OBB 连接性门控

## 适用场景

- 为游戏项目用代码方式管理可复现的 3D 模型与音效资产
- 让编码 Agent 以源文件形式生成并审查游戏资产
- 向 Unity/Godot/Minecraft 交付带 LOD 与碰撞元数据的资产

## 场景标签

 · 领域:游戏开发/内容创作工具

## 证据(README 行号)

> L5: *One deterministic compiler. Five game-asset domains. Built for developers and coding agents.*
> L26: Install the standalone CLI (Node.js 24+, no account or API key required), explore the embedded standard library, va

## 星数曲线

```mermaid
xychart-beta
    title "sigee-min/ashfox 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-21"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-30 35 → 2026-12-21 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0471733db815` · [字段定义](../../DATASET.md)*
