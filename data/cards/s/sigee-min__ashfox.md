# sigee-min/ashfox

⭐ 36 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**给开发者与编码 Agent 的确定性游戏资产编译器**

以 .ashfox 源文件形式编写模型、建筑、精灵、VFX 与立体音效五类游戏资产，经 Git 版本管理后由 CLI 编译为确定性交付物：GLB（含 LOD）、Three.js/Unity/Godot SDK 包与 Minecraft 资源。内置 211 模块标准库、几何连接与表情门限校验、基于心理声学 FFT 的音效验证门。支持 ashfox dev 实时监视、headless 预览渲染，无需账号或 API key，MIT 许可。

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

- 单一 .ashfox 源文件编译五类资产（Model/Structure/Sprite/VFX/Sound）
- 字节级稳定构建，输出可经 Git diff 审查
- 211 模块标准库（param/for/variant），LOD0–2 输出
- 内建几何/表情/音效频谱校验门限

## 适用场景

- 让编码 Agent 以代码方式生成可审查的 3D 模型与音效资产
- 为 Three.js/Unity/Godot/Minecraft 项目批量交付多引擎资产
- 在 Git 中对游戏资产做版本管理与代码评审

## 场景标签

 · 领域:游戏开发/资产工具链

## 证据(README 行号)

> L5: *One deterministic compiler. Five game-asset domains. Built for developers and coding agents.*
> L26: Install the standalone CLI (Node.js 24+, no account or API key required), explore the embedded standard library, va

## 星数曲线

```mermaid
xychart-beta
    title "sigee-min/ashfox 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-15"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-30 35 → 2026-12-15 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f9771b5ed99b` · [字段定义](../../DATASET.md)*
