# yjh051108/dsh-advisor

⭐ 13 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/yjh051108/dsh-advisor) · [官网](https://github.com/yjh051108/dsh-advisor#readme) · 个人维护 · 中文 README

**给 DeepSeek Harness 加第二模型审校的插件**

面向 DeepSeek Harness（DSH）的开源 advisor 插件：主工作模型之外引入第二个模型，读取同一会话上下文（系统提示、消息、工具调用与结果），在按需调用、每 N 步定期、交付前三类时机暂停主模型并回传审校意见；意见由主模型执行，advisor 自身不编辑文件。支持模型选择器、跟随主模型选项、可编辑提示词预设、视觉模型图像块、Timeline 快照读取；超时与错误时回退主模型。经 git clone 源码安装，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类审校时机：按需工具调用、定期审查（1–1000 步可调）、交付前检查
- 默认 advisor 模型或跟随主模型两种选择，支持会话级覆盖与 reasoning effort 设置
- 声明图像输入的模型接收原生图像块，纯文本 advisor 收到省略说明
- 确定性头/尾选取将完整转录适配审阅模型上下文窗口，含转义与不可信数据处理

## 适用场景

- 给 DSH 编码会话增加第二模型独立复核，抓住主模型遗漏的证据
- 在每次交付前自动检查界面细节等“几乎完成”的问题
- 编辑审校提示词预设以定制审查重点

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: An independent, open-source advisor plugin for DeepSeek Harness (DSH): a second model watches the working agent, cat
> L51:  - **On demand (`tool`)** — the main model calls the zero-argument `advisor` tool when it wants a second opinion.
> L59: - **Native DSH surfaces, light and dark.** Settings, model-menu entry and pane, advisor tool row, composer activity

## 星数曲线

```mermaid
xychart-beta
    title "yjh051108/dsh-advisor 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 14
    line [3, 8, 12, 13, 13]
```

2026-12-17 3 → 2026-12-23 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a3fbbac6d2a3` · [字段定义](../../DATASET.md)*
