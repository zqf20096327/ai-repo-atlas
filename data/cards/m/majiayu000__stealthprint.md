# majiayu000/stealthprint

⭐ 33 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/majiayu000/stealthprint) · 个人维护 · 中文 README

**对 OpenAI 兼容端点上的匿名模型做指纹鉴别的 Python 工具库**

面向任何 OpenAI 兼容端点背后的隐匿/匿名模型提供指纹鉴别：端点、模型 ID 与 API key 均显式传入，不绑定具体模型名。通过 tokenizer 差分、wrapper 开销、上下文长度阶梯、错误文本、视觉/视频探测、分段与截断等多层探测收集证据，支持 catalog 监控（每 5 分钟定时检查）、webhook 通知与本地静态调查网站构建。README 明确探测调用可能产生计费，且强调匹配结果不构成对模型权重、架构或厂商的证明。提供 CLI 与 Python API，支持中英文界面。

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

- 12+ 层探测：tokenizer、wrapper、context、errors、vision、segment、truncation 等
- catalog 监控每 5 分钟定时检查并在 180 份归档目录上回测
- CLI 输出支持 en/zh 本地化，数据键保持英文
- 自定义探测集与本地候选 tokenizer 比对（零额外 API 成本）

## 适用场景

- 鉴别某个 OpenAI 兼容端点背后实际运行的模型
- 监控模型目录中新隐匿模型的出现与消失
- 对已建档模型做低成本哨兵复测以发现更换
- 为模型身份调查构建可复现的证据档案网站

## 场景标签

 · 领域:LLM 生态/模型鉴别与监控工具

## 证据(README 行号)

> L5: A reusable library for fingerprinting stealth / anonymous models served behind
> L187: |L1 tokenizer|`tokenizer`|Which open vocab does this model tokenize like? Hardest evidence; all comparison tokens 

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/stealthprint 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-04 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `babdd376ccee` · [字段定义](../../DATASET.md)*
