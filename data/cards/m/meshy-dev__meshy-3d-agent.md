# meshy-dev/meshy-3d-agent

⭐ 187 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/meshy-dev/meshy-3d-agent) · 组织维护 · 中文 README

**驱动 Meshy 平台做 3D 生成与打印准备的 agent 技能包**

为 Claude Code、Cursor、Codex 等 agent 主机提供的 SKILL.md 指令与参考文档（当前版本 1.2.1），仅含说明文本、不含运行时脚本，驱动 Meshy CLI 1.x（npm 安装的原生二进制）与 Meshy v2 API 完成 3D 资产生成与 3D 打印准备。两个技能分别覆盖文/图转 3D、纹理、重网格、UV、绑骨骼动画，以及白模、多色 3MF、模型修复、切片等。支持 Meshy 托管 MCP 工具与 CLI 的自动分工；CLI 需付费 Meshy 计划（Pro 及以上）且生成消耗 credits，本地打印处理无需登录。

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

- 两个 SKILL.md 技能：meshy-3d-generation（生成/纹理/UV/绑定）与 meshy-3d-printing（3MF/修复/切片）
- 按会话可用工具自动在 Meshy 托管 MCP 工具与本地 CLI 间分工
- 浏览器 OAuth 登录，凭据由 CLI 加密存储，技能不读取/打印 token
- 以 Claude 插件与 Cursor 插件两种形式分发，Cursor 插件附带模型预览规则

## 适用场景

- 用一句话把照片转成带纹理的 GLB 并保存到指定路径
- 为 3D 打印准备多色 3MF 并送入切片器
- 对生成模型做重网格、LOD 减面或格式转换

## 场景标签

 · 领域:3D 内容生成/创作工具

## 证据(README 行号)

> L3: Meshy skills for creating digital assets and preparing 3D prints. The skills drive
> L8: CLI; see Hosted tools. They are instructions and references only — no bundled

## 星数曲线

```mermaid
xychart-beta
    title "meshy-dev/meshy-3d-agent 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 128 --> 192
    line [133, 134, 137, 139, 142, 145, 148, 150, 153, 154, 155, 158, 161, 167, 169, 170, 171, 174, 175, 176, 178, 179, 183, 187]
```

2026-12-01 133 → 2026-12-30 187（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7b1a321f5e64` · [字段定义](../../DATASET.md)*
