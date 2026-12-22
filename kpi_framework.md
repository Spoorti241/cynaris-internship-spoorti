# KPI Framework – Retail Business

## 1. Business Domain

Retail and E-commerce

## 2. Objective

The objective is to monitor sales, profitability, customer activity, discounts and delivery performance using meaningful Key Performance Indicators (KPIs).

## 3. KPI Definitions

| No. | KPI                   | Formula                                 | Owner              | Frequency | Target        | Type    |
| --- | --------------------- | --------------------------------------- | ------------------ | --------- | ------------- | ------- |
| 1   | Total Sales           | SUM(Sales)                              | Sales Manager      | Monthly   | Growth >= 10% | Lagging |
| 2   | Total Profit          | SUM(Profit)                             | Finance Manager    | Monthly   | Growth >= 12% | Lagging |
| 3   | Profit Margin         | Profit / Sales \* 100                   | Finance Manager    | Monthly   | >= 15%        | Lagging |
| 4   | Total Orders          | DISTINCTCOUNT(Order ID)                 | Sales Manager      | Weekly    | Growth >= 10% | Lagging |
| 5   | Average Order Value   | Sales / Total Orders                    | Marketing Manager  | Monthly   | Growth >= 5%  | Lagging |
| 6   | Total Quantity Sold   | SUM(Quantity)                           | Operations Manager | Weekly    | Growth >= 10% | Lagging |
| 7   | Average Discount      | AVERAGE(Discount)                       | Pricing Manager    | Weekly    | <= 15%        | Leading |
| 8   | Average Shipping Days | Average of Ship Date - Order Date       | Logistics Manager  | Weekly    | <= 4 days     | Lagging |
| 9   | Active Customers      | DISTINCTCOUNT(Customer ID)              | CRM Manager        | Monthly   | Growth >= 10% | Lagging |
| 10  | Sales Growth          | Current Period Sales vs Previous Period | Business Head      | Monthly   | >= 10%        | Lagging |

Note: Targets are proposed business targets for this learning project, not actual company benchmarks. Growth targets are compared with the previous equivalent period.

## 4. Leading and Lagging Indicators

### Leading Indicators

Leading indicators help predict future business performance.

- Average Discount: Helps understand pricing decisions and their possible impact on future sales and profit.
- Marketing campaign activity can also be monitored as a leading indicator, although it is not included in the selected ten KPIs.

### Lagging Indicators

Lagging indicators measure results that have already happened.

- Total Sales
- Total Profit
- Profit Margin
- Total Orders
- Average Order Value
- Total Quantity Sold
- Average Shipping Days
- Active Customers
- Sales Growth

## 5. SMART KPI Criteria

SMART stands for:

- Specific: Clearly defines what needs to be measured.
- Measurable: Can be calculated using data.
- Achievable: Target should be realistic.
- Relevant: Supports business objectives.
- Time-bound: Has a specific measurement period.

## 6. Importance of KPI Design

KPIs help businesses measure performance, identify problems, monitor targets and make data-driven decisions.

Retail companies use KPIs to understand sales trends, customer behaviour, profit margins and delivery performance.

## 7. Conclusion

This KPI framework helps a retail business monitor important performance areas. A Power BI dashboard makes it easier for managers to understand business performance and take corrective actions.
