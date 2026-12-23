# `hithink-finance fund nav-volatility`

## 命令

```bash
hithink-finance fund nav-volatility --thscodes 510300.SH,158001.SZ --output result.json --format json
hithink-finance fund nav-volatility --codes-file codes.txt --output result.json --format json
```

## 参数

| 参数                     | 必填 | 说明                                                                        |
| ------------------------ | ---- | --------------------------------------------------------------------------- |
| `--thscodes <codes>`     | 是   | 1-20 comma-separated fund thscodes                                          |
| `--output <path>`        | 否   | write the response or data rows to a file                                   |
| `--file-format <format>` | 否   | output file format (requires --output)；可选: json, ndjson, csv；默认: json |

## 结果与字段语义

响应中的时间戳采用毫秒级 Unix 时间戳，时区按 `Asia/Shanghai`。

- `thscode` 是基金唯一标识，必须保留市场后缀。收益率、占比和回撤字段为百分数原值。
- 区间收益、最大回撤、最新净值快照和净值波动支持每批 1 至 20 只。用英文逗号分隔完整代码，按首次出现的请求顺序返回有数据的基金，重复代码只计一次查询。批次全未知返回 `3001`，查询成功但全批无可用数据返回 `3002`。

批量查询上游最新净值波动指标 `rsi`。`rsi` 为上游表格原值，采用 0 至 1 比例、四位小数，例如 `0.6589`；与历史业绩指标接口的 `rsi_pct` 百分数口径（例如 `65.89`）相差 100 倍，服务不做本地换算。响应不带顶层 `timestamp`。

缺少参数返回 `1001`，同时提供隐藏的 `thscode` 与 `thscodes` 返回 `1004`。格式错误返回 `1002`，超过 20 个输入代码返回 `1003`，全部代码未知返回 `3001`，查询成功但全批无有效值返回 `3002`。

### 业务数据示例（CLI data）

```json
{
  "item": [
    {
      "thscode": "510300.SH",
      "rsi": 0.6589
    },
    {
      "thscode": "158001.SZ",
      "rsi": 0.4504
    }
  ]
}
```

### 返回字段

`data` 只有 `item`，无顶层 `timestamp`。`data.item[]` 字段：

| 字段      | 类型   | 说明                                                                                                    |
| --------- | ------ | ------------------------------------------------------------------------------------------------------- |
| `thscode` | string | 带市场后缀的完整基金代码。                                                                              |
| `rsi`     | number | 净值波动 RSI 上游原值，0 至 1 比例、四位小数；与历史 `rsi_pct` 百分数口径不同，无有效值时不输出该基金。 |

## 批量与输入

- 支持 `--codes-file` 或 `--codes-stdin` 读取多 thscode；不要同时用 `--api-key-stdin` 和 `--codes-stdin`。
