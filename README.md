# HR Employee Attrition Analysis

**IBM HR Analytics 员工离职影响因素分析**

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Dataset](https://img.shields.io/badge/Dataset-IBM%20HR%20Analytics-orange)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

> 使用 Python 对 1,470 名员工进行 35 个维度的离职因素分析，识别关键驱动因素并构建高风险画像，最终以交互式数据看板呈现。

---

## 项目概览

| 维度 | 说明 |
|------|------|
| **数据来源** | IBM HR Analytics Employee Attrition & Performance（公开数据集） |
| **样本量** | 1,470 名员工，35 个特征 |
| **分析工具** | Python (pandas)，Chart.js 可视化 |
| **分析维度** | 人口统计、薪酬、满意度、加班、工龄、晋升等 |
| **核心目标** | 识别导致员工离职的关键因素，输出可落地的 HR 管理建议 |

---

## 核心发现

- **总体离职率**：16.1%（237/1,470）
- **加班是最强预测因子**：加班者离职率 30.5%，是不加班者（10.4%）的 **2.9 倍**
- **薪酬差距显著**：离职者月收入均值 $4,787 vs 在职者 $6,833（差距 $2,046）
- **入职 0-2 年是高风险窗口**：离职率 34.9%
- **高风险组合**：月收入 <$5K + 加班 + 低工作满意度 + 不满 3 年 — **离职率 58.6%**
- **销售代表离职率最高（39.8%）**，月薪仅 $2,626

---

## 项目结构

```
hr-employee-attrition-analysis/
├── analysis.py                  # 数据分析脚本（生成 JSON）
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv   # 原始数据集
├── dashboard/
│   ├── index.html               # 交互式数据看板
│   └── attrition_data.json     # 分析结果 JSON（analysis.py 生成）
├── requirements.txt             # Python 依赖
├── README.md
└── LICENSE
```

---

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 运行分析

```bash
python analysis.py
```

这会生成 `dashboard/attrition_data.json`。

### 3. 查看看板

在浏览器中打开 `dashboard/index.html`，即可看到完整的交互式数据看板。

---

## 看板内容

交互式看板包含以下图表：

| 图表 | 内容 |
|------|------|
| 关键指标卡片 | 总人数、离职率、留存率 |
| 部门离职率对比 | HR / R&D / Sales 三大部门 |
| 岗位离职率排行 | 9 个岗位的横向对比 |
| 收入与离职率 | 4 个收入区间的离职率 |
| 工龄与离职率 | 4 个工龄段的离职率 |
| 加班 × 部门交叉分析 | 加班对不同部门的差异化影响 |
| 满意度因素 | 工作/环境/生活平衡/人际关系 4 维度 |
| 高风险员工画像 | 多条件叠加的风险识别 |

---

## 给 HR 的行动建议

1. **入职 0-2 年是离职高发窗口** → 建立 90 天新人跟踪机制
2. **加班是离职预警信号** → HR 每月拉取加班数据，对连续加班 2 个月以上的员工主动面谈
3. **薪酬审查** → 重点关注月薪 <$5K + 加班的员工群体（离职风险最高）
4. **满意度调查不走过场** → 评分 1-2 分的员工是重点干预对象
5. **关注晋升停滞** → 距上次晋升超过 3 年的员工离职意愿显著上升

---

## 技能标签

`Python` `pandas` `Data Analysis` `Chart.js` `Data Visualization` `HR Analytics` `Statistical Analysis` `HTML/CSS`

---

## 作者

**Li Nan** — 2026 届人力资源管理专业毕业生

本项目独立完成，涵盖数据清洗、探索性分析、多维度交叉分析、风险模型构建与可视化展示全流程。
