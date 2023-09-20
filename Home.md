Welcome to the react-lightweight wiki!


## pancake-frontend

pancake-frontend/packages/uikit/src/components/Chart/PairPriceChart.tsx

```js
SwapLineChart
```

pancake-frontend/packages/uikit/src/widgets/RoiCalculator/PriceChart.tsx

```
export const PriceChart = memo(function PriceChart({
  prices,
}: Props) {
    prices && prices.length ? (
        <SwapLineChart
          data={prices}
```

pancake-frontend/packages/uikit/src/widgets/RoiCalculator/RoiCalculator.tsx

```
export function RoiCalculator({
  prices,

  const priceChart = (
    <Section title={t("History price")}>
      <PriceInvertSwitch baseCurrency={currencyA} onSwitch={onSwitchBaseCurrency} />
      <PriceChart
        prices={useMemo(
          () =>
            prices?.pairPriceData?.map((p) => ({ ...p, value: invertPrice ? p.value : p.value > 0 ? 1 / p.value : 0 })),
          [invertPrice, prices]
        )}
```

/uikit/src/widgets/RoiCalculator/RoiCalculatorModal.tsx

```
export function RoiCalculatorModal({
  ...rest

     <RoiCalculator {...rest} />
```


uikit/src/widgets/RoiCalculator/index.stories.tsx

```js
import { CurrencyAmount, Price } from "@pancakeswap/sdk";
  <RoiCalculatorModal
          price={
            new Price({
              baseAmount: CurrencyAmount.fromRawAmount(ethereumTokens.usdc, "1564567634"),
              quoteAmount: CurrencyAmount.fromRawAmount(ethereumTokens.weth, "1000000000000000000"),
            })
          }
```

pancake-frontend/packages/uikit/src/components/LiquidityChartRangeInput/index.stories.tsx

```js

import { CurrencyAmount, Price } from "@pancakeswap/sdk";
const { formattedData } = useDensityChartData({ tickCurrent, liquidity, feeAmount, currencyA, currencyB, ticks });

      <LiquidityChartRangeInput
        // price={0.0006380911608100259}
        price={
          new Price({
            baseAmount: CurrencyAmount.fromRawAmount(bscTokens.bnb, "15671741929954778"),
            quoteAmount: CurrencyAmount.fromRawAmount(bscTokens.cake, "10000000000000"),
          })
        }


          <Chart
            data={{ series: formattedData, current: price }}
```

uikit/src/components/LiquidityChartRangeInput/hooks.ts

```
import { computeSurroundingTicks } from "./utils";
export function useDensityChartData(poolInfo: {
  const { data: ticks = [] } = usePoolActiveLiquidity(poolInfo);

export function usePoolActiveLiquidity({
```

uikit/src/components/LiquidityChartRangeInput/utils.ts

```
import { tickToPrice } from "@pancakeswap/v3-sdk";

    const currentTickProcessed: TickProcessed = {
      liquidityActive: previousTickProcessed.liquidityActive,
      tick,
      liquidityNet: BigInt(sortedTickData[i].liquidityNet),
      price0: tickToPrice(token0, token1, tick).toFixed(PRICE_FIXED_DIGITS),
    };
```

