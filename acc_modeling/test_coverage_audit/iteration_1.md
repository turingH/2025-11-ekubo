📜 Iteration 1 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 触达的外部函数：positions.mint/deposit/withdraw、positions.maybeInitializePool、router.swap、MockExtension.accumulateFees、core.poolState (只读)。
- 状态转换映射：
  - 池初始化 -> 记录 poolKey/allPoolKeys；
  - deposit 增加 activePositions 和 poolBalances；
  - withdraw 减少 activePositions.liquidity 并从 poolBalances 扣减；
  - swap 通过 PoolBalanceUpdate 累计 delta0/delta1 到 poolBalances；
  - accumulateFees 直接将传入 amount0/amount1 加入 poolBalances。
- 边界条件：tick/tickSpacing 通过 bound 限定 MIN/MAX_TICK；swap 的 sqrtRatioLimit 绑定在 MIN_SQRT_RATIO~MAX_SQRT_RATIO；skipAhead 限制为 uint8；存取款流动性限制在已持有流动性范围。
- 覆盖的资产/负债入口：positions.deposit/withdraw 对 poolBalances 的入/出账；router.swap 对池资产 delta 入账；accumulateFees 对池费用入账。
- 覆盖的二级指标：price sqrtRatio 与 tick 范围有效性检查；activePositions 跟踪持仓；poolBalances 跟踪净资金流。
- 覆盖的 debit/credit posting：deposit 记借方 amount0/amount1；withdraw 记贷方；swap 依据 delta0/delta1 记账；accumulateFees 作为费用收入入账。
- 精度相关入口：swap 中 sqrtRatioLimit 边界、fee/delta 溢出捕获；无显式舍入检查。
- 覆盖的 revert/require 分支：deposit/withdraw/swap 捕获溢出、部分交换禁用、MaxLiquidityPerTickExceeded 等错误；accumulateFees 在扩展地址不匹配时预期空 revert。
- 覆盖的用户输入组合空间：池类型（集中式/稳定池）、是否带扩展、tick 组合、swap 方向（isToken1）、partial collectFees 标志、skipAhead fuzz 取值。

2. 单元测试覆盖的部分（补充或细化）
- 池价格/刻度有效性与池余额非负性持续检查（invariant_allPoolsHaveValidStates）。
- 存取款与 swap 的联合序列（随机 fuzz）对 poolBalances 的净变化跟踪。
- 稳定池创建时 tick 范围自动对齐；集中池 tick 按 spacing 对齐并限制上下界。
- swap 在价格上升/下降两条分支下的 sqrtRatioLimit 约束与 skipAhead 处理。

3. 单元测试未覆盖的部分（新增）
- poolBalances 仅按预期 delta 记账，未对照真实 token 余额或 core/positions 全局会计科目进行核对。
- accumulateFees 仅在扩展调用成功后直接增加 poolBalances，未验证扩展是否实际转入底层资产或处理 rounding/fee-share 分配。
- collectFees=true 分支仅扣减 poolBalances 中的 amount0/amount1，但未覆盖费用累计与提取的长期对账（可能导致费用累积后单边提取）。
- 未覆盖跨池之间或 owner/protocol fee 提取的会计对平衡影响；未考虑多池共同使用同一扩展导致的索引/累积器不同步。
- 精度/舍入在费用分配、swap delta 转换中的累积误差路径未有针对性测试。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| accumulateFees 成功但扩展未转入对应资产（或转账失败被吞） | poolBalances 资产增加但链上余额未变，出现单边 posting，资产≠负债+权益 | 测试直接将 amount0/amount1 加入 poolBalances，无 token 余额核对，扩展异常时记账与真实资金脱节 | 可疑 |
| collectFees 提现仅扣 poolBalances 而未验证 fees accumulator / core 余额 | 长期累积后提取可能导致 poolBalances 负数或真实资金不足，引发资产减少不匹配 | 未覆盖对累积费用的完整生命周期，会计上可能出现费用科目与实际余额偏差 | 可疑 |
| 缺少跨池/协议费提取对账 | 多池共用扩展导致费用/指标累积器不同步，资产和负债映射不一致 | 未有测试验证全局索引或协议费出账，可能形成 orphan posting | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：否（首轮）。
- 若重复：N/A
- 重复理由：N/A

6. 本轮结论
- 本轮关键新增思路：建立 poolBalances 记账模型并对比实际资金核对缺失路径。
- 新的风险点：扩展 accumulateFees 未验证资金入账；费用提取缺乏全周期对账；跨池费用/指标不同步。
- 是否需要下一轮：是。
- 下一轮建议方向：审阅 Orders/TWAMM 等扩展测试，聚焦时间推进、指数/利率累积器的舍入与长期对账路径。
- 若发现 finding：可疑路径已记录，见 findings 文件。
