# 机器智能学习计划（Python，3 周实战版）

## 学习目标
在 3 周内完成“每周都学、每周都做”，具备用 Python 独立完成以下任务的能力：
- 基于 BP（反向传播）算法的手写数字识别
- 使用 A* 算法求解 8 数码问题

## 需要掌握的代码能力
1. Python 基础能力
- 变量、循环、函数、类、模块化
- 文件读写、异常处理、虚拟环境、`pip`

2. 数值计算与数据处理
- NumPy 数组操作、矩阵运算、广播机制
- 基础数据可视化（matplotlib）

3. PyTorch 核心能力（补充重点）
- `Tensor`、自动求导、计算图
- `Dataset`、`DataLoader`、批训练
- `nn.Module` 搭建网络、前向传播
- 损失函数、优化器（SGD/Adam）、训练与验证循环
- 模型保存/加载、基础调参（学习率、batch size、epoch）

4. 算法实现能力
- 常用数据结构：`list`、`dict`、`set`、优先队列（`heapq`）
- 图搜索：BFS、DFS、A*
- 启发函数设计（错位数、曼哈顿距离）与复杂度意识

5. 工程习惯（分散到每周执行，不单独成周）
- 代码结构清晰、命名规范
- 能定位并修复常见 bug
- 实验可复现（固定随机种子、记录参数）

## 3 周安排（每周都学 + 每周都有产出）
### 第 1 周：基础搭建周
- 学：Python 核心语法 + NumPy 基础 + PyTorch 入门（Tensor/自动求导）
- 做：
  - 完成 15-20 个 Python/NumPy 小练习
  - 写一个最小 PyTorch 训练脚本（线性模型或两层 MLP）
  - 实现 BFS/DFS 基础模板
- 本周产出：
  - `python_numpy_basics.md`
  - `pytorch_min_train.py`
  - `search_basics.py`

### 第 2 周：双核心实验周（BP + A*）
- 学：PyTorch 网络搭建、训练循环、验证评估；A* 原理与启发函数
- 做：
  - 在 MNIST 上完成 BP 手写数字识别训练
  - 完成 8 数码 A* 求解器（状态表示、动作生成、目标判断）
  - 记录准确率、搜索步数、耗时
- 本周产出：
  - `mnist_bp_train.py`
  - `eight_puzzle_astar.py`
  - `week2_results.md`

### 第 3 周：强化优化周（不单独做应用项目）
- 学：PyTorch 调参方法、过拟合控制；A* 启发函数优化与性能分析
- 做：
  - 对 MNIST 模型做 2-3 组调参实验（学习率/批大小/网络宽度）
  - 对 8 数码做启发函数对比（错位数 vs 曼哈顿距离）
  - 整理两个实验的结论与可复现实验说明
- 本周产出：
  - `mnist_tuning_report.md`
  - `astar_heuristic_compare.md`
  - `final_summary.md`

## 每周执行节奏（建议）
- 工作日：每天 2 到 3 小时
- 周末：每天 3 到 5 小时
- 每天结束前 10 分钟记录：完成项、问题、次日计划

## 质量检查清单
- 代码可通过命令行运行
- BP 与 A* 核心逻辑能独立讲清
- 结果可复现（固定随机种子、记录参数）
- 每周都有可提交的代码与简短结果说明

## 推荐工具链
- Python 3.11+
- NumPy、matplotlib、scikit-learn、PyTorch
- VS Code + Git
