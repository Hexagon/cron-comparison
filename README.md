# cron-comparison

Automated benchmark of all JavaScript `cron` implementations, using [Renovate](https://github.com/renovatebot/renovate) and [GitHub Actions](https://docs.github.com/en/actions).

## Running locally

Run benchmark and show output in console

`npm run benchmark`

Run benchmark and update readme with results

`npm run update-readme`

## Credits

- Hexagon (Creator)
- sheerlox (Automated benchmark, Cleanup)

## Latest results

Tests performed at 2026-12-02T22:16:02.041Z

Tested libraries ([npm trends](https://npmtrends.com/cron-vs-croner-vs-cronosjs-vs-node-cron-vs-node-schedule)):

- [cron](https://github.com/kelektiv/node-cron) `v4.4.2`
- [croner](https://github.com/hexagon/croner) `v11.0.1`
- [cronosjs](https://github.com/jaclarke/cronosjs) `v1.7.1`
- [node-cron](https://github.com/node-cron/node-cron) `v4.6.0`
- [node-schedule](https://github.com/node-schedule/node-schedule) `v2.1.2`

#### Pattern `0 0 0 L 2 *`

```
Tests

cron            - FAIL  - Error: Unknown alias: l
croner          - OK    - 2027-02-28 00:00:00
cronosjs        - OK    - 2027-02-28 00:00:00
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2027-02-28 00:00:00

Benchmark (only OK)

croner          x 53,749 ops/sec ±0.75% (99 runs sampled)
cronosjs        x 121,575 ops/sec ±0.33% (99 runs sampled)
node-schedule   x 1,492 ops/sec ±0.40% (99 runs sampled)

Fastest is cronosjs
```

#### Pattern `0 0 0 * 2 5#L`

```
Tests

cron            - FAIL  - Error: Unknown alias: l
croner          - OK    - 2027-02-26 00:00:00
cronosjs        - FAIL  - Error: Field item invalid format
node-cron       - FAIL  - Error: 5#L is a invalid expression for week day
node-schedule   - FAIL  - TypeError: Cannot read properties of null (reading 'nextInvocation')

Benchmark (only OK)

croner          x 33,152 ops/sec ±0.24% (97 runs sampled)

Fastest is croner
```

#### Pattern `0 0 0 * 12 5#2`

```
Tests

cron            - FAIL  - Error: Field (dayOfWeek) cannot be parsed
croner          - OK    - 2026-12-11 00:00:00
cronosjs        - OK    - 2026-12-11 00:00:00
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2026-12-11 00:00:00

Benchmark (only OK)

croner          x 51,204 ops/sec ±2.25% (96 runs sampled)
cronosjs        x 105,628 ops/sec ±1.12% (95 runs sampled)
node-schedule   x 17,313 ops/sec ±1.16% (95 runs sampled)

Fastest is cronosjs
```

#### Pattern `0 0 0 L 12 5-6#3`

```
Tests

cron            - FAIL  - Error: Unknown alias: l
croner          - OK    - 2026-12-18 00:00:00
cronosjs        - OK    - 2026-12-18 00:00:00
node-cron       - FAIL  - Error: 5-6#3 is a invalid expression for week day
node-schedule   - FAIL  - TypeError: Cannot read properties of null (reading 'nextInvocation')

Benchmark (only OK)

croner          x 40,411 ops/sec ±0.08% (99 runs sampled)
cronosjs        x 86,551 ops/sec ±1.05% (95 runs sampled)

Fastest is cronosjs
```

#### Pattern `1 2 3 4 5 6`

```
Tests

cron            - OK    - 2027-05-01 03:02:01
croner          - OK    - 2027-05-01 03:02:01
cronosjs        - OK    - 2027-05-01 03:02:01
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2027-05-01 03:02:01

Benchmark (only OK)

cron            x 6,429 ops/sec ±0.77% (89 runs sampled)
croner          x 66,916 ops/sec ±1.86% (100 runs sampled)
cronosjs        x 86,923 ops/sec ±0.53% (97 runs sampled)
node-schedule   x 9,226 ops/sec ±0.34% (100 runs sampled)

Fastest is cronosjs
```

#### Pattern `*/3 */3 */3 * * *`

```
Tests

cron            - OK    - 2026-12-03 00:00:00
croner          - OK    - 2026-12-03 00:00:00
cronosjs        - OK    - 2026-12-03 00:00:00
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2026-12-03 00:00:00

Benchmark (only OK)

cron            x 8,376 ops/sec ±0.50% (97 runs sampled)
croner          x 61,149 ops/sec ±2.69% (96 runs sampled)
cronosjs        x 43,063 ops/sec ±0.63% (98 runs sampled)
node-schedule   x 34,872 ops/sec ±0.35% (100 runs sampled)

Fastest is croner
```

#### Pattern `0 0 0 29 2 1`

```
Tests

cron            - OK    - 2027-02-01 00:00:00
croner          - OK    - 2027-02-01 00:00:00
cronosjs        - OK    - 2027-02-01 00:00:00
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2027-02-01 00:00:00

Benchmark (only OK)

cron            x 8,529 ops/sec ±2.04% (94 runs sampled)
croner          x 65,433 ops/sec ±3.19% (95 runs sampled)
cronosjs        x 86,302 ops/sec ±0.65% (98 runs sampled)
node-schedule   x 18,583 ops/sec ±0.08% (100 runs sampled)

Fastest is cronosjs
```

#### Pattern `0 0 0 29 2 *`

```
Tests

cron            - OK    - 2028-02-29 00:00:00
croner          - OK    - 2028-02-29 00:00:00
cronosjs        - OK    - 2028-02-29 00:00:00
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2028-02-29 00:00:00

Benchmark (only OK)

cron            x 2,566 ops/sec ±0.17% (99 runs sampled)
croner          x 53,851 ops/sec ±3.56% (96 runs sampled)
cronosjs        x 91,954 ops/sec ±0.64% (99 runs sampled)
node-schedule   x 505 ops/sec ±0.12% (96 runs sampled)

Fastest is cronosjs
```

#### Pattern `15 15 */3 * * *`

```
Tests

cron            - OK    - 2026-12-03 00:15:15
croner          - OK    - 2026-12-03 00:15:15
cronosjs        - OK    - 2026-12-03 00:15:15
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2026-12-03 00:15:15

Benchmark (only OK)

cron            x 4,234 ops/sec ±0.38% (99 runs sampled)
croner          x 62,409 ops/sec ±0.27% (99 runs sampled)
cronosjs        x 53,373 ops/sec ±4.27% (97 runs sampled)
node-schedule   x 4,934 ops/sec ±0.20% (99 runs sampled)

Fastest is croner
```

#### Pattern `15 15 */3 */10 10 *`

```
Tests

cron            - OK    - 2027-10-01 00:15:15
croner          - OK    - 2027-10-01 00:15:15
cronosjs        - OK    - 2027-10-01 00:15:15
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2027-10-01 00:15:15

Benchmark (only OK)

cron            x 3,829 ops/sec ±0.57% (100 runs sampled)
croner          x 58,494 ops/sec ±0.23% (99 runs sampled)
cronosjs        x 79,453 ops/sec ±0.22% (96 runs sampled)
node-schedule   x 4,006 ops/sec ±0.32% (99 runs sampled)

Fastest is cronosjs
```

#### Pattern `15 15 */3 * 10 SUN,MON,TUE`

```
Tests

cron            - OK    - 2027-10-03 00:15:15
croner          - OK    - 2027-10-03 00:15:15
cronosjs        - OK    - 2027-10-03 00:15:15
node-cron       - FAIL  - 1970-01-01 00:00:00
node-schedule   - OK    - 2027-10-03 00:15:15

Benchmark (only OK)

cron            x 3,577 ops/sec ±4.03% (97 runs sampled)
croner          x 49,771 ops/sec ±0.22% (99 runs sampled)
cronosjs        x 63,408 ops/sec ±0.07% (100 runs sampled)
node-schedule   x 2,927 ops/sec ±0.31% (98 runs sampled)

Fastest is cronosjs
```

## Test summary

|    Library    | OK  | FAIL |        % OK        |
| :-----------: | :-: | :--: | :----------------: |
|     cron      |  7  |  4   | 63.63636363636363% |
|    croner     | 11  |  0   |        100%        |
|   cronosjs    | 10  |  1   | 90.9090909090909%  |
|   node-cron   |  0  |  11  |         0%         |
| node-schedule |  9  |  2   | 81.81818181818183% |
