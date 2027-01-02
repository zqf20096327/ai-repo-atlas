# MandalorianBatman/openui-solid

⭐ 10 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MandalorianBatman/openui-solid) · [官网](https://openui-solid.blundertech.com) · 个人维护

**为 Solid 应用渲染 LLM 生成的 OpenUI Lang 界面**

OpenUI 的 Solid 2 渲染器：模型以 OpenUI Lang 语句流式回答，`<Renderer>` 将每条语句边到达边绘制为原生 Solid 组件，已绘制元素保持 DOM 节点不变。提供标准库（82 组件）与聊天组件库，其系统提示与 React 版字节一致；通过 OpenUI 1.0 全部一致性测试（59/59 程序用例、12/12 交互检查）。依赖 `@openuidev/lang-core` 运行时，Live 模式需自行提供模型 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式渲染：语句到达即绘制，已绘制元素保持 DOM 节点
- OpenUI 1.0 一致性测试 59/59 程序用例、12/12 交互检查
- 标准库 82 组件与聊天库，系统提示与 @openuidev/react-ui 0.20.3 字节一致
- 777 个测试覆盖渲染、流式与服务器渲染

## 适用场景

- 在 Solid 应用中把模型回答渲染为可交互界面
- 构建流式生成 UI 的聊天应用（如示例 solid-chat）
- 复用 OpenUI 的标准/聊天组件库与提示词构建生成式界面

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: OpenUI lets a model answer with an interface instead of text: it writes a few lines of OpenUI Lang, and a renderer 
> L97: model text ──▶ lang-core runtime ─────────────────▶ openui-solid ─────────────▶ openui-solid-ui
> L102: `@openuidev/lang-core` is OpenUI's framework-independent runtime: on every chunk it parses and evaluates the progr

## 星数曲线

```mermaid
xychart-beta
    title "MandalorianBatman/openui-solid 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 9, 10, 10]
```

2026-12-14 5 → 2027-01-02 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `12bcf79c64aa` · [字段定义](../../DATASET.md)*
