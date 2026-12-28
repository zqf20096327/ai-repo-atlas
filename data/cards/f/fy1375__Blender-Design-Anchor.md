# fy1375/Blender-Design-Anchor

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/fy1375/Blender-Design-Anchor) · 个人维护 · 中文 README

**Blender 内直接标注 3D 锚点并交由本地 AI Agent 执行修改的插件**

面向 Blender 4.5+ 的插件：用户在视口中拾取物体、面、表面点或 3D 游标并附注修改请求，插件将对象引用与坐标打包成 KB 级任务简报，经本地文件队列与 Python CLI 交给 Codex/Antigravity/Claude Code 等编码 Agent；Agent 保存新的 .blend 修订版并回传到 Blender 视口，未保存草稿会自动备份，可在原提交下继续追加修改。README 附一组 BridgeBot 模型的对比实验数据（单次成对观察），并说明支持 Web 端 AI 聊天的导出包流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视口内混合选取物体/面/表面点/3D 游标并附加图片、PDF、3D 文件
- 通过本地文件队列与轻量 Python CLI 与 Agent 通信，无需独立后端
- 一键安装脚本为 Codex/Antigravity/Claude Code 注册 Skill
- Agent 保存新 .blend 修订版并直接重开于 Blender

## 适用场景

- 在 Blender 内直接指定要修改的零部件，让 AI Agent 代为执行建模修改
- 对称或遮挡部件的空间定位与消歧
- 对已有装配模型做多轮追加修改并保留修订版本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Pick parts, faces, or 3D locations and write what to change. Local AI Agents apply the edits and return a new <code
> L17: Requires **Blender 4.5+**. For first-time setup, download `blender_design_anchor-*.zip` and `bda_setup.py` from Git
> L59: - **Lightweight payload, local snapshots.** Object references and coordinates pack into a KB-sized task brief with 

## 星数曲线

```mermaid
xychart-beta
    title "fy1375/Blender-Design-Anchor 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-26", "2026-12-28"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-14 15 → 2026-12-28 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `8c2f86d409d8` · [字段定义](../../DATASET.md)*
