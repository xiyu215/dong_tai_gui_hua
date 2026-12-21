# dong_tai_gui_hua

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

强化学习**动态规划（Dynamic Programming）**迭代策略评估的最小示例，通过贝尔曼期望方程就地（in-place）迭代求解两状态马尔可夫决策过程的状态价值函数。

## 内容说明

单文件 `1.py`：

- **状态集合**：`L1`、`L2`，初始价值均为 `0.0`，折扣因子 $\gamma = 0.9$。
- **策略与转移**：在每个状态下以 `0.5 / 0.5` 等概率向两个方向转移，按贝尔曼期望方程同步更新 `V['L1']` 与 `V['L2']`：
  - $V(L_1) \leftarrow 0.5(-1 + 0.9 V(L_1)) + 0.5(1 + 0.9 V(L_2))$
  - $V(L_2) \leftarrow 0.5(0 + 0.9 V(L_1)) + 0.5(-1 + 0.9 V(L_2))$
- **收敛条件**：最大更新差值 $\Delta < 10^{-16}$ 时停止，打印最终状态价值字典 `V` 与迭代次数 `cnt`。

## 运行

仅依赖 Python 标准库，直接执行：

```bash
python 1.py
```
