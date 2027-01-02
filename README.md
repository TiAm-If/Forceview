# ForceView

**从肌电信号到仿人自适应夹持**

基于 ForceBand 论文的课程复现与创新实验，结合 EMG2Force 力度预测、MuJoCo 物理仿真及交互式三维可视化，探索机器人如何根据人体施力信息完成稳定抓取。

## 项目展示

下载 [Forceview.html](ShowAll/Forceview.html)，使用现代浏览器打开即可体验完整交互展示，无需安装额外依赖。

## 项目结构

| 阶段 | 实验内容 |
| :--- | :--- |
| 00 | 人体肌电、IMU 与五指受力数据可视化 |
| 01 | Franka Panda 机械臂基础抓取 |
| 02 | PD 闭环力控制 |
| 03 | 真实人体力度驱动仿真 |
| 04 | 仿人自适应防滑控制 |
| 05 | EMG2Force 预训练模型复现 |
| 06 | 预测力与防滑机制对照实验 |

## 创新点

### 自适应防滑控制

模拟人类握持物体时的自然反应：检测到滑移后快速增加夹持力，物体稳定后缓慢减力，并保留必要的安全余量，从而减少掉落和不必要的过度夹持。

### 果冻进度条 · Jelly Progress Bar

由 TiAmif 设计的交互式章节导航。支持拖拽选择、弹性形变、松手回弹与章节跳转，将导航功能与具有物理质感的交互动画结合。

## 实验结果

共完成 32 次最终对照仿真，在八组配对测试条件下：

| 控制策略 | 保持成功率 |
| :--- | :---: |
| 固定力 | 1/8 |
| 预测力 | 1/8 |
| 预测力 + 防滑 | 8/8 |
| 固定力 + 防滑 | 8/8 |

实验表明，滑移反馈能够显著改善所测试工况下的抓取保持能力。预测力结合防滑具有减少滑移的潜力，但尚未证明能够稳定降低夹持力度。

## 技术栈

- MuJoCo · 物理仿真
- Python / PyTorch · 模型推理与控制
- Three.js · 三维可视化
- HTML / CSS / JavaScript · 交互展示

## 参考资料

- [ForceBand 项目主页](https://forceband-emg.github.io/)
- [ForceBand 论文](https://arxiv.org/abs/2606.26093)
- [ForceBand 官方代码](https://github.com/Bottle101/ForceBand)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)

## 说明

本项目为课程学习性质的独立复现与扩展。网页展示的是离线模型推理及仿真实验回放，不代表实时物理仿真或实体机器人验证。

**Author: TiAmif**