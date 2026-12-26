# jizhi2005/zv-e10-softbrick-postmortem

⭐ 3 · C · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/jizhi2005/zv-e10-softbrick-postmortem) · 个人维护 · 中文 README

**Sony ZV-E10 软砖机主与 AI 协作的排查救援记录**

记录一台 Sony ZV-E10 因 /etc/ld.so.preload 注入库崩溃导致开机重启循环的全过程：故障机制（glibc 2.11.2 全局致命）、实测 2.66 秒启动时序、两条修复路径（清空 preload 或创建 smode 开关文件）、九类外部写入通道逐条实测排除，以及两条教训清单。记录由 AI agent（反汇编、波形测量、协议实现）与机主（硬件操作）协作产出，仓库另附 GPIO 采样器等自写工具，并设 AGENTS.md 供 AI agent 读取。当前状态未修复，附求助请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整故障机制：/etc/ld.so.preload 指向崩溃库导致每次 execve 失败、看门狗 2.7 秒复位
- 用 RK3588 USB 主机日志测得每轮 2.66 秒的启动时序表
- 九类外部写入通道（BootROM 串口、SD 升级器、HDMI CEC 等）逐条实测排除
- tools/ 含 GPIO 纳秒级采样器 edgecap.c 等自写排障工具

## 适用场景

- 救同型号软砖 ZV-E10 前先按 10 分钟流程判断通路
- 参考反汇编与启动时序方法排查嵌入式 Linux 设备启动循环
- 了解 AI agent 协作完成硬件逆向排查的工作方式

## 场景标签

 · 领域:硬件维修/逆向工程

## 证据(README 行号)

> L1: # ZV-E10 软砖排查与救援记录
> L63: > **本仓库的记录由 AI agent（DeepSeek Harness 上的 coding agent）与机主协作产出：**
> L69: > 一台 Sony ZV-E10（ILCE-ZV-E10，SoC CXD90045）因 `/etc/ld.so.preload` 指向一个崩溃的注入库而进入开机重启循环。

## 星数曲线

```mermaid
xychart-beta
    title "jizhi2005/zv-e10-softbrick-postmortem 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cac65d0af162` · [字段定义](../../DATASET.md)*
