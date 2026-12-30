# BEpusdt v1.24.4 · USDC · Bitpont

**Optional external checkout theme for staging.** LiMiT adapted BEpusdt’s official theme for buyers who have assets on a different network. Bitpont is a LiMiT product and may [earn a fee](https://www.bitpont.com/fees/). No affiliation with the BEpusdt maintainers is implied.

## Try it without rebuilding

1. Use a separate staging instance of [BEpusdt v1.24.4](https://github.com/v03413/BEpusdt/releases/tag/v1.24.4). Record the current theme and back up any existing external checkout files. Keep this archive outside the live server until reviewed.
2. Locate the service’s **working directory**. If it has no `static/checkout` folder, copy the complete `static/checkout` folder from this package there. It includes the unchanged `official` and `langge` themes because BEpusdt uses the external directory in place of its embedded collection. Existing external themes require a different procedure. Keep them intact, check that `official` matches v1.24.4 and copy only the new `bitpont` folder beside it. Stop if that name is already in use.
3. Restart the staging service. In **API设置 → 前台收银模板**, select **USDC · Bitpont** and save. This theme requires no environment flag, changes to payment addresses or Bitpont API keys. The [separate upstream proposal](https://github.com/v03413/BEpusdt/pull/251) uses an environment flag on the original theme.
4. Use a fresh, unassigned staging order. Select USDC and a supported network. Expand **Need USDC on this network?**. The links should match the table. Change to a different currency or network and confirm the panel disappears. Proceed to the QR screen without paying and confirm that it has no funding options.
5. Roll back by selecting the previous theme and saving. Before removing any files, confirm that the original theme renders again. If restoring the previous external directory or embedded collection, restart the service afterwards.

| Checkout choice | Swap | Bridge |
| --- | --- | --- |
| USDC on Solana | [USDT to USDC](https://www.bitpont.com/swap/usdt/usdc/) | [USDC from Polygon](https://www.bitpont.com/bridge/polygon/usdc/solana/usdc/) |
| USDC on Arbitrum | [ETH to USDC](https://www.bitpont.com/swap/arbitrum/eth/usdc/) | [USDC from Solana](https://www.bitpont.com/bridge/solana/usdc/arbitrum/usdc/) |

The buyer must use their own wallet, check the destination network, gas, fees and minimum output, then return to pay the exact invoice separately. A bridge can take longer than the invoice lasts. Start a fresh order after expiry. No wallet address, order amount, tracking ID or invoice reference is included in the four fixed URLs. The theme sends no automatic Bitpont requests.

## 中文安装说明

这是 LiMiT 为 BEpusdt v1.24.4 制作的可选第三方模板。Bitpont 是 LiMiT 的产品，可能收取费用。请先在测试环境验证。

1. 记录当前模板，备份已有外部模板。若服务工作目录中没有 `static/checkout`，请复制本包的整个 `static/checkout` 目录。外部目录会替代内嵌模板，因此必须保留原有模板。已有外部目录时，确认 `official` 为原版 v1.24.4 后，仅新增 `bitpont` 子目录，不要覆盖同名目录。
2. 重启测试服务，在 **API设置 → 前台收银模板** 选择 **USDC · Bitpont** 并保存。此独立模板无需设置环境变量。
3. 新建尚未分配地址的测试订单，选择 Solana 或 Arbitrum 上的 USDC。展开备款说明，核对两个入口。切换币种后入口应消失。进入二维码页面时不应出现备款选项。无需实际付款。
4. 备款仅用于买家自己的钱包。请勿使用商户收款地址。核对网络、手续费、燃料费及最低到账量，到账后返回单独付款。若已超时，请重新下单。
5. 回退时先切换并保存原模板，确认正常显示后再恢复原目录并重启服务。

## Provenance and checks

Modified on 30 December 2026 by the Bitpont project at LiMiT, with AI assistance. The six files in `static/checkout/bitpont` adapt [the official v1.24.4 template](https://github.com/v03413/BEpusdt/tree/8a91be6a155c28cc07db18aaad0ecd06aae71582/static/checkout/official) under the accompanying GNU GPL v3. Existing notices and third-party asset licenses remain in effect. The theme uses the official local icons and libraries. It adds localized funding options and order-state checks. No change to payment processing or settlement is required.

The release router rendered all three templates locally. Browser tests used simulated order responses and blocked external traffic. Public quote checks were unsigned. No device, merchant deployment, payment or revenue was verified. Recheck template compatibility before a BEpusdt upgrade.
