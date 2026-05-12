# 📘 Business Cycles — 期末复习笔记
**ECO2021 Basic Macroeconomics | Martin Shu | 2026**

> **考试信息速览**
> - 题型：24道选择题(24分) + 计算题(16分) + 简答题(20分)
> - 闭卷，不允许公式纸，可携带非编程/非图形计算器
> - 期末覆盖整学期，期中前内容约占20%
> - 简答题重点：**AD-AS框架**及相关机制（如菲利普斯曲线）

---

## 一、核心概念定义

### 1.1 商业周期（Business Cycles）

**商业周期**是短期经济波动的统称。长期来看，实际GDP以平均速率增长；短期来看，GDP围绕这一趋势上下波动，这种短期波动即商业周期。

| 术语 | 定义 |
|------|------|
| **Recession（衰退/收缩）** | 实际GDP增长率为**负**的时期 |
| **Peak（峰值）** | 衰退的**开始**，经济活动的最高点 |
| **Trough（谷值）** | 衰退的**结束**，经济活动的最低点 |
| **Expansion（扩张）** | 从谷值到下一个峰值的时期 |

#### NBER对衰退的定义（三个"D"）
NBER（美国全国经济研究局）将衰退定义为：经济活动出现**显著下降（Depth）**，**扩散至整个经济（Diffusion）**，且持续**时间超过几个月（Duration）**。

> ⚠️ **概念辨析陷阱**：衰退 ≠ GDP下降一个季度。NBER参考多项月度数据（实际个人收入、消费支出、就业等），判断标准包含深度、广度、持续时间。

---

### 1.2 商业周期的五大事实（Facts）

| 编号 | 事实 | 说明 |
|------|------|------|
| **Fact 1** | 经济波动是**不规律且不可预测的** | 衰退和扩张在时长和严重程度上各异 |
| **Fact 2** | 大多数宏观经济变量**同向波动** | 整个经济只有一个商业周期；GDP、投资、消费同升同降 |
| **Fact 3** | 产出下降时，**失业率上升**，产能利用率下降 | 失业率是反周期变量（counter-cyclical） |
| **Fact 4** | **通货膨胀在衰退中放缓** | 衰退期间物价上涨压力减小 |
| **Fact 5** | 商业周期在**贸易伙伴国之间协调联动** | 全球化导致各国周期趋同 |

#### Fact 2 细节：各变量的波动性比较
- **投资（Investment）**：波动性**最大**（highly volatile），且高度顺周期（pro-cyclical）
- **消费（Consumption）**：顺周期，但波动性小于投资
  - 耐用品（汽车、房屋、资本设备）> 服务和非耐用品（更稳定）
- **失业率（Unemployment）**：反周期；衰退中急剧上升，但下降**滞后于**经济复苏

---

## 二、潜在产出与产出缺口

### 2.1 潜在产出（Potential Output）$Y^*$

**潜在产出** $Y^*$ 是一个经济体能够可持续生产的最大实际GDP，又称"**充分就业GDP**（full-employment GDP）"。

- 实际产出**可以短暂超过** $Y^*$（超负荷运转资本和劳动力），但不可持续
- 潜在产出随时间增长（受技术进步、资本积累等驱动）
- 实际产出 $Y$ 围绕 $Y^*$ 波动，不总等于 $Y^*$

### 2.2 产出缺口公式 ⭐（计算题必考）

$$\text{Output Gap} = \frac{Y - Y^*}{Y^*} \times 100\%$$

| 情形 | 条件 | 产出缺口 | 含义 |
|------|------|---------|------|
| **Recessionary Gap（衰退性缺口）** | $Y < Y^*$ | **负值** | 产出和就业低于可持续水平 |
| **Expansionary Gap（扩张性缺口）** | $Y > Y^*$ | **正值** | 经济过热，导致通胀加速 |
| 均衡 | $Y = Y^*$ | 0 | 充分就业均衡 |

---

## 三、自然失业率与奥肯定律

### 3.1 自然失业率（Natural Rate of Unemployment）$u^*$

$$u^* = \text{摩擦性失业（Frictional）} + \text{结构性失业（Structural）}$$

- 当 $Y = Y^*$ 时，$u = u^*$
- **周期性失业（Cyclical Unemployment）** $= u - u^*$
  - 衰退性缺口：$u > u^*$，周期性失业 > 0
  - 扩张性缺口：$u < u^*$，周期性失业 < 0

### 3.2 奥肯定律（Okun's Law）⭐（计算题必考）

奥肯定律描述周期性失业变化与产出缺口变化之间的关系：

$$\boxed{\frac{Y - Y^*}{Y^*} \times 100\% = -2(u - u^*)}$$

**核心比率**：周期性失业每上升 **1个百分点**，产出缺口下降 **2个百分点**

#### 奥肯定律计算示例

**已知**：某年 $u = 9.7\%$，$u^* = 6.1\%$，$Y^* = \$5{,}584\text{bn}$

**求**：产出缺口

$$\text{Output Gap} = -2 \times (9.7\% - 6.1\%) = -2 \times 3.6\% = -7.2\%$$

**结论**：该年存在衰退性缺口，实际产出低于潜在产出7.2%。

| 年份 | $u$ | $u^*$ | 产出缺口 | 判断 |
|------|-----|--------|---------|------|
| 1982 | 9.7% | 6.1% | **-7.2%** | 衰退性缺口 |
| 1991 | 6.8% | 5.8% | **-2.0%** | 衰退性缺口 |
| 1998 | 4.5% | 5.2% | **+1.4%** | 扩张性缺口 |
| 2002 | 5.8% | 5.2% | **-1.2%** | 衰退性缺口 |

---

## 四、知识图谱：关键逻辑链条

```
实际GDP (Y) < 潜在GDP (Y*)
        ↓
    衰退性缺口（负产出缺口）
        ↓
  失业率 u > 自然率 u*（周期性失业>0）
        ↓
通货膨胀放缓（Inflation slows down）
        ↓
  需要稳定化政策（财政/货币政策干预）
```

```
实际GDP (Y) > 潜在GDP (Y*)
        ↓
    扩张性缺口（正产出缺口）
        ↓
  失业率 u < 自然率 u*
        ↓
  通货膨胀加速（Inflation accelerates）
        ↓
  需要紧缩性政策防止过热
```

---

## 五、模拟考题

### ✅ 选择题（Multiple Choice）

**Q1.** According to NBER, which of the following is the best definition of a recession?
- A. Two consecutive quarters of negative real GDP growth
- B. A significant decline in economic activity, spread across the economy, lasting more than a few months ✓
- C. Any period during which the unemployment rate rises above 6%
- D. A period during which real GDP falls below its potential level

**Q2.** Which of the following variables is most volatile during business cycles?
- A. Government spending
- B. Personal consumption of services
- C. Gross private domestic investment ✓
- D. Net exports

**Q3.** If the economy has an expansionary gap, then:
- A. Actual output is below potential output
- B. The unemployment rate is above the natural rate
- C. Inflation is likely to accelerate ✓
- D. The government should increase spending

**Q4.** Which of the following is COUNTER-cyclical?
- A. Investment
- B. Personal consumption
- C. Unemployment rate ✓
- D. Capacity utilization

**Q5.** According to Okun's Law, if cyclical unemployment increases by 2 percentage points, the output gap will change by:
- A. +4 percentage points
- B. -2 percentage points
- C. -4 percentage points ✓
- D. +2 percentage points

**Q6.** The "peak" of a business cycle refers to:
- A. The point where real GDP is highest in all of history
- B. The beginning of a recession, where output is at its cyclical high ✓
- C. The end of a recession
- D. The point where unemployment is at its lowest permanently

---

### ✅ 计算题（Calculation Questions）

**Q7.** 某年美国失业率为 $u = 7.8\%$，自然失业率为 $u^* = 5.0\%$，潜在产出 $Y^* = \$15{,}000\text{bn}$。

**(a)** 根据奥肯定律，该年的产出缺口是多少？

$$\text{Output Gap} = -2 \times (7.8\% - 5.0\%) = -2 \times 2.8\% = \mathbf{-5.6\%}$$

**(b)** 该年实际GDP约为多少亿美元？

$$Y = Y^* \times (1 + \text{Output Gap}) = 15{,}000 \times (1 - 0.056) = 15{,}000 \times 0.944 = \mathbf{\$14{,}160\text{bn}}$$

**(c)** 该经济处于衰退性缺口还是扩张性缺口？

**衰退性缺口（Recessionary Gap）**，因为 $Y < Y^*$，产出缺口为负。

---

**Q8.** 假设某年产出缺口为 $+2.4\%$，自然失业率为 $u^* = 4.5\%$。

根据奥肯定律，该年失业率 $u$ 是多少？

$$+2.4\% = -2(u - 4.5\%)$$
$$u - 4.5\% = -1.2\%$$
$$u = 4.5\% - 1.2\% = \mathbf{3.3\%}$$

---

### ✅ 简答题（Short Answer）

**Q9.** COVID-19 期间，美国2020年实际GDP下降了2.8%，失业率达8.05%。

**(a)** 用AD-AS图描绘2020年美国经济状态。

> **答题要点**：
> - 画出LRAS（竖线，位于 $Y^*$）、SRAS（向右上倾斜）、AD曲线
> - COVID冲击导致**AD大幅左移**（消费、投资、净出口下降）
> - 新的短期均衡：价格水平下降，实际GDP低于 $Y^*$，形成**衰退性缺口**
> - 失业率高于自然率（$u > u^*$）

**(b)** 政府向居民发放现金补贴，分析其短期效果。

> **答题要点**：
> - 政策类型：**扩张性财政政策**（增加转移支付 → 提高可支配收入 → 消费支出上升）
> - 效果：**AD曲线右移**
> - 短期结果：与政策干预前相比，价格水平上升，实际产出增加（但可能仍低于 $Y^*$）
> - 在图中标注：AD₁ → AD₂，新均衡点，标注 ΔP 和 ΔY

---

**Q10. 概念辨析**：解释"潜在产出"与"实际产出"的区别，并说明为什么实际产出可以短暂超过潜在产出？

> **参考答案**：
> - 潜在产出 $Y^*$ 是经济在正常资本和劳动力利用率下**可持续**生产的最大GDP
> - 实际产出 $Y$ 是某一时期实际生产的GDP，受需求侧因素短期影响
> - 超越 $Y^*$ 之所以可能：企业可以加班、过度使用机器设备，劳动者可以超时工作，但这不可持续——最终会导致通胀加速，迫使经济回归均衡

---

## 六、重点公式汇总

| 公式 | 内容 |
|------|------|
| 产出缺口 | $\dfrac{Y-Y^*}{Y^*} \times 100\%$ |
| 奥肯定律 | $\dfrac{Y-Y^*}{Y^*} \times 100\% = -2(u - u^*)$ |
| 周期性失业 | $u_{\text{cyclical}} = u - u^*$ |
| 自然失业率 | $u^* = $ 摩擦性失业 + 结构性失业 |

---

*本笔记基于 ECO2021 Mar 19/24 Business Cycles PPT 整理，结合期末考试题型设计模拟题。*
