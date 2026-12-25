# magicx-ai/ai-autocomplete-js

⭐ 3 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/magicx-ai/ai-autocomplete-js) · [官网](https://ai-autocomplete.com) · 组织维护

**为搜索框提供引导式 AI 自动补全的 JS SDK**

Intent-1 的 JavaScript SDK 集：核心包无运行时依赖，另有 React 与 Angular 封装。用户输入时建议下一个值得补充的细节（尺寸、日期、地点等），选项以下拉展示，选定后以 chip 形式写入输入框。支持整组件、保留自有输入框、headless 三种接入方式，内置日期选择、位置搜索、深浅主题与键盘/读屏支持。默认接托管服务（需 API key），所有端点可指向自建服务器。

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

- React/Angular/vanilla 三个包，核心无运行时依赖
- headless 模式：仅提供状态、事件与动作，UI 自行渲染
- 默认托管服务需 key，也可指向自建服务器
- 内置 mock 数据的 playground，无需 key 即可本地试用

## 适用场景

- 给网站搜索框加入引导式建议与 chip 式精确查询
- 在 Vue/Svelte 等框架中通过 vanilla 包接入
- 用自建后端提供补全建议服务

## 场景标签

 · 领域:搜索/前端组件

## 证据(README 行号)

> L9: **Intent-1** turns a search box (or any text input) into a guided one. As
> L46: By default, suggestions come from the hosted Intent-1 service, which needs a
> L48: SDK calls can point at your own server instead — see

## 星数曲线

```mermaid
xychart-beta
    title "magicx-ai/ai-autocomplete-js 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `26cabe94b371` · [字段定义](../../DATASET.md)*
