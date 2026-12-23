# Marker-Inc-Korea/ko-pii

⭐ 112 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Marker-Inc-Korea/ko-pii) · 组织维护

**韩国语 PII 检测与可逆假名化 Python 库**

基于规则、词典与格式校验的韩语个人身份信息（PII）检测与假名化库，无需 ML 模型或外部 API，核心运行时零依赖。提供 33 个标签的结构化标识符与韩文姓名/地址检测，支持 token 替换、部分遮蔽、删除等策略与按标签策略配置（PolicyProfile），检测到的原文移入 Vault 实现可逆还原。提供 Python API、CLI 与浏览器演示（原文不离开本地），含 JSON/JSONL 字段级处理、可选文件解析与 RAG/本地模型联动 extras，并面向发送 LLM 前的本地预遮蔽场景提供 prepare_messages/check_messages 接口。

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

- 规则·词典·格式校验引擎，核心无 ML 依赖，MIT 许可
- 33 个 PII 标签，支持按标签策略与 PolicyProfile 复用
- Vault 可逆假名化，原文移入 Vault 并支持还原
- CLI 与浏览器演示，浏览器端原文不发送到服务器

## 适用场景

- 发送给 LLM 之前在本地遮蔽消息中的韩语个人信息
- 对客服/物流文本中的姓名、电话、地址等做假名化处理
- 对 JSON/JSONL 数据按字段路径配置脱敏策略
- CI 中对文本输出做 PII 存在性检查

## 场景标签

`文档解析` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L5: **Rule-based Korean PII detection and reversible pseudonymization (no ML required).**
> L8: 기본 탐지 엔진은 규칙·사전·형식 검증으로 동작하며, ML 모델이나 외부 API가 필요하지 않습니다.
> L9: 문맥 기반 탐지를 위한 로컬 모델 연동은 선택 기능으로 제공합니다.
> L111: |Codex·Claude 연결|MCP 마스킹 전용 설정|

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/ko-pii 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-23"]
    y-axis "stars" 105 --> 113
    line [106, 107, 108, 109, 111, 112, 112]
```

2026-11-16 106 → 2026-12-23 112（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c6e6a6e92cf6` · [字段定义](../../DATASET.md)*
