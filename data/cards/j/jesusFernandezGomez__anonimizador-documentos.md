# jesusFernandezGomez/anonimizador-documentos

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/jesusFernandezGomez/anonimizador-documentos) · 个人维护

**上传到 AI 前本地匿名化文档的桌面应用**

面向 Windows/Mac/Linux 的开源桌面应用，在用户将 PDF、Word、Excel、OCR 扫描件、邮件等文档交给 ChatGPT、Claude、Gemini 或 Copilot 之前，于本地检测并遮蔽姓名、DNI、电话、邮箱、IBAN、地址等个人信息。提供标签、拟真假名、涂黑三种遮蔽模式，映射表保存在本地以将 AI 回复中的替换内容还原；带卫生、法律等场景档案，保存前有残留检查并生成 RGPD 匿名化报告。全部处理离线完成，内置本地 RoBERTa-BNE 西语姓名模型；自报准确率 98.9%。声明仅是假名化，不保证合规。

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

- 本地离线处理，文档不出电脑，无需注册账户
- 内置本地 RoBERTa-BNE 姓名模型，支持西班牙语、加泰罗尼亚语、加利西亚语、巴斯克语及英语
- 可逆标签/假名、不可逆涂黑三种模式，本地映射表还原 AI 回复中的真实数据
- 保存前残留检查与 RGPD 格式匿名化报告

## 适用场景

- 在将合同等文档上传给 ChatGPT/Claude 等服务前进行匿名化
- 在本地还原 AI 回复中的真实数据
- 为法律、健康或 HR 文档使用特定场景档案

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: Aplicación de escritorio para Windows, Mac y Linux, gratuita y de código abierto. Quita nombres, DNI, teléfonos, co
> L48: - **Formatos:** PDF (también escaneados, con OCR local), Word, Excel, PowerPoint, LibreOffice (.odt/.ods/.odp), cor

## 星数曲线

```mermaid
xychart-beta
    title "jesusFernandezGomez/anonimizador-documentos 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `93cb305d2a1d` · [字段定义](../../DATASET.md)*
