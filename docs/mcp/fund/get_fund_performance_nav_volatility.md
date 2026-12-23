# 基金净值波动

[业务导航](README.md)

> **info**
> 工具名：`get_fund_performance_nav_volatility`
>
> 对应 REST 端点：[`GET /api/fund/performance/nav-volatility`](../../api/fund/fund-performance.md#performance-nav-volatility--基金净值波动)


## 工具描述

> 批量查询基金净值波动 RSI。返回上游原值（0 至 1 比例、四位小数，如 0.6589），与历史指标 rsi_pct 的百分数口径相差 100 倍，不做本地换算；响应不带顶层 timestamp。

## 参数

| 参数 | 类型 | 必填 | 默认 | 说明 |
|---|---|---|---|---|
| `thscodes` | string | 是 | — | 1 至 20 个完整基金代码，用英文逗号分隔。 |

## 调用示例

```text
工具：get_fund_performance_nav_volatility
参数：
  - thscodes: "510300.SH,158001.SZ"
```

## 返回

通过 `data.item[]` 返回 `thscode` 与 `rsi`，响应不带顶层 `timestamp`。字段见 [基金净值波动](../../api/fund/fund-performance.md#performance-nav-volatility--基金净值波动)。
