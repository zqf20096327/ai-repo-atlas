# Han-DongHeun/nvmon

⭐ 35 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/Han-DongHeun/nvmon) · [官网](https://pypi.org/project/nvmon/) · 个人维护

**终端里的 NVIDIA GPU 监视器：单文件查看共享服务器 GPU 占用**

以单个 Python 文件实现的终端 NVIDIA GPU 监视工具，无第三方依赖，Python 3.6.1+ 即可运行。按 GPU 绘制利用率时间曲线，展示功耗、温度、风扇、时钟与 PCIe 流量，并把进程按账户与 conda 环境聚合为 job（识别 torchrun/deepspeed 等启动器）。支持四种视图、多主题、点击选择 job、按 GPU 隐藏/显示，可用 t/k 对选中的自有 job 发送 SIGTERM/SIGKILL，设置按主机保存在本地配置文件。可在 ssh 下运行，Windows 下无 t 键。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Python 文件、零依赖，可 curl 下载后直接运行
- 按账户与 conda 环境聚合进程为 job，可选中后终止或杀死
- 四种视图（曲线/进程/纯数字/GPU+MEM）与多套配色主题
- 适配 ssh、低色彩终端与中日韩双宽字符环境

## 适用场景

- 在多人共享的 GPU 训练服务器上查看各 job 的占用与归属
- 通过 ssh 监控远程主机的 GPU 利用率与显存
- 选中并终止自己跑飞的训练进程

## 场景标签

 · 领域:开发运维/GPU 监控

## 证据(README 行号)

> L3: A fancy NVIDIA GPU monitor for the terminal. One Python file, no dependencies.
> L72: A **job** is a process, or a launcher (torchrun, deepspeed…) with its workers.

## 星数曲线

```mermaid
xychart-beta
    title "Han-DongHeun/nvmon 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-13 34 → 2026-12-12 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `016d09a26ed3` · [字段定义](../../DATASET.md)*
