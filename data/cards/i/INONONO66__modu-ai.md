# INONONO66/modu-ai

⭐ 23 · TypeScript · 推送 2026-12-12 · [GitHub](https://github.com/INONONO66/modu-ai) · 个人维护

**聚合韩国64家政府机构AI检索，经OpenAI兼容API统一问答**

将分散在韩国中央部委、市/道/区厅与公共机构网站上的AI检索服务聚合为一个入口：以名称或slug定位机构后提问，答案附带来源资料链接与推荐追问。内部按LLM路由器结构实现，提供机构选择（--to）、round-robin/fill-first 负载分配、重试、故障转移、端点冷却与 token 流式输出；对外暴露 OpenAI 兼容 HTTP API 与 CLI，支持流式 SSE、search_results 与 related_questions 字段，不支持工具调用与图像。非官方项目，附免责与下架请求渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（/v1/chat/completions，SSE 流式）与 CLI 两种使用方式
- 内部 LlmRouter + Balancer：重试、故障转移、冷却、round-robin/fill-first
- 响应含来源 URL（search_results）与推荐追问（related_questions）
- 实现 LlmProvider 接口即可接入其他检索后端，Balancer 可复用

## 适用场景

- 一条命令查询护照补办材料、民愿室运营时间等政府信息
- 把 OpenAI SDK 或既有聊天客户端指向该 API 查询机构资料
- 指定某一地方机构（如 --to 화성）只检索该机构资料

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: - **끊기지 않는 응답**: 내부는 LLM 라우터처럼 동작해 기관 선택, 재시도, 장애 전환, 쿨다운,
> L87: 요청 ─▶ LlmRouter ─▶ AiproProvider ─▶ ModelCatalog (모델 → 후보 기관)
> L103: |`src/openai.ts`|OpenAI 호환 HTTP 변환|

## 星数曲线

```mermaid
xychart-beta
    title "INONONO66/modu-ai 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-20"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-14 22 → 2026-12-20 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7cb954d2c661` · [字段定义](../../DATASET.md)*
