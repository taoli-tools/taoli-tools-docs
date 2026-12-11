---
title: Binance 设置 - Taoli Tools 使用手册
description: 配置 Binance 币安交易所 API,支持现货、合约、杠杆交易和美股
head:
  - - meta
    - name: keywords
      content: Binance,币安,CEX,现货交易,永续合约,美股,Taoli Tools,API 配置
---

# Binance

返佣：19.99%+

邀请码：`TAOLITOOLS`

邀请链接：[https://www.binance.com/join?ref=TAOLITOOLS](https://www.binance.com/join?ref=TAOLITOOLS)

老用户换绑码：`TAOLIBACK`

换绑链接：[https://www.binance.com/zh-CN/activity/referral/bind-ref](https://www.binance.com/zh-CN/activity/referral/bind-ref)

> [!WARNING]
> 因 Binance API 限制，必须解除浏览器的跨域限制才可以使用，教程在 [解除浏览器跨域限制](../disable-browser-cors/)

> [!TIP]
> Binance API 有使用地区限制。如果当前所在地区无法正常调用，可以将 Taoli Tools [部署到服务器](../installation/)。推荐选择日本、韩国等地区的服务器，不受地区限制且延迟较低。

1. 打开「API 管理」页面 [https://www.binance.com/my/settings/api-management](https://www.binance.com/my/settings/api-management)
2. 点击「创建 API」，类型选择「系统生成」

   ![image.png](binance/image.png)

3. 点击「编辑权限」，勾选以下权限并保存。需要填写「只访问受信任的 IP」，或者取消勾选「默认安全限制」，才可以勾选 API 权限。在更改账户类型后，需要重新创建 API Key。
   1. 如果是经典账户，则权限如下：

      ![image.png](binance/image-2.png)

   2. 如果是统一账户，则权限如下：

      ![image.png](binance/image-3.png)

4. 在合约交易页面 [https://www.binance.com/futures/BTCUSDT](https://www.binance.com/futures/BTCUSDT) 点击右上角齿轮。仓位模式选择「单向持仓」。

   ![image.png](binance/image-1.png)

## 美股

Binance 的美股是券商托管的真实股票，和现货里的代币化股票（bStock）不是一回事。

- 美股归在现货里，BASE 带 `us:` 前缀，比如 `us:AAPL/USDC`、`us:SPY/USDC`，快捷配对写成 `BN-S:us:AAPL/USDC`。
- 第一次使用前要先在 Binance App 里开通美股交易（同意美股交易的免责声明），开通后一两分钟内生效。经典账户和统一账户都可以用，API Key 权限和现货一样。
- 只能用 USDC 交易，资金全部在「资金账户」里：买入从资金账户扣 USDC，卖出所得、撤单退款和持有的股票也都在资金账户。所以要先把 USDC 划转到资金账户才能买入。设置页里的余额显示为「Binance Stock」，即资金账户的总额。
- 只能先买后卖，不能做空。
- 每笔下单金额不低于 5 美元，实测每笔订单最低收 0.17 USDC 手续费，小额交易手续费占比很高。
- 市价单实际以盘口价格下限价单，3 秒内没有全部成交就撤掉剩余部分，已成交的部分照常计入。
- 支持常规时段、盘前盘后和夜盘交易，休市时不能下单。部分股票在盘前盘后和夜盘不支持碎股，下单会被拒。
- 美股没有 K 线。
