📜 Iteration 10 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 复盘 iteration_6~9，聚焦跨模块路径：router 多跳 + fee-on-transfer 代币 + wrapper + incentives 领取 + buybacks/twamm collect。
- 状态转移组合示例：fee-on-transfer token wrap → router 多跳 swap → accumulateFees/buybacks roll → collect → incentives claim → unwrap/withdrawMultiple。
- 边界：多模块顺序未在任何测试中 fuzz；各环节均假定 1:1 转账与足额余额。
- 覆盖资产入口：wrapper 收币、router 收入、buybacks roll 读取余额、incentives 发放、core withdrawMultiple 转出。
- 覆盖二级指标：wrapper totalSupply、pool feeGrowth、owedProtocolFees、rewardPerShare、buybacks saleRate。
- debit/credit：各模块各自记账，但缺少全局对账；在组合路径中可能出现重复贷记。
- 精度/rounding：包装比例、fee-on-transfer 扣税、rewardPerShare 截断、feeGrowth rounding 叠加。
- revert/require：各模块独立检查，但无跨模块 guard（例如 buybacks 不校验 wrapper/池余额）。
- 用户输入组合：未覆盖多用户并发与组合顺序，未测试税费代币 + wrapper 组合。

2. 单元测试覆盖的部分（补充或细化）
- 单模块 happy path：router 单跳、wrapper 1:1、incentives 单用户 claim、buybacks roll/collect/take、withdrawMultiple 即借即还。
- 部分 invariant：单池 solvency/TWAMM 执行下的内部资产负债平衡。

3. 单元测试未覆盖的部分（新增）
- 税费代币经 wrapper 后再参与 router/buybacks，池账面按未扣税金额记账，链上资产减少；collect/take/claim/withdraw 可重复提取。
- buybacks roll 对余额来源不核对，配合 wrapper/fee-on-transfer 可能创建虚假 saleRate；collect/take 将缺口扩大。
- incentives claim 与 withdrawMultiple 同时针对同一资产时的余额竞争：奖励减少 rewardPool，withdrawMultiple 仍可转出资产，资产侧透支。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| wrapper + fee-on-transfer + router 多跳 | 实际入池资产少于记账，后续 collect/withdraw 重复贷记 | 无全局余额核对，税费传播多跳 | 可疑 |
| buybacks roll 基于虚增余额 + collect/take | saleRate/collect 贷记未实际入账的资产，权益被高估 | 缺少链上余额校验 | 可疑 |
| incentives claim 与 withdrawMultiple 同时提取同一资产 | 奖励减少 rewardPool 但未锁定核心余额，withdrawMultiple 仍可转出，资产不足 | 未覆盖同步与限额 | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：综合 iteration_1~9 的风险点，强调组合路径。
- 若重复：指向 iteration_5、iteration_6、iteration_7、iteration_8。
- 重复理由简述：在既有单点缺口基础上形成系统性资金透支路径。

6. 本轮结论
- 本轮关键新增思路：税费/包装 + router + buybacks/incentives/withdraw 多环节组合导致资产少入却多次贷记。
- 新的风险点：组合路径的单边 posting 和 saleRate 虚增。
- 是否需要下一轮：否（已完成 10 轮）。
- 下一轮建议方向：直接新增测试覆盖税费代币 + wrapper + router 多跳，并在 collect/take/claim/withdraw 后核对链上余额。
- 若发现 finding：见 finding_unittest_3.md。
