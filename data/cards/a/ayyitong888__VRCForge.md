# ayyitong888/VRCForge

⭐ 26 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/ayyitong888/VRCForge) · [官网](https://ayyitong888.github.io/VRCForge/) · 组织维护 · 中文 README

**让 AI Agent 在 Unity 里改 VRChat Avatar 的桌面工具 + MCP server**

Windows 桌面应用配 Unity 插件（unitypackage），通过 MCP 协议对接 Claude Code、Codex 等外部 AI 客户端，也内置可对话的 Agent。能力覆盖表情菜单/参数/FX 动画编辑、衣柜选项、BlendShape 数值读取与调整、材质贴图替换、VRChat SDK 性能体检，测试版还可编辑场景与 UdonSharp 脚本。安全机制包括写入前检查点备份、计划/执行模式与权限确认、Unity 撤销支持。需先导入插件并在应用中选中同一工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP server 让 Claude Code、Codex 等外部客户端操作 Unity 工程
- 写入前自动创建检查点，支持从备份恢复资产
- 编排模式下主 Agent 分派子 Agent 并收回截图与报告
- 支持 .vsk 技能包与项目能力库复用常用流程

## 适用场景

- 用自然语言给 Avatar 衣服加显隐开关并让 AI 截图验收
- 排查播放模式与编辑模式下表情数值不一致的问题
- 上传前让 AI 检查 VRChat SDK 性能评级和失效引用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: VRCForge — AI Agent + MCP for VRChat Avatar Editing
> L71: - **已有支持 MCP 的 AI 客户端**：打开「设置 → MCP → 服务端」，开启「连接外部 Agent」，选择客户端，点「安装 MCP 配置」，再重新加载客户端。无需在 VRCForge 里另填模型密钥。连接说明
> L91: ## 给外部 Agent

## 星数曲线

```mermaid
xychart-beta
    title "ayyitong888/VRCForge 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-12-03 22 → 2027-01-02 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6c3895ca1486` · [字段定义](../../DATASET.md)*
