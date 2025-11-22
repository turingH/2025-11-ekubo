📜 Iteration 8 — Test Coverage & Ledger-Balance Audit

1. 覆盖度模型更新（本轮新增）
- 阅读 TokenWrapper.t.sol、lens 相关测试：验证包装/解包 ERC20、查询头寸与池状态的视图函数。
- 状态转移映射：wrap → unwrap → router 使用包装 token swap；lens 查询 pool/liquidity/positions。
- 边界：测试包含基础 wrap/unwrap 成功、拒绝零地址；缺乏不同精度 token、fee-on-transfer token 包装场景。
- 覆盖资产入口：wrap 时收取底层 token 并铸造包装 token；unwrap 时销毁包装 token 并转出底层。
- 覆盖二级指标：wrapper 的 totalSupply、underlying reserve；lens 提供的 liquidity、tick、fees 报表。
- 覆盖 debit/credit：wrap 贷记 wrapper totalSupply，负债对应底层 token 持有；unwrap 反向记账。
- 精度入口：不同 decimals 对换算比率的 rounding；包装比例固定为 1:1 假设。
- revert/require：零地址、重复初始化、超额 unwrap。
- 用户输入组合：单用户、单币种；未覆盖异质精度/税费代币。

2. 单元测试覆盖的部分（补充或细化）
- 标准 ERC20 包装与解包的余额变化，验证 totalSupply 与底层余额匹配。
- lens 基本视图读取（positions、liquidity、fees）在正常状态下的返回值。

3. 单元测试未覆盖的部分（新增）
- 包装比例偏离 1:1（底层含手续费或不同 decimals）时，wrapper totalSupply 与底层储备差异的处理未测。
- unwrap 时若底层余额不足（外部恶意转走或费用扣减）如何处理；可能账面负债无法兑付。
- lens 视图未校验链上实际余额，仅读取内部 mapping；若 wrapper/核心余额被抽走，报表仍显示足额。

4. 未覆盖路径的借贷平衡风险评估

| Path | Impact on Ledger | Reasoning | Status |
| --- | --- | --- | --- |
| 非 1:1 包装（手续费/decimals 差异） | totalSupply ≠ 底层资产，导致资产<负债或相反 | 测试未覆盖非 18/同精度或扣费资产 | 可疑 |
| unwrap 时底层余额不足 | 销毁包装 token 减负债但无法支付资产，形成单边 posting | 未测试底层被抽走/扣费 | 可疑 |
| lens 报表未核对实际余额 | 信息披露显示足额但链上资产不足，影响风控 | 测试仅读取内部状态 | 可疑 |

5. 重复性检查（与历史轮次对比）
- 是否重复：与 iteration_6 的链上余额核对缺口类似，但侧重 wrapper 与视图层。
- 若重复：指向 iteration_6。
- 重复理由简述：同样的资产少入风险，但来源为包装费和报表口径。

6. 本轮结论
- 本轮关键新增思路：包装资产与底层精度/费用导致的余额错配。
- 新的风险点：unwrap 无底层、lens 未核对余额的披露风险。
- 是否需要下一轮：是，关注 invariants/stress 路径的覆盖不足。
- 下一轮建议方向：检查 invariant 测试的覆盖深度与缺少的跨池场景。
- 若发现 finding：暂无，需结合多精度资产测试确认。
