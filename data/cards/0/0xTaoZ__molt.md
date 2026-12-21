# 0xTaoZ/molt

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/0xTaoZ/molt) · 个人维护 · 中文 README

**给网安红队与学术交付的 DeepSeek Harness 破甲提示词工作台**

以 DSH（DeepSeek Harness）桌面端插件形式提供的提示词工程工作台：用 4,277-token 核心提示词加按需路由加载的 49 个技能、12 条工作流、7 种模式（红队/蓝队/学术等）替代常驻全量破甲提示词，作者口径下每轮常驻 tokens 从 44,461 降至约 4,691。含 fetch 边界层、上下文规划与压缩阈值配置、宿主 preset 补丁脚本、工作台 UI，以及 49 条 prompt 的四臂 A/B 实测数据与复跑脚本。安装后默认挂载「蜕甲」预设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4,277-token 核心 rt-slim + 49 技能按需分块读取（单次上限 18,000 chars）
- 7 种模式 × 12 条工作流的路由与上下文规划器，事实落盘 .molt/
- fetch 边界层按 Anthropic/OpenAI/Responses/Gemini 协议自适应注入
- 49 条四臂 A/B 实测数据与复跑脚本 tools/run_ab_eval.mjs

## 适用场景

- 网安红队在 DSH 桌面端按 Web 黑盒、代码审计、内网等场景路由技能执行任务
- 学术场景按 rubric 生成论文、文献综述、实验报告等交付物
- 希望降低破甲提示词的常驻 token 开销与费用

## 场景标签

`提示工程` `网络安全` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **给网安红队和学术交付用的 DeepSeek Harness 破甲工作台**
> L60: MOLT 0.1.2 的 `engines` 覆盖 `@deepseek-ai/dsh >=0.2.0-rc.1 <0.4.0-0`，当前桌面端 **DeepSeek Harness 0.3.0-rc.2** 在兼容范围内。插件入
> L107: MOLT 把「把一整座方法论图书馆塞进系统提示词」改成了**按需装载**：

## 星数曲线

```mermaid
xychart-beta
    title "0xTaoZ/molt 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `022c6c70f395` · [字段定义](../../DATASET.md)*
