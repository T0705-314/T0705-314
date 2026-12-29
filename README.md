[![数据分析作品集，查看四份在线交互报告](docs/portfolio.svg)](https://t0705-314.github.io/T0705-314/)

应用统计硕士在读，正在寻找**数据分析实习**。我关心一个结论能不能经得起追问，比如换一个分母、换一个基准，或者只用当时已知的数据，结论还成立吗？

**[打开交互作品集 ↗](https://t0705-314.github.io/T0705-314/)**　每份报告都可以直接在浏览器里查看，源码和结果表可单独核对。

### 毕业论文

**[新能源股票选模](https://github.com/T0705-314/StockModelMatch)**　R、随机森林、XGBoost、逻辑回归　[查看逐股对照 ↗](https://t0705-314.github.io/StockModelMatch/report.html)

用指数和 55 只股票的行情构建 51 项量价指标，比较三种分类模型。在 15 只验证股中，9 只选中最优模型，含 1 只并列。逐股等权后，推荐方案的平均准确率为 66.00%，略低于固定使用逻辑回归的 66.24%。[核对论文原表](https://github.com/T0705-314/StockModelMatch/blob/main/docs/methods.md)

### Kaggle 公开数据练习

**[Olist 电商配送与评价](https://github.com/T0705-314/OlistDelivery)**　SQL 多表关联、分层比较　[查看评价时点 ↗](https://t0705-314.github.io/OlistDelivery/)

从 99,441 笔订单出发，先解决商品和评价重复计数，再核对承诺送达日。逾期订单的低分率在全部评价中为 62.42%，仅看签收后回复的评价时为 19.44%。

**[零售顾客复购](https://github.com/T0705-314/RetailCohorts)**　SQL 窗口函数、同期群分析　[切换观察窗口 ↗](https://t0705-314.github.io/RetailCohorts/)

整理 541,909 行交易，按顾客和购买日去重。在观察满 90 天的 3,368 人中，1,523 人再次购买，复购率为 45.22%。可按首购月份和市场复核分母。

**[共享单车需求预测](https://github.com/T0705-314/BikeDemandLab)**　Python、NumPy、时间序列　[查看每周误差 ↗](https://t0705-314.github.io/BikeDemandLab/)

连续 52 周模拟周一排班前的预测。与近四周同日均值相比，岭回归日均绝对误差下降 5.62%，在 29 周表现更好。[查看未来数据隔离测试](https://github.com/T0705-314/BikeDemandLab/blob/main/tests/test_forecast.py)

---

三份公开数据练习均使用 AI 辅助开发，附数据来源、复现步骤和自动测试。
