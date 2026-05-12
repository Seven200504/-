# 📘 Prices & Inflation — 期末复习笔记
**ECO2021 Basic Macroeconomics | Martin Shu | 2026**

> **考试信息速览**
> - 题型：24道选择题(24分) + 计算题(16分) + 简答题(20分)
> - 闭卷，不允许公式纸，可携带非编程/非图形计算器
> - 本章与后续联动：实际利率→金融市场/货币政策；菜单成本→SRAS斜率；CPI→菲利普斯曲线目标；通胀↔AD-AS均衡

---

## 一、价格指数概述

**价格指数（Price Index）**：衡量一组商品和服务的当前平均价格相对于基准年价格水平的比值。基准年价格指数 = 100。

| 指数 | 衡量内容 | 编制机构 |
|------|---------|---------|
| **GDP平减指数（GDP Deflator）** | 所有GDP最终商品的价格 | BEA（美国） |
| **CPI（消费者价格指数）** | 典型消费者"购物篮"的价格 | BLS（美国）/ NBS（中国） |
| **核心通胀（Core Inflation）** | CPI剔除食品和能源 | BLS |
| **PPI（生产者价格指数）** | 中间品价格 | BLS |
| **PCE价格指数** | 个人消费支出价格（企业调查） | BEA |

---

## 二、GDP平减指数 ⭐（计算题必考）

$$\text{GDP Deflator} = \frac{\text{Nominal GDP}}{\text{Real GDP}} \times 100$$

$$\pi_{t+1} = \frac{P_{t+1} - P_t}{P_t}$$

- 基准年GDP平减指数 = **100**
- GDP平减指数反映所有国内生产商品的价格变化

### 计算示例（中国GDP数据，2020为基准年）

| 年份 | 实际增长率 | 名义GDP（万亿元） | 实际GDP（2020价格） | GDP平减指数 | 通胀率 |
|------|---------|--------------|----------------|-----------|-------|
| 2017 | — | 83.2 | 83.2 / 1.022 / 1.060 / 1.067 ≈ 71.3 | 116.7 | — |
| 2018 | 6.7% | 91.9 | 71.3 × 1.067 ≈ **76.1** | 120.8 | — |
| 2019 | 6.0% | 98.7 | 76.1 × 1.060 ≈ **80.7** | 122.3 | — |
| 2020 | 2.2% | 101.4 | 80.7 × 1.022 ≈ **82.5** | **100.0** | — |
| 2021 | 8.1% | 114.4 | 82.5 × 1.081 ≈ **89.2** | 128.3 | — |

> ⚠️ **注意**：官方公布的GDP增长率是**实际GDP增长率**，不是名义GDP增长率。需要根据实际增长率反推实际GDP。

---

## 三、消费者价格指数（CPI）⭐（计算题必考）

### CPI计算步骤（5步法）

1. **固定"篮子"**：通过居民调查确定典型消费者购买的商品种类和数量
2. **找价格**：收集篮子中所有商品的价格数据
3. **计算篮子成本**：$\text{Basket Cost}_t = \sum P_{it} \times Q_{ib}$（用当期价格 × 基准年数量）
4. **选基准年，计算指数**：$\text{CPI}_t = 100 \times \dfrac{\text{Basket Cost}_t}{\text{Basket Cost}_b}$
5. **计算通胀率**：$\pi = \dfrac{\text{CPI}_{t} - \text{CPI}_{t-1}}{\text{CPI}_{t-1}} \times 100\%$

### CPI计算示例（披萨+拿铁篮子，基准年2003）

| 年份 | 披萨价格 | 拿铁价格 | 篮子成本（4披萨+10拿铁） | CPI | 通胀率 |
|------|---------|---------|----------------------|-----|-------|
| 2003 | \$10 | \$2.00 | \$60 | **100** | — |
| 2004 | \$11 | \$2.50 | \$69 | **115** | 15% |
| 2005 | \$12 | \$3.00 | \$78 | **130** | 13% |

### CPI篮子构成（美国，近似权重）

Housing 42% > Transportation 17% > Food & Beverages 15% > Medical Care 6% > Recreation 6% > Education & Communication 6% > Apparel 4% > Other 4%

---

## 四、通货膨胀调整：名义量 vs. 实际量

$$\text{实际量} = \frac{\text{名义量}}{\text{价格指数}/100}$$

### 实际收入对比示例

| 年份 | 名义收入 | CPI | 实际收入 |
|------|---------|-----|---------|
| 2000 | \$20,000 | 100 | \$20,000 |
| 2005 | \$22,000 | 125 | \$22,000 / 1.25 = **\$17,600** |

**结论**：尽管2005年名义收入更高，但\$20,000（2000年）的实际购买力更强。

### 实际工资

$$\text{Real Wage} = \frac{\text{Nominal Wage}}{\text{CPI}/100}$$

**美国生产工人工资示例**：

| 年份 | 名义工资 | CPI | 实际工资 |
|------|---------|-----|---------|
| 1970 | \$3.40 | 38.8 | \$3.40 / 0.388 = **\$8.76** |
| 2004 | \$15.68 | 188.9 | \$15.68 / 1.889 = **\$8.30** |

**结论**：1970年实际工资高于2004年，名义上涨≠实际改善。

### 跨期价格转换（Deflating across years）

$$\text{价格（以Y年美元计）} = \text{价格（以X年美元计）} \times \frac{\text{CPI}_Y}{\text{CPI}_X}$$

**石油价格示例**：1979年\$38/桶 → 换算成2007年美元：\$38 × (210/76.7) = **\$104**（高于2007年实际价格\$83）。

---

## 五、指数化（Indexing）

**Indexing**：将名义量每期按特定价格指数的百分比增幅自动调整，防止通胀侵蚀购买力。

**应用场景**：社会保障金（Social Security）、部分劳动合同工资条款（COLA：Cost-of-Living Adjustment）

**有指数化的劳动合同示例**：

| 年份 | 实际工资 | 价格指数 | 名义工资 |
|------|---------|---------|---------|
| 1 | \$12.00 | 100 | \$12.00 |
| 2 | \$12.24 (+2%) | 105 | \$12.24 × 1.05 = **\$12.85** |
| 3 | \$12.48 (+2%) | 110 | \$12.48 × 1.10 = **\$13.73** |

---

## 六、CPI的偏差（Problems with CPI）⭐（概念辨析必考）

### 偏差1：替代偏差（Substitution Bias）

- CPI使用**固定篮子**，但消费者会在价格上涨时转向相对便宜的替代品
- CPI**高估**了生活成本的真实上升幅度
- **示例**：咖啡涨价时消费者改喝茶，固定篮子CPI = 150，"真实CPI" = 125

### 偏差2：质量变化未被计量（Unmeasured Quality Change）

- CPI只追踪价格变化，不追踪质量变化
- 现在的电脑价格与10年前相近，但性能大幅提升
- CPI**高估**通胀（同样的价格买到了更好的商品）

### 偏差3：新商品引入（Introduction of New Goods）

- CPI篮子难以及时纳入新商品（无基准年价格）
- 新商品理论上只会**降低**生活成本（消费者可选择不购买）
- CPI**高估**通胀（忽略了新商品带来的福利改善）

> **三种偏差共同结论**：CPI测算的通胀率倾向于**高估**实际生活成本上涨幅度。这是为什么Fed（联储）更偏好PCE指数作为通胀参考。

---

## 七、通胀与利率 ⭐（Fisher方程 — 计算题必考）

### 名义利率 vs. 实际利率

| | 名义利率 $i$ | 实际利率 $r$ |
|-|-----------|-----------|
| **定义** | 金融资产或债务的年度名义价值增长率 | 金融资产或债务实际购买力的年度增长率 |
| **特点** | 合同中最常见的标明利率，未剔除通胀 | 真实借贷成本 |

### Fisher方程 ⭐⭐

$$\boxed{r = i - \pi}$$

$$\boxed{i = r + \pi^e}$$

- $r$：实际利率；$i$：名义利率；$\pi$：实际通胀率；$\pi^e$：预期通胀率
- **意义**：贷款人会根据**预期**通胀率设定名义利率，以保证实际回报

### 计算示例

存入\$1,000，名义利率 $i$ = 9%，当年通胀率 $\pi$ = 3.5%：

$$r = i - \pi = 9.0\% - 3.5\% = \mathbf{5.5\%}$$

该\$1,000存款的实际购买力增长了5.5%。

### 意外通胀的分配效应

- **意外通胀（Unexpected Inflation）**：有利于**借款人**，损害**贷款人**
  - 借款人用购买力更低的货币还款
  - 给定名义利率，通胀越高 → 实际利率越低
- **意外通胀也损害固定工资工人**：工资的实际购买力下降，雇主受益

---

## 八、通货膨胀的成本 ⭐（简答题）

| 成本类型 | 说明 |
|---------|------|
| **Noisy Prices（价格信号噪音）** | 通胀使价格频繁变动；买卖双方难以分辨价格上涨是相对价格变化还是通胀引起的，决策效率下降 |
| **Menu Costs（菜单成本）** | 企业频繁更新价格的成本（重印、更新系统等）；也是**名义刚性（Nominal Rigidity）**的来源 |
| **Shoe Leather Costs（皮鞋成本）** | 持有现金会贬值，人们频繁去银行取小额现金以减少现金持有量，消耗时间和精力 |
| **Tax Distortions（税收扭曲）** | 税法通常假设零通胀；通胀侵蚀折旧抵扣的实际价值，增加企业实际税负 |
| **Redistribution of Wealth（财富再分配）** | 意外通胀从债权人/工人转移财富给债务人/雇主，扭曲激励机制 |
| **Difficulty in Long-Run Planning（长期规划困难）** | 通胀波动使退休储蓄等长期规划难以准确估算 |

> **政策含义**：大多数经济学家认为**低而稳定的通胀**（约2%）有助于经济健康运行。

### 恶性通胀（Hyperinflation）

- 定义：极高的通胀率（一般指月通胀率超过50%或年率>100%）
- 成本被极度放大，人们尽力减少现金持有
- **案例**：津巴布韦2008年11月通胀率约79.6亿%，最终于2009年停止发行本币

---

## 九、与后续章节的联动 🔗

| 通胀概念 | 联动章节 | 说明 |
|---------|---------|------|
| **菜单成本 → 名义刚性** | **AD-AS：SRAS** | 价格粘性是SRAS向右上倾斜的核心原因；短期内价格不能立即调整 |
| **通胀与产出缺口** | **商业周期/AD-AS** | 扩张性缺口 → 通胀加速；衰退性缺口 → 通胀放缓（Fact 4） |
| **预期通胀 $\pi^e$** | **菲利普斯曲线** | 菲利普斯曲线将失业率与通胀直接挂钩；$\pi = \pi^e - \epsilon(u - u^*)$ |
| **实际利率 $r = i - \pi$** | **金融市场** | 投资决策基于实际利率；货币政策通过名义利率影响实际利率 |
| **CPI目标** | **货币政策（Taylor Rule）** | 央行货币政策规则中包含通胀缺口：$i = r^* + \pi + a(\pi - \pi^*) + b(Y-Y^*)/Y^*$ |
| **通胀预期 $\pi^e$** | **货币银行** | 央行管理通胀预期是货币政策传导的核心机制 |

---

## 十、模拟考题

### ✅ 选择题

**Q1.** Which of the following is a problem with using CPI to measure inflation?
- A. CPI uses the prices of all goods and services in GDP
- B. CPI uses a fixed basket of goods and therefore misses consumer substitution ✓
- C. CPI is calculated using business surveys rather than consumer surveys
- D. CPI deflator always equals 100 in the current year

**Q2.** If the nominal interest rate is 8% and the inflation rate is 3%, what is the real interest rate?
- A. 11%
- B. 8%
- C. 5% ✓
- D. 3%

**Q3.** Which of the following best describes "shoe leather costs" of inflation?
- A. The cost to companies of printing new price lists
- B. The reduction in purchasing power of fixed-income workers
- C. The cost of managing cash holdings to minimize losses from inflation ✓
- D. The redistribution of wealth from lenders to borrowers

**Q4.** Unexpected inflation tends to:
- A. Benefit lenders and hurt borrowers
- B. Benefit borrowers and hurt lenders ✓
- C. Have no effect on wealth distribution because prices adjust
- D. Benefit both borrowers and lenders equally

**Q5.** The GDP deflator differs from the CPI in that the GDP deflator:
- A. Measures only consumer prices, while CPI measures all prices
- B. Includes prices of all final goods produced in the economy, not just consumer goods ✓
- C. Uses a fixed basket, while CPI uses chain weighting
- D. Is compiled by the Bureau of Labor Statistics

**Q6.** If CPI in year 1 is 120 and CPI in year 2 is 126, what is the inflation rate?
- A. 6%
- B. 126%
- C. 5% ✓
- D. 4.8%

> **解析**：通胀率 = (126 - 120) / 120 × 100% = 5%

---

### ✅ 计算题

**Q7.** 某经济体只购买两种商品，基准年为2020年。数据如下：

| 商品 | 2020价格 | 2020数量（篮子） | 2023价格 |
|------|---------|--------------|---------|
| 食品 | \$5/kg | 100 kg | \$7/kg |
| 交通 | \$2/次 | 200次 | \$2.5/次 |

**(a)** 计算2023年CPI（以2020为基年）。

$$\text{篮子成本（2020）} = 5 \times 100 + 2 \times 200 = 500 + 400 = \$900$$
$$\text{篮子成本（2023）} = 7 \times 100 + 2.5 \times 200 = 700 + 500 = \$1{,}200$$
$$\text{CPI}_{2023} = \frac{1{,}200}{900} \times 100 = \mathbf{133.3}$$

**(b)** 2023年的通胀率是多少？

$$\pi = \frac{133.3 - 100}{100} \times 100\% = \mathbf{33.3\%}$$

---

**Q8.** 某员工2020年名义工资为\$50,000，CPI为100；2023年名义工资为\$62,000，CPI为133.3。

该员工的实际工资是增加还是减少了？

$$\text{实际工资（2020）} = \frac{50{,}000}{100/100} = \$50{,}000$$
$$\text{实际工资（2023）} = \frac{62{,}000}{133.3/100} = \frac{62{,}000}{1.333} = \mathbf{\$46{,}511}$$

**结论**：实际工资从\$50,000降至\$46,511，**实际工资下降**，尽管名义工资上涨了24%。

---

**Q9.** 名义利率为6%，通胀率为4%。
- **(a)** 实际利率是多少？ → $r = 6\% - 4\% = \mathbf{2\%}$
- **(b)** 若通胀率意外升至7%，借款人和贷款人各有何影响？
  - **借款人受益**：实际利率变为 $6\% - 7\% = -1\%$，实际上借款成本为负
  - **贷款人受损**：实际回报率为负，购买力被侵蚀

---

### ✅ 概念辨析题

**Q10.** 解释为什么CPI可能高估通货膨胀，并列举至少三种偏差来源。

> **参考答案**：
> CPI使用固定篮子衡量消费者生活成本，存在以下三种系统性高估偏差：
> 1. **替代偏差**：当某商品价格上涨，理性消费者会减少购买并转向替代品，但固定篮子未捕捉这一行为，因此高估了生活成本增加；
> 2. **质量变化**：CPI未能充分反映商品质量提升（如电脑性能），相同价格下质量更好的商品意味着单位质量成本下降，CPI高估了真实通胀；
> 3. **新商品引入**：新产品上市后可降低消费者的生活成本（消费者可自主选择），但固定篮子未纳入新商品，错失了这一福利改善。

---

## 十一、重点公式汇总

| 公式 | 内容 |
|------|------|
| GDP平减指数 | $\dfrac{\text{Nominal GDP}}{\text{Real GDP}} \times 100$ |
| 通胀率（GDP平减指数法） | $\pi_{t+1} = \dfrac{P_{t+1} - P_t}{P_t}$ |
| CPI | $100 \times \dfrac{\text{当期篮子成本}}{\text{基准年篮子成本}}$ |
| 通胀率（CPI法） | $\dfrac{\text{CPI}_{t} - \text{CPI}_{t-1}}{\text{CPI}_{t-1}} \times 100\%$ |
| 实际量 | $\text{名义量} \div (\text{CPI}/100)$ |
| Fisher方程（事后） | $r = i - \pi$ |
| Fisher方程（事前） | $i = r + \pi^e$ |

---

*本笔记基于 ECO2021 Jan 15/20 Prices & Inflation PPT 整理，结合期末考试题型及与后续章节联动关系设计。*
