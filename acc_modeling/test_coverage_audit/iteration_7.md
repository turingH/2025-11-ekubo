📜 Iteration 7 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 阅读 Incentives.t.sol、MEVCaptureRouter.t.sol、Incentives 辅助库：测试激励发放、存取奖励、基础 rate 更新。
- 状态转移映射：stake → accrueRewards → claim → unstake；或 router 触发 mev capture 奖励分配。
- 边界：覆盖常规 stake/unstake 成功路径与单次 claim；缺少长期多周期 accrual、快进多 block。
- 覆盖资产入口：奖励池的 rewardToken 发放；用户 stake 资产的抵押记录。
- 覆盖二级指标：rewardPerShare、user rewardDebt、pendingRewards。
- 覆盖 debit/credit：奖励发放时 rewardPool 减少、用户增加；stake/unstake 更新抵押份额。
- 精度入口：rewardPerShare 以 1e12/1e18 精度累积；四舍五入与截断点。
- revert/require：重复 claim、零地址限制、仅治理可配置参数。
- 用户输入组合：单用户单仓位；未 fuzz 多用户交错 stake/claim；未覆盖暂停/切换 reward token。

2. 单元测试覆盖的部分（补充或细化）
- 单用户 stake→accrue→claim→unstake 的 happy path，验证奖励发放与余额减少。
- rewardPerShare 在一次 accrue/claim 中的递增逻辑。
- MEV capture router 在单一触发下的奖励转移调用成功。

3. 单元测试未覆盖的部分（新增）
- 多用户交错 stake/claim 导致 rewardDebt 更新顺序差异；可能产生多领或少领。
- 长期多周期 accrual（block 跳跃、奖励补充后再次发放）对 rounding 的累积影响未测。
- 极端情况下 rewardPool 余额不足时的处理（应 revert 还是部分发放）未覆盖；可能导致资产侧不足而账面减少负债。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| 多用户交错 claim | rewardDebt 更新若未同步可能重复贷记奖励，负债>资产 | 测试单用户，不验证并发顺序 | 可疑 |
| rewardPerShare 长期累积 rounding | 四舍五入截断导致长期欠付或超付，权益失真 | 未有多周期 fuzz | 可疑 |
| 奖励池余额不足时发放 | 若按账面应付减少负债但未实际转账，形成单边 posting | 测试未覆盖余额不足分支 | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：与 iteration_2/3 的收益类风险相似，但聚焦激励池与 rewardDebt 累积。
- 若重复：指向 iteration_3。
- 重复理由简述：同样关注收益分配对资产/负债对称性的破坏。

6. 本轮结论
- 本轮关键新增思路：奖励分配的 rewardPerShare 精度与并发表现。
- 新的风险点：多用户交错 claim 与余额不足导致的单边记账。
- 是否需要下一轮：是，关注 wrapper/lens 计算口径对资产视图的影响。
- 下一轮建议方向：检查 TokenWrapper、lens 报表的覆盖与资产披露一致性。
- 若发现 finding：暂无，待补充多用户序列测试。
