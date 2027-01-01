# priyanshusharan-cmd/campusiq

⭐ 46 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/priyanshusharan-cmd/campusiq) · [官网](https://priyanshusharan-cmd.github.io/campusiq/) · 个人维护

**面向大学生的离线优先课表、考勤与 GPA 管理应用**

用 React Native/Web（TypeScript）与 Kotlin/Compose 实现的大学生伴侣应用：聚合课表、考勤出勤与 SGPA/CGPA 统计，支持拍照让 AI 读取课表或成绩单并生成可逐行审核的导入提案；学术计算为本地纯函数、不依赖 AI。无后端无账号，数据存于设备；AI 需用户自带 key（Gemma/Claude/ChatGPT）或连本机 Ollama，也可完全无 AI 使用。提供 Android APK、iOS IPA 与 GitHub Pages Web 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 读取课表/成绩单照片并生成可审核的导入提案，保存前逐行确认
- Bring-your-own-key：Gemma/Claude/ChatGPT 或本机 Ollama（gemma4:e4b-it-qat），按序回退
- 无后端无账号，数据留在设备，密钥存于 Keystore/Keychain/页内存
- 考勤与 GPA 计算为本地纯函数，无需 AI 参与并可无 AI 使用

## 适用场景

- 拍照导入课表并手动核对后保存
- 查询能否翘课、还需上几节课才能回到目标出勤率
- 规划期末各科需要多少分达到目标 SGPA
- 导出 PDF 报告与全量数据备份

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **A college companion that turns scattered timetables, attendance records and marksheets into one clear picture of s
> L35: > **No backend, no account, no bundled AI key.** Every build is self-contained: your data stays on your device, and
> L125: CampusIQ's academic engine lives in `src/lib` as small, pure, testable functions. No AI is involved in these calcu

## 星数曲线

```mermaid
xychart-beta
    title "priyanshusharan-cmd/campusiq 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-02 46 → 2027-01-01 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9928e77c855f` · [字段定义](../../DATASET.md)*
