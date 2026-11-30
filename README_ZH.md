# 双云端免费 GPU / TPU 调度技能包（`cloud-gpu-agent-skills`）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-agentskills.io-6366f1.svg)](https://agentskills.io)
[![Google Colab T4](https://img.shields.io/badge/Colab-Tesla%20T4%2016GB-f97316.svg)](#双云端算力智能路由矩阵)
[![Kaggle T4x2 / TPU](https://img.shields.io/badge/Kaggle-T4x2%2032GB%20%7C%20TPU%20v5e--8-0ea5e9.svg)](#双云端算力智能路由矩阵)

> **维护声明（按现状开源发布）**
>
> 本仓库基于 MIT 协议**按现状免费开源分享**，仅供社区学习参考与自主二次改造。仓库已主动关闭 Issues、Discussions、Wiki 与 Projects，不提供持续维护承诺或工单支持；欢迎直接 Fork 按自身工作流自由定制。

[English Documentation (README.md)](./README.md)

一套自包含、遵循 `agentskills.io` 开放规范的 **双云端免费 GPU / TPU 自动调度 Agent Skills 技能包**。帮助轻薄本与无独显设备上的 AI 编程代理（**Qoder**、**Claude Code**、**Cursor**、**Codex**、**GitHub Copilot**、**Gemini CLI**）告别本地 CPU 硬扛深度学习/推理任务，自动在 **Google Colab（`google-colab-cli`）** 与 **Kaggle（官方 `kaggle` CLI）** 之间智能路由算力，内置用完即停配额保护与隐私脱敏护栏。

---

## 效果预览

### 1. 双云端免费 GPU / TPU 算力路由架构

![双云端算力调度架构预览](assets/preview-routing-arch.png)
*智能分流策略：短平快与交互式任务（1–20 分钟）走 Google Colab T4（16GB 显存）用完即停；大显存（>16GB 双卡）/ 1–12 小时无人值守通宵训练走 Kaggle 官方 CLI（Tesla T4 × 2 = 32GB 或 TPU v5e-8）。*

### 2. Colab 与 Kaggle 选型决策卡与安全护栏

![Colab 与 Kaggle 选型决策卡预览](assets/preview-comparison-card.png)
*一目了然的显存/时长决策矩阵、官方 CLI 生命周期、零密钥泄露红线与高频踩坑速查（OAuth2/ADC 鉴权、`A100` 回退陷阱、Kaggle 新号首次 `QUEUED` 激活说明）。*

---

## 快速安装

### 一行命令安装（推荐 · 兼容 `agentskills.io` 生态）

```bash
npx skills add lyrics0097/cloud-gpu-agent-skills
```

一次自动安装 `colab-operator` 与 `kaggle-gpu-operator` 两项技能，原生兼容 **Qoder**、**Claude Code**、**Cursor**、**Codex**、**GitHub Copilot** 与 **Gemini CLI**。

<details>
<summary><strong>手动克隆安装（<code>git clone</code>）</strong></summary>

```bash
git clone https://github.com/lyrics0097/cloud-gpu-agent-skills.git

# 以 Qoder CLI / IDE 为例
mkdir -p .qoder/skills
cp -r cloud-gpu-agent-skills/skills/colab-operator .qoder/skills/
cp -r cloud-gpu-agent-skills/skills/kaggle-gpu-operator .qoder/skills/
```

其他代理请将 `skills/colab-operator` 与 `skills/kaggle-gpu-operator` 复制到 `.claude/skills/`、`.cursor/skills/` 或 `.codex/skills/`。

</details>

### 本地 CLI 前置依赖

```bash
# colab-operator 依赖（Google Colab CLI）
uv tool install google-colab-cli
# 或: pip install -U google-colab-cli

# kaggle-gpu-operator 依赖（Kaggle 官方 CLI >= 2.2）
python -m pip install -U kaggle
```

---

## 双云端算力智能路由矩阵

| 任务特征 | 调度技能 | 免费云端硬件与配额 | 运行模式 | 典型适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **短平快 / 交互调试（1–20 分钟）** | `colab-operator` | Tesla T4（16GB 显存） | `colab --auth=oauth2 run --gpu T4`（跑完自动销毁） | Whisper `large-v3` 语音转写、批量 Embedding、CV/OCR 推理、快速原型验证 |
| **大显存 / 双卡并行（>16GB）** | `kaggle-gpu-operator` | **Tesla T4 × 2（32GB 显存）** 或 **TPU v5e-8** | `kaggle kernels push`（私有异步批处理） | 多骨干网络视觉训练、LoRA 微调、双卡 DataParallel |
| **通宵离线 / 兜底（1–12 小时）** | `kaggle-gpu-operator` | 单次最长 **12 小时**，约 30 小时/周 | 本地电脑休眠/关机不影响云端执行 | 长时间模型训练、超参搜索、Colab 配额暂满时无感切换 |

---

## 核心特性与内置避坑护栏

- **100% 官方 CLI 合规路线**：仅调用 `google-colab-cli`（OAuth2 / ADC）与 Kaggle 官方 `kaggle >= 2.2` CLI，无浏览器黑盒脚本、零封号风险。
- **内置配额防浪费机制**：优先采用 `colab run` 一次性阅后即焚（报错也会自动释放 VM），长会话强制结束 `colab stop -s <name>`；Kaggle 全程锁定 `"is_private": true` 私有运行并禁止死循环高频轮询。
- **沉淀真实工程避坑经验**：
  - 明确 `--auth=oauth2` 必须放在子命令之前、区分 CLI 鉴权与 VM 内部 `colab auth`、以及 `gcloud` ADC 必需的 4 个 scopes。
  - 严禁 Agent 交互式调用会阻塞等待 TTY 的子命令（`repl` / `console` / `drivemount`）。
  - 完整记录 Kaggle 新号首次 headless 推送卡 `QUEUED` 的一键激活解法，以及 `NvidiaTeslaP100` 退役后的 `NvidiaTeslaT4` / `TpuV5E8` 正确配置。
- **隐私与凭证零外传铁律**：明文禁止向云端 VM 上传 API Key、Token、`.env`、密码或未经确认的个人敏感文件。

---

## 目录结构

```text
cloud-gpu-agent-skills/
├── LICENSE
├── README.md
├── README_ZH.md
├── assets/
│   ├── preview-routing-arch.png       # 双云端免费 GPU/TPU 算力调度架构图
│   └── preview-comparison-card.png    # Colab vs Kaggle 选型对比与护栏速查卡
└── skills/
    ├── colab-operator/
    │   └── SKILL.md                   # Google Colab T4/TPU 命令行调度技能
    └── kaggle-gpu-operator/
        └── SKILL.md                   # Kaggle T4x2 / TPU v5e-8 异步批处理技能
```

---

## 使用示例

**1. 一次性调用 Colab T4 进行高精度语音转写或模型推理：**

```text
请使用 colab-operator 技能在 Colab T4 云端 GPU 上运行 faster-whisper large-v3
转写 ./lecture_clip.mp3，将结果保存为 ./transcript.txt，并在完成后确保释放云端会话。
```

**2. 打包提交 Kaggle T4×2 私有通宵训练任务：**

```text
请使用 kaggle-gpu-operator 技能为 ./train.py 生成 is_private=true、
machine_shape=NvidiaTeslaT4 的 kernel-metadata.json，推送至 Kaggle 后台运行，
并给出状态查询与结果拉取命令。
```

---

## 同系列开源 Agent Skills 工具箱

由 [lyrics0097](https://github.com/lyrics0097) 整理发布的轻量自包含 `agentskills.io` 工具集：

- [`stem-circuit-notes-skill`](https://github.com/lyrics0097/stem-circuit-notes-skill) — 理工科双语靶向自学与电路图绘制技能（国标 GB/T 4728 / IEEE 纯 SVG 电路图、纯 CSS 离线复习看板、`localStorage` 随堂错题本与 `<50ms` 确定性质量门禁）。
- [`stem-lab-prep-guide-skill`](https://github.com/lyrics0097/stem-lab-prep-guide-skill) — 实体电子电路实验课前预习手册与 A4 美化 PDF 生成技能（测试点编号标注、仪器插孔速查表、4 格示波器波形对照与分步操作模板）。

---

## 开源协议

MIT License — Copyright (c) 2026 [lyrics0097](https://github.com/lyrics0097)。
