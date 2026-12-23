# sigee-min/ashfox

⭐ 36 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**为开发者和编码代理提供的确定性游戏资产即代码编译器**

以 .ashfox DSL 编写模型、建筑、精灵、VFX 与立体音效五类游戏资产，纳入 Git 版本管理后编译为确定性交付物：GLB（含 LOD）、Three.js/Unity/Godot SDK 包及 Minecraft 格式资源。内置标准库、连通性与表情等几何约束校验、心理声学 FFT 音频门限验证，并提供 watch 模式与 headless 渲染 CLI。安装需 Node.js 24+，无需账号或 API key，MIT 许可。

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

- 确定性字节稳定构建，源文件可 Git diff 审查
- 五大资产域统一 DSL 编译，输出 GLB/Three.js/Unity/Godot/Minecraft 格式
- 几何完整性校验（OBB 连通门限、表情悬垂门限）与心理声学 FFT 音频验证
- 提供 ashfox dev 实时监听与 ashfox render headless 预览

## 适用场景

- 在 Git 中以代码形式版本化管理 3D 模型与建筑资产
- 为 Unity/Godot/Minecraft 项目批量产出一致的角色与场景资源
- 让编码代理生成可复现、可审查的游戏资产源文件

## 场景标签

 · 领域:游戏开发工具链

## 证据(README 行号)

> L14: Author models, buildings, sprites, VFX, and stereo sound effects in unified `ashfox 1` `.ashfox` source files, vers
> L26: Install the standalone CLI (Node.js 24+, no account or API key required), explore the embedded standard library, va

## 星数曲线

```mermaid
xychart-beta
    title "sigee-min/ashfox 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-23"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-30 35 → 2026-12-23 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0088a2c59124` · [字段定义](../../DATASET.md)*
