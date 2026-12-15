# dsh-balance-ball

[![npm version](https://img.shields.io/npm/v/dsh-balance-ball?color=4c8bf5)](https://www.npmjs.com/package/dsh-balance-ball)
[![npm downloads](https://img.shields.io/npm/dm/dsh-balance-ball)](https://www.npmjs.com/package/dsh-balance-ball)
[![License: MIT](https://img.shields.io/npm/l/dsh-balance-ball)](https://github.com/StarRob1n/dsh-account-balance/blob/main/LICENSE)
[![awesome-dsh-plugin](https://img.shields.io/badge/awesome--dsh--plugin-%E5%B7%B2%E6%94%B6%E5%BD%95-8a2be2)](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)

DeepSeek Harness 插件：一个可拖动的悬浮球，常驻显示你的 **DeepSeek 账户余额**，点击展开详情面板，查看今日消耗、实时价格、工作日价格区间和 token 消耗估算。

![悬浮球](https://raw.githubusercontent.com/StarRob1n/dsh-account-balance/main/assets/screenshot-ball.png)

![详情面板](https://raw.githubusercontent.com/StarRob1n/dsh-account-balance/main/assets/screenshot-panel.png)

## 功能

- **悬浮球**：圆形、可拖动，位置会记住（重启 DSH 后回到上次位置）；颜色随余额状态变化（绿=充足、黄=少于10元、红=耗尽），同时标注当前是高峰还是空闲时段
- **详情面板**：点击悬浮球展开，可固定、跟随悬浮球移动；面板放在球上方或下方由可用空间自动决定，并在窗口边缘自动夹紧
- **账户余额**：充值钱包 + 赠送钱包（OAuth 登录专用，非 API key 余额）；标题后的 🌐 打开官网用量明细，底部「去充值」直达充值页
- **今日消耗**：从本机 `cost-meter` 日账读取当天的花费、调用次数与 token 数（本地记录，非官方账单）；当天没有记录时显示账本最后记录的日期
- **手动刷新**：面板右上角的刷新按钮会强制重新抓取定价并清掉日账缓存，重新拉取余额与今日消耗（刷新中显示加载状态）
- **实时价格**：从 DeepSeek 官方定价页自动抓取 Flash / Pro 的输入输出单价，每 6 小时自动更新
- **工作日价格区间**：阶梯图展示工作日 9-12、14-18 高峰时段与其余空闲时段的价格，标注当前时段
- **消耗估算区间**：按缓存命中/未命中给出"还能用多少 token"的乐观~悲观区间

## 安装

### 方式一：npm

```bash
dsh plugin add dsh-balance-ball
```

### 方式二：GitHub

```bash
dsh plugin add github:StarRob1n/dsh-account-balance
```

如果你的 DSH profile 不叫默认名字，加上 `--profile <名字>` 指定（profile 名字就是 `~/.dsh/profiles/` 下的目录名）。

安装后重启 DSH，右下角会出现悬浮球。

## 注意事项

1. **需要 OAuth 登录**：本插件读取的是 `deepseek-account`（平台登录）的账户余额，不是 API key 余额。如果你只有 API key、没有账号登录，余额会显示不可用。
2. **价格来源**：价格从 DeepSeek 官方定价页（`api-docs.deepseek.com`）抓取，每 6 小时自动刷新，也可点面板内的"刷新"按钮手动更新。若抓取失败，会回退到内置的兜底参考价，并明确标注。
3. **估算仅供参考**：token 消耗估算假设输入:输出 ≈ 3:1，给出"全缓存命中 ~ 全未命中"区间，实际消耗介于两者之间。

## 兼容性

- DSH >= 0.2.0
- Node >= 20

## License

MIT
