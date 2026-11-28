# seukwoo/nudg

⭐ 3 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/seukwoo/nudg) · [官网](https://seukwoo.github.io/nudg/demo/) · 个人维护

**给 AI 编辑的 JSON 交互描述格式与跨端动效运行时**

nudg 用一个小 JSON 文件描述 UI 交互：状态、事件与过渡动效，由 TypeScript/Swift/Kotlin 运行时在 web、iOS、Android 播放同一份文件，并配有共享一致性测试套件。通过 MCP 向 AI 编码工具提供 recipe/validate/simulate/compare/critique 等工具，AI 修改文件后以文本和帧图像呈现修改前后的对比供人判断；同时提供 from-css 迁移、audit 审计、预设与 recipe 目录。使用需 Node 22.4+，核心包 gzip 约 14 kB。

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

- 一份 .nudg.json 同时在 web/iOS/Android 运行，附一致性测试套件
- MCP 工具集：AI 用 simulate/compare/critique 以文本与帧图自检动效
- from-css 将 CSS @keyframes 转为 nudg 文件并在 60 点对比证明等价
- recipe 目录映射 FAB/bottom-sheet 等常用 UI 词汇到版本化交互契约

## 适用场景

- 让 AI 编码代理按自然语言调整应用动效并自查结果
- 把既有应用中的 CSS 动画迁移到跨端统一的交互文件
- 为 web/iOS/Android 统一维护同一份交互与动效定义

## 场景标签

 · 领域:前端/移动端交互与动效工具

## 证据(README 行号)

> L30: nudg describes a UI interaction in a small JSON file next to your component: its states, the events that move betwe
> L226: - **Portable.** Any platform that can set a property and send an event can run nudg. The spec and a language-neutr


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `94e761754f55` · [字段定义](../../DATASET.md)*
