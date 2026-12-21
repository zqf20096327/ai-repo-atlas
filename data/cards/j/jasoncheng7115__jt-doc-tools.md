# jasoncheng7115/jt-doc-tools

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**给企业与机关的自架 PDF/Office 文件处理平台，55 个工具**

自架式整合文件平台，将填单用印、水印、合并拆分、转档、去识别化、电子发票、逐句翻译等 55 个工具集成在网页界面，支持 Linux/macOS/Windows 单机或内网多人使用。企业功能含本机/LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、审计记录、SIEM 转送与 REST API。部分工具（会议摘要、公文撰擬、LLM 校正）调用 LLM，OCR 默认用 EasyOCR 引擎，支持外部 GPU 识别服务器；28 个工具不需 Office 引擎，多数 AI 功能为可选项。AGPL v3 许可，数据不上云。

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

- 55 个工具覆盖 PDF/Office 填单用印、转档、去识别化、发票处理
- 企业功能：LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、审计记录、SIEM 转送
- OCR 双引擎（EasyOCR 默认、Tesseract 备援），可接外部 GPU 识别服务器（DGX Spark/H100/4090）
- MCP 接口供 Claude Code/Codex/OpenCode 调用非 LLM 工具；AI 用印逐颗章核准

## 适用场景

- 企业/机关内部自架文件处理平台，完成用印、转档、比对等流程
- 扫描件 OCR 转可搜索 PDF，批量去识别化处理敏感文件
- 台湾电子发票与乘车证明批量整理报帐
- 公文撰擬与会议逐字稿摘要（需人工核对）

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-17", "2026-12-21"]
    y-axis "stars" 250 --> 255
    line [251, 253, 254, 254]
```

2026-11-22 251 → 2026-12-21 254（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `230356e2d0be` · [字段定义](../../DATASET.md)*
