# gabynox11/mapgab

⭐ 6 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/gabynox11/mapgab) · 个人维护

**面向 ECU 调校人员的本地 AI 发动机地图分析工作台**

本地运行引擎地图调校工作台：读取 .bin、HEX、S19 等计算器文件，自动检测 EDC15/16/17 地图并按形态识别其角色，从文件与 VIN 推断车辆信息，执行完整性/一致性自动鉴定，配合 OBD/KWP 诊断日志逐档修正 stage，并通过虚拟台架校验，最终导出 WinOLS .kp 与 XDF 格式。全程在本地 PC 运行、不上传云端；可选接入本地 Ollama 助手与 whisper.cpp 语音输入。仅支持 Windows 10/11，提供安装包与开发者手动安装两条路径，部分 VM/备份路径配置仍固定于原机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测 EDC15/16/17 地图并按共享形态库识别角色（涡轮、扭矩、轨压等）
- 本地 AI 助手（Ollama）与本地语音听写（whisper.cpp）
- 内置 OBD/KWP（ELM327）诊断与日志导入，按转速区间逐档修正
- 导出 WinOLS map pack (.kp) 与 XDF，支持 A2L/DAMOS 定义导入

## 适用场景

- 分析 ECU 读取文件并自动定位、识别发动机地图
- 结合真实日志与虚拟台架逐阶段调整调校参数
- 整理个人调校文件的车型/计算器/软件版本目录并导出到 WinOLS/TunerPro

## 场景标签

 · 领域:汽车/ECU 调校工具

## 证据(README 行号)

> L5: **Atelier de cartographie moteur local, assisté par une IA locale.** MapGab analyse les fichiers de calculateurs mot
> L43: - **Assistant IA local** (Ollama, sur le PC ou un téléphone du réseau), dictée vocale locale (whisper.cpp), jargon 
> L47: - Pilotage optionnel d'outils tiers installés par l'utilisateur dans une VM (WinOLS, ECM Titanium) : **leurs licenc

## 星数曲线

```mermaid
xychart-beta
    title "gabynox11/mapgab 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-09 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c1c1626d34aa` · [字段定义](../../DATASET.md)*
