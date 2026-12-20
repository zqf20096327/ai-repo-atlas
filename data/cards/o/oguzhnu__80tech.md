# oguzhnu/80tech

⭐ 3 · Python · 推送 2026-12-13 · [GitHub](https://github.com/oguzhnu/80tech) · 个人维护

**面向城市/农业/居住决策的环境数字孪生与AI分析平台**

土耳其 GENÇLİK 2053 黑客松开发的原型平台：将气象、空气质量、太阳能潜力、OpenStreetMap 建筑几何与绿地数据整合到交互式 3D 地图中，用户选点后可查看环境条件并用自然语言提问。场景引擎对植树、增绿、光伏安装等干预进行基于假设的量化评估并生成对比图表；Google Gemini 提供自然语言解读，无 API key 时回退到规则式模式。通过 Windows 下的 .bat 脚本安装与启动，依赖 Python 3 与 Node.js，明确声明不作为最终规划或诊断依据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源环境数据（Open-Meteo、CAMS、PVGIS、OSM/Overpass、Nominatim）整合于单张交互地图
- 基于 Gemini 的自然语言助手，含无密钥的规则式回退
- 植树/增绿/光伏等干预场景的量化模拟与对比图表
- 启发式 EcoRisk 评分与建筑阴影几何分析

## 适用场景

- 市政部门对新建区域做环境预评估与绿化方案模拟
- 农户查看地块温湿度、风速、降水以辅助种植计划
- 个人在选房时对比不同区域的空气质量与日照条件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: CityCo; belediyeler, kamu kurumları, çiftçiler ve bireysel kullanıcılar için geliştirilen, yapay zekâ destekli bir d
> L38: - Google Gemini destekli doğal dil asistanı ve anahtarsız kural tabanlı alternatif.
> L82: Gemini olmadan da çevresel veri panelleri, harita, hesaplama motoru ve kural tabanlı analiz kullanılabilir. Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "oguzhnu/80tech 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5af1a6e09fad` · [字段定义](../../DATASET.md)*
