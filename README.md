# Mall Customers 聚类分析

本仓库基于 [Mall Customer Segmentation Data](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) 数据集，进行一维聚类分析实验，并整理了聚类评估指标的完整笔记。

---

## 数据集

`Mall_Customers.csv` 包含 200 条商场顾客记录，字段如下：

| 字段 | 说明 |
|:---|:---|
| `CustomerID` | 顾客编号 |
| `Gender` | 性别（Male / Female）|
| `Age` | 年龄 |
| `Annual Income (k$)` | 年收入（千美元）|
| `Spending Score (1-100)` | 消费评分（1–100，由商场根据顾客行为和支出情况综合评定）|

---

## 文件结构

```
.
├── Mall_Customers.csv              # 原始数据
├── cluster.ipynb                   # 聚类分析 Notebook
├── 关于聚类分析的评估指标.md        # 聚类评估指标笔记
└── README.md                       # 本文件
```

---

## 分析内容（`cluster.ipynb`）

对 `Spending Score (1-100)` 进行**一维聚类**，对比两种经典算法：

- **K-Means 聚类**
- **层次聚类（Ward 法）**

主要步骤：
1. 数据加载与基本检查
2. 一维数据可视化
3. 分别应用 K-Means 与层次聚类
4. 使用多种指标评估与对比聚类结果

---

## 聚类评估指标笔记（`关于聚类分析的评估指标.md`）

系统整理了聚类分析中常用的评估指标，分为三类：

| 类型 | 是否需要真实标签 | 代表指标 |
|:---:|:---:|:---|
| **内部指标** | ❌ 不需要 | WCSS、轮廓系数、CH 指数、DB 指数、Dunn 指数 |
| **外部指标** | ✅ 需要 | ARI、NMI、AMI、FMI、Purity |
| **相对指标** | ❌ 不需要 | 肘部法则、Gap Statistic |

笔记中给出了各指标的**定义、公式、取值范围、优缺点及适用场景**，并提供了指标选择建议。

---

## 环境依赖

- Python 3.x
- pandas
- numpy
- matplotlib
- scikit-learn
- scipy

安装依赖：

```bash
pip install pandas numpy matplotlib scikit-learn scipy
```

---

## 使用方式

1. 克隆仓库：
   ```bash
   git clone <repo-url>
   cd cluster
   ```

2. 安装依赖（见上文）

3. 打开 Jupyter Notebook：
   ```bash
   jupyter notebook cluster.ipynb
   ```

4. 阅读 `关于聚类分析的评估指标.md` 了解评估指标细节

---

## 参考

- 数据集来源：[Kaggle - Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
