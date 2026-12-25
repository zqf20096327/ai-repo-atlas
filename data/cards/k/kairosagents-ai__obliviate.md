# kairosagents-ai/obliviate

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/kairosagents-ai/obliviate) · 组织维护

**本地医疗记录文件夹去标识工具，跨文件一致替换 PHI/PII**

对上传的整包文件夹（笔记、EHR 导出、CSV/JSON/XML、扫描件）执行去标识：模型先 survey 提出逐组处理计划并由用户批准，RapidOCR 在本机读扫描件，模型定位每个标识值，代码生成保持格式的假值（同州邮编、同偏移日期），同一真实值在所有文件中得到同一假值。可选 verify 阶段用对抗模型与 judge 模型复查输出。需 Docker 与 Anthropic/OpenAI API key，真实数据按所选模型发送给云端供应商，README 声明其输出本身不构成 HIPAA 合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一真实值在所有文件与页面得到同一假值，保持跨文件一致性
- 六阶段流程：survey 计划需用户批准、本机 OCR、模型定位、代码生成保形假值
- verify 阶段用对抗模型加 judge 模型复查泄漏，每条发现链接到文件位置
- 扫描件上真实值被涂盖并写入假值，zip 内文件名同样被替换

## 适用场景

- 整文件夹医疗记录共享前的 PHI 去标识
- 含扫描件的病历需要 OCR 加一致的假值替换
- 去标识后用 verify 做二次泄漏检查供人工复核

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Obliviate de-identifies a whole folder of medical records: notes, EHR exports, CSV, JSON, XML, and scanned pages. It
> L19: 3. A model points at each identifying value where it stands: this file and line, or this box on this page.
> L22: 6. When you ask for it, verify runs. One model hunts the output for leaks, and a judge model reviews every replacem

## 星数曲线

```mermaid
xychart-beta
    title "kairosagents-ai/obliviate 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-17 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4f9fe00b0352` · [字段定义](../../DATASET.md)*
