# ranxi2001/llm-watercheck

⭐ 4 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ranxi2001/llm-watercheck) · 个人维护 · 中文 README

**给 LLM API 中转站用户检测渠道降智掺水的测试工具**

面向使用第三方 LLM API 中转渠道的用户，通过三个脚本检测渠道是否在服务端动手脚：watercheck.py 测推理 token 密度分布识别降档签名，tokencheck.py 用已知计数探针加最小二乘拟合测输入 token 膨胀（固定注入/比例放大），sigparse.py 解析 Claude thinking 签名的 AEAD 信封并做篡改回传测试。README 说明局限：需接口回传 reasoning_tokens，题库公开可被过拟合，定位是筛查而非实锤；另提供 watercheck.dev 在线版与本仓库 checker/ 目录的 Node 版检测代码。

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

- 推理 token 密度分布检测降档签名（真推理随难度波动，压过的贴地板带）
- 已知计数探针 + 最小二乘拟合分离输入 token 的固定注入与比例放大
- Claude thinking 签名 AEAD 信封解析与篡改回传决定性验证
- 配套 watercheck.dev 在线版，支持 OpenAI/Anthropic/Gemini 三协议

## 适用场景

- 购买「官key」「满血版」中转渠道后验证是否被降档
- 排查按上报 prompt_tokens 计费时被注入或放大计费
- 核验 Claude 中转线的 thinking 签名是否被伪造或剥离

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L26: |`watercheck.py`|**推理降档**|推理 token 密度分布——掺水渠道唯一造不了假的信号|
> L28: |`sigparse.py`|**Claude 签名验真**|解析 thinking 签名信封做筛查，篡改回传做决定性验证|

## 星数曲线

```mermaid
xychart-beta
    title "ranxi2001/llm-watercheck 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-29 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `53223b9c583d` · [字段定义](../../DATASET.md)*
