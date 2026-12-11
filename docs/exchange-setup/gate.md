---
title: Gate 设置 - Taoli Tools 使用手册
description: 配置 Gate 交易所 API,支持现货、合约、杠杆交易和美股,最高 70% 返佣
head:
  - - meta
    - name: keywords
      content: Gate,CEX,现货交易,永续合约,杠杆交易,美股,Taoli Tools,API 配置
---

# Gate

返佣：合约 64%，现货 60%。注册后把 Gate UID 发给 [Aliez Ren](https://telegram.me/aliez_ren)，并在 App 里确认升级为超级代理，即可登记返佣。（使用 API 下单时，合约 44%，现货 40%）

邀请码：`TAOLITOO`

邀请链接：[https://www.gate.com/share/taolitoo](https://www.gate.com/share/taolitoo)

> [!WARNING]
> 因 Gate API 限制，必须解除浏览器的跨域限制才可以使用，教程在 [解除浏览器跨域限制](../disable-browser-cors/)

> [!WARNING]
> Gate 杠杆交易有 bug：有一定概率不能自动借币，重试就可以；还有一定概率不能自动还币，需要手动还币

1. 首先升级到统一账户：[https://www.gate.com/myaccount/myfunds/spot](https://www.gate.com/myaccount/myfunds/spot)

   ![image.png](gate/image.png)

2. 打开一个合约交易页面，比如 [https://www.gate.com/futures/USDT/BTC_USDT](https://www.gate.com/futures/USDT/BTC_USDT)
3. 点击右上角齿轮按钮
4. 设置「账户模式」为「跨币种保证金模式」或「组合保证金模式」，设置「持仓模式」为「单向持仓」

   ![image.png](gate/image-3.png)

5. 打开 API Key 管理页面：[https://www.gate.com/myaccount/api_key_manage](https://www.gate.com/myaccount/api_key_manage)
6. 点击创建 API Key，按照下图设置。

   ![image.png](gate/image-1.png)

7. 如果下单时遇到额度限制（RISK_LIMIT_EXCEEDED），可以在下图位置调整风险限额。

   ![image.png](gate/image-2.png)

8. Gate 市价买入现货（或现货杠杆）传入的参数是 U 的数量，而不是币的数量，所以可能会导致实际成交数量和设置的 Size 略微有些出入。

9. API 的 TradFi 功能需要先在交易所里同意相关条款才会出现。TradFi 的关仓和开仓 Size 如果不一致，可能会导致 P&L 计算出错。

## 美股

Gate 的美股是券商托管的真实股票，和现货里的代币化股票（xStock）不是一回事。

- 美股归在现货里，BASE 带 `us:` 前缀，比如 `us:AAPL/USDT`、`us:SPY/USDT`，快捷配对写成 `GT-S:us:AAPL/USDT`。
- 第一次使用前要先在 Gate App 里开通股票交易。
- 股票账户是独立的资金账户，要先把 USDT 从现货账户划转到股票账户才能买入。设置页里的余额显示为「Gate Stock」。
- 价格按美元计，和 USDT 按 1:1 结算。只支持美股，港股、韩股和日股按当地货币计价，没法和其他以美元计价的交易对比价。
- 只能先买后卖，不能做空。
- 市价单在夜盘也能成交。
- 股票下单频率限制比较严，被限制时 Taoli Tools 会自动等待重试，下单可能会慢几秒。
- 股票盘口靠轮询获取，同时运行的 Gate 美股交易对不要超过 9 个，否则盘口刷新不及时，会提示价格过期而不下单。
- 美股没有 K 线。
