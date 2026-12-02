# yxw007/vscode-translate-next

⭐ 78 · CSS · MIT · 推送 2026-11-08 · [GitHub](https://github.com/yxw007/vscode-translate-next) · 个人维护 · 中文 README

**面向程序员的 VSCode 多引擎翻译插件**

一个 VSCode 插件，底层由 translate 库提供翻译支持，集成 Google、Bing、Azure、Amazon、百度、DeepL、腾讯等多种翻译引擎，并支持自定义引擎接入（含 DeepSeek 等大模型配置）。功能覆盖悬停翻译、注释批量替换、终端文本翻译、插件详情与 Markdown 预览沉浸式翻译、选中文本智能生成变量命名等。要求 VSCode >= 1.91.0，从 Marketplace 安装，注册 translate.yanxuwen.cn 账号并登录后使用；部分引擎需自行配置 API key，腾讯引擎将于 2026/07/31 下线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Google/Bing/Azure/Amazon/百度/DeepL/腾讯等多种翻译引擎与自定义引擎
- 选中中文文本按快捷键生成符合语言规范的变量命名（camelCase/snake_case 等）
- Hover 翻译支持自定义文件扩展名白名单
- 提供翻译缓存、按需开关功能以控制翻译字符消耗

## 适用场景

- 写代码时悬停快速翻译注释和文档
- 批量将项目中的外文注释替换为中文
- 根据中文语义一键生成变量/函数命名
- 阅读外文插件详情页和 Markdown 文档时辅助翻译

## 场景标签

 · 领域:开发者工具/翻译

## 证据(README 行号)

> L7: 每个程序员都必备的一款vscode翻译插件神器，它让你不在惧怕多国语言，而是让你更专注的沉浸式写代码🚀
> L9: > 底层由 translate 提供翻译支持
> L31: - **根据选中文本，智能生成变量** — 选中中文/外文文本，一键生成符合当前语言命名规范的标识符

## 星数曲线

```mermaid
xychart-beta
    title "yxw007/vscode-translate-next 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-12-02"]
    y-axis "stars" 75 --> 79
    line [76, 77, 76, 77, 78, 78]
```

2026-10-30 76 → 2026-12-02 78（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3b928f629d61` · [字段定义](../../DATASET.md)*
