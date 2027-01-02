# sigee-min/ashfox

⭐ 38 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**给开发者与编码代理的确定性游戏资产 DSL 编译器**

以 `.ashfox` 源文件形式编写模型、建筑、精灵、VFX 与立体音效五类游戏资产，经 Git 版本管理后由 CLI 编译为确定性产物：GLB（含 LOD0–2）、Three.js/Bevy SDK、Minecraft 方块与资源包、WAV/OGG 音频。内置标准库（param/for/variant）、几何连接性校验门槛与心理声学 FFT 验证门槛，支持 `ashfox dev` 热更新与 `ashfox render` 无头预览，无需账号或 API key。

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

- 单一 DSL 覆盖模型/建筑/精灵/VFX/音效五个资产域
- 字节级稳定构建，支持 Git diff 与可审查源码
- 0.15u OBB 连接性门槛与表情越界等几何完整性校验
- 编译目标含 GLB、Three.js/Bevy SDK 与 Minecraft 格式

## 适用场景

- 在 Git 中版本化管理游戏 3D/2D/音频资产
- 让编码代理按确定性流水线生成游戏资产
- 为 Minecraft 生成方块、资源包与音效事件
- 在 Three.js/Bevy 项目中交付带骨架与 LOD 的模型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: *One deterministic compiler. Five game-asset domains. Built for developers and coding agents.*
> L14: Author models, buildings, sprites, VFX, and stereo sound effects in unified `ashfox 1` `.ashfox` source files, vers

## 星数曲线

```mermaid
xychart-beta
    title "sigee-min/ashfox 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-30 35 → 2027-01-02 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `bdaad0f4c9d8` · [字段定义](../../DATASET.md)*
