# jasoncheng7115/jt-doc-tools

⭐ 253 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源的 PDF/Office 文件处理平台，55 个工具整合**

以自托管 Web 服务形式（默认 http://127.0.0.1:8765）提供 55 个文件处理工具：合并/拆分/旋转、水印、填单用印、转档、OCR、去识别化、差異比对、逐句翻译、台湾电子发票处理、公文撰拟等。企业功能含本机/LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、审计记录、SIEM 转送、REST API 与 MCP 接口。OCR 提供 EasyOCR/Tesseract 双引擎，并支持外接 GPU 识别服务器；LLM 相关功能（会议摘要、公文撰拟、提取重排）为可选。Linux/macOS/Windows 可单机或内网架站，数据不上云。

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

- 55 个 PDF/Office 工具整合于单一自托管平台
- 企业认证与审计：LDAP/AD、SSO(OIDC+SAML)、RBAC、SIEM 转送、REST API、MCP
- OCR 双引擎（EasyOCR 默认、Tesseract 备援），可选外部 GPU 识别服务器（DGX Spark/H100/4090）
- 用印申请审批流：逐关核准、保管人用印、全程审计记录

## 适用场景

- 企业/机关内网自架文件处理平台，替代多款零散 PDF 小工具
- 公文与报告流程：公文撰拟、用印申请、骑缝章、送件前检核
- 批量 OCR 扫描件并转可搜索 PDF，或转 Markdown 做后续处理
- 报帐场景：电子发票 QR 解析、名片辨识、乘车证明整理

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac
> L124: - **名片辨識**（Beta）— 名片照片或掃描檔一次匯入（手機可以連拍），一張照片放好幾張名片也能自動切卡（可拖四角修正），辨識姓名 / 公司 / 職稱 / 電話 / 分機 / Email / 統編 / 地址（繁中＋英文，也

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-12-03", "2026-12-14"]
    y-axis "stars" 249 --> 254
    line [250, 251, 253, 253]
```

2026-11-15 250 → 2026-12-14 253（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6d4658b4b427` · [字段定义](../../DATASET.md)*
