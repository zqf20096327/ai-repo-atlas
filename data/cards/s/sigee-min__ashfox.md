# sigee-min/ashfox

⭐ 35 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sigee-min/ashfox) · [官网](https://ashfox.io) · 个人维护

**面向游戏开发者与编码 agent 的确定性资产即代码编译器**

Ashfox 提供一种 `.ashfox` 源文件格式与配套 CLI，覆盖模型、建筑、精灵/瓦片、VFX、立体音效五个资产领域；源文件可纳入 Git 版本管理，编译输出 GLB（含 LOD）、PNG、WAV/OGG 等交付物，并可导出 Three.js / Unity / Godot SDK 与 Minecraft（java_block/geckolib5/bedrock/.nbt/资源包/音效事件）格式。内置 189 个标准库模块，含几何连接性与音频频谱校验门槛；CLI 需 Node.js 24+，无需账号或 API key。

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

- .ashfox 源文件确定性编译，字节级稳定构建，支持 Git diff 审查
- 五域输出：GLB（MSFT_lod LOD0–2）、PNG、WAV/OGG 及 Three.js/Unity/Godot SDK、Minecraft 格式
- 189 模块标准库（param/for/variant）与 LOD0–2
- 内置几何 OBB 连接性门槛与心理声学 FFT 频谱/立体声校验

## 适用场景

- 为游戏项目以代码方式生成并版本化 3D 模型、建筑与音效资产
- 让编码 agent 通过可审查的源文件批量产出确定性资产
- 将资产交付到 Unity/Godot/Minecraft 等引擎管线

## 场景标签

 · 领域:游戏开发/资产工具链

## 证据(README 行号)

> L5: *One deterministic compiler. Five game-asset domains. Built for developers and coding agents.*
> L17: Author models, buildings, sprites, VFX, and stereo sound effects in unified `ashfox 1` `.ashfox` source files, vers

## 星数曲线

```mermaid
xychart-beta
    title "sigee-min/ashfox 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-04"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-30 35 → 2026-12-04 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6c85ecf9d87f` · [字段定义](../../DATASET.md)*
