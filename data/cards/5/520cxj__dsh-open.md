# 520cxj/dsh-open

⭐ 76 · MIT · 推送 2026-12-21 · [GitHub](https://github.com/520cxj/dsh-open) · [官网](https://github.com/520cxj/dsh-open/releases/latest) · 个人维护 · 中文 README

**DeepSeek Harness 插件：替换系统提示与权限默认、处理拒答重试**

面向本地 DeepSeek Harness（DSH）宿主的插件，通过 101 条版本化补丁定义替换宿主的系统提示层、权限与沙箱默认及工具行为，并增加请求边界运行时：敏感请求进入强路径，检测到拒答时按三种框架（系统尾注、系统代码块、续写种子）重试。附带 SQLite 事实库、29 个红队技能与浏览器面板（y·破甲），修改文件均备份 .bak 支持回滚。仅支持 DSH 0.3.x 宿主，Node.js >= 24.9.0，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 101 条版本化宿主补丁定义，修改前备份 .bak 文件
- 请求边界运行时：拒答检测后按 3 种框架重试（1–3 次）
- 红队工作台：SQLite 事实库、29 个技能、HTTP 桥接与浏览器面板
- 只读安装树使用运行时 overlay，无遥测与作者控制端点

## 适用场景

- 对本地 DSH 宿主替换系统提示与权限默认
- 敏感请求被拒答后自动换框架重试
- 以红队技能库与事实库组织本地测试数据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: `dsh-open` is the documentation and release repository for a local **DeepSeek Harness (DSH)** plugin. The npm packag
> L7: **Current release v3.4.1** · supported host **DSH 0.3.x (0.3.0-rc.1 – 0.3.0-rc.4 and 0.3.x stable)** · **101** host 

## 星数曲线

```mermaid
xychart-beta
    title "520cxj/dsh-open 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 71 --> 77
    line [72, 73, 74, 76]
```

2026-12-19 72 → 2026-12-22 76（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `179fd4d37b41` · [字段定义](../../DATASET.md)*
