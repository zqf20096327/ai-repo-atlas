# meshy-dev/meshy-3d-agent

⭐ 183 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/meshy-dev/meshy-3d-agent) · 组织维护 · 中文 README

**让 AI agent 调用 Meshy 平台生成 3D 资产与准备打印的技能包**

为 Claude Code、Codex、Cursor、OpenClaw 等 agent 主机提供两个 SKILL.md 技能：meshy-3d-generation（文/图/2D/动作生成 3D、纹理、重网格、UV、绑骨动画）与 meshy-3d-printing（白模、多色 3MF、分析修复、切片器对接）。技能本身只是指令与参考、无内置脚本，通过驱动 Meshy CLI（npm 安装的原生二进制）调用 Meshy v2 API；会话中若列出 Meshy 托管 MCP 服务器工具则优先使用。CLI 需付费 Meshy 计划（Pro 及以上），生成消耗 Meshy 积分；本地打印处理不需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能覆盖 3D 资产生成与 3D 打印准备两条工作流
- 驱动 meshy-cli 原生二进制并可选搭配 Meshy 托管 MCP 服务器
- 浏览器 OAuth 登录，凭证由 CLI 加密存储，技能不读取/打印令牌
- 支持中国站点（api.meshy.cn）与 --region cn 登录

## 适用场景

- 让 agent 把照片转成带纹理的 GLB/FBX 模型文件
- 在 agent 会话中完成缩放、LOD、格式转换等模型处理
- 准备 3D 打印：重缩放 OBJ、生成多色 3MF、对接切片器

## 场景标签

 · 领域:3D 内容生成/agent 技能

## 证据(README 行号)

> L3: Meshy skills for creating digital assets and preparing 3D prints. The skills drive
> L78: |meshy-3d-generation|Text/image/2D/motion, textures, remesh, conversion, sizing, UV, rigging and animation|
> L104: Meshy's hosted MCP server gives an agent Meshy's tools with nothing to install: generating,

## 星数曲线

```mermaid
xychart-beta
    title "meshy-dev/meshy-3d-agent 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 128 --> 188
    line [133, 134, 137, 139, 142, 145, 148, 150, 153, 154, 155, 158, 161, 167, 169, 170, 171, 174, 175, 176, 178, 179, 183, 183]
```

2026-11-30 133 → 2026-12-29 183（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `619f324ec75f` · [字段定义](../../DATASET.md)*
