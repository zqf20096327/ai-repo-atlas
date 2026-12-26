# jasoncheng7115/jt-doc-tools

⭐ 255 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源的 PDF/Office 文件处理平台，55 个工具整合**

整合式 PDF / Office 文档处理平台，提供页面合并拆分、水印、转档、扫描拼合、去识别化、加密、发票与名片识别等 55 个工具。企业功能含 LDAP/AD 认证、SSO、RBAC、审计记录、SIEM 转送、REST API 与 MCP 接口（供 Claude Code 等调用非 LLM 工具）。部分 AI 功能为可选（LLM 摘要、OCR 校正、公文撰拟）。不上云、数据本地化，Linux/macOS/Windows 可单机或内网多人使用。AGPL v3。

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

- 55 个工具：合并/拆分/水印/转档/去识别化/加密/发票处理等
- 企业功能：LDAP/AD 认证、SSO(OIDC+SAML)、RBAC、审计记录、SIEM 转送
- MCP 接口供 Claude Code/Codex/OpenCode 调用非 LLM 工具
- 可选外部 GPU 识别服务器（DGX Spark/H100/4090）加速 OCR

## 适用场景

- 机关/企业内网自架统一文件处理平台
- 公文撰拟、用印申请与审批流程管理
- 扫描件 OCR 可搜索化与批量文件去识别化

## 场景标签

`OCR` `文档解析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 250 --> 256
    line [251, 253, 254, 255, 255]
```

2026-11-27 251 → 2026-12-26 255（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1aad1903e841` · [字段定义](../../DATASET.md)*
