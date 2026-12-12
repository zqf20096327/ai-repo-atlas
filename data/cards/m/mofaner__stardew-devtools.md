# mofaner/stardew-devtools

⭐ 3 · C# · 推送 2026-12-10 · [GitHub](https://github.com/mofaner/stardew-devtools) · 个人维护 · 中文 README

**面向 AI Agent 与开发者的星露谷 1.6 模组开发资料库与测试工具**

提供 `sdv-dev` CLI 与 AI Skill 两类形态：内置 SQLite FTS5 离线知识库，覆盖 SMAPI/MonoGame/xTile 接口检索与源码反编译、168 张 1.6 数据表、6,200+ 中英原版条目与官方 Wiki；支持 C# 与 HLSL 着色器免 SDK 编译、GMCM 配置生成、语义/外键/Harmony 等静态体检、地图贴图离线渲染，以及隔离进档交互、零重启热更新与性能采样自动化测试。运行要求 Windows 10/11 x64、已装游戏 1.6+ 与 SMAPI 4.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite FTS5 离线知识库：源码反编译、数据表结构与中英原版条目
- 免 SDK 编译 C# 与 .fx 着色器，生成 GMCM 配置菜单
- 静态体检覆盖 1.6 语义、跨表外键、NPC 日程对话与 Harmony 补丁
- 隔离进档实测、零重启热更新与帧耗时/IL 性能采样

## 适用场景

- 开发星露谷 1.6 模组时离线查询 API 与原版数据
- 让 Claude Code 等 AI 工具代为安装并调用模组开发技能
- 上线前对模组做静态查错与实机自动化测试
- 免启动游戏预览地图贴图与 CP 补丁效果

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: 面向 AI Agent 与开发者的星露谷物语 1.6 模组开发资料库、静态体检与实机自动化测试工具（`sdv-dev` CLI + AI Skill）。
> L81: - `skills/stardew-devtools/`：AI Agent 技能文件

## 星数曲线

```mermaid
xychart-beta
    title "mofaner/stardew-devtools 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b7d91882e8fc` · [字段定义](../../DATASET.md)*
