# jasoncheng7115/jt-doc-tools

⭐ 257 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**给企业与个人用的自托管 PDF/Office 文档处理平台**

自托管的整合式 PDF/Office 文档处理平台，整合 55 个工具：合并/拆分、水印、用印、转档、去识别化、OCR、差异比对、逐句翻译、电子发票与名片处理等。提供本机/LDAP/AD 认证、SSO、RBAC、审计记录、REST API 与 MCP 接口（供 Claude Code 等调用）。部分工具标注需 OxOffice/LibreOffice 引擎；LLM 相关功能（摘要、公文撰拟、OCR 校正）为可选项，数据不上云、纯内网可运行。以一行脚本安装，支持 Linux/macOS/Windows。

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

- 55 个文档处理工具整合于单一自托管平台
- 企业功能：LDAP/AD 认证、SSO（OIDC/SAML）、RBAC、审计与 SIEM 转送
- MCP 接口供 Claude Code/Codex/OpenCode 调用非 LLM 工具
- OCR 双引擎（EasyOCR/Tesseract），支持外部 GPU 识别服务器部署

## 适用场景

- 公司内部用印申请与审批流程的文档处理
- 扫描件 OCR 后转为可搜索、可复制文本
- 台湾电子发票 QR Code 批量解出并导出报帐表格
- 内网环境自建多人使用的文档处理站点

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-17", "2026-12-24", "2026-12-27"]
    y-axis "stars" 250 --> 258
    line [251, 253, 254, 255, 257]
```

2026-11-28 251 → 2026-12-27 257（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `fa4244eb8176` · [字段定义](../../DATASET.md)*
