# jasoncheng7115/jt-doc-tools

⭐ 255 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**给企业/机关的自架 PDF/Office 文档处理平台，55 个工具**

自架、开源的整合式 PDF/Office 文件处理平台，提供 55 个工具：页面合并拆分、浮水印、格式转档、扫描拼合、去识别化、电子发票处理、OCR、逐句翻译等，主打资料不上云、本地运行。企业功能含 LDAP/AD 认证、SSO、RBAC、稽核记录、REST API 与 MCP 接口。部分工具需 OxOffice/LibreOffice 引擎；OCR 提供 EasyOCR/Tesseract 双引擎及可选外部 GPU 识别服务器；公文撰拟、会议摘要、名片辨识等功能提供可选 LLM 协助，去 AI 后平台仍可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个 PDF/Office 工具整合，Linux/macOS/Windows 三平台单机或内网架站
- 企业功能：LDAP/AD 认证、OIDC/SAML SSO、RBAC、稽核记录、SIEM 转送、REST API
- OCR 双引擎（EasyOCR 预设、Tesseract 备援），支持外部 GPU 识别服务器一键部署
- 提供 MCP 接口供 Claude Code / Codex / OpenCode 调用非 LLM 工具

## 适用场景

- 机关/企业内部文件填单、用印、骑缝章与审批流程数字化
- 内网环境下批量转档、OCR、去识别化等文件处理
- 台湾电子发票 QR Code 解析与报帐整理
- 名片批次辨识入库与会议逐字稿摘要

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L118: - **公文撰擬** [需 OxOffice/LibreOffice] — 白話需求寫成「簽」（主旨 / 說明 / 擬辦）或「函」（稱謂與期望語依行文關係決定），或依來文與你的辦理方向擬「簽辦意見」；**格式由程式排、內容由 L

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-17", "2026-12-24"]
    y-axis "stars" 250 --> 256
    line [251, 253, 254, 255]
```

2026-11-25 251 → 2026-12-24 255（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d659cb15b75c` · [字段定义](../../DATASET.md)*
