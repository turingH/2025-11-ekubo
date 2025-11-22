📜 Iteration 5 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 汇总前四轮覆盖模型，聚焦跨模块组合路径：扩展 accumulateFees + TWAMM buybacks + flash withdrawMultiple。
- 新增关联场景：
  - 费用累积（MockExtension.accumulateFees）虚增 poolBalances 后，buybacks 从 core/扩展读取余额并 roll，形成二次虚增。
  - roll/collect 后再通过 withdrawMultiple 从 core 提取，核心未校验各模块欠款的组合余额。
- 边界条件：跨模块没有统一余额守护；各测试均未 fuzz 组合顺序。

2. 单元测试覆盖的部分（补充或细化）
- 各模块独立 happy path：
  - accumulateFees 成功调用即增加 poolBalances。
  - TWAMM/Orders 的时间推进与基本 swap/collectProceeds。
  - RevenueBuybacks roll/collect/take 正常值断言。
  - withdrawMultiple 借出后即时偿还。

3. 单元测试未覆盖的部分（新增）
- 缺少跨模块对账：扩展虚增余额 + buybacks roll + core withdraw 组合未验证真实资产是否覆盖账面贷记。
- 未覆盖资产在扩展/核心/买回合约之间的双重记账或重复提取（先 collect 再 withdrawMultiple 或 take）。
- 没有针对 poolBalances 与链上 token 余额的全局一致性断言；不同模块各自维护余额映射，缺乏汇总检查。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| accumulateFees 虚增后 buybacks roll | 资产在扩展账面增加、buybacks 视为可卖出，collect/take 后形成多重贷记 | 无跨模块余额核对，roll 仅看本地余额 | 可疑 |
| buybacks collect + core withdrawMultiple 叠加 | 同一基础资产可被收益提取和 flash 借出，若缺少总账限制则资产侧透支 | 测试均在模块内部闭环，未验证全局净额 | 可疑 |
| poolBalances 与链上余额长期偏离 | swap/fees/order/withdraw 多来源并行，未有全局 invariant，可能资产≠负债 | 无总账式 invariant | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：部分延伸 iteration_1~4 的风险点，强调跨模块组合。
- 若重复：指向 iteration_1、iteration_3、iteration_4。
- 重复理由简述：在已有单模块发现基础上组合成系统级风险场景。

6. 本轮结论
- 本轮关键新增思路：跨模块资金流组合导致的累积记账缺口。
- 新的风险点：虚增余额链式放大、收益与借贷叠加提取。
- 是否需要下一轮：否（已完成 5 轮）。
- 下一轮建议方向：落地验证新增 finding 并补充全局余额 invariant 测试。
- 若发现 finding：见 finding_unittest_2.md。
