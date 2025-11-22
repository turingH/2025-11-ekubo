📜 Iteration 9 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 阅读 TWAMMInvariantTest.t.sol、SolvencyInvariantTest.t.sol 的 fuzz 场景：聚焦价格/tick 随机行走与仓位增减。
- 状态转移映射：fuzz deposit → swap → addLiquidity/removeLiquidity → collectFees；部分包含 time advance 与 TWAMM execute。
- 边界：fuzz 主要覆盖常规价格范围；缺乏极端 sqrtPriceX96 上下界、最小 liquidity、fee=0 组合。
- 覆盖资产入口：随机 swap 输入、liquidity 提供/移除。
- 覆盖二级指标：liquidity、tick 累积、feeGrowth、owedProtocolFees。
- 覆盖 debit/credit：swap 时资产流入流出、collectFees 贷记 protocol fees、positions 记账 tokenOwed。
- 精度入口：sqrtPrice、fee 计算中整型截断；极端价格下的 Q96 精度损耗。
- revert/require：反转 tick、liquidity=0、price bounds 检查。
- 用户输入组合：随机但有界；未覆盖跨池互相关联的流动性变动。

2. 单元测试覆盖的部分（补充或细化）
- fuzz 下 swap 与 liquidity 变化的内部 invariant（资产负债比对内部计算）。
- collectFees 与 protocol fee 的基础累积与释放。
- TWAMM execute 在部分时间推进下的费用与流动性变化。

3. 单元测试未覆盖的部分（新增）
- 极端价格（接近 sqrtPrice max/min）下的 fee 与 liquidity rounding，可能导致 feeGrowth 为负或累积溢出。
- fee=0 或极低费率下的协议费记账路径未测，owedProtocolFees 可能与实际流入不符。
- 跨池或跨 tick spacing 的 liquidity 重叠情况下的净资产汇总未测；可能导致全局资产<负债。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| 极端价格 + 低流动性 | rounding/overflow 导致 feeGrowth/owedProtocolFees 失真，资产负债错配 | 未 fuzz sqrtPrice 上下界与最小 liquidity | 可疑 |
| fee=0 或低费率 | protocol fee 记录为零但仍有滑点损失，资产侧减少但负债不减 | 缺少 fee=0 覆盖 | 可疑 |
| 多池跨 tick spacing 叠加 | 全局资产净值未聚合核对，个别池透支不易发现 | fuzz 单池为主 | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：与 iteration_6 的 solvency 缺口相关，但强调极端价格与 fee=0 情况。
- 若重复：指向 iteration_6。
- 重复理由简述：同类资产/负债核对缺失，但新增极端参数维度。

6. 本轮结论
- 本轮关键新增思路：极端价格与低费率导致的 feeGrowth/owedProtocolFees 精度风险。
- 新的风险点：fee=0、最小 liquidity 下的资产侧透支。
- 是否需要下一轮：是，收束到跨模块资金流的终局检查。
- 下一轮建议方向：综合 router/incentives/wrapper/invariants，形成全局资金闭环验证思路。
- 若发现 finding：暂无，需待跨模块组合确认。
