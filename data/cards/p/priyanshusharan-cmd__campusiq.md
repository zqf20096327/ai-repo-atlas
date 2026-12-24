# priyanshusharan-cmd/campusiq

⭐ 46 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/priyanshusharan-cmd/campusiq) · [官网](https://priyanshusharan-cmd.github.io/campusiq/) · 个人维护

**大学生的离线课表/考勤/GPA 应用，AI 拍照导入数据**

面向大学生的 Expo + React Native 应用，将课表、考勤与 SGPA/CGPA 记录汇总在一处：出勤缺口计算、绩点统计与期末规划均由本地纯函数完成，不涉及 AI。AI 用于读取课表或成绩单照片并生成可逐行审阅的导入提案，用户确认后才保存；AI 提供者由用户自备 key 或连接本机电脑上的 Ollama（gemma4:e4b-it-qat），多个提供者按顺序回退。无后端、无账号，数据留在设备；提供 Android APK、iOS 侧载 IPA 与 GitHub Pages 网页版，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 读取课表/成绩单照片，生成可审阅的导入提案后才保存
- 考勤、SGPA/CGPA 与期末规划为本地确定性计算，不依赖 AI
- 自带 key 或本机 Ollama (gemma4:e4b-it-qat)，多提供者顺序回退
- 无后端无账号，数据留在设备；支持 APK/IPA/Web 与源码运行

## 适用场景

- 拍下课表照片让 AI 导入，逐行核对后保存
- 计算还差几节课能回到 75% 出勤目标
- 按目标 SGPA 规划期末各科需要的分数

## 场景标签

 · 领域:教育/学生效率工具

## 证据(README 行号)

> L125: CampusIQ's academic engine lives in `src/lib` as small, pure, testable functions. No AI is involved in these calcu
> L162: |💻 **Your computer**|Ollama with `gemma4:e4b-it-qat`, on the same Wi-Fi|Free|

## 星数曲线

```mermaid
xychart-beta
    title "priyanshusharan-cmd/campusiq 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-25 46 → 2026-12-24 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `401405014dba` · [字段定义](../../DATASET.md)*
