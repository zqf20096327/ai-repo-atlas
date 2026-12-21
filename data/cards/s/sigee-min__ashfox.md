# sigee-min/ashfox

⭐ 36 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**为开发者和编码 Agent 提供的确定性游戏资产编译器**

以 .ashfox 源文件形式编写五类游戏资产（模型、建筑、精灵、VFX、立体音效），纳入 Git 版本管理后编译为确定性输出：GLB（含 LOD）、PNG、WAV/OGG，并生成 Three.js/Unity/Godot SDK 包与 Minecraft 资源。内置标准库（param/for/variant）、几何连接性与表情溢出门限校验、心理声学 FFT 音频门限校验；提供 CLI 的 init/dev/render 子命令与 Asset Studio 在线预览。要求 Node.js 24+，无需账号或 API key，MIT 许可。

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

- 五类资产域统一 DSL 编写，字节级确定性构建可入 Git diff
- 输出 GLB/PNG/WAV 并适配 Three.js、Unity、Godot、Minecraft
- 内置 std/ 标准库、LOD0–2 与 .hooks.json 锚点/碰撞体
- 几何完整性门限（0.15u OBB 连接、表情 ≤0.5u）与音频 FFT 校验

## 适用场景

- 为 Three.js/Unity/Godot 项目批量生成可复现的 3D 模型与建筑
- 让编码 Agent 以代码方式生成并版本化游戏资产
- 用 DSL 合成真立体游戏音效与 VFX 素材
- 为 Minecraft 制作模型、资源包与音效事件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: *One deterministic compiler. Five game-asset domains. Built for developers and coding agents.*
> L14: Author models, buildings, sprites, VFX, and stereo sound effects in unified `ashfox 1` `.ashfox` source files, vers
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `714d86532b35` · [字段定义](../../DATASET.md)*
