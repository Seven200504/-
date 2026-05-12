# 📘 GDP — 期末复习笔记
**ECO2021 Basic Macroeconomics | Martin Shu | 2026**

> **考试信息速览**
> - 题型：24道选择题(24分) + 计算题(16分) + 简答题(20分)
> - 闭卷，不允许公式纸，可携带非编程/非图形计算器
> - 期末覆盖整学期，期中前内容约占20%
> - 本章与后续联动：GDP分解(Y=C+I+G+NX) → AD曲线；实际GDP → 潜在产出/产出缺口；GDP平减指数 → 通胀章节

---

## 一、GDP的定义

> **GDP = 一国（经济体边界内）在一定时期内生产的所有最终商品和服务的市场价值**

关键词拆解：

| 关键词 | 含义 |
|--------|------|
| **市场价值（Market Value）** | 以当前价格计量，可加总不同商品 |
| **最终商品和服务（Final G&S）** | 排除中间品，避免重复计算 |
| **在一定时期内生产（Produced）** | 流量概念，非存量；二手商品交易不计入 |
| **经济体边界内（Within the border）** | 属地原则，非属人原则 |

---

## 二、"算不算GDP？" 判断练习 ⭐

| 情景 | 算入哪国GDP？ | 说明 |
|------|-------------|------|
| 上海特斯拉工厂生产汽车 | ✅ 中国GDP | 在中国境内生产 |
| 比亚迪在巴西建厂生产 | ❌ 不算中国GDP | 不在中国境内 |
| 星巴克购买牛奶（中间品） | ❌ 不算（通过咖啡算入） | 中间品避免重复计算 |
| 购买二手房 | ❌ 不算（房产建成时已计入） | 仅中介佣金计入 |
| 朋友帮你搬家（无报酬） | ❌ 不算 | 非市场活动 |
| 企业库存增加 | ✅ 算（正库存投资） | 库存变动计入投资I |
| 政府向失业者发放失业救济金 | ❌ 不算 | 转移支付，非政府购买 |

> ⚠️ **库存细节**：GDP计算库存变动量（ΔInventory），不是库存水平。本期生产但未售出 → 库存投资↑；本期售出去年库存 → 库存投资↓

---

## 三、GDP三种核算方法

### 3.1 支出法（Expenditure Approach）⭐（最重要）

$$\boxed{Y = C + I + G + NX}$$

#### C — 消费（Consumption）
家庭对最终商品和服务的支出，分三类：
- **耐用品（Durable Goods）**：汽车、家电（波动性大）
- **非耐用品（Non-durable Goods）**：食品、服装
- **服务（Services）**：医疗、教育（最稳定，占比最大）

> 📌 **注意**：购买**新房**算作投资I（住宅投资），不算C

#### I — 投资（Investment / Gross Private Domestic Investment）
- 企业固定投资（厂房、机械设备）
- 住宅投资（新建住房）
- 库存投资（ΔInventory）
- **R&D支出**（2013年后纳入GDP统计）

> ❌ **不算投资的**：购买股票、债券等金融资产（金融投资 ≠ 宏观经济学中的Investment）

#### G — 政府购买（Government Purchases）
- 政府消费（公务员工资、办公采购）+ 政府投资（基础设施）
- ❌ **不包括转移支付**（社保、失业救济、养老金）— 这些是再分配，非直接购买商品服务

#### NX — 净出口（Net Exports）
$$NX = X(\text{出口}) - IM(\text{进口})$$
- 出口：外国人购买本国生产的商品 → 计入本国GDP
- 进口：本国人购买外国商品 → 从GDP中扣除（C/I/G已包含进口部分，须减去）

---

### 3.2 增值法（Value-Added Approach）

各生产环节只计算**新增价值**：

$$\text{Value Added} = \text{Revenue} - \text{Cost of Intermediate Inputs}$$

**示例**：面包生产链

| 环节 | 销售收入 | 中间品成本 | 增值 |
|------|---------|-----------|------|
| 农民（小麦） | \$0.20 | \$0 | \$0.20 |
| 面粉厂 | \$0.35 | \$0.20 | \$0.15 |
| 面包厂 | \$0.60 | \$0.35 | \$0.25 |
| 超市 | \$1.00 | \$0.60 | \$0.40 |
| **合计** | — | — | **\$1.00** |

三种方法计算结果应相等：增值法总增值 = 支出法最终商品价格 = \$1.00 ✓

---

### 3.3 收入法（Income Approach）

$$\text{GDP} = \text{工资（Wages）} + \text{利润（Profits）} + \text{利息（Interest）} + \text{租金（Rent）} + \text{折旧（Depreciation）} + \text{税（Taxes）}$$

- 劳动者工资 + 资本所有者利润/利息/租金 + 间接税
- 理论上等于支出法（收入来自生产，生产等于支出）

---

## 四、名义GDP vs. 实际GDP ⭐（计算题必考）

| | 名义GDP | 实际GDP |
|-|---------|---------|
| **定义** | 当期价格 × 当期产量 | 基准年价格 × 当期产量 |
| **公式** | $\sum P_t \times Q_t$ | $\sum P_b \times Q_t$ |
| **反映** | 产出 + 价格双重变化 | 仅反映产出的真实变化 |
| **比较用途** | 不可直接跨期比较 | 可用于跨期实际增长比较 |

### GDP平减指数（GDP Deflator）⭐

$$\text{GDP Deflator} = \frac{\text{Nominal GDP}}{\text{Real GDP}} \times 100$$

- 衡量**整体价格水平**变化
- 与CPI的区别：GDP平减指数涵盖所有国内生产商品，CPI仅跟踪居民消费篮子

### 计算示例

假设某经济体只生产苹果和橙子：

| 年份 | 苹果价格 | 苹果数量 | 橙子价格 | 橙子数量 |
|------|---------|---------|---------|---------|
| 2020（基准年） | \$1 | 100 | \$2 | 50 |
| 2021 | \$1.5 | 110 | \$2.5 | 60 |

- **名义GDP 2021** = 1.5×110 + 2.5×60 = 165 + 150 = **\$315**
- **实际GDP 2021**（基准年2020价格）= 1×110 + 2×60 = 110 + 120 = **\$230**
- **GDP平减指数 2021** = 315/230 × 100 ≈ **136.96**（意味着价格水平上涨约37%）

---

## 五、链式加权法（Chain Weighting）

**问题背景**：固定基准年法（Fixed-Base Year）在产品价格结构变化时会产生偏差（如计算机价格大幅下降，但性能大幅提升）。

**链式加权法**：取相邻两年分别作基准年，计算两个增长率，取其几何平均值：

$$g_{\text{chain}} = \sqrt{g_{t/t-1}^{\text{base}=t-1} \times g_{t/t-1}^{\text{base}=t}}$$

**优点**：对基准年选择不敏感，更准确反映真实增长

---

## 六、人均实际GDP与生活水平

$$\text{Real GDP per Capita} = \frac{\text{Real GDP}}{\text{Population}}$$

**GDP作为生活水平指标的局限性**：

| 局限 | 说明 |
|------|------|
| 忽略非市场活动 | 家务劳动、自给农业不计入 |
| 忽略休闲价值 | 工作时间更短但GDP更低的国家未必福祉低 |
| 忽略分配不平等 | GDP高但基尼系数大，社会福利可能低 |
| 忽略环境成本 | 污染性生产拉高GDP但降低社会福利 |
| 忽略地下经济 | 黑市、非正规经济未被统计 |

---

## 七、与后续章节的联动 🔗

| GDP概念 | 联动章节 | 说明 |
|---------|---------|------|
| **Y = C + I + G + NX** | **AD-AS（后续重点）** | Y是总需求AD的核心；政策分析中AD曲线的移动直接对应C、I、G、NX的变化 |
| **实际GDP vs. 潜在GDP** | **商业周期** | 产出缺口 = (Y - Y\*)/Y\*；实际GDP围绕潜在GDP波动 |
| **GDP平减指数** | **通货膨胀** | 通胀率的一种衡量方式；与CPI的异同是考点 |
| **投资I的波动性** | **储蓄与金融市场** | 投资需要资金来源（储蓄）；储蓄-投资恒等式 S = I（封闭经济） |
| **NX净出口** | **汇率与国际贸易** | 汇率变动影响NX；经常账户 ≈ NX |
| **消费C的稳定性** | **消费理论** | 持久收入假说解释为何C比I稳定 |

---

## 八、模拟考题

### ✅ 选择题（Multiple Choice）

**Q1.** Which of the following would be included in China's GDP?
- A. A Chinese factory worker's wages earned while working at a factory in Vietnam
- B. Sales of a used car by one Chinese household to another
- C. The value of new smartphones produced at a Foxconn factory in Shenzhen ✓
- D. Welfare payments made by the Chinese government to low-income families

**Q2.** In the GDP expenditure approach, which of the following is classified as Investment (I)?
- A. A household purchases 100 shares of Apple stock
- B. The government builds a new highway
- C. A firm purchases new machinery for its factory ✓
- D. A family buys a used house from another family

**Q3.** If nominal GDP is \$500 billion and the GDP deflator is 125, then real GDP is:
- A. \$625 billion
- B. \$400 billion ✓
- C. \$375 billion
- D. \$500 billion

> **解析**：Real GDP = Nominal GDP / GDP Deflator × 100 = 500 / 125 × 100 = **\$400bn**

**Q4.** Which of the following is NOT included in government purchases (G) in GDP?
- A. Salaries paid to public school teachers
- B. Defense spending on military equipment
- C. Social security payments to retirees ✓
- D. Construction of a new government building

**Q5.** A bakery buys \$200 worth of flour and uses it to produce \$800 worth of bread. What is the bakery's contribution to GDP?
- A. \$1,000
- B. \$800
- C. \$600 ✓
- D. \$200

> **解析**：Value Added = \$800 - \$200 = **\$600**

**Q6.** Which of the following is the best measure of a country's economic output and living standard over time?
- A. Nominal GDP
- B. Total GDP
- C. Real GDP per capita ✓
- D. GDP deflator

---

### ✅ 计算题（Calculation Questions）

**Q7.** 某经济体仅生产两种商品：电脑和大米。数据如下：

| 年份 | 电脑价格 | 电脑数量 | 大米价格（/kg） | 大米数量（kg） |
|------|---------|---------|--------------|--------------|
| 2022（基准年） | \$1,000 | 50 | \$2 | 10,000 |
| 2023 | \$900 | 60 | \$2.2 | 10,500 |

**(a)** 计算2023年名义GDP。

$$\text{Nominal GDP}_{2023} = 900 \times 60 + 2.2 \times 10{,}500 = 54{,}000 + 23{,}100 = \mathbf{\$77{,}100}$$

**(b)** 计算2023年实际GDP（以2022年为基准年）。

$$\text{Real GDP}_{2023} = 1{,}000 \times 60 + 2 \times 10{,}500 = 60{,}000 + 21{,}000 = \mathbf{\$81{,}000}$$

**(c)** 计算2023年GDP平减指数，并判断价格水平变化方向。

$$\text{GDP Deflator}_{2023} = \frac{77{,}100}{81{,}000} \times 100 \approx \mathbf{95.2}$$

**结论**：GDP平减指数 < 100，说明2023年价格水平相对2022年**下降**（通货紧缩）。

---

**Q8.** 已知某国支出数据（单位：十亿美元）：

| 项目 | 金额 |
|------|------|
| 个人消费支出 C | 12,500 |
| 政府购买 G | 3,200 |
| 国内私人投资 I | 3,800 |
| 出口 X | 2,100 |
| 进口 IM | 2,800 |

计算该国GDP。

$$Y = C + I + G + NX = 12{,}500 + 3{,}800 + 3{,}200 + (2{,}100 - 2{,}800)$$
$$= 12{,}500 + 3{,}800 + 3{,}200 - 700 = \mathbf{\$18{,}800 \text{bn}}$$

---

### ✅ 概念辨析题

**Q9.** 解释为什么购买二手房不计入当期GDP，而向房产中介支付的佣金要计入GDP。

> **参考答案**：
> - GDP统计的是**当期新生产**的商品和服务的市场价值。二手房在最初建造时已计入当期GDP，再次买卖只是存量资产的所有权转让，不产生新的生产活动。
> - 但房产中介提供了**当期的服务**（撮合交易、信息服务），这是新生产的服务，因此佣金计入当期GDP的服务消费（C）。

**Q10.** 某国GDP大幅增长，但人民生活水平并未提升。请列举可能的原因。

> **参考答案**（任选3点）：
> - GDP增长全部来自**人口增长**，人均GDP未变
> - GDP增长由**军事/政府支出**拉动，居民可支配消费未增加
> - 经济增长伴随**严重环境污染**，降低生活质量
> - **收入分配恶化**（贫富差距拉大），大多数人未受益
> - 增长来自**工作时间延长**，牺牲了休闲时间
> - 大量生产属于**出口商品**，国内消费受限

---

## 九、重点公式汇总

| 公式 | 内容 |
|------|------|
| 支出法 | $Y = C + I + G + NX$ |
| 名义GDP | $\sum P_t \times Q_t$ |
| 实际GDP | $\sum P_b \times Q_t$（$b$为基准年） |
| GDP平减指数 | $\dfrac{\text{Nominal GDP}}{\text{Real GDP}} \times 100$ |
| 增值法 | $\text{Value Added} = \text{Revenue} - \text{Intermediate Costs}$ |
| 人均实际GDP | $\dfrac{\text{Real GDP}}{\text{Population}}$ |

---

*本笔记基于 ECO2021 Jan 6/13 GDP PPT 整理，结合期末考试题型及与后续章节联动关系设计。*
