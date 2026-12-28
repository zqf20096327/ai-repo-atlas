# Alan5168/fapiao-clipper

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Alan5168/fapiao-clipper) · [官网](https://i.laoli.site) · 个人维护 · 中文 README

**中国发票自动识别与报销管理工具（云端 OCR + 本地解析）**

面向中国自由职业者与小微企业的发票处理工具：通过 IMAP 扫描邮箱附件、监控本地目录自动收票；数字 PDF/OFD 走本地文本解析，扫描件/图片默认调用 OpenAI 兼容云端视觉 API 识别，可选本机 MLX OCR 兜底；提供自动验真、风险预警、报销 Excel 与合并 PDF 导出、A4 拼版打印。含 Streamlit Web UI 与云端无状态 API/MCP 服务。需自行申请并配置云端 API Key；默认路径已不再包含本机大模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分级识别链：PDF 文本层/OFD XML 本地解析 → OpenAI 兼容云端视觉 → MLX 本地 OCR 兜底，含二维码核对
- 自动验真与风控：真伪、红冲、重复报销、品名与事由不符等异常检测
- 一键导出报销 Excel 明细与合并 PDF 报销包
- 提供 Streamlit Web UI 与远程 Streamable HTTP MCP 服务

## 适用场景

- 自由职业者批量整理邮箱与本地目录中的发票并生成报销包
- 小微企业管理报销流程并只复核异常票据
- 数字票全本地识别，避免上传云端

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L131: |2|**OpenAI 兼容云端视觉**（默认）|扫描件/图片或文本置信度不足|走你的 Ark/硅基等额度|
> L206: - **视觉识别（默认）**：任意 OpenAI-compatible 多模态 API（火山引擎方舟 / 硅基流动 / 自定义）

## 星数曲线

```mermaid
xychart-beta
    title "Alan5168/fapiao-clipper 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-20", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [17, 18, 17, 17]
```

2026-12-16 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `566abcf0c236` · [字段定义](../../DATASET.md)*
