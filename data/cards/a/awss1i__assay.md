# awss1i/assay

⭐ 109 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/awss1i/assay) · [官网](https://pypi.org/project/assay-ui/) · 个人维护 · 中文 README

**无 LLM 的网页 QA CLI：自动发现控件并检查页面缺陷**

面向网页的确定性 QA 命令行工具：在 Chromium 中打开页面，枚举每个控件并逐一操作，报告页面自相矛盾之处（如列表为空却显示计数 1、Undo 按钮首次点击无效）。无需编写测试脚本或基准截图，不调用 LLM、无需 API key，同页面每次运行结果一致。以 skill 与 plugin 形式接入十五种编码代理框架，部分框架可在每轮修改页面后自动运行检查；通过 pip/uv/pipx 安装，输出带截图的 HTML 报告并以退出码表示失败。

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

- 从页面发现的控件自动生成检查项，无需维护测试脚本或参考截图
- 无 LLM、无 API key，运行结果确定且可复现
- Skill 支持 15 种编码代理框架，部分框架每轮结束后自动触发检查
- 重复失败归并为 same finding，输出带截图的 HTML 报告

## 适用场景

- 让 Claude Code 等编码代理在写完页面后自动运行 QA 检查
- 对本地 HTML 页面做无需编写测试脚本的快速质检
- 在脚本或流水线中以非零退出码判断页面检查是否失败

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13:  An agent-native QA CLI for web pages. Deterministic, no tests to write, no LLM.
> L27: - **No LLM.** There's no API key and no cost, every run gives the same

## 星数曲线

```mermaid
xychart-beta
    title "awss1i/assay 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-28"]
    y-axis "stars" 107 --> 111
    line [108, 109, 108, 110, 109, 109]
```

2026-10-26 108 → 2026-11-28 109（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `38c3dba67d27` · [字段定义](../../DATASET.md)*
