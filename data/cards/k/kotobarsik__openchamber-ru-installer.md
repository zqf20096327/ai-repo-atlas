# kotobarsik/openchamber-ru-installer

⭐ 21 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kotobarsik/openchamber-ru-installer) · 个人维护

**为 OpenChamber 桌面版安装俄语界面翻译的 Windows 安装器**

面向 Windows 平台 OpenChamber Desktop（Electron 应用）的俄语本地化补丁工具：通过 PowerShell 一行命令或本地 CMD 脚本定位已安装的应用（注册表/标准路径），备份待修改文件为 .bak，从仓库拉取 ru.ts 翻译源生成语言块，并按文件内容定位并补丁 i18n 核心与各语言词典；安装后用户在应用设置中选择俄语。带版本戳校验、失败自动回滚、node --check 语法验证与卸载还原；官方应用更新后需重新安装翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PowerShell 一行命令安装/卸载，翻译每次从 GitHub 拉取即为更新
- 补丁前创建 .bak 备份，任一错误自动回滚全部改动
- 按文件内容定位补丁锚点，兼容 OpenChamber v1.14.x–v2.9.0 多种构建形态
- 翻译覆盖 v2.9.0 英文词典全部 10,932 个键

## 适用场景

- 让俄语用户以母语界面使用 OpenChamber 桌面版
- OpenChamber 官方更新后重新应用俄语翻译
- 通过 -Force、环境变量等参数在脚本中自动化安装/卸载

## 场景标签

 · 领域:软件本地化/桌面工具

## 证据(README 行号)

> L3: Простой установщик русского перевода для **десктоп-версии** OpenChamber (Windows, Electron).
> L44: 5. Запустите OpenChamber снова, откройте **Settings → Appearance → Language → Russian**.
> L57: - Патчит ядро i18n, карту `locale → Intl` и карту дневных подсказок (файлы определяются по содержимому, а не по име

## 星数曲线

```mermaid
xychart-beta
    title "kotobarsik/openchamber-ru-installer 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 22
    line [14, 13, 14, 16, 18, 19, 20, 21, 21]
```

2026-11-29 14 → 2026-12-28 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9c433e8af9ce` · [字段定义](../../DATASET.md)*
