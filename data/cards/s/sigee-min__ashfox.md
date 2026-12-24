# sigee-min/ashfox

⭐ 36 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**给开发者与编码 agent 的确定性游戏资产编译器**

以 .ashfox 源文件编写模型、建筑、精灵、VFX 与立体音效五类游戏资产，纳入 Git 版本管理，经 CLI 编译为 GLB、PNG、WAV/OGG 及 Three.js/Bevy SDK、Minecraft 资源包等交付物。强调字节级可复现构建、OBB 连通性与表情溢出等校验闸门、内置 std/ 标准库与 LOD0–2。提供 npm 安装的独立 CLI（需 Node.js 24+，无需账号或 API key），含 init/dev/render 等命令与在线 Asset Studio 预览。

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

- 五类资产域统一 DSL，编译为多引擎交付物（Three.js/Bevy/Minecraft）
- 字节级确定性构建，源文件可纳入 Git diff 评审
- 内置 std/ 标准库、LOD0–2、连通性与表情等校验闸门
- CLI 提供 init/dev/render 命令与 Asset Studio 在线预览

## 适用场景

- 用代码化源文件为游戏项目生成并版本管理 3D 模型与音效资产
- 让编码 agent 自动编写并编译游戏资产
- 向 Minecraft 输出方块、资源包与音效事件

## 场景标签

 · 领域:游戏开发/资产工具

## 证据(README 行号)

> L5: *One deterministic compiler. Five game-asset domains. Built for developers and coding agents.*
> L26: Install the standalone CLI (Node.js 24+, no account or API key required), explore the embedded standard library, va

## 星数曲线

```mermaid
xychart-beta
    title "sigee-min/ashfox 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-24"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-30 35 → 2026-12-24 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dbbf5818e72a` · [字段定义](../../DATASET.md)*
