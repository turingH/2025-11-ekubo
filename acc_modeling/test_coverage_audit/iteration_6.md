📜 Iteration 6 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 阅读 Router.t.sol、SwapTest.t.sol、SolvencyInvariantTest.t.sol：覆盖单路径 swap、exactInput/Output、router 权限检查、基本 solvency invariant。
- 状态转移映射：deposit → router exactInput（单池）→ collectFees；或 swap → skim → collect。
- 边界：部分测试包含 zero-for-one 与 one-for-zero 两侧、tick 边界跳变、fee-on-transfer 模拟（仅限部分 stub）。
- 覆盖资产入口：router 通过 transferFrom 收取输入资产；pool 更新 reserves 与 feeGrowth；core 记录 owedProtocolFees。
- 覆盖二级指标：feeGrowthGlobal、liquidity、tick 累积指标的常规更新。
- 覆盖 debit/credit：pool 对应 token0/token1 记账，protocol fee 贷记 owedProtocolFees。
- 精度入口：fee 计算、sqrtPriceX96 变换、amountSpecifiedRemaining rounding。
- revert/require：权限检查（owner/maker）、solvency invariant 对核心负债总额校验。
- 用户输入组合：单跳 exactInput/Output，多数为对称 token 规模；未 fuzz fee-on-transfer 负滑点。

2. 单元测试覆盖的部分（补充或细化）
- Router 单跳 swap 成功路径（包含 zero-for-one/one-for-zero），验证收到的 output >= 预期。
- 基本 solvency invariant：仓位变动后总资产 ≥ 总负债（基于内部状态）。
- feeGrowth 与 protocol fee 累积在常规 swap 中的增减。

3. 单元测试未覆盖的部分（新增）
- 跨多池多跳 exactInput/Output 对总资产净值的影响未覆盖；未验证中间池滑点导致的资产/负债偏差。
- fee-on-transfer 或税费代币在 router 调用中的记账差异：池记账基于 amountSpecified，但链上实际转入减少。
- solvency invariant 依赖内部 mapping，不核对实际 ERC20 余额；未覆盖极端 tick 反向跳导致费用负值/溢出。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| Router 多跳 + fee-on-transfer 代币 | 中间转账被扣税，池账面贷记按未扣税金额，资产侧不足 | 测试未对比 transfer 后实际余额；多跳放大缺口 | 可疑 |
| 极端 tick 反向跳 + protocol fee 累计 | feeGrowth rounding 可能为负或溢出，owedProtocolFees 失真 | 未有覆盖极端 tick 跳变及收敛检查 | 可疑 |
| solvency invariant 仅核对内部总账 | ERC20 实际余额缺口不被发现，资产<负债 | 测试未比对链上余额 | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：部分延伸 iteration_1（核心余额缺口）但扩展到 router 多跳与税费代币。
- 若重复：指向 iteration_1。
- 重复理由简述：继续关注资产少入导致的账面贷记虚增。

6. 本轮结论
- 本轮关键新增思路：router 多跳与税费代币导致的链上余额与账面不符。
- 新的风险点：fee-on-transfer 传播造成多重贷记、protocol fee rounding 误差。
- 是否需要下一轮：是，需检查激励与奖励累积模块。
- 下一轮建议方向：分析 Incentives 与分发路径的覆盖缺口。
- 若发现 finding：暂无，待跨模块验证。
