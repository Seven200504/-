# 📘 Aggregate Demand — 期末复习笔记
**ECO2021 Basic Macroeconomics | Martin Shu | 2026**

> **考试信息速览**
> - 题型：24道选择题(24分) + 计算题(16分) + 简答题(20分)
> - 闭卷，不允许公式纸，可携带非编程/非图形计算器
> - 期末覆盖整学期，期中前内容约占20%
> - 简答题重点：**AD-AS框架**及相关机制（如菲利普斯曲线）

---

## 一、核心概念定义

### 1.1 国民收入核算恒等式

宏观经济的总产出（GDP）由四大支出构成：

$$\boxed{Y = C + I + G + NX}$$

| 符号 | 含义 | 中文 |
|------|------|------|
| **Y** | GDP (income and output) | 国内生产总值（收入与产出） |
| **C** | Consumption | 消费 |
| **I** | Investment | 投资 |
| **G** | Government purchases | 政府购买 |
| **NX** | Net exports (Exports − Imports) | 净出口 |

---

### 1.2 总需求曲线（Aggregate Demand Curve）

**总需求曲线（AD）** 将**价格水平（P）**与经济体中对商品和服务的**总支出水平（AE）**联系起来。对于每一个可能的价格水平，它显示经济体中的总支出总量。

| 概念 | 定义 |
|------|------|
| **Aggregate Expenditure（总支出，AE）** | 在**特定价格水平**下的总支出**水平/点** |
| **Aggregate Demand（总需求，AD）** | 价格水平与总支出之间的**整条关系/曲线** |

> ⚠️ **概念辨析陷阱**：AE 是 AD 曲线上的**一个点**；AD 是整条**曲线**。沿AD移动 = AE变化（由P变化引起）；AD整条线移动 = AD变化（由非P因素引起）。

#### 沿AD曲线的移动 vs. AD曲线的平移

| 变化类型 | 图示 | 原因 | 例子 |
|----------|------|------|------|
| **Movement along AD**（沿AD移动） | 点在曲线上滑动 | 价格水平 P 变化 | P↓ → AE↑（向下移动） |
| **Shift of AD**（AD曲线平移） | 整条曲线左/右移 | 非价格因素变化 | G↑ → AD右移 |

---

## 二、为何AD曲线向下倾斜？（三大效应）⭐

> **关键前提**：AD曲线向下倾斜的原因**不同于**微观经济学中单个市场的需求曲线。在微观市场中，一种商品涨价时消费者转向替代品。但在**总体经济层面**，价格水平变化反映**所有**商品与服务价格的变化，消费者**无法在总体上用替代品**。

AD曲线向下倾斜通过以下三个效应解释：

### 2.1 财富效应（Wealth Effect）

$$P \downarrow \quad \rightarrow \quad \text{实际财富（Real Wealth）} \uparrow \quad \rightarrow \quad \text{购买力} \uparrow \quad \rightarrow \quad C \uparrow \quad \rightarrow \quad AE \uparrow$$

| 步骤 | 机制 |
|------|------|
| ① 价格水平下降 | P↓ |
| ② 家庭持有的名义财富（货币、债券等）实际购买力上升 | Real Wealth↑ |
| ③ 消费支出增加 | C↑ |
| ④ 总支出增加 | AE↑ |

> **消费函数**：$C = f(YD, YD^e, r, \text{Wealth}, \text{Price level})$，其中财富和价格水平直接影响消费。

---

### 2.2 利率效应（Interest Rate Effect）

$$P \downarrow \quad \rightarrow \quad \text{货币需求} \downarrow \quad \rightarrow \quad r \downarrow \quad \rightarrow \quad \text{借贷激励} \uparrow,\ \text{储蓄激励} \downarrow \quad \rightarrow \quad C \uparrow,\ I \uparrow \quad \rightarrow \quad AE \uparrow$$

| 步骤 | 机制 |
|------|------|
| ① 价格水平下降 | P↓ |
| ② 交易所需货币量减少，货币需求下降 | Money Demand↓ |
| ③ 利率下降 | r↓ |
| ④ 借贷成本降低 → 消费信贷增加，企业投资增加 | C↑, I↑ |
| ⑤ 总支出增加 | AE↑ |

> **投资函数**：$I = f(r, Y, Y^e, \text{Tax policy})$，其中利率 r 是关键负相关因素。

---

### 2.3 国际贸易效应（International Trade Effect）

$$P \downarrow \ (\text{相对 } P^*) \quad \rightarrow \quad \text{实际汇率 } \varepsilon = \frac{e \times P}{P^*} \downarrow \quad \rightarrow \quad \text{本国商品相对便宜} \quad \rightarrow \quad NX \uparrow \quad \rightarrow \quad AE \uparrow$$

| 步骤 | 机制 |
|------|------|
| ① 本国价格水平相对外国下降 | P↓ (relative to P*) |
| ② 实际汇率下降（本币实际贬值） | Real Exchange Rate↓ |
| ③ 本国商品在国际市场上更具竞争力 | Exports↑, Imports↓ |
| ④ 净出口增加 | NX↑ |
| ⑤ 总支出增加 | AE↑ |

> **净出口函数**：$NX = f(e, Y, Y^*, \text{Tastes}, \text{Trade policy})$

---

### 2.4 三大效应总结

$$\boxed{P \downarrow \quad \xrightarrow{\text{Wealth Effect}} \quad C \uparrow \quad \xrightarrow{\text{Interest Rate Effect}} \quad C \uparrow, I \uparrow \quad \xrightarrow{\text{Trade Effect}} \quad NX \uparrow \quad \Rightarrow \quad AE \uparrow}$$

| 效应 | 传导机制 | 受影响的支出成分 | 核心中间变量 |
|------|----------|-------------------|-------------|
| **财富效应** | P↓ → 实际财富↑ → 消费↑ | C | 实际财富（Real Wealth） |
| **利率效应** | P↓ → 货币需求↓ → r↓ → 借贷↑ | C, I | 利率（Interest Rate, r） |
| **国际贸易效应** | P↓ → 实际汇率↓ → 净出口↑ | NX | 实际汇率（Real Exchange Rate） |

因此：**P↓ → AE↑**，AD曲线向右下方倾斜。

---

## 三、AD曲线的移动因素（Shift Factors）⭐

### 3.1 四大类移动因素总览

AD曲线的移动由**价格水平以外的因素**引起：

| 类别 | 因素 | AD右移（扩张） | AD左移（收缩） |
|------|------|---------------|---------------|
| **货币政策** | 货币供给（MS） | MS↑ | MS↓ |
| **财政政策** | 政府购买（G） | G↑ | G↓ |
| **财政政策** | 税收（T） | T↓ | T↑ |
| **预期** | 预期未来可支配收入（YD^e） | YD^e↑ | YD^e↓ |
| **预期** | 预期未来产出（Y^e） | Y^e↑ | Y^e↓ |
| **国外变量** | 外国收入（Y*） | Y*↑ | Y*↓ |
| **国外变量** | 汇率变动 | 本币贬值 | 本币升值 |

---

### 3.2 货币政策（Monetary Policy）

货币政策由**中央银行**执行，通过调节**货币供给**影响AD。

$$\text{MS} \uparrow \quad \rightarrow \quad r \downarrow \quad \rightarrow \quad C \uparrow, I \uparrow \quad \rightarrow \quad \text{AD 右移}$$

$$\text{MS} \downarrow \quad \rightarrow \quad r \uparrow \quad \rightarrow \quad C \downarrow, I \downarrow \quad \rightarrow \quad \text{AD 左移}$$

> 在中国：由**中国人民银行（PBoC）**执行货币政策。

---

### 3.3 财政政策（Fiscal Policy）

财政政策由**政府**执行，通过调整**政府购买（G）**和/或**税收（T）**影响AD。

| 政策方向 | 具体措施 | AD移动 |
|----------|----------|--------|
| **扩张性财政** | G↑ 或 T↓ | AD **右移** |
| **紧缩性财政** | G↓ 或 T↑ | AD **左移** |

> 在中国：财政预算由**国务院**提出，由**全国人大**审批。

---

### 3.4 预期变化（Changes in Expectations）

| 预期类型 | 影响函数 | 右移条件 | 左移条件 |
|----------|----------|----------|----------|
| **对未来收入的预期** | $C = f(YD, \mathbf{YD^e}, r, W, P)$ | YD^e↑ → C↑ | YD^e↓ → C↓ |
| **对未来经济前景的预期** | $I = f(r, Y, \mathbf{Y^e}, \text{Tax})$ | Y^e↑ → I↑ | Y^e↓ → I↓ |

---

### 3.5 国外变量变化（Changes in Foreign Variables）

| 变量 | 影响函数 | 右移条件 | 左移条件 |
|------|----------|----------|----------|
| **外国收入（Y*）** | $NX = f(e, Y, \mathbf{Y^*}, \text{Tastes}, \text{Trade})$ | Y*↑ → 出口↑ → NX↑ | Y*↓ → 出口↓ → NX↓ |
| **汇率（e）** | 同上 | 本币贬值 → NX↑ | 本币升值 → NX↓ |
| **贸易政策** | 同上 | 贸易自由化 | 贸易壁垒增加 |

---

## 四、知识图谱：关键逻辑链条

### 4.1 AD曲线向下倾斜的因果链

```
价格水平 P↓
    │
    ├──→ 实际财富↑ ──→ C↑ ──┐
    │                         │
    ├──→ 货币需求↓ → r↓ ──→ C↑, I↑ ──┼──→ AE↑
    │                         │
    └──→ 实际汇率↓ ──→ NX↑ ──┘

结论：P↓ → AE↑（AD曲线向右下方倾斜）
```

### 4.2 AD曲线移动的判断逻辑

```
AD是否移动？
    │
    ├── 原因是否为 P 变化？
    │   ├── 是 → Movement ALONG AD（沿曲线移动，AE变化）
    │   └── 否 → 继续判断 ↓
    │
    └── 原因是否为以下因素？
        ├── 货币政策（MS变化） → AD整条平移
        ├── 财政政策（G/T变化） → AD整条平移
        ├── 预期变化（YD^e / Y^e变化） → AD整条平移
        └── 国外变量（Y* / e变化） → AD整条平移
```

### 4.3 扩张性政策传导链

```
扩张性货币政策（MS↑）
    ↓
利率 r↓
    ↓
消费 C↑ + 投资 I↑
    ↓
总支出 AE↑
    ↓
AD 曲线右移
```

```
扩张性财政政策（G↑ 或 T↓）
    ↓
政府购买直接增加 / 可支配收入增加 → C↑
    ↓
总支出 AE↑
    ↓
AD 曲线右移
```

---

## 五、模拟考题

### ✅ 选择题（Multiple Choice）

**Q1.** Which of the following best explains why the Aggregate Demand curve slopes downward?

- A. When the price of one good rises, consumers substitute toward cheaper goods
- B. A decrease in the price level reduces the demand for money, lowering interest rates, which stimulates consumption and investment ✓
- C. As output increases, firms must charge higher prices to cover increasing marginal costs
- D. The government mandates lower prices during recessions to stimulate spending

**Q2.** The "wealth effect" in the AD framework refers to:

- A. An increase in stock market wealth directly increasing government spending
- B. A decrease in the price level increasing the real purchasing power of household wealth, thereby increasing consumption ✓
- C. Higher interest rates making bonds more valuable
- D. Foreign investors buying more domestic assets when prices fall

**Q3.** A movement along the AD curve (rather than a shift) would be caused by:

- A. An increase in government purchases
- B. The central bank increasing the money supply
- C. A decrease in the overall price level ✓
- D. An increase in expected future income

**Q4.** Which of the following would shift the AD curve to the LEFT?

- A. The central bank increases the money supply
- B. The government cuts income taxes
- C. Households become pessimistic about future income ✓
- D. Foreign income (Y*) increases

**Q5.** The international trade effect suggests that when the domestic price level falls (relative to foreign prices):

- A. Imports increase because foreign goods become cheaper
- B. Net exports decrease
- C. The real exchange rate falls, making domestic goods more competitive, increasing net exports ✓
- D. The nominal exchange rate must also fall

**Q6.** A change in which of the following would cause a SHIFT of the AD curve rather than a movement along it?

- A. The GDP deflator
- B. The Consumer Price Index (CPI)
- C. Expected future output (Y^e) ✓
- D. The overall price level (P)

**Q7.** If the government increases spending on infrastructure (G↑) and simultaneously the central bank reduces the money supply (MS↓), the AD curve will:

- A. Definitely shift right
- B. Definitely shift left
- C. Shift in an indeterminate direction (depends on magnitudes) ✓
- D. Not shift at all

**Q8.** The AD curve differs from a microeconomic demand curve because:

- A. The AD curve is upward sloping
- B. At the aggregate level, consumers cannot substitute away from all goods when the overall price level rises ✓
- C. The AD curve only applies in the long run
- D. The AD curve is vertical

---

### ✅ 计算题（Calculation Questions）

**Q9.** 假设消费函数为 $C = 200 + 0.8(Y - T)$，投资 $I = 300 - 10r$，政府购买 $G = 400$，税收 $T = 400$，净出口 $NX = 100$。（单位：十亿元）

**(a)** 当利率 $r = 5$ 时，计算均衡总支出 AE。

$$C = 200 + 0.8(Y - 400)$$
$$I = 300 - 10 \times 5 = 300 - 50 = 250$$

在均衡时 $Y = AE = C + I + G + NX$：

$$Y = 200 + 0.8(Y - 400) + 250 + 400 + 100$$
$$Y = 200 + 0.8Y - 320 + 250 + 400 + 100$$
$$Y = 630 + 0.8Y$$
$$0.2Y = 630$$
$$Y = \mathbf{3150 \text{ 十亿元}}$$

**(b)** 若利率从 5 降至 3，新的均衡产出为多少？

$$I = 300 - 10 \times 3 = 300 - 30 = 270$$

$$Y = 200 + 0.8(Y - 400) + 270 + 400 + 100$$
$$Y = 200 + 0.8Y - 320 + 270 + 400 + 100$$
$$Y = 650 + 0.8Y$$
$$0.2Y = 650$$
$$Y = \mathbf{3250 \text{ 十亿元}}$$

**(c)** 结合AD曲线，解释这一变化在AD图中如何体现。

**这是沿AD曲线的移动（Movement along AD）**。P↓ → r↓ → I↑ → AE↑ → Y↑，在AD曲线上从一点向下移动到另一点。

---

**Q10.** 某经济体的总支出由以下构成：$C = 500 + 0.75(Y - T)$，$I = 400$，$G = 600$，$T = 600$，$NX = 200$。（单位：十亿元）

**(a)** 计算均衡产出 Y。

$$Y = 500 + 0.75(Y - 600) + 400 + 600 + 200$$
$$Y = 500 + 0.75Y - 450 + 400 + 600 + 200$$
$$Y = 1250 + 0.75Y$$
$$0.25Y = 1250$$
$$Y = \mathbf{5000 \text{ 十亿元}}$$

**(b)** 若政府购买增加 100（即 G = 700），计算新的均衡产出和政府支出乘数。

$$Y = 500 + 0.75(Y - 600) + 400 + 700 + 200$$
$$Y = 1350 + 0.75Y$$
$$0.25Y = 1350$$
$$Y = \mathbf{5400 \text{ 十亿元}}$$

$$\text{乘数} = \frac{\Delta Y}{\Delta G} = \frac{5400 - 5000}{100} = \frac{400}{100} = \mathbf{4}$$

乘数为 4，与 $\frac{1}{1 - MPC} = \frac{1}{1 - 0.75} = 4$ 一致。

**(c)** 在AD-AS图中，政府购买增加会如何影响AD曲线？

**AD曲线向右平移（Shift right）**。G↑ 直接增加总支出 AE，在每一价格水平下总支出都更高，因此整条AD曲线向右移动。

---

### ✅ 简答题（Short Answer）

**Q11.** 详细解释AD曲线向下倾斜的三大效应。为什么AD曲线的斜率不能像微观需求曲线那样用"替代效应"来解释？

> **答题要点**：
>
> **三大效应**：
> 1. **财富效应（Wealth Effect）**：P↓ → 家庭名义财富的实际购买力↑ → C↑ → AE↑
> 2. **利率效应（Interest Rate Effect）**：P↓ → 交易货币需求↓ → r↓ → 借贷成本↓、储蓄激励↓ → C↑ + I↑ → AE↑
> 3. **国际贸易效应（International Trade Effect）**：P↓（相对P*） → 实际汇率↓ → 本国商品更有竞争力 → NX↑ → AE↑
>
> **为什么不能用"替代效应"解释**：
> - 微观需求曲线：一种商品涨价 → 消费者转向该商品的替代品 → 该商品需求量下降
> - **总体价格水平上升意味着所有商品和服务的价格普遍上涨**，消费者无法在所有商品之间进行替代
> - AD曲线必须通过宏观层面的三个效应（财富、利率、国际贸易）来解释

---

**Q12.** 2020年新冠疫情冲击全球经济。

**(a)** 从AD角度，分析疫情如何影响总需求的各个组成部分。

> **答题要点**：
> - **C（消费）**：封锁措施 → 消费支出大幅下降；对未来收入预期悲观（YD^e↓） → 消费进一步下降
> - **I（投资）**：不确定性↑ → 企业推迟或取消投资计划；预期未来产出 Y^e↓ → I↓
> - **G（政府购买）**：各国政府增加支出（抗疫、补贴），G可能↑
> - **NX（净出口）**：全球供应链中断 → 贸易量↓；外国收入 Y*↓ → 出口需求↓
> - **综合**：C↓、I↓、NX↓ 共同导致AD大幅左移

**(b)** 用AD图描绘疫情冲击，并说明政府财政刺激（如发放现金）如何影响AD。

> **答题要点**：
> - 画出初始AD曲线
> - 疫情冲击：AD左移（AD₀ → AD₁），价格水平和产出均下降
> - 财政刺激（现金补贴）：
>   - 属于**扩张性财政政策**
>   - 增加家庭可支配收入 → C↑
>   - AD右移（AD₁ → AD₂），部分抵消初始冲击
> - 图示应标注：AD₀、AD₁、AD₂，以及对应的价格水平和产出变化

---

**Q13. 概念辨析**：解释"沿AD曲线移动（Movement along AD）"与"AD曲线平移（Shift of AD）"的区别。对以下每个事件判断属于哪种情况：

> **(a) 物价水平（CPI）下降5%**：
> **沿AD曲线移动**。P变化是AD曲线横轴变量，P↓使经济沿AD曲线向下移动（AE↑）。
>
> **(b) 央行降低利率**：
> **AD曲线右移**。货币政策（MS↑ → r↓）是外部因素，在每一P水平下AE都更高。
>
> **(c) 消费者对未来经济变得悲观**：
> **AD曲线左移**。预期YDe↓ → C↓，在每一P水平下AE都更低。
>
> **(d) 中国的主要贸易伙伴国陷入衰退**：
> **AD曲线左移**。Y*↓ → 中国出口↓ → NX↓，在每一P水平下AE都更低。

---

## 六、重点公式汇总

| 公式 | 内容 |
|------|------|
| 国民收入恒等式 | $Y = C + I + G + NX$ |
| 消费函数 | $C = f(YD, YD^e, r, \text{Wealth}, P)$ |
| 投资函数 | $I = f(r, Y, Y^e, \text{Tax policy})$ |
| 净出口函数 | $NX = f(e, Y, Y^*, \text{Tastes}, \text{Trade policy})$ |
| 实际汇率 | $\varepsilon = \dfrac{e \times P}{P^*}$ |
| 政府支出乘数 | $\dfrac{\Delta Y}{\Delta G} = \dfrac{1}{1 - MPC}$ |

---

## 七、易错点辨析

| 易混淆概念 | 正确理解 |
|------------|----------|
| **AE vs AD** | AE是特定P下的支出水平（点），AD是P-AE关系的整条曲线 |
| **Movement vs Shift** | P变 → Movement along AD；G/T/MS/预期/国外变量变 → Shift of AD |
| **微观vs宏观需求曲线** | 微观可用替代效应解释；宏观**不能**，需用财富/利率/贸易三大效应 |
| **AD向下倾斜 ≠ 需求定律** | 需求定律是微观概念；AD斜率由三大宏观效应决定 |
| **财政vs货币政策** | 财政政策 = G和T（政府执行）；货币政策 = MS（央行执行） |

---

*本笔记基于 ECO2021 April 7, 2026 Aggregate Demand PPT 整理，结合期末考试题型设计模拟题。*
