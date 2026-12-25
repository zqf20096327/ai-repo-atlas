# ninedter/pcap-hunter

⭐ 183 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ninedter/pcap-hunter) · 个人维护 · 中文 README

**面向 SOC/DFIR 分析师的 PCAP 威胁猎杀工作台**

上传 .pcap/.pcapng 文件后运行 Zeek 与 TShark 管线，应用网络检测器（C2/beacon 检测、JA3 指纹、MITRE ATT&CK 映射），将结果保存为可搜索、关联与导出的案例。支持 OSINT 情报扩充与可选的 LLM 多语言威胁报告，LLM 可来自本地或云端；无 LLM 与 OSINT key 时，包分析、检测与导出仍可离线运行。面向 SOC 分析师、威胁猎手与应急响应人员，输出报告、IOC、STIX 或 ATT&CK layer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Zeek + TShark 管线在本地机器运行，结果存为可检索案例
- C2/beacon 检测、JA3 指纹与 MITRE ATT&CK 映射
- 可选 LLM 威胁报告，支持本地或云端模型
- 导出报告、IOC feed、STIX bundle 与 ATT&CK layer

## 适用场景

- 把原始 PCAP 转成可核验的发现与交接材料
- 对抓包做 C2/beacon 检测并映射到 ATT&CK
- 离线环境下分析流量并生成 IOC/STIX 导出

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **PCAP Hunter** is a threat-hunting workbench for packet captures. You upload a
> L12: and export. Optional OSINT lookups and an optional **LLM** report build on the
> L140: **Generate AI threat report** controls only the optional report stage for that

## 星数曲线

```mermaid
xychart-beta
    title "ninedter/pcap-hunter 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-04", "2026-12-14", "2026-12-18", "2026-12-25"]
    y-axis "stars" 175 --> 184
    line [176, 177, 178, 182, 183, 183]
```

2026-11-26 176 → 2026-12-25 183（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `014a13261190` · [字段定义](../../DATASET.md)*
