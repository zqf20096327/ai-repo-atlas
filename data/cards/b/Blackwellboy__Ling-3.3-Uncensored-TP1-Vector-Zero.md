# Blackwellboy/Ling-3.3-Uncensored-TP1-Vector-Zero

⭐ 4 · Shell · 推送 2026-12-30 · [GitHub](https://github.com/Blackwellboy/Ling-3.3-Uncensored-TP1-Vector-Zero) · 组织维护

**在一台 DGX Spark 上运行 Ling 3.3 flash 的本地 LLM 服务**

在单台 DGX Spark 上部署 561B 参数的 Ling-3.3-flash 非审查版权重（1.5-bit 量化）的安装与服务脚本，基于 janght-cuda 引擎，附带 4-bit 打包的草稿模型做推测解码。通过 git clone 加 install.sh 完成下载、校验、建引擎文件并启动服务，暴露 OpenAI/Anthropic 风格 API；支持最高 1,048,576 上下文、多用户并发（USERS 配置）。限制：仅限 DGX Spark/CUDA 13 硬件、纯文本输入、权重许可证禁止对外托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 风格 API 服务，默认上下文 262,144，可设至 1,048,576
- 投机解码：4-bit 草稿模型猜词、主模型校验
- USERS 配置支持最多 8 个并发会话
- 更新/回滚机制：git pull 更新、按 commit 切回旧版本并复用权重

## 适用场景

- 在 DGX Spark 上本地部署 Ling-3.3-flash 供自己调用 API
- 长文档场景下读取数十万 token 的上下文
- 小团队多人共用一台 Spark 的并发推理服务

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Uncensored **Ling-3.3-flash**, a 561-billion-parameter model, on **one DGX Spark**, with an OpenAI- and Anthropic-st
> L63: git clone https://github.com/Blackwellboy/Ling-3.3-Uncensored-TP1-Vector-Zero.git ~/vectorzero && bash ~/vectorzero
> L103: curl -s http://127.0.0.1:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{

## 星数曲线

```mermaid
xychart-beta
    title "Blackwellboy/Ling-3.3-Uncensored-TP1-Vector-Zero 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f007f2e0b780` · [字段定义](../../DATASET.md)*
