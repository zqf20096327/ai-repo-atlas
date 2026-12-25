# baidu-maps/jsapi-skills

⭐ 47 · JavaScript · 推送 2026-12-23 · [GitHub](https://github.com/baidu-maps/jsapi-skills) · 组织维护 · 中文 README

**百度地图 JSAPI 的 AI 助手技能集：让 AI 引用准确 API 文档写地图代码**

该仓库为百度地图 JSAPI 提供 AI 助手 Skills，包含 4 个技能：WebGL 版（BMapGL）、JavaScript API 4.0（BMap）、基于 three.js 的 3D 可视化库 MapVThree，以及 UI 组件库 jsapi-ui-kit。技能以 SKILL.md 形式组织并附参考文档与示例，供 Claude、Cursor 等支持 skills 的客户端按需加载，使 AI 回答与生成的代码符合百度地图 JSAPI。安装支持 npx skills add 一键方式或手动 clone 后将技能目录链接/复制到客户端 skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个技能覆盖 WebGL 2D/2.5D、v4.0、3D MapVThree 与 UI 组件库
- SKILL.md 列出参考文件清单，AI 按需加载文档
- 支持 npx skills add 一键安装与手动 symlink 注册两种方式
- 兼容 Claude Desktop 与 Cursor 的 skills 目录机制

## 适用场景

- 用 Claude/Cursor 开发百度地图 JSAPI 应用时让 AI 依据准确文档生成代码
- 开发 WebGIS、数字孪生类 2D/3D 地图可视化应用时查阅 MapVThree 用法
- 快速集成地点搜索与 POI 详情等标准化地图 UI 组件

## 场景标签

`代码生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository provides AI assistant **Skills** for Baidu Map JSAPI. Use them with Claude, Cursor, or other clients
> L88: `SKILL.md` lists all reference files so the AI can load them as needed.

## 星数曲线

```mermaid
xychart-beta
    title "baidu-maps/jsapi-skills 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-26 46 → 2026-12-25 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `66ee7bc01113` · [字段定义](../../DATASET.md)*
