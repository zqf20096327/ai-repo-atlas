# ttadev24/VNeGov

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ttadev24/VNeGov) · [官网](https://ttadev24.github.io/VNeGov/) · 组织维护

**面向胡志明市市民的政务手续开源问答与办件准备助手**

为胡志明市居民提供行政手续咨询的开源助手：市民可提问手续信息、拍照读取已有证件、生成带法律依据的准备单（含费用、时限、必交材料、预填表单）。答案中的数字来自服务器端已审定数据而非 AI 生成；无依据的问题进入司法局人工复核流程，通过后写入 JSON-LD 知识条目。架构分两层：Tầng 1 为 Keycloak/APISIX/PostgreSQL/Flowable 等无头平台，Tầng 2 为 Next.js/Fastify 应用加本地 ASR/TTS/OCR 服务。默认本地 Ollama 运行，配置 Anthropic key 后切换 Claude。Docker Compose 部署，需约 12 GB 内存，建议 4 GB VRAM GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 回答逐条附法条依据，无依据问题不展示并转人工复核
- 拍照读取最多 4 份证件并生成带二维码的准备单，照片不留存
- 支持本地部署（Ollama + 本地 ASR/TTS/OCR），可配置 Claude
- 提供只读 MCP 服务器供外部单位 AI 接入，默认关闭

## 适用场景

- 市民在提交前查询手续、核对所需证件与费用
- 行政区划合并后查询旧坊对应的新坊及办理地点
- 政府部门以低代码方式编排手续流程并审核问答知识条目
- 在数据不出单位的前提下本地化运行政务问答助手

## 场景标签

`文档问答` `OCR` `语音识别` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Trợ lý nguồn mở giúp người dân TP.HCM hỏi thủ tục hành chính, đọc giấy tờ mình đang có và mang về một phiếu chuẩn b
> L67: |**Hỏi đáp có căn cứ**|Trả lời dạng khối (lệ phí, thời hạn, giấy tờ, các bước, căn cứ) kèm liên kết tới Điều luật. 
> L123: Hệ thống có hai tầng. **Tầng 1** là nền tảng lõi headless, không biết "phường" hay "thủ tục" là gì: Keycloak, APIS

## 星数曲线

```mermaid
xychart-beta
    title "ttadev24/VNeGov 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-17"]
    y-axis "stars" 2 --> 7
    line [5, 6, 3, 3]
```

2026-12-03 5 → 2026-12-17 3（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `9678a2ab7881` · [字段定义](../../DATASET.md)*
