# JAX学习

这个仓库记录了我按照 JAX-FEM 官方教程逐课学习有限元仿真、自动微分和反问题优化的 notebook。

官方教程入口：[JAX-FEM Learn by Examples](https://deepmodeling.github.io/jax-fem/learn/overview.html)

## 课程索引

| 课程 | 主题 | Notebook | 主要内容 |
| --- | --- | --- | --- |
| Lesson 1 | Poisson Equation | [Lession 1 -Poisson Equation.ipynb](./Lession%201%20Poisson%20Equation/Lession%201%20-Poisson%20Equation.ipynb) | 泊松方程、弱形式、网格、Dirichlet 边界条件、求解与云图可视化 |
| Lesson 2 | Linear Elasticity | [Lession 2-Linear Elasticity.ipynb](./Lession%202%20Linear%20Elasticity/Lession%202-Linear%20Elasticity.ipynb) | 线弹性方程、位移向量场、应力张量、Neumann 边界载荷与位移结果保存 |
| Lesson 3 | Hyper Elasticity | [Lession 3 Hyper Elasticity.ipynb](./Lession%203%20Hyper%20Elasticity/Lession%203%20Hyper%20Elasticity.ipynb) | 超弹性、变形梯度、Neo-Hookean 能量、`jax.grad` 计算一阶 Piola-Kirchhoff 应力、PETSc 求解 |
| Lesson 4 | Plasticity | [Lession 4 Plasticity.ipynb](./Lession%204%20Plasticity/Lession%204%20Plasticity.ipynb) | J2 塑性、return mapping、历史变量 `internal_vars`、加载循环、平均应力-位移曲线 |
| Lesson 5 | Compute Gradients | [Lession 5 Compute Gradients.ipynb](./Lession%205%20Compute%20Gradients/Lession%205%20Compute%20Gradients.ipynb) | PDE 约束问题的自动微分、`ad_wrapper`、目标函数梯度、有限差分验证 |
| Lesson 6 | Topology Optimization | [Lession 6 Topology Optimization.ipynb](./Lession%206%20Topology%20Optimization/Lession%206%20Topology%20Optimization.ipynb) | SIMP 拓扑优化、密度变量、MMA 优化器、体积分数约束、目标函数下降曲线 |
| Lesson 7 | Source Field Identification | [Lession 7 Source Field Identificcation.ipynb](./Lession%207%20Source%20Field%20Identification/Lession%207%20Source%20Field%20Identificcation.ipynb) | 源场识别、体内参数 `internal_vars`、目标函数梯度、源场恢复与真实源场对比 |
| Lesson 8 | Traction Force Identification | [Traction force Identification.ipynb](./Lession%208%20Traction%20force%20Identification/Traction%20force%20Identification.ipynb) | 边界 traction 识别、`internal_vars_surfaces`、边界载荷梯度、梯度下降恢复边界力 |
| Lesson 9 | Thermal Mechanical Control | [Lession 9 Thermal mechanical control.ipynb](./Lession%209%20Thermal%20mechanical%20control/Lession%209%20Thermal%20mechanical%20control.ipynb) | 热-力耦合控制、温度 Dirichlet 边界作为设计变量、目标位移控制、梯度验证和二维可视化 |

## 运行环境

这些 notebook 基于本地 JAX-FEM 开发环境完成，主要依赖：

- Python
- JAX / JAX NumPy
- JAX-FEM
- NumPy / SciPy
- Matplotlib
- meshio / gmsh
- PETSc / petsc4py（部分课程）

## 目录说明

每一课放在单独的 `Lession ...` 文件夹中，包含：

- `.ipynb`：主要学习笔记和代码
- `.pdf` / `.html`：部分课程的导出版本
- `data/`：部分课程生成的网格或 VTK 结果文件

`ilovepdf_pages-to-jpg/` 是 PDF 转图片的临时目录，已从版本控制中排除。
