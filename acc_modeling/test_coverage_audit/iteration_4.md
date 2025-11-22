📜 Iteration 4 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 新增关注测试：WithdrawMultipleTest（FlashAccountant + Core.lock）。
- 触达的外部函数：core.lock、Core.withdraw/withdrawTwo、CoreLib.withdrawMultiple、core.pay、TestToken.transfer、vm.prank（模拟偿还）。
- 状态转换映射：
  - setUp 初始化 Core 与 TestToken，向 core 预置 ETH 余额。
  - 每个 test 通过 currentAction+currentData 在 locked_6416899205 中执行多种 withdraw 场景，并在同一函数内完成 repay。
  - withdrawMultiple 直接通过 callData 触发，随后 recipients 将资金转回并调用 core.pay 归还。
- 边界条件：测试未 fuzz，使用固定 amount/recipient；未触达溢出/余额不足等分支。
- 覆盖的资产/负债入口：core.withdraw/withdrawTwo/withdrawMultiple 从核心转出资产；core.pay 把资产归还；flash accountant 假定债务在锁期间结清。
- 覆盖的二级指标：无显式指标，仅通过余额对比验证收付。
- 覆盖的 debit/credit posting：withdraw 系列贷记外部账户、借记核心余额；pay 借记外部账户、贷记核心。
- 精度相关入口：无；使用整型固定金额。
- 覆盖的 revert/require 分支：未覆盖核心在余额不足或解锁失败时的分支；withdrawMultiple call 使用低级调用仅检查 success。
- 覆盖的用户输入组合空间：多 token 组合（单 token、双 token、同 token 多次、混合重复）；不同 recipient；但未 fuzz 数量或 token 地址异常。

2. 单元测试覆盖的部分（补充或细化）
- withdrawMultiple 在 packed calldata 组合下的基本资金转出+转入闭环（借出后立即还款）。
- 同一 token 多次转出、不同/相同接收人以及混合 token 的 happy path。

3. 单元测试未覆盖的部分（新增）
- 未验证 core.lock 期间债务的累积或多次 withdraw 未及时 repay 的影响，假设单笔后即偿还。
- withdrawMultiple 的余额不足/重入/非法 token 情景未覆盖；未核对 core 真实余额与 pay 归还金额的匹配（如部分归还、重复 pay）。
- 未覆盖 flash accountant 对跨交易生命周期的账簿累积（只在单次锁内闭合），缺少长期净额对账。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| 部分归还或重复归还未测 | 核心资产可能被少还或多还，形成资产≠负债 | 测试固定“完全偿还”路径，未断言 core 余额、无负债记录核对 | 可疑 |
| withdrawMultiple 在余额不足或异常 token 时的分支 | 可能导致未借出即记账或错误借记，产生 orphan posting | 未覆盖错误分支与 revert 行为 | 可疑 |
| 多次 lock 叠加债务 | 账面负债累积但测试仅单次闭环，长期对账缺失 | 未测试跨锁周期 | 待下一轮 |

5. 重复性检查（与历史轮次对比）
- 是否重复：否。
- 若重复：N/A
- 重复理由简述：聚焦 flash accountant 借还闭环，与前几轮的池/买回/订单会计维度不同。

6. 本轮结论
- 本轮关键新增思路：检查 flash accounting 借还流程在单次锁内闭环，寻找未覆盖的部分归还与错误路径。
- 新的风险点：余额不足/部分归还未测试；重复 pay/多锁叠加缺乏对账。
- 是否需要下一轮：是。
- 下一轮建议方向：汇总跨模块缺口、形成具体 finding；关注 Router/extension 交互未对账的组合路径。
- 若发现 finding：下一轮给出具体案例。
