
## Mark Holt
Multiplier: 0.5

Github: [@mh0lt](https://github.com/mh0lt)

Team: Erigon

## Contributions

## Q4 2026


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Commit] [execution/state: versioned-state foundation (1/2, split of #23967) (#24132)](https://github.com/erigontech/erigon/commit/6551cef51685508cb231d70ed64c455aa5183466) - 2026-10-20
* [Pull Request] [execution/state, execution/stagedsync: parallel-exec follow-up — scope BAL cold-read exemption, version+valStatus validation, test coverage](https://github.com/erigontech/erigon/pull/25330) - 2026-11-01
* [Commit] [execution/state, execution/stagedsync: parallel-exec follow-up — scope BAL cold-read exemption, version+valStatus validation, test coverage (#25330)](https://github.com/erigontech/erigon/commit/333b26329283bd5a914e31920ee6baeb1f6bb17f) - 2026-11-01
* [Pull Request] [execution/stagedsync, execution/state: fold commitment from the version map; delete calcState](https://github.com/erigontech/erigon/pull/25491) - 2026-11-05
* [Commit] [execution/stagedsync, execution/state: fold commitment from the version map; delete calcState (#25491)](https://github.com/erigontech/erigon/commit/6ac9c93bbeb499238be7a74b589a2f86fd8f7440) - 2026-11-05
* [Review] [Review on: execution/stagedsync: a named re-run waits for its writer to validate](https://github.com/erigontech/erigon/pull/25785#pullrequestreview-5783941086) - 2026-11-05
* [Pull Request] [execution/stagedsync: intra-block commitment checkpoints (COMMITMENT_INTRABLOCK_TXS)](https://github.com/erigontech/erigon/pull/26472) - 2026-11-17
* [Commit] [execution/stagedsync: intra-block commitment checkpoints (COMMITMENT_INTRABLOCK_TXS) (#26472)](https://github.com/erigontech/erigon/commit/82ea0528bd4201943453aa46f732438d8e4eb391) - 2026-11-18
* [Pull Request] [execution/state: collapse the version-map account readers onto one interpreter](https://github.com/erigontech/erigon/pull/26555) - 2026-11-19
* [Pull Request] [execution, rpc: commit genesis through the apply path and compute its root from the version map](https://github.com/erigontech/erigon/pull/26588) - 2026-11-19
* [Pull Request] [execution/state: make the version-map interpreter balance self-destruct/revival-consistent](https://github.com/erigontech/erigon/pull/26573) - 2026-11-19
* [Pull Request] [execution/state, node/privateapi: add versioned IBS constructors](https://github.com/erigontech/erigon/pull/26576) - 2026-11-19
* [Pull Request] [rpc/jsonrpc: construct tracing state via the versioned IBS constructors](https://github.com/erigontech/erigon/pull/26580) - 2026-11-19
* [Pull Request] [rpc/jsonrpc: construct eth/overlay/witness state via the versioned IBS constructors](https://github.com/erigontech/erigon/pull/26582) - 2026-11-19
* [Commit] [execution/state: collapse the version-map account readers onto one interpreter (#26555)](https://github.com/erigontech/erigon/commit/fdd1f1552ff0b49a94add2975e03bffc2b4cf0da) - 2026-11-20
* [Commit] [execution, rpc: commit genesis through the apply path and compute its root from the version map (#26588)](https://github.com/erigontech/erigon/commit/75f3faf32c46694f3dae229c7dd21d0795477f02) - 2026-11-20
* [Pull Request] [execution/state: make the versioned write paths stateObject-free (CreateAccount, SetCode, SetIncarnation, TouchAccount, SetStorage)](https://github.com/erigontech/erigon/pull/26626) - 2026-11-20
* [Pull Request] [execution/state: journal revert coverage + versioned balance/nonce writes stateObject-free](https://github.com/erigontech/erigon/pull/26623) - 2026-11-20
* [Pull Request] [execution: simplify and de-version the IntraBlockState](https://github.com/erigontech/erigon/pull/26659) - 2026-11-21
* [Pull Request] [execution/state: delete the materialized stateObject type](https://github.com/erigontech/erigon/pull/26658) - 2026-11-21
* [Pull Request] [execution: remove dead/redundant materialized finalize machinery](https://github.com/erigontech/erigon/pull/26657) - 2026-11-21
* [Pull Request] [db/kv/membatchwithdb: arena-allocate membatch keys/values](https://github.com/erigontech/erigon/pull/26661) - 2026-11-21
* [Commit] [execution: remove dead/redundant materialized finalize machinery (#26657)](https://github.com/erigontech/erigon/commit/edee460229d424f6844cd4795ebe47797dfaf880) - 2026-11-24
* [Commit] [execution/state: make the versioned write paths stateObject-free (CreateAccount, SetCode, SetIncarnation, TouchAccount, SetStorage) (#26626)](https://github.com/erigontech/erigon/commit/e2ef25a30570256fc69b1d54649d02dc3e07a267) - 2026-11-23
* [Commit] [execution/state: delete the materialized stateObject type (#26658)](https://github.com/erigontech/erigon/commit/4b6c6fcbdee0646dd25865b9f0479b6653f2adf1) - 2026-11-24
* [Pull Request] [execution: de-version the IntraBlockState naming (versioned is a stutter)](https://github.com/erigontech/erigon/pull/26835) - 2026-11-25
* [Commit] [execution: simplify and de-version the IntraBlockState (#26659)](https://github.com/erigontech/erigon/commit/e95a733d2a625ecea19047749ed32046eb18edf6) - 2026-11-25
* [Pull Request] [docs: pending block processing (pre-confirmations) design proposal](https://github.com/erigontech/erigon/pull/27132) - 2026-12-01
* [Issue] [Pending block processing (pre-confirmations / flashblocks) in execution and RPC](https://github.com/erigontech/erigon/issues/27133) - 2026-12-01
* [Commit] [execution: block-wide log aggregate + extract ReceiptState (state separation 4/6) (#27225)](https://github.com/erigontech/erigon/commit/42ff469e0439b5a776ef25361ea9de1a65bbb6d8) - 2026-12-03
* [Commit] [execution: wire BlockState through taskVersion and IntraBlockState (state separation 3/6) (#27224)](https://github.com/erigontech/erigon/commit/b9167455c428c27803542c73e181d1cf6a201683) - 2026-12-03
* [Commit] [execution: introduce BlockState store owned by the block executor (state separation 2/6) (#27223)](https://github.com/erigontech/erigon/commit/be46e700ea24fc3e23623abab0451bc144575770) - 2026-12-03
* [Commit] [execution/state: bind the block version map at construction (state separation 1/6) (#27219)](https://github.com/erigontech/erigon/commit/0348dde5ab277b812d3640d241a39242b6337dbe) - 2026-12-03
* [Commit] [docs: pending block processing (pre-confirmations) design proposal (#27132)](https://github.com/erigontech/erigon/commit/f606e303505db67ccfabffc2e33a56e043c87564) - 2026-12-04
* [Pull Request] [p2p: keep the connection the lower node ID dialled](https://github.com/erigontech/erigon/pull/27330) - 2026-12-04
* [Pull Request] [rpc: apply state overrides through one declarative base reader [retire IBS 2/4]](https://github.com/erigontech/erigon/pull/27350) - 2026-12-04
* [Pull Request] [execution, rpc: construct per-tx state instead of a reused IBS [retire IBS 1/4]](https://github.com/erigontech/erigon/pull/27349) - 2026-12-04
* [Pull Request] [execution, rpc: per-phase construction + delete SetTxContext [retire IBS 3/4]](https://github.com/erigontech/erigon/pull/27351) - 2026-12-04
* [Pull Request] [execution/exec: consolidate execTask/taskVersion into TxTask [consolidate TxTask]](https://github.com/erigontech/erigon/pull/27352) - 2026-12-04
* [Pull Request] [execution/exec: extract BlockContext + stateless workers [make workers stateless]](https://github.com/erigontech/erigon/pull/27353) - 2026-12-04
* [Pull Request] [execution: rename the TransactionState receiver ibs -> ts [retire IBS 4/4]](https://github.com/erigontech/erigon/pull/27354) - 2026-12-04
* [Commit] [execution, rpc: construct per-tx state instead of a reused IBS [retire IBS 1/4] (#27349)](https://github.com/erigontech/erigon/commit/e57e96738ee713c92aba44eb83458300729c27e1) - 2026-12-05
* [Review] [Review on: cl/sentinel/service, execution/stagedsync: tests no longer recover a nil dereference](https://github.com/erigontech/erigon/pull/27690#pullrequestreview-6278219524) - 2026-12-10
* [Review] [Review on: execution/state: change a promoted cell-store path in place under a lock](https://github.com/erigontech/erigon/pull/27669#pullrequestreview-6277195139) - 2026-12-10
* [Review] [Review on: execution/state: skip the lifecycle walk for an account that was never destructed](https://github.com/erigontech/erigon/pull/27671#pullrequestreview-6277192340) - 2026-12-10
* [Commit] [cl/phase1/forkchoice: reuse beacon-state copy buffers for checkpoint builds and gossip validation (#27167)](https://github.com/erigontech/erigon/commit/bc4ddc5a2d87a6cc32997b897fcfb1625c8d88bd) - 2026-12-10
* [Commit] [node, execution: remove the experimental.bal flag; gate BAL on Amsterdam (#27658)](https://github.com/erigontech/erigon/commit/10770c64561ab48e0bdca4c303a0507be47cecb3) - 2026-12-10
* [Commit] [p2p: keep the connection the lower node ID dialled (#27330)](https://github.com/erigontech/erigon/commit/e0371855c1d719a4f097e0076f2231cd27ad5f47) - 2026-12-10
* [Commit] [p2p: pool the rlpx ReadMsg copy buffer (#27378)](https://github.com/erigontech/erigon/commit/7e4e8195c45c3849ea1420d17071b111be0d0f1f) - 2026-12-09

* [Issue] [execution/state: unify kindSelfdestruct revert to a single contentless-aware restore (remove the committed==!prev invariant)](https://github.com/erigontech/erigon/issues/27967) - 2026-12-16
* [Review] [Review on: execution/state: formally-backed consolidation of the parallel-executor cell store](https://github.com/erigontech/erigon/pull/27618#pullrequestreview-6422744872) - 2026-12-19
* [Review] [Review on: execution: relative-balance model for parallel execution (abs/rel)](https://github.com/erigontech/erigon/pull/28175#pullrequestreview-6487668119) - 2026-12-23
* [Issue] [EEST hegota-devnet@v1.0.0 fixtures lag EIP-8141 #12845 (12000 vs 9000 frame intrinsic)](https://github.com/erigontech/erigon/issues/28540) - 2026-12-26
* [Pull Request] [execution: adopt the hegota-devnet-1 EIP-8141 frame implementation (supersedes #28183)](https://github.com/erigontech/erigon/pull/28630) - 2026-12-27
[erigontech/rpc-tests](https://github.com/erigontech/rpc-tests)
* [Pull Request] [integration: regenerate debug_trace* expected for erigon #27534 (refund-before-step + fork opcode names)](https://github.com/erigontech/rpc-tests/pull/675) - 2026-12-09
* [Commit] [integration: regenerate debug_trace* expected for erigon #27534 (refund-before-step + fork opcode names) (#675)](https://github.com/erigontech/rpc-tests/commit/d134748112b2300231974173b8da78586c0dd6d8) - 2026-12-09

[ethereum/execution-specs](https://github.com/ethereum/execution-specs)
* [Pull Request] [fix(test-client-clis): map erigon's 128-bit frame fee overflow rejections](https://github.com/ethereum/execution-specs/pull/4269) - 2026-12-24
* [Commit] [fix(test-client-clis): map erigon's 128-bit frame fee overflow rejections (#4269)](https://github.com/ethereum/execution-specs/commit/51692985ff023778f6539fb9c9d07faf86adac00) - 2026-12-29
## Q3 2026


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Pull Request] [ci, db/state: matrix-test serial vs parallel commitment across the test workflows](https://github.com/erigontech/erigon/pull/22141) - 2026-07-01
* [Pull Request] [execution/cache, execution/commitment, db/state: consolidate cache stack (freelru + persistent code cache)](https://github.com/erigontech/erigon/pull/22154) - 2026-07-02
* [Review] [Review on: execution: reduce BAL-driven parallel exec re-executions by 10x](https://github.com/erigontech/erigon/pull/22190#pullrequestreview-4623892258) - 2026-07-03
* [Issue] [execution/state: GetCodeHash over-refresh + read-path/object-reuse follow-up (after #21536)](https://github.com/erigontech/erigon/issues/22225) - 2026-07-03
* [Issue] [Parallel exec: calcFees coinbase==burnt exclusivity should match serial on burnt-contract chains](https://github.com/erigontech/erigon/issues/22224) - 2026-07-03
* [Issue] [Rationalize normalizeWriteSet: collapse its 7 write-set passes (behavior-preserving)](https://github.com/erigontech/erigon/issues/22216) - 2026-07-03
* [Issue] [Clearing account code to empty leaves stale CodeDomain entry (codeHash mismatch / INVALID under ERIGON_ASSERT)](https://github.com/erigontech/erigon/issues/22204) - 2026-07-03
* [Review] [Review on: execution/cache, execution/commitment, db/state: consolidate cache stack (freelru + persistent code cache)](https://github.com/erigontech/erigon/pull/22154#pullrequestreview-4635548666) - 2026-07-06
* [Commit] [execution/state: typed-vio refactor (L2 — typed AddressEntry + WriteCell[T] + sync.Pool) (#21536)](https://github.com/erigontech/erigon/commit/1f0f5b3e7add57383792746edbe3c0412f788523) - 2026-07-06
* [Commit] [execution/cache, execution/commitment, db/state: consolidate cache stack (freelru + persistent code cache) (#22154)](https://github.com/erigontech/erigon/commit/b4ad655fb24f41a26817f98af1fb27418a969eea) - 2026-07-07
* [Pull Request] [db/state, execution/commitment: fix parallel-commitment worker reads + add COMMITMENT_PARALLEL toggle](https://github.com/erigontech/erigon/pull/22354) - 2026-07-09
* [Commit] [BAL-driven parallel commitment (#21416)](https://github.com/erigontech/erigon/commit/ddeddcfbc08f260d1f9ec3af6bfea16a49d4510e) - 2026-07-09
* [Pull Request] [execution/state: cache-free parallel execution via versionMap unification (noMaterialize) + warm-read caching](https://github.com/erigontech/erigon/pull/22409) - 2026-07-12
* [Commit] [db/state, execution/commitment: fix parallel-commitment worker reads + add COMMITMENT_PARALLEL toggle (#22354)](https://github.com/erigontech/erigon/commit/d184f8a75d365a0d4856bdb8fea751d6fbc051f0) - 2026-07-12
* [Issue] [IBS versionMap unification: complete the single versionedio model (remove the stateObject)](https://github.com/erigontech/erigon/issues/22458) - 2026-07-14
* [Issue] [execution/execmodule, node/shards: remove the global Events.LatestSD published-SD pointer (decouple readers via a publication id)](https://github.com/erigontech/erigon/issues/22494) - 2026-07-15
* [Review] [Review on: db, execution: harden StateCache read-fills against stale overwrites and unwinds](https://github.com/erigontech/erigon/pull/22467#pullrequestreview-4712142695) - 2026-07-16
* [Review] [Review on: execution/cache: fence GenericCache generation swaps and make size accounting exact](https://github.com/erigontech/erigon/pull/22466#pullrequestreview-4712237244) - 2026-07-16
* [Issue] [execution: SD-owned run-task worker abstraction + drop the parallel-exec scheduler queue](https://github.com/erigontech/erigon/issues/22520) - 2026-07-16
* [Review] [Review on: execution/state: cache-free parallel execution via versionMap unification (noMaterialize) + warm-read caching](https://github.com/erigontech/erigon/pull/22409#pullrequestreview-4721991274) - 2026-07-17
* [Issue] [db/kv, db/state: add an additive RangeReader interface and fold in the harness range machinery](https://github.com/erigontech/erigon/issues/22550) - 2026-07-17
* [Review] [Review on: [wip] execution/commitment: fix parallel commitment wrong trie root (re-land #22257 + storage-fold nav path fix)](https://github.com/erigontech/erigon/pull/22495#pullrequestreview-4730638517) - 2026-07-19
* [Review] [Review on: exec: reuse IntraBlockState map capacity across Reset](https://github.com/erigontech/erigon/pull/22578#pullrequestreview-4733826447) - 2026-07-20
* [Review] [Review on: exec: return version-map cells to their pools at block end](https://github.com/erigontech/erigon/pull/22577#pullrequestreview-4733826342) - 2026-07-20
* [Review] [Review on: commitment: preserve account load flags across storage folds](https://github.com/erigontech/erigon/pull/22604#pullrequestreview-4734589177) - 2026-07-20
* [Review] [Review on: exec: return block-finalize IntraBlockState to the stateObject pool](https://github.com/erigontech/erigon/pull/22574#pullrequestreview-4733824872) - 2026-07-20
* [Review] [Review on: exec: return system-tx IntraBlockState to the stateObject pool](https://github.com/erigontech/erigon/pull/22573#pullrequestreview-4733824764) - 2026-07-20
* [Review] [Review on: execution, rpc: release IntraBlockState in unit tests](https://github.com/erigontech/erigon/pull/22582#pullrequestreview-4733828871) - 2026-07-20
* [Review] [Review on: exec: return the displaced write set when merging finalize writes](https://github.com/erigontech/erigon/pull/22579#pullrequestreview-4733828773) - 2026-07-20
* [Issue] [aggregator: OpenFolder → closeWhatNotInList bypasses the visible-generation retirement path, races concurrent RO tx into nil *Decompressor](https://github.com/erigontech/erigon/issues/22646) - 2026-07-21
* [Commit] [execution/state: cache-free parallel execution via versionMap unification (noMaterialize) + warm-read caching (#22409)](https://github.com/erigontech/erigon/commit/85a4d41108a86f51dd405836dedaf555804d1dc9) - 2026-07-22
* [Pull Request] [execution/state: seed full code trio in BAL version-map pre-population](https://github.com/erigontech/erigon/pull/22718) - 2026-07-24
* [Review] [Review on: execution/p2p: improve bal fetcher reliability](https://github.com/erigontech/erigon/pull/22715#pullrequestreview-4771991112) - 2026-07-24
* [Review] [Review on: [DO-NOT-MERGE] execution: update EIP-7928 for glamsterdam-devnet-7](https://github.com/erigontech/erigon/pull/22555#pullrequestreview-4771922017) - 2026-07-24
* [Review] [Review on: [DO-NOT-MERGE] execution: update EIP-8037 for glamsterdam-devnet-7](https://github.com/erigontech/erigon/pull/22548#pullrequestreview-4771921731) - 2026-07-24
* [Review] [Review on: [DO-NOT-MERGE] execution: update EIP-2780 runtime gas](https://github.com/erigontech/erigon/pull/22537#pullrequestreview-4771921373) - 2026-07-24
* [Review] [Review on: [DO-NOT-MERGE] execution: update EIP-8282 contracts for glamsterdam-devnet-7](https://github.com/erigontech/erigon/pull/22526#pullrequestreview-4771920964) - 2026-07-24
* [Review] [Review on: [DO-NOT-MERGE] execution: update devnet fixtures to v7.2.0](https://github.com/erigontech/erigon/pull/22517#pullrequestreview-4771920573) - 2026-07-24
* [Commit] [execution/state: seed full code trio in BAL version-map pre-population (#22718)](https://github.com/erigontech/erigon/commit/f15de4fbc44dfd8444e634211c23e0eba1fb9f33) - 2026-07-25
* [Pull Request] [execution: parallel-only ExecV3 + ephemeral single-block replay harness](https://github.com/erigontech/erigon/pull/22733) - 2026-07-25
* [Review] [Review on: ci, db/state: matrix-test serial vs parallel commitment across the test workflows](https://github.com/erigontech/erigon/pull/22141#pullrequestreview-4799032645) - 2026-07-28
* [Pull Request] [execution: carry the block access list as a first-class block object](https://github.com/erigontech/erigon/pull/22894) - 2026-07-30
* [Pull Request] [db/kv/membatchwithdb: surface DomainReader read errors instead of swallowing them](https://github.com/erigontech/erigon/pull/22893) - 2026-07-30
* [Pull Request] [execution, rpc: exec/RPC robustness fixes](https://github.com/erigontech/erigon/pull/22892) - 2026-07-30
* [Commit] [execution: carry the block access list as a first-class block object (#22894)](https://github.com/erigontech/erigon/commit/d33d977b7de5d3fc987462aebd4adda611d37057) - 2026-07-31
* [Commit] [execution, rpc: exec/RPC robustness fixes (#22892)](https://github.com/erigontech/erigon/commit/050ac8a1a73221294d887226607f79345b1559c3) - 2026-07-31
* [Commit] [db/kv/membatchwithdb: surface DomainReader read errors instead of swallowing them (#22893)](https://github.com/erigontech/erigon/commit/8324709a75ead9b3cd266d41007c592ce6792e8d) - 2026-07-31
* [Review] [Review on: execution: parallel-only ExecV3 + ephemeral single-block replay harness](https://github.com/erigontech/erigon/pull/22733#pullrequestreview-4839308400) - 2026-08-02
* [Commit] [ci, db/state: matrix-test serial vs parallel commitment across the test workflows (#22141)](https://github.com/erigontech/erigon/commit/fc00a6e6de29580a483f9bd5ec9711c9d93c59ee) - 2026-08-03
* [Pull Request] [execution/commitment: lower deepStorageThreshold to 128](https://github.com/erigontech/erigon/pull/23141) - 2026-08-10
* [Commit] [execution/commitment: lower deepStorageThreshold to 128 (#23141)](https://github.com/erigontech/erigon/commit/3f6910a2d6b821033fce1f9cbb461d952225d493) - 2026-08-10
* [Review] [Review on: execution/state: abort when a create consumes absence before the destructor's flush](https://github.com/erigontech/erigon/pull/23176#pullrequestreview-4905559226) - 2026-08-11
* [Commit] [execution: parallel-only ExecV3 + ephemeral single-block replay harness (#22733)](https://github.com/erigontech/erigon/commit/36e6f2d69670313a2d73e46f9a13a6d2715afe2a) - 2026-08-11
* [Review] [Review on: calcState: skip the commitment calculator's dead baseline read](https://github.com/erigontech/erigon/pull/23210#pullrequestreview-4915546490) - 2026-08-12
* [Review] [Review on: ci: set devnet spec tests max failures to 0](https://github.com/erigontech/erigon/pull/23688#pullrequestreview-5067643534) - 2026-08-31
* [Review] [Review on: ci: update eest devnet fixtures to v8.1.2](https://github.com/erigontech/erigon/pull/23681#pullrequestreview-5066598229) - 2026-08-31
* [Review] [Review on: ci: set hive eest devnet v8.1.3 max failures to 0](https://github.com/erigontech/erigon/pull/23750#pullrequestreview-5090434789) - 2026-09-02
* [Review] [Review on: ci: pin Geth used by Hive DevP2P](https://github.com/erigontech/erigon/pull/23756#pullrequestreview-5091697087) - 2026-09-02
* [Pull Request] [Parallel execution: Block-STM executor + versioned state + parallel commitment](https://github.com/erigontech/erigon/pull/23967) - 2026-09-14
* [Pull Request] [execution/state: state-layer upgrade (1/3, split of #23967)](https://github.com/erigontech/erigon/pull/24132) - 2026-09-18
* [Pull Request] [execution: parallel executor + normalize removal (2/3, split of #23967)](https://github.com/erigontech/erigon/pull/24133) - 2026-09-18
* [Review] [Review on: execution: Block-STM parallel execution + write-side finalization (2/2, split of #23967)](https://github.com/erigontech/erigon/pull/24133#pullrequestreview-5271780039) - 2026-09-21
* [Review] [Review on: execution/state: versioned-state foundation (1/2, split of #23967)](https://github.com/erigontech/erigon/pull/24132#pullrequestreview-5275687432) - 2026-09-22
## Q2 2026


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Review] [Review on: execution: deduplicate BuiltBlock and AssembledBlock](https://github.com/erigontech/erigon/pull/20274#pullrequestreview-4051954856) - 2026-04-02
* [Review] [Review on: cmd: fix typo in flag beacon.api.ide.timeout](https://github.com/erigontech/erigon/pull/20289#pullrequestreview-4051947458) - 2026-04-02
* [Review] [Review on: execution: enforce EIP-8037 state gas limit in block builder](https://github.com/erigontech/erigon/pull/20255#pullrequestreview-4056094006) - 2026-04-03
* [Review] [Review on: commitment: add persistent branch cache across Process() calls](https://github.com/erigontech/erigon/pull/19954#pullrequestreview-4058468599) - 2026-04-04
* [Pull Request] [cmd, ethconfig: consolidate flag reading and remove global statecfg side effects](https://github.com/erigontech/erigon/pull/20390) - 2026-04-07
* [Review] [Review on: execution: fix EIP-8037 state gas reservoir restore & CREATE state gas ordering](https://github.com/erigontech/erigon/pull/20290#pullrequestreview-4069155838) - 2026-04-07
* [Pull Request] [stagedsync, state: parallel executor fixes from bal-devnet-3](https://github.com/erigontech/erigon/pull/20386) - 2026-04-07
* [Issue] [aggregator: coordinate block file creation with domain collation](https://github.com/erigontech/erigon/issues/20387) - 2026-04-07
* [Issue] [sentry: StatusDataProvider opens excessive MDBX readers, blocking GC page reclamation](https://github.com/erigontech/erigon/issues/20383) - 2026-04-07
* [Commit] [notifications, rpc: overlay publish, pre-commit dispatch, native types, embedded RPC overlay (#20195)](https://github.com/erigontech/erigon/commit/28072913e0c2ce2afa6bb662922b7500cc116fa4) - 2026-04-07
* [Review] [Review on: execution: fix BAL access index gap in block assembler](https://github.com/erigontech/erigon/pull/20410#pullrequestreview-4074285227) - 2026-04-08
* [Review] [Review on: ci: skip TestExecutionSpecBlockchainDevnet on macOS (too slow)](https://github.com/erigontech/erigon/pull/20422#pullrequestreview-4075913984) - 2026-04-08
* [Issue] [db: add drainReaders flag to BeginTemporalRw and TryBeginTemporalRo/TryView for MDBX GC](https://github.com/erigontech/erigon/issues/20415) - 2026-04-08
* [Commit] [Add caplin support for assertor minimal presets (#20190)](https://github.com/erigontech/erigon/commit/e3cd3ffcaf9a5d4f45e5c6c9c49ef6dcea3cadbf) - 2026-04-08
* [Commit] [stagedsync, state: parallel executor fixes from bal-devnet-3 (#20386)](https://github.com/erigontech/erigon/commit/4c16b8f115b7a2be4559a8f536f262826b0acb90) - 2026-04-08
* [Commit] [cmd, ethconfig: consolidate flag reading and remove global statecfg side effects (#20390)](https://github.com/erigontech/erigon/commit/dd05cc3d53326b452cf112e8fa2f5bca7dd81936) - 2026-04-08
* [Pull Request] [snapshots: align state files to block file boundary on startup](https://github.com/erigontech/erigon/pull/20434) - 2026-04-09
* [Pull Request] [node/app: add component framework](https://github.com/erigontech/erigon/pull/20450) - 2026-04-09
* [Pull Request] [cl: replace Clique dev mode with embedded PoS consensus](https://github.com/erigontech/erigon/pull/20451) - 2026-04-09
* [Review] [Review on: execution: fix BAL validation in parallel executor + add Glamsterdam assertoor CI](https://github.com/erigontech/erigon/pull/20252#pullrequestreview-4084542970) - 2026-04-09
* [Pull Request] [ethconfig: consolidate flag reading into BuildEthConfig entry point](https://github.com/erigontech/erigon/pull/20449) - 2026-04-09
* [Issue] [exec: partial block at snapshot boundary passes incomplete receipts to Finalize](https://github.com/erigontech/erigon/issues/20452) - 2026-04-09
* [Review] [Review on: log: append-style formatter](https://github.com/erigontech/erigon/pull/20459#pullrequestreview-4088886947) - 2026-04-10
* [Pull Request] [rpc, exec: wire receipts.Generator to shared derive package, add RCacheV2 fast path](https://github.com/erigontech/erigon/pull/20485) - 2026-04-10
* [Pull Request] [exec: fix partial block receipt reconstruction (#20452)](https://github.com/erigontech/erigon/pull/20467) - 2026-04-10
* [Pull Request] [node/components/storage: extract storage component from backend.go](https://github.com/erigontech/erigon/pull/20476) - 2026-04-10
* [Review] [Review on: node/app: add component framework](https://github.com/erigontech/erigon/pull/20450#pullrequestreview-4088034754) - 2026-04-10
* [Pull Request] [node: introduce nodebuilder component registry](https://github.com/erigontech/erigon/pull/20473) - 2026-04-10
* [Pull Request] [node/components: auth plugin, downloader extraction, event guidelines](https://github.com/erigontech/erigon/pull/20470) - 2026-04-10
* [Pull Request] [plugins/auth: add UCAN core library with EOA signer and MDBX store](https://github.com/erigontech/erigon/pull/20472) - 2026-04-10
* [Pull Request] [node/components: extract downloader from backend.go, add event guidelines](https://github.com/erigontech/erigon/pull/20471) - 2026-04-10
* [Commit] [cl: replace Clique dev mode with embedded PoS consensus (#20451)](https://github.com/erigontech/erigon/commit/4d52bd5e14bb09240d538ada7535788e7b3d8de2) - 2026-04-10
* [Pull Request] [db: atomic per-key prune deletion, prune consistency assertion](https://github.com/erigontech/erigon/pull/20503) - 2026-04-12
* [Pull Request] [db: atomic per-key prune deletion, ViewID fix, collation step assertion](https://github.com/erigontech/erigon/pull/20502) - 2026-04-12
* [Pull Request] [node/components/storage/snapshot: add file inventory, trust model, range arithmetic](https://github.com/erigontech/erigon/pull/20527) - 2026-04-13
* [Pull Request] [downloader: decentralized snapshot distribution via chain.toml P2P discovery](https://github.com/erigontech/erigon/pull/20526) - 2026-04-13
* [Review] [Review on: execution: fix BAL recording when coinbase == transaction target](https://github.com/erigontech/erigon/pull/20501#pullrequestreview-4097397000) - 2026-04-13
* [Issue] [db/state: merge schedule non-determinism across nodes — impacts decentralized snapshot distribution](https://github.com/erigontech/erigon/issues/20531) - 2026-04-13
* [Commit] [exec: fix partial block receipt reconstruction (#20452) (#20467)](https://github.com/erigontech/erigon/commit/50fd650c49424579bb5ba390c82abda31239d20f) - 2026-04-13
* [Review] [Review on: [wip] snapshots: align state files to block file boundary on startup](https://github.com/erigontech/erigon/pull/20508#pullrequestreview-4104421707) - 2026-04-14
* [Review] [Review on: stagedsync: enforce strict BAL validation during fork validation (EIP-7928)](https://github.com/erigontech/erigon/pull/20581#pullrequestreview-4116824599) - 2026-04-15
* [Pull Request] [ci: pin glamsterdam kurtosis to last-known-good ethereum-package commit](https://github.com/erigontech/erigon/pull/20591) - 2026-04-15
* [Pull Request] [node/app: address PR 20450 review comments](https://github.com/erigontech/erigon/pull/20583) - 2026-04-15
* [Pull Request] [node/app/component: use []*component for relations storage](https://github.com/erigontech/erigon/pull/20585) - 2026-04-15
* [Pull Request] [node/app/event: use atomic.Pointer[handlerMap] for lock-free Publish](https://github.com/erigontech/erigon/pull/20584) - 2026-04-15
* [Issue] [Partial Statefulness for Erigon: EIP-7928 + Sparse Snapshots](https://github.com/erigontech/erigon/issues/20587) - 2026-04-15
* [Commit] [node/app: add component framework (#20450)](https://github.com/erigontech/erigon/commit/db621b9bda151eb373d328fc62e37983d9282e17) - 2026-04-15
* [Review] [Review on: ci: add Glamsterdam devnet shard to hive-eest workflow](https://github.com/erigontech/erigon/pull/20603#pullrequestreview-4122102812) - 2026-04-16
* [Review] [Review on: execution: remove dbBALBytes fallback, fix zero-balance BAL writes](https://github.com/erigontech/erigon/pull/20602#pullrequestreview-4122099049) - 2026-04-16
* [Review] [Review on: execution/state: optimize transient storage zero-write fast path](https://github.com/erigontech/erigon/pull/20568#pullrequestreview-4122160634) - 2026-04-16
* [Commit] [rpc, exec: wire receipts.Generator to shared derive package, add RCacheV2 fast path (#20485)](https://github.com/erigontech/erigon/commit/c174add7e4095f68ad6a69873795dcc6e6091d96) - 2026-04-16
* [Commit] [node/components/storage/snapshot: add file inventory, trust model, range arithmetic (#20527)](https://github.com/erigontech/erigon/commit/d685a28eb835ca9a9c1086df841fd8f58f86c87d) - 2026-04-16
* [Commit] [plugins/auth: add UCAN core library with EOA signer and MDBX store (#20472)](https://github.com/erigontech/erigon/commit/3fb9bac558fcf89bc3a66bd7329c388c44cdb244) - 2026-04-16
* [Commit] [node/app: address PR 20450 review comments (#20583)](https://github.com/erigontech/erigon/commit/32c61232e2a7cca95c560ca37d28d53060611d1a) - 2026-04-16
* [Commit] [downloader: decentralized snapshot distribution via chain.toml P2P discovery (#20526)](https://github.com/erigontech/erigon/commit/3ef2c33e5009972ce8f76610046bb2721b32b801) - 2026-04-16
* [Commit] [node/app/component: use []*component for relations storage (#20585)](https://github.com/erigontech/erigon/commit/3456be6cdcc98685e96355c5904dbf2f61252bc0) - 2026-04-16
* [Commit] [node/app/event: use atomic.Pointer[handlerMap] for lock-free Publish (#20584)](https://github.com/erigontech/erigon/commit/3d1c72bd70a67a02a408894d3faba181ed625dce) - 2026-04-16
* [Pull Request] [node/components/sentry: extract sentry component from backend.go](https://github.com/erigontech/erigon/pull/20629) - 2026-04-17
* [Pull Request] [db/state: restore empty tombstones on unwind and honor them in getLatestFromDb](https://github.com/erigontech/erigon/pull/20627) - 2026-04-17
* [Review] [Review on: execution: enforce strict BAL validation (EIP-7928)](https://github.com/erigontech/erigon/pull/20602#pullrequestreview-4128827682) - 2026-04-17
* [Pull Request] [db/state: prune TemporalMemBatch overlay entries past unwindToTxNum](https://github.com/erigontech/erigon/pull/20625) - 2026-04-17
* [Pull Request] [node/eth, db/downloader: gate chain.toml v2 publish paths behind --snap.p2p-manifest](https://github.com/erigontech/erigon/pull/20615) - 2026-04-17
* [Pull Request] [db/kv/membatchwithdb: delegate HistorySeek / HistoryRange to backing tx](https://github.com/erigontech/erigon/pull/20624) - 2026-04-17
* [Issue] [chain.toml V2: versioned snapshot manifest for decentralised archive distribution](https://github.com/erigontech/erigon/issues/20617) - 2026-04-17
* [Issue] [chain.toml V2 target format: what we're building toward](https://github.com/erigontech/erigon/issues/20619) - 2026-04-17
* [Issue] [chain.toml V2 baseline: what ships first (PR #20527)](https://github.com/erigontech/erigon/issues/20618) - 2026-04-17
* [Commit] [db/state: prune TemporalMemBatch overlay entries past unwindToTxNum (#20625)](https://github.com/erigontech/erigon/commit/2698b381bbae5b2d9b912f2bdc262bbecf03b7b6) - 2026-04-17
* [Commit] [node/eth, db/downloader: gate chain.toml v2 publish paths behind --snap.p2p-manifest (#20615)](https://github.com/erigontech/erigon/commit/5d6a5ac584bc15ae69a6d4b652bcfa690d0b9000) - 2026-04-17
* [Commit] [node/components/storage: extract storage component from backend.go (#20476)](https://github.com/erigontech/erigon/commit/8d1883ebd10a1cd9f50fda218094e02120a2ee51) - 2026-04-18
* [Commit] [db/kv/membatchwithdb: delegate HistorySeek / HistoryRange to backing tx (#20624)](https://github.com/erigontech/erigon/commit/a5fb044db5fa8195892d88fa74f0345c060f4cec) - 2026-04-18
* [Commit] [node/components: extract downloader from backend.go, add event guidelines (#20471)](https://github.com/erigontech/erigon/commit/56ea4a2ffb93ee4ec51a1c7f59134f1b1d0e50ac) - 2026-04-18
* [Commit] [db/state: restore empty tombstones on unwind and honor them in getLatestFromDb (#20627)](https://github.com/erigontech/erigon/commit/d593fd35361553f572b510f4698a49db82769bf9) - 2026-04-18
* [Commit] [node/components/sentry: extract sentry component from backend.go (#20629)](https://github.com/erigontech/erigon/commit/e33b55911f0da9e9f2736feeef855cdde85354f7) - 2026-04-19
* [Review] [Review on: execution/state: preserve versionedReads for destroyed accounts in FinalizeTx](https://github.com/erigontech/erigon/pull/20660#pullrequestreview-4138191578) - 2026-04-20
* [Review] [Review on: db/state: preserve per-step unwind entries so Flush reverts every orphan](https://github.com/erigontech/erigon/pull/20710#pullrequestreview-4146654360) - 2026-04-21
* [Pull Request] [cmd/utils: expose executor perf toggles as --exec.* CLI flags](https://github.com/erigontech/erigon/pull/20797) - 2026-04-24
* [Pull Request] [p2p/protocols/eth: EIP-8159 eth/71 wire protocol (PR 1/3)](https://github.com/erigontech/erigon/pull/20793) - 2026-04-24
* [Pull Request] [p2p/sentry, node/eth: EIP-8159 eth/71 BAL fetcher + background downloader (PR 3/3)](https://github.com/erigontech/erigon/pull/20795) - 2026-04-24
* [Pull Request] [p2p/protocols/eth, p2p/sentry: EIP-8159 eth/71 handler + sentry dispatch (PR 2/3)](https://github.com/erigontech/erigon/pull/20794) - 2026-04-24
* [Issue] [bal-devnet-3: block 503 gas mismatch (EIP-8037 state-gas accounting)](https://github.com/erigontech/erigon/issues/20791) - 2026-04-24
* [Commit] [cmd/utils: expose executor perf toggles as --exec.* CLI flags (#20797)](https://github.com/erigontech/erigon/commit/3fa93ab9faa18f6630972d2117a764f1309d5c8b) - 2026-04-24
* [Pull Request] [parallel commitment calculations implemented](https://github.com/erigontech/erigon/pull/20805) - 2026-04-25
* [Pull Request] [p2p: preserve full enode for inbound connections from static peers](https://github.com/erigontech/erigon/pull/20827) - 2026-04-26
* [Commit] [p2p/protocols/eth: EIP-8159 eth/71 wire protocol (PR 1/3) (#20793)](https://github.com/erigontech/erigon/commit/0f080ebe93dd4dc6c07cac66b26deaa6709a2dac) - 2026-04-26
* [Pull Request] [ci: temporarily skip debug_traceBlockByNumber/test_{33,34} after prestateTracer fix](https://github.com/erigontech/erigon/pull/20845) - 2026-04-27
* [Commit] [p2p/protocols/eth, p2p/sentry: EIP-8159 eth/71 handler + sentry dispatch (PR 2/3) (#20794)](https://github.com/erigontech/erigon/commit/c568a381bdbda2220e6d6503f46de7dff68e0b22) - 2026-04-27
* [Commit] [p2p: preserve full enode for inbound connections from static peers (#20827)](https://github.com/erigontech/erigon/commit/e2606f209ef6c50619216b2cd8fc3272c069adad) - 2026-04-27

* [Pull Request] [p2p/sentry, rpc: restore eth/71 server-side dispatch (EIP-7928 / EIP-8159 Amsterdam)](https://github.com/erigontech/erigon/pull/20893) - 2026-04-28
* [Pull Request] [[bal-devnet-3] p2p, txpool: fix Hive eth devp2p test failures (#20733)](https://github.com/erigontech/erigon/pull/20879) - 2026-04-28
* [Pull Request] [[bal-devnet-3] p2p/protocols/eth, p2p/sentry: EIP-8159 eth/71 handler + sentry dispatch (#20794)](https://github.com/erigontech/erigon/pull/20881) - 2026-04-28
* [Pull Request] [[bal-devnet-3] p2p/protocols/eth: EIP-8159 eth/71 wire protocol (#20793)](https://github.com/erigontech/erigon/pull/20880) - 2026-04-28
* [Commit] [cmd/utils: add --exec.serial flag to clamp workers to 1 (#20853)](https://github.com/erigontech/erigon/commit/5340dd0a5049947d87bde9f758e5d8010ac60437) - 2026-04-28
* [Commit] [ci: temporarily skip debug_traceBlockByNumber/test_{33,34} after prestateTracer fix (#20845)](https://github.com/erigontech/erigon/commit/93b3463022bd27101b756882a769a656cec3d299) - 2026-04-28
* [Pull Request] [[bal-devnet-3] --exec.no-prune now disables all DB pruning](https://github.com/erigontech/erigon/pull/20914) - 2026-04-29
* [Pull Request] [execution/stagedsync, cmd/utils: --exec.no-prune now disables all DB pruning](https://github.com/erigontech/erigon/pull/20915) - 2026-04-29
* [Pull Request] [snapshot-flow: trust + validation + producer-gate scaffolding (low-risk preparation)](https://github.com/erigontech/erigon/pull/20933) - 2026-04-30
* [Issue] [Erigon trails geth/besu/nethermind by ~1.5–2× on cold-SSTORE-bloated workloads; planned fix blocked by --experimental.concurrent-commitment wrong-trie-root bug](https://github.com/erigontech/erigon/issues/20920) - 2026-04-30
* [Commit] [execution/stagedsync, cmd/utils: --exec.no-prune now disables all DB pruning (#20915)](https://github.com/erigontech/erigon/commit/fda665c0ab797989b0f286bb8bedcdb0a881bbdb) - 2026-04-30
* [Issue] [commitment: GetAsOf on-disk shortcut missing — drives ~2 GiB unnecessary history-file I/O on SSTORE-bloated benchmark](https://github.com/erigontech/erigon/issues/20955) - 2026-05-02
* [Issue] [exec3/remove-rwtx-threading-merge-main ~34% slower than bal-devnet-3 on SSTORE-bloated benchmark — for visibility](https://github.com/erigontech/erigon/issues/20956) - 2026-05-02
* [Issue] [exec3 finalizeTx/Simple: coinbase-handling tests stale post-merge](https://github.com/erigontech/erigon/issues/20962) - 2026-05-03
* [Issue] [parallel commitment calculator: ModeUpdate sibling-encoding bug](https://github.com/erigontech/erigon/issues/20961) - 2026-05-03
* [Pull Request] [commitment: extract unfoldKeyPath as per-key traversal primitive](https://github.com/erigontech/erigon/pull/20988) - 2026-05-04
* [Pull Request] [commitment: extract canonical DecodeBranchInto (refactor toward representation reduction)](https://github.com/erigontech/erigon/pull/20984) - 2026-05-04
* [Pull Request] [commitment: WarmupCache hit/miss/evict observability counters](https://github.com/erigontech/erigon/pull/20983) - 2026-05-04
* [Pull Request] [stagedsync/exec3_parallel: re-enable trie warmup (8× throughput on SSTORE-bloat workload)](https://github.com/erigontech/erigon/pull/20982) - 2026-05-04
* [Pull Request] [cmd, dbg: add --exec.no-background-maintenance flag for focused perf testing](https://github.com/erigontech/erigon/pull/20977) - 2026-05-04
* [Issue] [Commitment trie bottleneck investigation: measurements + proposed solution for #20920](https://github.com/erigontech/erigon/issues/20976) - 2026-05-04
* [Commit] [p2p/sentry, node/eth: EIP-8159 eth/71 BAL fetcher + background downloader (PR 3/3) (#20795)](https://github.com/erigontech/erigon/commit/2d73b3dcd5216b5d228eabcc91a657f6a5025f5b) - 2026-05-04
* [Pull Request] [[bal-devnet-3] rpc/jsonrpc, cmd: tooling used to find the eth/71 dispatch bug (#20893)](https://github.com/erigontech/erigon/pull/21003) - 2026-05-05
* [Commit] [parallel commitment calculations implemented (#20805)](https://github.com/erigontech/erigon/commit/b72aa7b4f7e3ea209f54c09c5d9b07cd5715ca43) - 2026-05-05
* [Review] [Review on: snapshot-flow: trust + validation + producer-gate scaffolding (low-risk preparation)](https://github.com/erigontech/erigon/pull/20933#pullrequestreview-4238894672) - 2026-05-06
* [Pull Request] [ci: matrix-test serial vs parallel exec across the test workflows](https://github.com/erigontech/erigon/pull/21017) - 2026-05-06
* [Pull Request] [[bal-devnet-3] cmd, dbg: add --exec.no-background-maintenance flag (#20977)](https://github.com/erigontech/erigon/pull/21015) - 2026-05-06
* [Pull Request] [stagedsync: fix commitmentCalculator asOfReader.txNum=0 lazy-load on snapshot-loaded chains](https://github.com/erigontech/erigon/pull/21010) - 2026-05-06
* [Review] [Review on: execution/execmodule: use last known finalised hash for fcu finalisedBlockNum](https://github.com/erigontech/erigon/pull/21007#pullrequestreview-4234438543) - 2026-05-06
* [Review] [Review on: execution/engineapitester: refactor enginex and engineapitester to not depend on testing.TB](https://github.com/erigontech/erigon/pull/21006#pullrequestreview-4234414937) - 2026-05-06
* [Commit] [cmd, dbg: add --exec.no-background-maintenance flag for focused perf testing (#20977)](https://github.com/erigontech/erigon/commit/6c23cd54e6d61de506bb29292f942bd221bb1d6e) - 2026-05-06
* [Pull Request] [execution/stagedsync: extract helpers so robustness tests drive production](https://github.com/erigontech/erigon/pull/21046) - 2026-05-07
* [Pull Request] [execution/stagedsync: don't flag maxBlockNum on partial-batch apply-loop exit](https://github.com/erigontech/erigon/pull/21039) - 2026-05-07
* [Pull Request] [state, stagedsync: parallel-exec wrong-root fix for SD vs EIP-161 emptyRemoval](https://github.com/erigontech/erigon/pull/21032) - 2026-05-07
* [Pull Request] [execution/execmodule: wire stateCache into canonical UpdateForkChoice](https://github.com/erigontech/erigon/pull/21042) - 2026-05-07
* [Review] [Review on: ci: matrix-test serial vs parallel exec across the test workflows](https://github.com/erigontech/erigon/pull/21017#pullrequestreview-4243482354) - 2026-05-07
* [Commit] [stagedsync: fix commitmentCalculator asOfReader.txNum=0 lazy-load on snapshot-loaded chains (#21010)](https://github.com/erigontech/erigon/commit/69d618119bcede6c2ce0d674397926335b12dbec) - 2026-05-07
* [Review] [Review on: execution/stagedsync: advance Execution stage to snapshot commitment block](https://github.com/erigontech/erigon/pull/21069#pullrequestreview-4253128511) - 2026-05-08
* [Pull Request] [db/state: serialize Aggregator.Set*Workers to fix race with collate (blocks #21039 CI)](https://github.com/erigontech/erigon/pull/21062) - 2026-05-08
* [Commit] [state, stagedsync: parallel-exec wrong-root fix for SD vs EIP-161 emptyRemoval (#21032)](https://github.com/erigontech/erigon/commit/95d96627ceedcda47cff3075b409365eb7f43170) - 2026-05-08
* [Commit] [execution/stagedsync: don't flag maxBlockNum on partial-batch apply-loop exit (#21039)](https://github.com/erigontech/erigon/commit/2346a98bc86b77d90aeb12bfdbff69c2456f5ae9) - 2026-05-08
* [Commit] [execution/execmodule: wire stateCache into canonical UpdateForkChoice (#21042)](https://github.com/erigontech/erigon/commit/9907f6efa521a2d29b5c889505c9ef6989037738) - 2026-05-08
* [Commit] [db/state: serialize Aggregator.Set*Workers to fix race with collate (blocks #21039 CI) (#21062)](https://github.com/erigontech/erigon/commit/2d4e53d0fa80e9c0e71529ed183bea07c73458fe) - 2026-05-08
* [Pull Request] [.claude/skills: add panda-install skill](https://github.com/erigontech/erigon/pull/21090) - 2026-05-10
* [Pull Request] [execution/stagedsync, db/state: parallel-commitment correctness for reorg/unwind + SD recreate](https://github.com/erigontech/erigon/pull/21088) - 2026-05-10
* [Commit] [.claude/skills: add panda-install skill (#21090)](https://github.com/erigontech/erigon/commit/78c23781984fe7b0ea923f8514b4ab10e299233a) - 2026-05-11
* [Review] [Review on: execution/stagedsync, db/state: parallel-commitment correctness for reorg/unwind + SD recreate](https://github.com/erigontech/erigon/pull/21088#pullrequestreview-4263281557) - 2026-05-11
* [Issue] [Parallel-exec hardening: residual functional test failures under EXEC3_PARALLEL=true unrelated to commitment-accumulator races](https://github.com/erigontech/erigon/issues/21108) - 2026-05-11
* [Issue] [Parallel-exec hardening: stage-exec-test (from-0 / chaintip / resume-nonchaintip) fails in both serial and parallel modes](https://github.com/erigontech/erigon/issues/21107) - 2026-05-11
* [Issue] [Lock-free parallel execution: derive per-block changesets post-hoc, remove changeset accumulator from the exec path](https://github.com/erigontech/erigon/issues/21106) - 2026-05-11
* [Commit] [execution/stagedsync, db/state: parallel-commitment correctness for reorg/unwind + SD recreate (#21088)](https://github.com/erigontech/erigon/commit/bfa03df625c6928a354b79427ed344e74567c76b) - 2026-05-11
* [Pull Request] [execution: parallel-exec correctness + perf fixes; gate residual EXEC3_PARALLEL flakes (#21136)](https://github.com/erigontech/erigon/pull/21153) - 2026-05-12
* [Pull Request] [execution/stagedsync: install the per-block changeset accumulator before any of the block's writes](https://github.com/erigontech/erigon/pull/21145) - 2026-05-12
* [Issue] [Parallel-exec: route the per-tx writeset through one faithful path; remove normalizeWriteSet/calcState; carry serial-finalize signals on ExecutionResult](https://github.com/erigontech/erigon/issues/21138) - 2026-05-12
* [Issue] [Parallel-exec: residual functional failures skipped to land the exec-mode CI matrix](https://github.com/erigontech/erigon/issues/21136) - 2026-05-12
* [Pull Request] [execution/stagedsync: fix parallel-exec BAL race from duplicate coinbase BalancePath write in finalize](https://github.com/erigontech/erigon/pull/21177) - 2026-05-13
* [Pull Request] [execution/stagedsync: use applyTx for commitment txNum to avoid stale fallback](https://github.com/erigontech/erigon/pull/21174) - 2026-05-13
* [Review] [Review on: execution: fix unwind edge cases for parallel exec and add benchmark-parallel exec shards to CI](https://github.com/erigontech/erigon/pull/21163#pullrequestreview-4279276638) - 2026-05-13
* [Commit] [execution/stagedsync: use applyTx for commitment txNum to avoid stale fallback (#21174)](https://github.com/erigontech/erigon/commit/448a0828b563184f002bf8d1f300c50c41e0429a) - 2026-05-13
* [Commit] [execution: parallel-exec correctness + perf fixes; gate residual EXEC3_PARALLEL flakes (#21136) (#21153)](https://github.com/erigontech/erigon/commit/958b2fbb8579135330894416119014c267cbe26b) - 2026-05-15
* [Commit] [execution/stagedsync: fix parallel-exec BAL race from duplicate coinbase BalancePath write in finalize (#21177)](https://github.com/erigontech/erigon/commit/9912fc5661e6edb0dd2e9dfa55ac7b445cfc0b0a) - 2026-05-14
* [Pull Request] [execution/state: mirror createObjectChange dirty-tracking on resetObjectChange (#21138)](https://github.com/erigontech/erigon/pull/21220) - 2026-05-15
* [Review] [Review on: ci: matrix-test serial vs parallel exec across the test workflows](https://github.com/erigontech/erigon/pull/21017#pullrequestreview-4296541584) - 2026-05-15
* [Pull Request] [cmd/integration: respect ERIGON_-prefixed EXEC3_PARALLEL in stages.go default](https://github.com/erigontech/erigon/pull/21210) - 2026-05-15
* [Pull Request] [execution/stagedsync: extract minIBS post-apply path into a dedicated method](https://github.com/erigontech/erigon/pull/21212) - 2026-05-15
* [Pull Request] [execution/stagedsync: drop dead finalizeWithIBS + finalizeTx (delta-args)](https://github.com/erigontech/erigon/pull/21211) - 2026-05-15
* [Review] [Review on: execution: implement EIP-8037 changes and simplifications for bal-devnet-7](https://github.com/erigontech/erigon/pull/21207#pullrequestreview-4296131584) - 2026-05-15
* [Issue] [Parallel-exec: resetObjectChange.dirtied() asymmetry drops SD-revival writes for some scenarios; narrow fix needed](https://github.com/erigontech/erigon/issues/21217) - 2026-05-15
* [Issue] [Parallel exec: TestDeleteRecreateSlotsAcrossManyBlocks intermittently hits 'too many incarnations' cap under -race CI load](https://github.com/erigontech/erigon/issues/21215) - 2026-05-15
* [Review] [Review on: cmd/integration, execution/stagedsync: fix from-0 flow (env-prefix + reset-progress-delete)](https://github.com/erigontech/erigon/pull/21210#pullrequestreview-4303533944) - 2026-05-16
* [Issue] [engine_getBlobs p50 ≈ 55 ms (rank 6/6) vs reth 3.5 ms on ethpandaops fleet — likely p.lock contention](https://github.com/erigontech/erigon/issues/21226) - 2026-05-16
* [Pull Request] [execution/stagedsync: reject blocks containing a tx with gas > block gas limit](https://github.com/erigontech/erigon/pull/21237) - 2026-05-17
* [Pull Request] [execution: align transaction-validation error wording with go-ethereum](https://github.com/erigontech/erigon/pull/21235) - 2026-05-17
* [Pull Request] [execution/stagedsync: reject blocks containing a tx with gas > block gas limit](https://github.com/erigontech/erigon/pull/21236) - 2026-05-17
* [Pull Request] [execution/state: don't drop CodePath writes for newly-created accounts in SetCode](https://github.com/erigontech/erigon/pull/21234) - 2026-05-17
* [Pull Request] [agents.md: ban adding test skips without explicit user request](https://github.com/erigontech/erigon/pull/21232) - 2026-05-17
* [Issue] [Align tx-validation error wording with go-ethereum (paired with rpc-tests golden update)](https://github.com/erigontech/erigon/issues/21239) - 2026-05-17
* [Commit] [agents.md: ban adding test skips without explicit user request (#21232)](https://github.com/erigontech/erigon/commit/23f2119585e0c6e84d479a2084e75b0469ab6240) - 2026-05-17
* [Pull Request] [Fixes for EEST max-allowed-failures: 0 shards](https://github.com/erigontech/erigon/pull/21260) - 2026-05-18
* [Commit] [Fixes for EEST max-allowed-failures: 0 shards (#21260)](https://github.com/erigontech/erigon/commit/2b1da694115270fb2a750434836e695743720cfd) - 2026-05-19
* [Commit] [execution: extract EIP-8037 inclusion check, run it for parallel exec (#21237)](https://github.com/erigontech/erigon/commit/9424ac368d8003d3aaf324f5784fc25b6807ae54) - 2026-05-18
* [Commit] [cmd/integration, execution/stagedsync: fix from-0 flow (env-prefix + reset-progress-delete) (#21210)](https://github.com/erigontech/erigon/commit/7569867d8c710766b05524fa4f298cedc54c8636) - 2026-05-18
* [Commit] [execution/state: don't drop CodePath writes for newly-created accounts in SetCode (#21234)](https://github.com/erigontech/erigon/commit/cd444e6f492cc901e8cf06bacc77c2a7e8c7ef1d) - 2026-05-18
* [Pull Request] [execution: fix parallel-exec SD-recreate flake + validator false positives](https://github.com/erigontech/erigon/pull/21294) - 2026-05-20
* [Pull Request] [execution/rlp, execution/types: cut RLP header-decode allocations](https://github.com/erigontech/erigon/pull/21287) - 2026-05-19
* [Pull Request] [execution/engineapi/engineapitester: respect caller deadline in RetryEngine](https://github.com/erigontech/erigon/pull/21274) - 2026-05-19
* [Issue] [execution/state: collapse BlockStateCache write-buffer into direct SharedDomains writes](https://github.com/erigontech/erigon/issues/21285) - 2026-05-19
* [Commit] [execution/engineapi/engineapitester: respect caller deadline in RetryEngine (#21274)](https://github.com/erigontech/erigon/commit/2d99c85a25f02c909cfa27aa71e431578cdc7da7) - 2026-05-19
* [Pull Request] [execution/state: per-path revival resolution in versionedRead](https://github.com/erigontech/erigon/pull/21323) - 2026-05-20
* [Review] [Review on: execution: fix parallel-exec SD-recreate flake + validator false positives](https://github.com/erigontech/erigon/pull/21294#pullrequestreview-4327678014) - 2026-05-20
* [Review] [Review on: execution/state: exclude own-tx writes from SD revival check](https://github.com/erigontech/erigon/pull/21286#pullrequestreview-4325309631) - 2026-05-20
* [Issue] [parallel-exec: remove skipCheck and the heuristics compensating for skip-overridden results](https://github.com/erigontech/erigon/issues/21319) - 2026-05-20
* [Issue] [parallel-exec: validateReadImpl recursive cross-validate probes are inert no-ops](https://github.com/erigontech/erigon/issues/21318) - 2026-05-20
* [Commit] [execution: fix parallel-exec SD-recreate flake + validator false positives (#21294)](https://github.com/erigontech/erigon/commit/8990fc459394b44b1092f2c1367d8ba10b66ec69) - 2026-05-20
* [Commit] [execution/rlp, execution/types: cut RLP header-decode allocations (#21287)](https://github.com/erigontech/erigon/commit/e00f595661a6060691c8c53602b13e7eb8532cd1) - 2026-05-20
* [Pull Request] [execution: remove parallel-exec skipCheck — validator is sole source of truth (#21319)](https://github.com/erigontech/erigon/pull/21344) - 2026-05-21
* [Pull Request] [execution/state: per-path revival in versionedRead MVReadResultNone branch](https://github.com/erigontech/erigon/pull/21345) - 2026-05-21
* [Review] [Review on: db/kv/membatchwithdb: use Append in MemoryMutation.Flush for sorted-key tables](https://github.com/erigontech/erigon/pull/21313#pullrequestreview-4341018467) - 2026-05-21
* [Review] [Review on: rpc/jsonrpc, node/ethconfig: enable FcuBackgroundCommit by default](https://github.com/erigontech/erigon/pull/21293#pullrequestreview-4341050308) - 2026-05-21
* [Pull Request] [node/eth: wait for the KZG warmup goroutine on shutdown](https://github.com/erigontech/erigon/pull/21325) - 2026-05-21
* [Commit] [execution/stagedsync: drop dead finalizeWithIBS + finalizeTx (delta-args) (#21211)](https://github.com/erigontech/erigon/commit/44bbf3890eee0c2f5e46087c4f3ac14fb4c9cf69) - 2026-05-21
* [Commit] [node/eth: wait for the KZG warmup goroutine on shutdown (#21325)](https://github.com/erigontech/erigon/commit/b7ccfa652b1c244ab1827cf5f867f6748b239746) - 2026-05-21
* [Commit] [execution/state: per-path revival resolution in versionedRead (#21323)](https://github.com/erigontech/erigon/commit/0870ec08747753c00f24b905907284f1bdbad280) - 2026-05-21
* [Pull Request] [execution/stagedsync: tests for finalize coinbase/burnt fee write invalidation](https://github.com/erigontech/erigon/pull/21373) - 2026-05-22
* [Review] [Review on: execution/engineapi: replay cached validation error on bad-block short-circuit](https://github.com/erigontech/erigon/pull/21362#pullrequestreview-4343982603) - 2026-05-22
* [Commit] [execution/state: per-path revival in versionedRead MVReadResultNone branch (#21345)](https://github.com/erigontech/erigon/commit/95567f1836f462c4345254870e58a051a623ae8f) - 2026-05-22
* [Pull Request] [State Cache Consolidation](https://github.com/erigontech/erigon/pull/21380) - 2026-05-23
* [Pull Request] [[PROBE-ONLY] EngineXTestRunner: force-evict tester per Run — investigates #21380 EEST regression (hypothesis: cache reuse across tests)](https://github.com/erigontech/erigon/pull/21383) - 2026-05-23
* [Pull Request] [[PROBE-ONLY] revert BranchCache lifecycle family — investigates #21380 EEST regression](https://github.com/erigontech/erigon/pull/21381) - 2026-05-23
* [Pull Request] [Parallel-exec correctness fixes (PR #3 of the perf stack)](https://github.com/erigontech/erigon/pull/21387) - 2026-05-24
* [Pull Request] [StateCache LRU + Mode rework (PR #2 of the perf stack)](https://github.com/erigontech/erigon/pull/21386) - 2026-05-24
* [Review] [Review on: execution/stagedsync: tests for finalize coinbase/burnt fee write invalidation](https://github.com/erigontech/erigon/pull/21373#pullrequestreview-4358797267) - 2026-05-25
* [Commit] [execution/stagedsync: tests for finalize coinbase/burnt fee write invalidation (#21373)](https://github.com/erigontech/erigon/commit/644b538e28f6ec081785e481c9401e43c0be247e) - 2026-05-25
* [Commit] [ci: matrix-test serial vs parallel exec across the test workflows (#21017)](https://github.com/erigontech/erigon/commit/7827ec7268ffc9f4c4b97cfab6740d2f8fb1fdb2) - 2026-05-25
* [Pull Request] [execution/stagedsync: move coinbase/burnt tip credit out of finalize into apply-loop pre-validate step](https://github.com/erigontech/erigon/pull/21423) - 2026-05-26
* [Review] [Review on: execution/stagedsync: move coinbase/burnt tip credit out of finalize into apply-loop pre-validate step](https://github.com/erigontech/erigon/pull/21423#pullrequestreview-4365290038) - 2026-05-26
* [Pull Request] [BAL-driven parallel commitment (PR #5 of the perf stack)](https://github.com/erigontech/erigon/pull/21416) - 2026-05-26
* [Pull Request] [FCU semaphore decouple + foreground-priority bg-commit worker (PR #4 of the perf stack)](https://github.com/erigontech/erigon/pull/21414) - 2026-05-26
* [Pull Request] [stagedsync/exec3_parallel: re-enable trie warmup on parallel path](https://github.com/erigontech/erigon/pull/21454) - 2026-05-27
* [Review] [Review on: State Cache Consolidation (PR #1 of the perf stack)](https://github.com/erigontech/erigon/pull/21380#pullrequestreview-4370331431) - 2026-05-27
* [Pull Request] [common/dbg, execution: PERF_PROFILES env knob + pprof labels for parallel exec phases](https://github.com/erigontech/erigon/pull/21516) - 2026-05-29
* [Commit] [common/dbg, execution: PERF_PROFILES env knob + pprof labels for parallel exec phases (#21516)](https://github.com/erigontech/erigon/commit/a192da320e76c41fe0a7d4b4c44825d0af79471b) - 2026-05-30
* [Pull Request] [execution/state: typed-vio refactor (L2 — typed AddressEntry + WriteCell[T] + sync.Pool)](https://github.com/erigontech/erigon/pull/21536) - 2026-05-31
* [Commit] [stagedsync/exec3_parallel: re-enable trie warmup on parallel path (#21454)](https://github.com/erigontech/erigon/commit/07d53af1a4d29857d898b4a44df42419cfef6318) - 2026-05-31
* [Review] [Review on: execution/types: clear AuRa/PoS fields on Header decode to stop hoisted-reuse leak](https://github.com/erigontech/erigon/pull/21478#pullrequestreview-4400484800) - 2026-06-01
* [Pull Request] [common/dbg: default EXEC3_PARALLEL=true](https://github.com/erigontech/erigon/pull/21591) - 2026-06-02
* [Pull Request] [execution/state, stagedsync: parallel-exec SD-revival and metamorphic-CREATE2 fixes](https://github.com/erigontech/erigon/pull/21590) - 2026-06-02
* [Review] [Review on: execution/state, stagedsync: parallel-exec SD-revival and metamorphic-CREATE2 fixes](https://github.com/erigontech/erigon/pull/21590#pullrequestreview-4421570909) - 2026-06-03
* [Commit] [execution/state, stagedsync: parallel-exec SD-revival and metamorphic-CREATE2 fixes (#21590)](https://github.com/erigontech/erigon/commit/da0a479b795330c0f8cd7763c5bf0207b0f88f07) - 2026-06-03
* [Pull Request] [db/state/execctx: fix AccountsDomain codeHash decode (DeserialiseV3) — correctness](https://github.com/erigontech/erigon/pull/21623) - 2026-06-04
* [Pull Request] [fix: PoS dev mode — enable Fusaka (Fulu CL + Osaka EL) block production](https://github.com/erigontech/erigon/pull/21646) - 2026-06-05
* [Issue] [execution/stagedsync (senders): ECDSA sender-recovery underutilises cores (~5/12) — serial feed/drain/flush bottleneck](https://github.com/erigontech/erigon/issues/21637) - 2026-06-05
* [Commit] [common/dbg: default EXEC3_PARALLEL=true (#21591)](https://github.com/erigontech/erigon/commit/011159cbd6d6663067501ea5e9f4f8b5cf9b0252) - 2026-06-05
* [Review] [Review on: execution: fix parallel exec to produce changesets at end of each batch as serial](https://github.com/erigontech/erigon/pull/21659#pullrequestreview-4443303893) - 2026-06-06
* [Review] [Review on: execution: rationalise extremely verbose bal logging](https://github.com/erigontech/erigon/pull/21649#pullrequestreview-4442356223) - 2026-06-06
* [Review] [Review on: execution: fix sporadic bal mismatches due to phantom accesses in system txns](https://github.com/erigontech/erigon/pull/21654#pullrequestreview-4442355574) - 2026-06-06
* [Pull Request] [execution/stagedsync: parallel-exec - flush invalid-tx writes as Estimate](https://github.com/erigontech/erigon/pull/21667) - 2026-06-07
* [Pull Request] [db/state/kvmetrics: process-level channel-fed KV-read metrics collector](https://github.com/erigontech/erigon/pull/21663) - 2026-06-07
* [Review] [Review on: execution/p2p: rewrite the eth/71 BAL fetcher due to correctness issues](https://github.com/erigontech/erigon/pull/21679#pullrequestreview-4449504863) - 2026-06-08
* [Commit] [execution/stagedsync: parallel-exec - flush invalid-tx writes as Estimate (#21667)](https://github.com/erigontech/erigon/commit/17a45ce1b6b8f24d9288de8867adff1dff709992) - 2026-06-08
* [Pull Request] [execution/stagedsync: recover CodePath alongside CodeHashPath in parallel normalizeWriteSet](https://github.com/erigontech/erigon/pull/21706) - 2026-06-09
* [Pull Request] [execution/stagedsync: cancel executor on first ErrWrongTrieRoot](https://github.com/erigontech/erigon/pull/21731) - 2026-06-10
* [Pull Request] [[r3.5] execution/stagedsync: cancel executor on first ErrWrongTrieRoot](https://github.com/erigontech/erigon/pull/21733) - 2026-06-10
* [Pull Request] [[r3.5] execution/stagedsync: preserve real error through ErrExecAbortError wrap](https://github.com/erigontech/erigon/pull/21727) - 2026-06-10
* [Issue] [Unify the temporal kv GetLatest interface — eliminate accreted duck-typed metered-getter variants](https://github.com/erigontech/erigon/issues/21739) - 2026-06-11
* [Commit] [fix: PoS dev mode — enable Fusaka (Fulu CL + Osaka EL) block production (#21646)](https://github.com/erigontech/erigon/commit/d47ea5bf37b40f5b8d56291d4d35c85c30c37282) - 2026-06-10
* [Issue] [Thread caller context through the state-read path (replace context.TODO() bridges) — for metrics, then tracing/logging](https://github.com/erigontech/erigon/issues/21756) - 2026-06-11
* [Issue] [kv/state caches: tidy FlushOption + make cache consistency under unwind (txNum, epoch)-based without full iteration](https://github.com/erigontech/erigon/issues/21752) - 2026-06-11
* [Pull Request] [.claude: anchor the comment policy as a rule + advisory write-time hook](https://github.com/erigontech/erigon/pull/21775) - 2026-06-12
* [Review] [Review on: execution/stagedsync: recover CodePath alongside CodeHashPath in parallel normalizeWriteSet](https://github.com/erigontech/erigon/pull/21706#pullrequestreview-4488309790) - 2026-06-12
* [Review] [Review on: execution/stagedsync: recover CodePath alongside CodeHashPath in parallel normalizeWriteSet](https://github.com/erigontech/erigon/pull/21706#pullrequestreview-4491505138) - 2026-06-13
* [Commit] [.claude: anchor the comment policy as a rule + advisory write-time hook (#21775)](https://github.com/erigontech/erigon/commit/db998ff9492c7b13314eae9b6511982e5ece850f) - 2026-06-13
* [Pull Request] [cl/validator/devvalidator: fix dev-mode validator drain that halts the chain (Electra attestation gap + divide-by-zero guard)](https://github.com/erigontech/erigon/pull/21851) - 2026-06-16
* [Commit] [State Cache Consolidation (PR #1 of the perf stack) (#21380)](https://github.com/erigontech/erigon/commit/193d04ae2e617a61fabb725d12154eef2f364111) - 2026-06-16
* [Commit] [cl/validator/devvalidator: fix dev-mode validator drain that halts the chain (Electra attestation gap + divide-by-zero guard) (#21851)](https://github.com/erigontech/erigon/commit/677d3acaa9375e20d4a1f74ae335dcbc1f96708e) - 2026-06-19
* [Pull Request] [execution/stagedsync: AuRa genesis bypass for parallel-exec emptyRemoval](https://github.com/erigontech/erigon/pull/21930) - 2026-06-21
* [Pull Request] [[r3.5] execution/stagedsync: AuRa genesis bypass for parallel-exec emptyRemoval](https://github.com/erigontech/erigon/pull/21931) - 2026-06-21
* [Pull Request] [db/state: skip DomainDel(AccountsDomain) when prev value is already nil](https://github.com/erigontech/erigon/pull/21939) - 2026-06-22
* [Review] [Review on: execution/state: typed-vio refactor (L2 — typed AddressEntry + WriteCell[T] + sync.Pool)](https://github.com/erigontech/erigon/pull/21536#pullrequestreview-4544128821) - 2026-06-22
* [Pull Request] [execution/state, execution/stagedsync: retain AuRa SystemAddress in all EIP-161 empty-removal paths (extend #21930 family)](https://github.com/erigontech/erigon/pull/21937) - 2026-06-22
* [Pull Request] [[r3.5] execution/state, execution/stagedsync: retain AuRa SystemAddress in all EIP-161 empty-removal paths](https://github.com/erigontech/erigon/pull/21938) - 2026-06-22
* [Commit] [db/state: skip DomainDel(AccountsDomain) when prev value is already nil (#21939)](https://github.com/erigontech/erigon/commit/306e2c9f66432542e10b16a3679b7398948481ee) - 2026-06-22
* [Commit] [execution/stagedsync: cancel executor on first ErrWrongTrieRoot (#21731)](https://github.com/erigontech/erigon/commit/e78531bd5604985c3e24c195655416ada6f6e313) - 2026-06-22
* [Commit] [execution/state, execution/stagedsync: retain AuRa SystemAddress in all EIP-161 empty-removal paths (extend #21930 family) (#21937)](https://github.com/erigontech/erigon/commit/e431ed42b9e913e4bcb91050bff4253740600252) - 2026-06-22
* [Commit] [execution/stagedsync: AuRa genesis bypass for parallel-exec emptyRemoval (#21930)](https://github.com/erigontech/erigon/commit/3208ccf13cb39df73135ebac38541bd8cdd188e3) - 2026-06-22
* [Review] [Review on: execution/stagedsync: recover CodePath alongside CodeHashPath in parallel normalizeWriteSet](https://github.com/erigontech/erigon/pull/21706#pullrequestreview-4554587481) - 2026-06-23
* [Pull Request] [[r3.5] exec: overlay-wrap the worker chainTx once in resetTx so every reader is overlay-aware](https://github.com/erigontech/erigon/pull/21975) - 2026-06-23
* [Review] [Review on: execution/cache: StateCache LRU + Mode + (txNum,epoch) lazy unwind](https://github.com/erigontech/erigon/pull/21386#pullrequestreview-4551755750) - 2026-06-23
* [Pull Request] [feat: extension points for embedding applications](https://github.com/erigontech/erigon/pull/21976) - 2026-06-23
* [Pull Request] [exec: overlay-wrap the worker chainTx once in resetTx so every reader is overlay-aware](https://github.com/erigontech/erigon/pull/21962) - 2026-06-23
* [Pull Request] [[r3.5] db/state: collapse duplicate same-block DeleteAccount in BlockStateCache](https://github.com/erigontech/erigon/pull/21957) - 2026-06-23
* [Commit] [exec: overlay-wrap the worker chainTx once in resetTx so every reader is overlay-aware (#21962)](https://github.com/erigontech/erigon/commit/250d37f8d6b6ef80894dd418a189957a51c5ee1d) - 2026-06-23
* [Pull Request] [execution: route block validation through Engine, split gas limit, add CommitmentModel](https://github.com/erigontech/erigon/pull/22007) - 2026-06-24
* [Pull Request] [cl: pluggable consensus engine for multi-chain (beacon/rollup/dev)](https://github.com/erigontech/erigon/pull/22025) - 2026-06-25
* [Review] [Review on: BAL-driven parallel commitment](https://github.com/erigontech/erigon/pull/21416#pullrequestreview-4582272813) - 2026-06-26
* [Review] [Review on: execution/stagedsync: checkpoint commitment at step boundaries in parallel exec](https://github.com/erigontech/erigon/pull/22092#pullrequestreview-4593789446) - 2026-06-29
* [Issue] [Code and account domain writes should be atomic at the IBS/writer layer](https://github.com/erigontech/erigon/issues/22103) - 2026-06-29
* [Review] [Review on: [r3.5] execution/stagedsync: checkpoint commitment at step boundaries in parallel exec](https://github.com/erigontech/erigon/pull/22111#pullrequestreview-4600325542) - 2026-06-30
* [Issue] [execution/cache: replace warmup drain-on-unwind with getter-level epoch capture](https://github.com/erigontech/erigon/issues/22116) - 2026-06-30
* [Issue] [Flaky: TestFromZero_BranchCacheCoherentAcrossBatches/parallel — GetAsOf on TemporalMemBatch with inMemHistoryReads disabled](https://github.com/erigontech/erigon/issues/22118) - 2026-06-30
* [Commit] [execution/cache: StateCache LRU + Mode + (txNum,epoch) lazy unwind (#21386)](https://github.com/erigontech/erigon/commit/5874c5edbc1bf494f62408eb4654e8741c8d3350) - 2026-06-30
* [Commit] [execution: route block validation through Engine, split gas limit (#22007)](https://github.com/erigontech/erigon/commit/1bfb21e198b6528b4e6c0a6a21a95a632b80b037) - 2026-06-30
[erigontech/rpc-tests](https://github.com/erigontech/rpc-tests)
* [Pull Request] [mainnet/debug_traceBlockByNumber: refresh test_33/test_34 for prestateTracer deleted-accounts fix](https://github.com/erigontech/rpc-tests/pull/554) - 2026-04-27
## Q1 2026


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Pull Request] [Add invalid block marker for hive](https://github.com/erigontech/erigon/pull/18634) - 2026-01-12
* [Pull Request] [Invalid block execution fixes](https://github.com/erigontech/erigon/pull/18706) - 2026-01-17
* [Pull Request] [Fix Failing Non List Validation Hive Tests](https://github.com/erigontech/erigon/pull/18666) - 2026-01-29
* [Pull Request] [Parallel short tests fixes](https://github.com/erigontech/erigon/pull/18914) - 2026-02-07

* [Pull Request] [ Add EIP-7843: SLOTNUM implementation](https://github.com/erigontech/erigon/pull/19147) - 2026-02-14
* [Issue] [Remove TxNum & BlockNum from SharedDomains](https://github.com/erigontech/erigon/issues/19289) - 2026-02-18
* [Issue] [Remove ExecV3 from SpawnBuilderExecStage](https://github.com/erigontech/erigon/issues/19318) - 2026-02-19
* [Issue] [Remove Silkworm support from codebase](https://github.com/erigontech/erigon/issues/19403) - 2026-02-22
* [Pull Request] [Fix/bal selfdestruct netzero](https://github.com/erigontech/erigon/pull/19528) - 2026-02-27
* [Issue] [Refactor execution module gRPC interface to plain Go interface](https://github.com/erigontech/erigon/issues/19527) - 2026-02-27
* [Issue] [Downloader: missing torrent metadata for old files can block node startup, or cuase confusing logging](https://github.com/erigontech/erigon/issues/19545) - 2026-03-01
* [Issue] [BAL Related Performance Evaluation](https://github.com/erigontech/erigon/issues/19589) - 2026-03-03
* [Issue] [Remove ExecV3: End-to-end verification (build, lint, hive tests)](https://github.com/erigontech/erigon/issues/19636) - 2026-03-04
* [Issue] [Remove ExecV3: Refactor SpawnBuilderExecStage](https://github.com/erigontech/erigon/issues/19635) - 2026-03-04
* [Issue] [Remove ExecV3: Refactor BlockAssembler to accept StateWriter](https://github.com/erigontech/erigon/issues/19634) - 2026-03-04
* [Issue] [Remove ExecV3: Varied block scenarios (execution-spec-test style)](https://github.com/erigontech/erigon/issues/19633) - 2026-03-04
* [Issue] [Remove ExecV3: Extend BAL test with varied transaction types](https://github.com/erigontech/erigon/issues/19632) - 2026-03-04
* [Issue] [Remove ExecV3: Add EngineApiTester builder integration tests](https://github.com/erigontech/erigon/issues/19631) - 2026-03-04
* [Issue] [Remove ExecV3: Extend ExecModuleTester block assembly tests](https://github.com/erigontech/erigon/issues/19630) - 2026-03-04
* [Issue] [Remove ExecV3: Create faked TxnProvider for deterministic builder testing](https://github.com/erigontech/erigon/issues/19629) - 2026-03-04
* [Issue] [Rationalize IntraBlockState to a 2-Cache Model](https://github.com/erigontech/erigon/issues/19623) - 2026-03-04
* [Issue] [Testing restart instability](https://github.com/erigontech/erigon/issues/19669) - 2026-03-05
* [Issue] [Decentralized snapshot distribution via discv5 + BitTorrent](https://github.com/erigontech/erigon/issues/19660) - 2026-03-05
* [Issue] [Decentralized snapshot distribution: Identity trust via UCAN delegation](https://github.com/erigontech/erigon/issues/19659) - 2026-03-05
* [Issue] [Decentralized snapshot distribution: Statistical trust via threshold consensus](https://github.com/erigontech/erigon/issues/19658) - 2026-03-05
* [Issue] [Decentralized snapshot distribution: POC — ENR + BitTorrent flow](https://github.com/erigontech/erigon/issues/19657) - 2026-03-05
* [Issue] [Phase 1f: Block overfill and filtering rule tests](https://github.com/erigontech/erigon/issues/19645) - 2026-03-05
* [Issue] [IBS 2-Cache Phase 4b: Remove external GetOrNewStateObject callers; reimplement SetStorage override](https://github.com/erigontech/erigon/issues/19706) - 2026-03-06
* [Issue] [IBS 2-Cache Phase 2b: Remove BalanceIncreaseSet from serial/parallel applyUpdates path](https://github.com/erigontech/erigon/issues/19705) - 2026-03-06
* [Issue] [IBS 2-Cache Phase 5: Remove stateObject](https://github.com/erigontech/erigon/issues/19704) - 2026-03-06
* [Issue] [IBS 2-Cache Phase 4: Journal reverts via VersionedWrites only; migrate resetObjectChange](https://github.com/erigontech/erigon/issues/19703) - 2026-03-06
* [Issue] [IBS 2-Cache Phase 3: Fix timing hole; eliminate rs.accounts](https://github.com/erigontech/erigon/issues/19702) - 2026-03-06
* [Issue] [IBS 2-Cache Phase 2: Derive StateUpdates directly from VersionedWrites](https://github.com/erigontech/erigon/issues/19701) - 2026-03-06
* [Issue] [IBS 2-Cache Phase 1: Establish test baseline](https://github.com/erigontech/erigon/issues/19700) - 2026-03-06
* [Pull Request] [claude: add CI test skills (unit, all, race, hive, rpc, ci-orchestrator)](https://github.com/erigontech/erigon/pull/19784) - 2026-03-10
* [Pull Request] [execution/state: regression test for originStorage A→B→A skip bug (follow-up to #19748)](https://github.com/erigontech/erigon/pull/19776) - 2026-03-10
* [Pull Request] [execution/state: fix WriteAccountStorage skip using stale blockOriginStorage](https://github.com/erigontech/erigon/pull/19748) - 2026-03-10
* [Pull Request] [execution/stagedsync: enable deferred commitment updates for parallel fork validation](https://github.com/erigontech/erigon/pull/19749) - 2026-03-10
* [Commit] [claude: add CI test skills (unit, all, race, hive, rpc, ci-orchestrator) (#19784)](https://github.com/erigontech/erigon/commit/f7e672af3151c7a764ccb2085b03a06602be4cea) - 2026-03-11
* [Commit] [execution/state: fix WriteAccountStorage skip using stale blockOriginStorage (#19748)](https://github.com/erigontech/erigon/commit/4f7caee2a467a902a778cce3579d0bbae7a3693a) - 2026-03-10
* [Commit] [execution/stagedsync: enable deferred commitment updates for parallel fork validation (#19749)](https://github.com/erigontech/erigon/commit/2ad804246f4787896888cd5c1c5b5c3dfcfed911) - 2026-03-10
* [Commit] [Remove unused 'isBlockProduction' from ExecV3 (#19760)](https://github.com/erigontech/erigon/commit/495b946f5484d7f7489bfbf05bb7b01e2feac35a) - 2026-03-10
* [Review] [Review on: vm: fix CREATE/CREATE2 collision with EIP-7702 delegated accounts](https://github.com/erigontech/erigon/pull/19777#pullrequestreview-3924380241) - 2026-03-10
* [Review] [Review on: txpool: penalize peers sending malformed p2p messages](https://github.com/erigontech/erigon/pull/19781#pullrequestreview-3924372755) - 2026-03-10
* [Pull Request] [db/kv/mdbx: fix deadlock in async tx channel on context cancellation](https://github.com/erigontech/erigon/pull/19856) - 2026-03-12
* [Pull Request] [state, stagedsync: split apply loop into state/index/commitment + decouple accumulator](https://github.com/erigontech/erigon/pull/19817) - 2026-03-12
* [Issue] [EVM multi-dimensional gas: architecture analysis and migration assessment](https://github.com/erigontech/erigon/issues/19865) - 2026-03-12
* [Issue] [Evaluate running public Caplin checkpoint sync endpoints for dev/test](https://github.com/erigontech/erigon/issues/19860) - 2026-03-12
* [Issue] [Design: TransactionState/BlockState separation, TxTask refactoring, cross-process TX caching](https://github.com/erigontech/erigon/issues/19855) - 2026-03-12
* [Commit] [state, stagedsync: split apply loop into state/index/commitment + decouple accumulator (#19817)](https://github.com/erigontech/erigon/commit/e9b4f19101f129482423e41ab327d3a97ca5e7c9) - 2026-03-12
* [Commit] [parallel: reduce execRequests/in/applyResults buffers from 100k to prevent OOM (#19818)](https://github.com/erigontech/erigon/commit/2e1545e5e8eb6cbb25cef42eaa016c44ebb15684) - 2026-03-12
* [Commit] [execution/stagedsync: use read-only tx in MiningStep (#19821)](https://github.com/erigontech/erigon/commit/cdc5c5b66ab6485611aca944414ca457891773b1) - 2026-03-12
* [Review] [Review on: stagedsync: add BAD_BLOCK_HALT env var, fix parallel STOP_AFTER_BLOCK](https://github.com/erigontech/erigon/pull/19803#pullrequestreview-3945162386) - 2026-03-13
* [Pull Request] [stagedsync: fix parallel executor deadlock in scheduleExecution](https://github.com/erigontech/erigon/pull/19877) - 2026-03-13
* [Pull Request] [execution/vm: skip CanTransfer for zero-value calls (EIP-7928)](https://github.com/erigontech/erigon/pull/19872) - 2026-03-13
* [Pull Request] [commitment, stagedsync: replace progress channel with callback](https://github.com/erigontech/erigon/pull/19874) - 2026-03-13
* [Pull Request] [execmodule: add block overlay to SharedDomains for InsertBlocks](https://github.com/erigontech/erigon/pull/19876) - 2026-03-13
* [Pull Request] [stagedsync, execmodule: halt on invalid block during parallel initial sync](https://github.com/erigontech/erigon/pull/19870) - 2026-03-13
* [Issue] [execmodule: block overlay in SharedDomains + persistent SD across operations](https://github.com/erigontech/erigon/issues/19875) - 2026-03-13
* [Issue] [exec module: decouple startup, execution, prune, retire, and publish flows](https://github.com/erigontech/erigon/issues/19873) - 2026-03-13
* [Commit] [execution/vm: skip CanTransfer for zero-value calls (EIP-7928) (#19872)](https://github.com/erigontech/erigon/commit/eea4801c50482f45db5c6658eca3ef725efd8236) - 2026-03-13
* [Commit] [commitment, stagedsync: replace progress channel with callback (#19874)](https://github.com/erigontech/erigon/commit/f1808aa45edf7461b640828d51d7380ac55e2b1e) - 2026-03-13
* [Commit] [db/kv/mdbx: fix deadlock in async tx channel on context cancellation (#19856)](https://github.com/erigontech/erigon/commit/2b495bb1bc750c45fa732ca650e73b22b51adc80) - 2026-03-13
* [Pull Request] [membatchwithdb: pure Go in-memory KV store replacing MDBX for MemoryMutation](https://github.com/erigontech/erigon/pull/19882) - 2026-03-14
* [Pull Request] [etl, state: reduce allocation pressure in parallel executor](https://github.com/erigontech/erigon/pull/19884) - 2026-03-14
* [Pull Request] [state, stagedsync: enable deferred branch updates for parallel executor](https://github.com/erigontech/erigon/pull/19885) - 2026-03-14
* [Pull Request] [commitment: add warmup cache hit/miss metrics](https://github.com/erigontech/erigon/pull/19887) - 2026-03-14
* [Pull Request] [bal-devnet-2 working update: fix BAL system address filter and gas_table tracking](https://github.com/erigontech/erigon/pull/19894) - 2026-03-14
* [Pull Request] [stagedsync: fix cross-block state race in parallel executor](https://github.com/erigontech/erigon/pull/19891) - 2026-03-14
* [Issue] [TxLookup prune burns constant 2s per block at chain tip regardless of work](https://github.com/erigontech/erigon/issues/19890) - 2026-03-14
* [Commit] [commitment: add warmup cache hit/miss metrics (#19887)](https://github.com/erigontech/erigon/commit/37ebab40874ea3cde31b3c8ee5238bd359a96247) - 2026-03-14
* [Commit] [stagedsync: fix parallel executor deadlock in scheduleExecution (#19877)](https://github.com/erigontech/erigon/commit/6e4206ff205a431904290a4bac22f9a517846089) - 2026-03-14
* [Commit] [execmodule: add block overlay to SharedDomains for InsertBlocks (#19876)](https://github.com/erigontech/erigon/commit/f52ded823f2058dcb96188dbe7c6a2b994cb293c) - 2026-03-14
* [Pull Request] [builder: collapse builderstages into builder, replace staged-sync machinery with plain struct](https://github.com/erigontech/erigon/pull/19830) - 2026-03-15
* [Pull Request] [dbg: add IGNORE_BAL env var for BAL vs non-BAL benchmarking](https://github.com/erigontech/erigon/pull/19903) - 2026-03-15
* [Review] [Review on: integration stage_exec: deadlock at the end](https://github.com/erigontech/erigon/pull/19902#pullrequestreview-3950207399) - 2026-03-15
* [Commit] [builder: collapse builderstages into builder, replace staged-sync machinery with plain struct (#19830)](https://github.com/erigontech/erigon/commit/ff37bf9a580522b800357d79e96eff0a802c24e7) - 2026-03-15
* [Commit] [dbg: add IGNORE_BAL env var for BAL vs non-BAL benchmarking (#19903)](https://github.com/erigontech/erigon/commit/c107a56030845815f36771e60d9532c8519f93ea) - 2026-03-15
* [Commit] [state, stagedsync: enable deferred branch updates for parallel executor (#19885)](https://github.com/erigontech/erigon/commit/26ac5edf538028a399983004667ca4e1c540806e) - 2026-03-15
* [Commit] [stagedsync: fix cross-block state race in parallel executor (#19891)](https://github.com/erigontech/erigon/commit/44f107be514f81e10f4a9fd39ae0e5aed3a18c88) - 2026-03-15
* [Commit] [stagedsync, execmodule: halt on invalid block during parallel initial sync (#19870)](https://github.com/erigontech/erigon/commit/47546d2495d4e2f3820cbb29dc88534b7f671ec9) - 2026-03-15
* [Pull Request] [execmodule: extract PipelineExecutor for unified hasMore loop](https://github.com/erigontech/erigon/pull/19938) - 2026-03-16
* [Pull Request] [db/test: add full lifecycle benchmark harness](https://github.com/erigontech/erigon/pull/19931) - 2026-03-16
* [Pull Request] [vm/benchmark: add EVM performance benchmarks targeting mainnet bottlenecks](https://github.com/erigontech/erigon/pull/19932) - 2026-03-16
* [Commit] [db/test: add full lifecycle benchmark harness (#19931)](https://github.com/erigontech/erigon/commit/f727c55cdba4aefca8610852e152ee16d6fefeed) - 2026-03-17
* [Commit] [etl, state: reduce allocation pressure in parallel executor (#19884)](https://github.com/erigontech/erigon/commit/d7c9ea86c7fb996a4d0865dbab558ddbb90f425f) - 2026-03-16
* [Commit] [bal-devnet-2 working update: fix BAL system address filter and gas_table tracking (#19894)](https://github.com/erigontech/erigon/commit/91fcb077a3bbfae93bf820ec03e988b6b3aef4f4) - 2026-03-16
* [Pull Request] [execmodule: extract PipelineExecutor, internalize ForkValidator](https://github.com/erigontech/erigon/pull/19961) - 2026-03-17
* [Pull Request] [exec3_parallel: eliminate IBS round-trip in finalize path](https://github.com/erigontech/erigon/pull/19814) - 2026-03-18
* [Pull Request] [commitment: add persistent branch cache across Process() calls](https://github.com/erigontech/erigon/pull/19954) - 2026-03-17
* [Review] [Review on: execution/vm: disable the value transfer in syscall](https://github.com/erigontech/erigon/pull/19277#pullrequestreview-3963193061) - 2026-03-17
* [Pull Request] [commitment: enable warmup cache for all paths + add cache miss counters](https://github.com/erigontech/erigon/pull/19952) - 2026-03-17
* [Review] [Review on: [wip] evm: dedup `accounts.InternAddress` calls for `calle`. v1](https://github.com/erigontech/erigon/pull/19939#pullrequestreview-3958856174) - 2026-03-17
* [Review] [Review on: [wip] evm: dedup `accounts.InternAddress` calls for calle. v2](https://github.com/erigontech/erigon/pull/19940#pullrequestreview-3958852738) - 2026-03-17
* [Issue] [execmodule: send notifications before DB commit](https://github.com/erigontech/erigon/issues/19957) - 2026-03-17
* [Issue] [tracking: execution module consolidation (PipelineExecutor, notifications, Cache)](https://github.com/erigontech/erigon/issues/19958) - 2026-03-17
* [Issue] [commitment: consolidate BAL-driven cache warming into single entry point](https://github.com/erigontech/erigon/issues/19955) - 2026-03-17
* [Commit] [exec3_parallel: eliminate IBS round-trip in finalize path (#19814)](https://github.com/erigontech/erigon/commit/8b25da6f37c7534a5f359d0486529c3ea3d07fcf) - 2026-03-18
* [Commit] [execmodule: cross-call overlay with RO tx pipeline execution (#19882)](https://github.com/erigontech/erigon/commit/ec7bb868302cb85a7a3193dd8e53ce3052bc203f) - 2026-03-17
* [Commit] [vm/benchmark: add EVM performance benchmarks targeting mainnet bottlenecks (#19932)](https://github.com/erigontech/erigon/commit/a7c972baf86eadb3b035d624610b52cdeb9e7700) - 2026-03-17
* [Review] [Review on: evm: accesList.Reset()](https://github.com/erigontech/erigon/pull/19983#pullrequestreview-3968769395) - 2026-03-18
* [Review] [Review on: execution/vm: disable the value transfer in syscall](https://github.com/erigontech/erigon/pull/19277#pullrequestreview-3974192815) - 2026-03-19
* [Review] [Review on: rpc: implement eth_getBlockAccessList (EIP-7928)](https://github.com/erigontech/erigon/pull/19929#pullrequestreview-3974029314) - 2026-03-19
* [Pull Request] [caplin: unified Engine API client for standalone mode](https://github.com/erigontech/erigon/pull/20035) - 2026-03-20
* [Review] [Review on: execution: fix BLOCKHASH returning zero for unfrozen headers](https://github.com/erigontech/erigon/pull/20037#pullrequestreview-3982425658) - 2026-03-20
* [Review] [Review on: execution: revert CodeSizePath in codeChange journal entry](https://github.com/erigontech/erigon/pull/20039#pullrequestreview-3982413936) - 2026-03-20
* [Review] [Review on: execution: charge GAS_CREATE state gas before initcode size check](https://github.com/erigontech/erigon/pull/20038#pullrequestreview-3982417802) - 2026-03-20
* [Review] [Review on: stagedsync, membatchwithdb: fix data race in parallel executor overlay](https://github.com/erigontech/erigon/pull/20036#pullrequestreview-3981864457) - 2026-03-20
* [Commit] [commitment: enable warmup cache for all paths + add cache miss counters (#19952)](https://github.com/erigontech/erigon/commit/9a77d9e51b878b4f9ef0b347a5ae6c137182bc4f) - 2026-03-20
* [Commit] [execmodule: extract PipelineExecutor, internalize ForkValidator (#19961)](https://github.com/erigontech/erigon/commit/3248639b5bb5ac923f86a89fa266895bf575fc6f) - 2026-03-21
* [Review] [Review on: execution/vm: fix EIP-8037 code deposit gas on failure](https://github.com/erigontech/erigon/pull/20101#pullrequestreview-3991987719) - 2026-03-23
* [Issue] [Parallel initial sync: commitment failure causes retry on dirty state](https://github.com/erigontech/erigon/issues/20106) - 2026-03-23
* [Pull Request] [fix bal-devnet-3 testing anomalies](https://github.com/erigontech/erigon/pull/20143) - 2026-03-24
* [Pull Request] [execution/stagedsync: fix parallel executor reorg with deferred commitment](https://github.com/erigontech/erigon/pull/20131) - 2026-03-24
* [Review] [Review on: execution: fix EIP-8037 GasPool two-dimensional block gas accounting](https://github.com/erigontech/erigon/pull/20134#pullrequestreview-4001009557) - 2026-03-24
* [Review] [Review on: execution/vm: fix EIP-8037 state gas spill restoration on frame failure](https://github.com/erigontech/erigon/pull/20108#pullrequestreview-3998477184) - 2026-03-24
* [Commit] [execution/stagedsync: fix parallel executor reorg with deferred commitment (#20131)](https://github.com/erigontech/erigon/commit/883557592d4f7618f8edc7fa5b8222bcc723dfae) - 2026-03-24
* [Commit] [caplin: unified Engine API client for standalone mode (#20035)](https://github.com/erigontech/erigon/commit/082697d2a0399fd6410eaf89a0ba51c482f61934) - 2026-03-25
* [Commit] [fix bal-devnet-3 testing anomalies (#20143)](https://github.com/erigontech/erigon/commit/994011634f543a42df7a36a63dfabd64e17ceb6d) - 2026-03-25
* [Review] [Review on: stagedsync: fix parallel executor dropping last receipt from cache](https://github.com/erigontech/erigon/pull/20041#pullrequestreview-4012320917) - 2026-03-26
* [Review] [Review on: execution: fix bal-devnet-3 hive error messages](https://github.com/erigontech/erigon/pull/20196#pullrequestreview-4021110397) - 2026-03-27
* [Pull Request] [Add caplin support for assertor minimal presets](https://github.com/erigontech/erigon/pull/20190) - 2026-03-27
* [Review] [Review on: test: update engine-x benchmarks to v0.0.7 and convert to Benchmark functions](https://github.com/erigontech/erigon/pull/20193#pullrequestreview-4021113254) - 2026-03-27
* [Pull Request] [notifications, rpc: overlay publish, pre-commit dispatch, native types, embedded RPC overlay](https://github.com/erigontech/erigon/pull/20195) - 2026-03-27
* [Review] [Review on: cl: wire EIP-7843 slot number for Glamsterdam](https://github.com/erigontech/erigon/pull/20175#pullrequestreview-4020075075) - 2026-03-27
* [Issue] [componentization: TxPool component extraction and modular tx pipeline](https://github.com/erigontech/erigon/issues/20192) - 2026-03-27
* [Issue] [caplin: embedded dev validator for single-node development testing](https://github.com/erigontech/erigon/issues/20191) - 2026-03-27
* [Pull Request] [execmodule, eth: fix roTx leak in updateForkChoice + improve shutdown ordering](https://github.com/erigontech/erigon/pull/20220) - 2026-03-29
* [Issue] [commitment: move BranchCache behind PatriciaContext interface](https://github.com/erigontech/erigon/issues/20218) - 2026-03-29
* [Commit] [execmodule, eth: fix roTx leak in updateForkChoice + improve shutdown ordering (#20220)](https://github.com/erigontech/erigon/commit/ef63408ad1d472a50074bc960a99f5dd2cd765b1) - 2026-03-30
[erigontech/rpc-tests](https://github.com/erigontech/rpc-tests)
* [Pull Request] [Add null slotnumber to erigon_ api](https://github.com/erigontech/rpc-tests/pull/523) - 2026-02-13
## Q4 2025


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Commit] [rpcademon: update rpc-test with new label latest test (#17298)](https://github.com/erigontech/erigon/commit/bdc5f1c336345893983021c8b83ffa308ebed1d1) - 2025-10-01
* [Pull Request] [Move exec metrics](https://github.com/erigontech/erigon/pull/17306) - 2025-10-01
* [Commit] [remove dup call](https://github.com/erigontech/erigon/commit/72f52ea2e12c1f1417fbea3fae6ddc3df4441934) - 2025-10-01
* [Commit] [unhide var](https://github.com/erigontech/erigon/commit/6ea35421b0dae8711e656202f63c0afc7687c57e) - 2025-10-02
* [Commit] [add unwind traces](https://github.com/erigontech/erigon/commit/e258e1ee63ecb010b51f14ae64aae5bfb60981f9) - 2025-10-02
* [Commit] [fix error typo](https://github.com/erigontech/erigon/commit/30cbe615c7a677c4fbee5acff37bbf2ff1f5d3f9) - 2025-10-02
* [Commit] [spil exec serial and parallel into own files](https://github.com/erigontech/erigon/commit/15347904dd5d5bc22fb9da55bc0f9d520b46e5f4) - 2025-10-02
* [Pull Request] [Split exec3 inner functions into  exec3_serial & exec3_parallel](https://github.com/erigontech/erigon/pull/17338) - 2025-10-03
* [Commit] [fix tests](https://github.com/erigontech/erigon/commit/0081f6f1820cb368d564e58be7aaf0219d4b383a) - 2025-10-03
* [Commit] [added syscheck on linux (#17286)](https://github.com/erigontech/erigon/commit/774973bad0ee29f56382c8603ae0b9672b5e0cf9) - 2025-10-05
* [Commit] [blob calc logging](https://github.com/erigontech/erigon/commit/0800eb19ee5a3e6cd0e5f6458d1e5ec4c268b54f) - 2025-10-06
* [Commit] [blob calc logging](https://github.com/erigontech/erigon/commit/e2b04f70029c1db90318d1b388a949ffc8c079a0) - 2025-10-06
* [Commit] [blob calc logging](https://github.com/erigontech/erigon/commit/eebfbdcf687e1f9a44f2488956af8296372e4202) - 2025-10-06
* [Commit] [blob calc logging](https://github.com/erigontech/erigon/commit/30e3663ff0b999481f4a90d8e3e709c8a817d386) - 2025-10-06
* [Commit] [fix lint](https://github.com/erigontech/erigon/commit/158de9049c6468e802f928dd72102a0c664dbf82) - 2025-10-07
* [Pull Request] [Extend blocklimit beyond frozen steps](https://github.com/erigontech/erigon/pull/17381) - 2025-10-07
* [Commit] [take last commited tx from domains](https://github.com/erigontech/erigon/commit/abbc08db5abf0a65c7a49ac2bb922aa5a4ebea82) - 2025-10-07
* [Commit] [fix compile errors](https://github.com/erigontech/erigon/commit/5f61f15086099a1bbc9fce9ee413c99bc02b12c8) - 2025-10-07
* [Commit] [ignor error for refactor pr](https://github.com/erigontech/erigon/commit/78e84d108372ce29f12d2255e8b0c34a06f24796) - 2025-10-09
* [Pull Request] [Unwrap Shared Doman and Temporal Tx Params](https://github.com/erigontech/erigon/pull/17402) - 2025-10-09
* [Commit] [mining uses sd with mb](https://github.com/erigontech/erigon/commit/ef1e6ccd5b3c62af2fe77cbe47c6e13ddd8688f5) - 2025-10-10
* [Commit] [replace ContractRef with account](https://github.com/erigontech/erigon/commit/91ac958755d47fa92a38810b1405916ac76c0e67) - 2025-10-11
* [Commit] [replace ContractRef with account](https://github.com/erigontech/erigon/commit/92df80ba5e324e69180468b3ecda531abd8d9cd1) - 2025-10-11
* [Commit] [deps: up `x` deps (#15562)](https://github.com/erigontech/erigon/commit/9c45574d9caede08d65daf5846bf9b151a3a4c1b) - 2025-10-11
* [Commit] [remove redundant wrapper](https://github.com/erigontech/erigon/commit/25115e1c88c5a5271aa915f8db3123b7e50139a8) - 2025-10-11
* [Commit] [fix sd nesting](https://github.com/erigontech/erigon/commit/9833ddfceb4ffe7b25a3ba920f8ffa18259ab142) - 2025-10-11
* [Commit] [log dynamic gas](https://github.com/erigontech/erigon/commit/a2de84714673b4bca1e22b615c5aa3ccf2e7c617) - 2025-10-13
* [Issue] [Improve Block Production Uint Tests](https://github.com/erigontech/erigon/issues/17508) - 2025-10-16
* [Issue] [NewPayload spam for slots with invalid blocks](https://github.com/erigontech/erigon/issues/17505) - 2025-10-16
* [Issue] [Consolidate Mining Execution](https://github.com/erigontech/erigon/issues/17529) - 2025-10-17
* [Pull Request] [Add block reader to trace block initializer](https://github.com/erigontech/erigon/pull/18459) - 2025-12-25
## Q3 2025


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Pull Request] [Move bhilai fork to bor config and fix fork id tests (#15867)](https://github.com/erigontech/erigon/pull/15870) - 2025-07-01
* [Pull Request] [cherry pick: forkid_test fix from release/3.0.10](https://github.com/erigontech/erigon/pull/15869) - 2025-07-01
* [Pull Request] [Add bor init to txpool configuration](https://github.com/erigontech/erigon/pull/15941) - 2025-07-04
* [Commit] [err not string](https://github.com/erigontech/erigon/commit/cb4dcdadc45612185d12f1820ac6657407d61340) - 2025-07-05
* [Commit] [remove missing var](https://github.com/erigontech/erigon/commit/88e8b589866c9a617a11de039d1cdbafd9cbc75b) - 2025-07-05
* [Pull Request] [Lookup last receipt if not present](https://github.com/erigontech/erigon/pull/15947) - 2025-07-05
* [Commit] [fix lint](https://github.com/erigontech/erigon/commit/39427348a8ed9e49103654a40a896fef8bf21422) - 2025-07-07
* [Pull Request] [Misc async testing refactors](https://github.com/erigontech/erigon/pull/15977) - 2025-07-07
* [Commit] [sync submodule to main](https://github.com/erigontech/erigon/commit/e4851fd2b69cc745c0098cb5237172f0a08137a7) - 2025-07-07
* [Commit] [Lookup last receipt if not present (#15947)](https://github.com/erigontech/erigon/commit/5ca5cf28a44b9b37374d354640cda630acc29faf) - 2025-07-07
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/6684ed7ecd908b2a6672c75100b3a427c03da3b4) - 2025-07-07
* [Commit] [fix concurrency groups (CG) for workflow jobs (#15723)](https://github.com/erigontech/erigon/commit/2ebd1c38b07bc491774d0f5cb28d7338423aa3aa) - 2025-07-07
* [Pull Request] [Add versioning check for recovery](https://github.com/erigontech/erigon/pull/15968) - 2025-07-07
* [Commit] [Misc async testing refactors (#15977)](https://github.com/erigontech/erigon/commit/c3c2f384ed0bfa027af3bb051c268a01b3b8e313) - 2025-07-08
* [Commit] [Add bor init to txpool configuration (#15941)](https://github.com/erigontech/erigon/commit/992007f88f4ac9af7f390638fbf07c39764db2d4) - 2025-07-08
* [Commit] [Add versioning check for recovery (#15968)](https://github.com/erigontech/erigon/commit/b810e9847cbe04400824e22db6efaa10c69f5ab2) - 2025-07-08
* [Commit] [Expose debug mux to downstream components (#15982)](https://github.com/erigontech/erigon/commit/b7ab135e80f629eb945b836a75ab372a3e291d27) - 2025-07-08
* [Commit] [purify parse files fix (#15973)](https://github.com/erigontech/erigon/commit/c8d86cc4f8d5704d41b4b9f04a5b41bd509c70ee) - 2025-07-09
* [Commit] [remove polygonSync](https://github.com/erigontech/erigon/commit/a2988ec1d26c2be3a874cee8128e98a8600f03d3) - 2025-07-12
* [Commit] [Cherry pick state sync overrides (#16063)](https://github.com/erigontech/erigon/commit/3b206481c595bb1aea4aa410eca5d1667fee0405) - 2025-07-12
* [Commit] [proposerPriority from VotingPower to ProposerPriority (#15595)](https://github.com/erigontech/erigon/commit/88e9152686f820eff04760192e843bf2b3e87443) - 2025-07-13
* [Commit] [revert set max checkpoints to 1000 (new heimdall limit)](https://github.com/erigontech/erigon/commit/b960d55a7b618bbb42104420ad66150bcc4b05ca) - 2025-07-16
* [Commit] [set max checkpoints to 1000 (new heimdall limit)](https://github.com/erigontech/erigon/commit/21463d702acca696d33d32774ce3bce9c755b436) - 2025-07-16
* [Commit] [wrt](https://github.com/erigontech/erigon/commit/febd081c46d844f6b731afa47e7d214a00d95171) - 2025-07-17
* [Commit] [print](https://github.com/erigontech/erigon/commit/b3be07facdd81c99f32763cd8af5138572c8ddc2) - 2025-07-17
* [Commit] [print cb](https://github.com/erigontech/erigon/commit/eee4a29e6711c77a6459aa57fb3cd1adf99173fd) - 2025-07-17
* [Commit] [print cb](https://github.com/erigontech/erigon/commit/1c1cb265070cdfbc061cef9aedaa3759e241b219) - 2025-07-17
* [Commit] [reace finalize](https://github.com/erigontech/erigon/commit/3303fbd171e64079b6424fe6dadf6cc34eacbac2) - 2025-07-17
* [Commit] [no dirty](https://github.com/erigontech/erigon/commit/81d37f45f3614ed97711fd83876fcfa4c7a9a042) - 2025-07-17
* [Commit] [print vr](https://github.com/erigontech/erigon/commit/bad1e65869f7cd7cc312dc432faf28f7c2bfb520) - 2025-07-17
* [Commit] [print vr](https://github.com/erigontech/erigon/commit/ecce42f4636b6edaa2a4d4741e8e87e8fee4ba4e) - 2025-07-17
* [Commit] [add stats update](https://github.com/erigontech/erigon/commit/b053c1e39a6f8a02f8d7748a5f6abe17016b340d) - 2025-07-17
* [Commit] [flush index-1 writes](https://github.com/erigontech/erigon/commit/1b125e50623e63997d0db122842ab63ca1434ec2) - 2025-07-17
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/1ed8fd408c87d4319d8023d31f0292ea6a898e80) - 2025-07-17
* [Commit] [fix update stats](https://github.com/erigontech/erigon/commit/df1620cc3d85dce04c856d351b9cae8867c6ea82) - 2025-07-18
* [Commit] [print commitment trace header](https://github.com/erigontech/erigon/commit/571b2db33646028f60ac260f8e685dfab72182fe) - 2025-07-18
* [Commit] [remove prints](https://github.com/erigontech/erigon/commit/a4491bdc0082e4a11296bf5e8a23838c268ea47f) - 2025-07-18
* [Commit] [retain state writer](https://github.com/erigontech/erigon/commit/7a52fdfe21c62333b66a2c473ed5367ac2dc3504) - 2025-07-18
* [Pull Request] [Add bor init to txpool configuration [main]](https://github.com/erigontech/erigon/pull/16160) - 2025-07-18
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/e1ca393044021187d637de2bc050167127fbb1fe) - 2025-07-18
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/12da5ef58b3eb36e4acf7d1ae91dd4b7720c64ea) - 2025-07-18
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/b32b41988dd7ba010834b26200b9bb5e64484857) - 2025-07-18
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/2f3e8f65fc3d23a44b5a2646975749c25013321b) - 2025-07-18
* [Commit] [add prints](https://github.com/erigontech/erigon/commit/afd719abffac7444067090090f612ef459260327) - 2025-07-18
* [Commit] [add prints](https://github.com/erigontech/erigon/commit/9baafb17ab83ae4ea9d3992cf4b112d1295ef52f) - 2025-07-18
* [Commit] [add tx logging](https://github.com/erigontech/erigon/commit/0c568f81a837d4b3221be6d7cb1b725ce631b8ee) - 2025-07-19
* [Commit] [add tx logging](https://github.com/erigontech/erigon/commit/f0fd71e0d110d9b1d738056c443f6d9968bca7af) - 2025-07-19
* [Commit] [add tx logging](https://github.com/erigontech/erigon/commit/cb17c11997c3f2b1bb559b0efc1d18c80dfcecbf) - 2025-07-19
* [Commit] [add gas logging](https://github.com/erigontech/erigon/commit/7a9394f793acc1ffd703e90225a6ce988a04b8a3) - 2025-07-19
* [Commit] [fix apply panics](https://github.com/erigontech/erigon/commit/0f0f9621e0d32e24dda99728a06ab807bd63824d) - 2025-07-19
* [Commit] [refactor write set](https://github.com/erigontech/erigon/commit/5d28c04c7518800ea8244f30787013dea0da3f13) - 2025-07-19
* [Commit] [eport correct error block](https://github.com/erigontech/erigon/commit/6dfbdd511032258b3d6616a3e61c9582a3c6c64a) - 2025-07-20
* [Commit] [print apply trace](https://github.com/erigontech/erigon/commit/fe3c012704cc25812620e66a56951b99fb0d762e) - 2025-07-20
* [Commit] [one result per tx](https://github.com/erigontech/erigon/commit/56bbd7ad8e5b9d1c0413f36fa50286ab31f16cb8) - 2025-07-20
* [Commit] [reset context for blocks](https://github.com/erigontech/erigon/commit/b76b0a679da1476ece50199fdf527f0df73fa833) - 2025-07-20
* [Commit] [print update stack](https://github.com/erigontech/erigon/commit/95bc6e99b57f19c63c978c70238db4035baa3fc2) - 2025-07-20
* [Commit] [make state updates ordered](https://github.com/erigontech/erigon/commit/b85a67e74b41f4745d9c0a6077856be130f6224b) - 2025-07-20
* [Commit] [make state updates ordered](https://github.com/erigontech/erigon/commit/85b5f980b4e124b86589a2f1b20be824488773ae) - 2025-07-20
* [Commit] [make state updates ordered](https://github.com/erigontech/erigon/commit/c331e33422e4f132f9ec6ed6e2d7ca97c3c3ff30) - 2025-07-20
* [Commit] [make state updates ordered](https://github.com/erigontech/erigon/commit/eebda6b9b0cd04957d005d9fe9b4b351b0fd4935) - 2025-07-20
* [Commit] [update couunt printers](https://github.com/erigontech/erigon/commit/950345c0cecf431da9f220be0fc2861dcc21e875) - 2025-07-20
* [Commit] [apply print accounts content](https://github.com/erigontech/erigon/commit/d86c3c92d05494eb860ba3e1bd76ca1702ff5dd6) - 2025-07-20
* [Commit] [add account to storage trace](https://github.com/erigontech/erigon/commit/d76d1b969bc65801d9da8070e6334273781403e3) - 2025-07-20
* [Commit] [add blobgas processing](https://github.com/erigontech/erigon/commit/d5a9767e129e0bede5bb941ed46fe3e1dfa3a554) - 2025-07-20
* [Commit] [always trace apply](https://github.com/erigontech/erigon/commit/67514e9cde7e7686c73d61746035fc1881e14b43) - 2025-07-20
* [Commit] [log exec loop apply progress](https://github.com/erigontech/erigon/commit/1e821181b7fcdc0d93ed72931c66110b7a797e74) - 2025-07-20
* [Commit] [updated submodule](https://github.com/erigontech/erigon/commit/6ffec823642b98dfc04a6732d5466080b8b03ed8) - 2025-07-21
* [Commit] [execution/stagedsync: add stage metrics (#16127)](https://github.com/erigontech/erigon/commit/881d17cca82c460472e850f14c743c9a4cd89ee3) - 2025-07-21
* [Commit] [move flush to executer](https://github.com/erigontech/erigon/commit/a0f6047f313543cfb60032dcfb4867954067b1e7) - 2025-07-21
* [Commit] [clear trace printers](https://github.com/erigontech/erigon/commit/db38cd747586aaecdd94752b2282e16f9c2d8eff) - 2025-07-21
* [Commit] [clear trace printers](https://github.com/erigontech/erigon/commit/26110efc10302628d52afe71741f714d2b42bc34) - 2025-07-21
* [Commit] [clear trace printers](https://github.com/erigontech/erigon/commit/3909eef66d56e01e6b53e80e88eab0b1b50634e8) - 2025-07-21
* [Commit] [no commit](https://github.com/erigontech/erigon/commit/113cf995274c79014928e70263d56e4eb7bf4557) - 2025-07-21
* [Commit] [log touch](https://github.com/erigontech/erigon/commit/2ec529a93af8314a4febfdeec3875f55aaa5be32) - 2025-07-21
* [Commit] [log touch](https://github.com/erigontech/erigon/commit/4b6519af626eebb183bc775eeff1b9d395533f96) - 2025-07-21
* [Commit] [log touch](https://github.com/erigontech/erigon/commit/8628702d65543d2e3735d98fd54f3e82e628c21c) - 2025-07-21
* [Commit] [log touch](https://github.com/erigontech/erigon/commit/064b133ccbc4837c45715639bb79c9100d7f0b54) - 2025-07-21
* [Commit] [don't reset commitement on clear ram](https://github.com/erigontech/erigon/commit/16ccf0632f9481bcaa35e6d9af4507172738942f) - 2025-07-21
* [Commit] [log touch](https://github.com/erigontech/erigon/commit/8baffb0ddf85c06e07e590106cb0fb7df4c26891) - 2025-07-21
* [Commit] [no system tx on genesis](https://github.com/erigontech/erigon/commit/370e55b08df1f0f8c11f06ad32403e0f8aae075a) - 2025-07-22
* [Commit] [close in on map exit](https://github.com/erigontech/erigon/commit/1bb27aa8aae1b30bd1f94dd6fd40fc2e460074d7) - 2025-07-23
* [Commit] [out close back to map](https://github.com/erigontech/erigon/commit/77d663fc33f0cf5efd2a8442235d38e2101abb78) - 2025-07-24
* [Commit] [parent check doesn't fail - fixed with maps](https://github.com/erigontech/erigon/commit/89de4615b042fcda80c70ecac7dd271f41427019) - 2025-07-25
* [Commit] [trace reciepts flag](https://github.com/erigontech/erigon/commit/5b6db6a45495da674e92c7d3301ab8f1d70b7831) - 2025-07-27
* [Commit] [panic on end block](https://github.com/erigontech/erigon/commit/a1e8bedcda04b574b4d0283da85ca1e8918dc0e3) - 2025-07-27
* [Commit] [add log tracing](https://github.com/erigontech/erigon/commit/e70cd0b2cd349f610afd4a3e2a25939e159e8547) - 2025-07-27
* [Commit] [add log tracing](https://github.com/erigontech/erigon/commit/1ffdba19f76c1948f008e2c6f6bcaec05257838e) - 2025-07-27
* [Commit] [log stack](https://github.com/erigontech/erigon/commit/cd21e8bd089b22d5ba17ab096f642720de0f6a1d) - 2025-07-28
* [Commit] [fix gas trace calc](https://github.com/erigontech/erigon/commit/4e1b9cff87f9acc3cfb351611159c60d6fb3f894) - 2025-07-29
* [Commit] [add gas printer](https://github.com/erigontech/erigon/commit/e96e8a50fd649bec43d9b9cf15fad8aa995e6d73) - 2025-07-29
* [Commit] [trace gas](https://github.com/erigontech/erigon/commit/180627810a6a2783e8ede46bf813f716c37fb005) - 2025-07-29
* [Commit] [dont print fees](https://github.com/erigontech/erigon/commit/34d68f5ce5be43a5e7894e0f48cc11ceb91ca118) - 2025-07-30
* [Commit] [don't revert non writeset reads](https://github.com/erigontech/erigon/commit/aa15136d111c3801ff243b50a4c0326246fee673) - 2025-07-30
* [Commit] [don't revert non writeset reads](https://github.com/erigontech/erigon/commit/4edf1f7bcf5fd19a59d56a1081e97436a030749c) - 2025-07-30
* [Commit] [don't revert non writeset reads](https://github.com/erigontech/erigon/commit/a2c881b9b9d19437a2da60677313a28e0c2e1b61) - 2025-07-30
* [Commit] [don't revert storage read](https://github.com/erigontech/erigon/commit/6587e647dd47d136c251dc0d3f5ae2f4c1ee7e99) - 2025-07-30
* [Commit] [use hash from result](https://github.com/erigontech/erigon/commit/1cc9ddfcd39924c2e14436ac4a9a8e63e6bf781e) - 2025-07-31
* [Commit] [no F](https://github.com/erigontech/erigon/commit/5dd6742bdbfe6a4779c0b63cc15f56cc7f478806) - 2025-07-31
* [Commit] [tidy prints](https://github.com/erigontech/erigon/commit/41aa125a6705a0a18d9bdbb00e9cdf85eb27ebee) - 2025-07-31
* [Commit] [finalize inline with validation](https://github.com/erigontech/erigon/commit/faf43b48dc6dda2a1c0bc054fda7e7491e0aeea3) - 2025-07-31
* [Commit] [print finalize](https://github.com/erigontech/erigon/commit/73b0d3e69a2d3ca8176895e667975bfca70106fa) - 2025-07-31
* [Commit] [print finalize](https://github.com/erigontech/erigon/commit/a4adc6bcf9032915ab89aede9876a076fdf366c3) - 2025-07-31
* [Commit] [trace coinbase writes](https://github.com/erigontech/erigon/commit/c32f564a8464e8b6db743aaa86e6d3cea54a9c7f) - 2025-07-31
* [Commit] [remove coinbase printer](https://github.com/erigontech/erigon/commit/84fd8d3591b2da82dd3621ed95e3f831171dca5b) - 2025-08-01
* [Commit] [include storage version check](https://github.com/erigontech/erigon/commit/b2ae0050c60960dc2c26126c8540613b1dcacdda) - 2025-08-01
* [Commit] [fixed version validation + deleted account buffering](https://github.com/erigontech/erigon/commit/9b7c6d1e9a85f940180542d242516a73a53c0a92) - 2025-08-03
* [Commit] [pribt gas fail](https://github.com/erigontech/erigon/commit/1fa03ff628d2ebe2463c184d07e6dd196a55adcd) - 2025-08-04
* [Commit] [remove validate printer](https://github.com/erigontech/erigon/commit/cb15dddda61e00be1cfe039bc3029c1acf06cae2) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/9c5aef029a0a4f5ce5c00e8426556b76e257074d) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/a789a17f34cd1a18c75ce655359912bab682422d) - 2025-08-04
* [Commit] [use tx not tx index for too early check](https://github.com/erigontech/erigon/commit/4e353411ff6a305d950c362e74f9c25bd01363b9) - 2025-08-04
* [Commit] [use tx not tx index for too early check](https://github.com/erigontech/erigon/commit/6607a5a40f729b16d63304be00d6036e23ed6782) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/04f89cfe8f90dcaed735b11411f9104c5b38b813) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/f1e7c2b36ce0cf89fcbe4453d0d841e76791ccf0) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/0fa6fa955745ac25606aa2cbfd083791a19b91fd) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/fd3143bfa6013c8e6e2d2d621b4b7c8985e594be) - 2025-08-04
* [Commit] [lock queue close](https://github.com/erigontech/erigon/commit/b818a20c3a2a40868c1f43ea7c1d0892583d3ae2) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/a558aad65eb3a1915974e217fd202813c3294ab4) - 2025-08-04
* [Commit] [validate printer](https://github.com/erigontech/erigon/commit/130bea4493e4c199add8ee7bacaabfa183a2d8b3) - 2025-08-04
* [Commit] [add heaer time test flag](https://github.com/erigontech/erigon/commit/69cf9bf39d31d1ab8301bb64c7f6def66ee8a851) - 2025-08-04
* [Commit] [remove redundant change set add](https://github.com/erigontech/erigon/commit/996a8b9f04e3903016b325e97ce3063a616fa059) - 2025-08-04
* [Commit] [any map change triggers a dep panic](https://github.com/erigontech/erigon/commit/f2a4f1a688ffdc36522db9ed38fe1138edbc7c8f) - 2025-08-05
* [Commit] [adjust start & end block processing](https://github.com/erigontech/erigon/commit/7ad2bab891c4b8b3b9dafbdfd886e606e62e19df) - 2025-08-05
* [Commit] [adjust start & end block processing](https://github.com/erigontech/erigon/commit/b1a91dcb392f19321f1b373516d88f9a5c3c542f) - 2025-08-05
* [Commit] [remove printer](https://github.com/erigontech/erigon/commit/2cfa8731424a91e136dce3c70332dd6652c94754) - 2025-08-06
* [Commit] [fix last receipt index](https://github.com/erigontech/erigon/commit/a9fcc475bab000bf142482fc2014b24782efd964) - 2025-08-06
* [Commit] [fix last receipt index](https://github.com/erigontech/erigon/commit/a947df9d1e13a29a16ccf51c2f14fff7e15acfc4) - 2025-08-06
* [Commit] [fix last receipt index](https://github.com/erigontech/erigon/commit/ba5b34b861d30611f64a7ccad755f50c536e562a) - 2025-08-06
* [Commit] [check printer](https://github.com/erigontech/erigon/commit/41b034ba57aafd36e3098ccbeb501f25944b00bc) - 2025-08-06
* [Commit] [check printer](https://github.com/erigontech/erigon/commit/ab58d77ca5de183277ade00b4513a8684e74ca65) - 2025-08-06
* [Commit] [check printer](https://github.com/erigontech/erigon/commit/817af62591aaa0eeecf6bff9509a9c4c235b34cc) - 2025-08-06
* [Commit] [any map change triggers a dep panic](https://github.com/erigontech/erigon/commit/0fd2a9f9d379da4eb20473f272f546f6ccd64548) - 2025-08-06
* [Commit] [print commited  block](https://github.com/erigontech/erigon/commit/9b759361550098065e4e4c9214aa04c018e7f9d8) - 2025-08-07
* [Commit] [print dom block](https://github.com/erigontech/erigon/commit/9166ae347528a4d9b55e4cf246c26fa1cf5b2f2a) - 2025-08-07
* [Commit] [tracer: fix prestates for EIP7702 transactions (#16016)](https://github.com/erigontech/erigon/commit/9fd2fc8efa7a9207f8b3a3a5b33c2bb0169ed3cb) - 2025-08-07
* [Commit] [flushed block no](https://github.com/erigontech/erigon/commit/26d6f3cd982dd70af9557903389145ddefcafd16) - 2025-08-07
* [Commit] [print commited  block](https://github.com/erigontech/erigon/commit/303913e0185f24310c6dca59830a180594530c27) - 2025-08-08
* [Commit] [print commited  block](https://github.com/erigontech/erigon/commit/ccfa69e13ad12ce96c30ccba5fb996b8dfc688da) - 2025-08-08
* [Commit] [print commited  block](https://github.com/erigontech/erigon/commit/4d422c73f706482c9bad93abea3d87848ee16464) - 2025-08-08
* [Commit] [compiling - untested](https://github.com/erigontech/erigon/commit/7749382b7c7047f1a2972dbfb32e4085188fa4a0) - 2025-08-09
* [Commit] [remove commit printers](https://github.com/erigontech/erigon/commit/43226c24604e97c376a279e800aa867747168546) - 2025-08-10
* [Commit] [remove commit printers](https://github.com/erigontech/erigon/commit/8513dadd5ae1d7d2dd9fdb885ba02e43cca6971b) - 2025-08-10
* [Commit] [initial twigfile testing](https://github.com/erigontech/erigon/commit/4ecec129e21be99b6cf1efdfa55e88bd5bb93258) - 2025-08-10
* [Commit] [add comittement check for last output tx](https://github.com/erigontech/erigon/commit/cd598dc396e6051dee6a7fdef1b6e06d7f9fae31) - 2025-08-11
* [Commit] [add comittement check for last output tx](https://github.com/erigontech/erigon/commit/09b9e4d0a59c23cbc013c526e546f62765687276) - 2025-08-11
* [Commit] [add steps in files report to temporal getters](https://github.com/erigontech/erigon/commit/023d0c672fba9c743e38721bcb810b921ac9715b) - 2025-08-11
* [Commit] [twigfile tests passing](https://github.com/erigontech/erigon/commit/b865a5df9fa41af45e9f284d40437ad0dbcb416f) - 2025-08-11
* [Commit] [rpcdaemon: Estimate gas align to geth (#16397)](https://github.com/erigontech/erigon/commit/cee3f4af2e1c8e3fbd0081558177b899e5c73784) - 2025-08-11
* [Commit] [add pretty printers](https://github.com/erigontech/erigon/commit/b58d25fbf4200ac8268288f7af4f59a9812b21d8) - 2025-08-15
* [Commit] [log trie metrics](https://github.com/erigontech/erigon/commit/06dd25901e822abddc8b8ef41903bff3c9469de3) - 2025-08-15
* [Commit] [init state object on zero](https://github.com/erigontech/erigon/commit/fdf02b8d1b77713b98355d93584af39defef3cdc) - 2025-08-15
* [Commit] [log trie metrics](https://github.com/erigontech/erigon/commit/60a6b68cdb6a8bc02b02c30781dc93f98b7c118d) - 2025-08-15
* [Commit] [consolidate metrics](https://github.com/erigontech/erigon/commit/cbbee592ed6377a52f87ca2800afacae765545f5) - 2025-08-16
* [Commit] [aways record read on create](https://github.com/erigontech/erigon/commit/28f848f5a1836ccd12c3f8e567a91f2e6bf2ad29) - 2025-08-16
* [Commit] [adjust account logic](https://github.com/erigontech/erigon/commit/bb6923d7d7527ffcb12b45d3cc31d0abc97c8450) - 2025-08-16
* [Commit] [log trie metrics](https://github.com/erigontech/erigon/commit/cdbb67b1709854ddb4e6560f7d9e7248db082f4f) - 2025-08-16
* [Commit] [log trie metrics](https://github.com/erigontech/erigon/commit/23ee704ebff32b5550b049cbac074fc2c707b99c) - 2025-08-16
* [Commit] [log trie metrics](https://github.com/erigontech/erigon/commit/c07efe85e589324f26ef8f32ddcc63eec0f5891f) - 2025-08-16
* [Commit] [fixed create balance versioning](https://github.com/erigontech/erigon/commit/6ab7c307400a7712c61d6b2ea565590e54e3adda) - 2025-08-17
* [Commit] [add unknown version](https://github.com/erigontech/erigon/commit/b8e413ff583e5cb80a18b3d3d2f88350b0ed4ec7) - 2025-08-17
* [Commit] [add unknown version](https://github.com/erigontech/erigon/commit/4b521a814836b8e5b87ae5cda17aabf0268b5555) - 2025-08-17
* [Commit] [-1 is valid tx index](https://github.com/erigontech/erigon/commit/3c533df0cc0fa5df3da2965d73fc764265f04228) - 2025-08-18
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/b998147999db2674689296be3b5ddc74825bbb81) - 2025-08-18
* [Commit] [fix nonce wascommitted](https://github.com/erigontech/erigon/commit/f53428507f3cf08197733d658ced625ff2f0db52) - 2025-08-18
* [Commit] [reset gauges](https://github.com/erigontech/erigon/commit/eea507d7685f8c64a0dde87027393ed9bd899987) - 2025-08-20
* [Commit] [metrics upadtes](https://github.com/erigontech/erigon/commit/21266a9f542e2c60cd31e9e758422267d7ec1131) - 2025-08-20
* [Commit] [monitor comit progress in exec](https://github.com/erigontech/erigon/commit/0d7a31896d588b21d37bdd51cc5fcf60eab1f602) - 2025-08-21
* [Commit] [spelling](https://github.com/erigontech/erigon/commit/1124fc6ea1b002ee97e55d22ef40ebea3b688059) - 2025-08-22
* [Commit] [update printers](https://github.com/erigontech/erigon/commit/ee2e0fff444c3b26e27ab2520def3e4efe426058) - 2025-08-23
* [Commit] [add trace prefix](https://github.com/erigontech/erigon/commit/904b64596839f5c774de28ff81adc3373555e534) - 2025-08-24
* [Commit] [update printers](https://github.com/erigontech/erigon/commit/1669e5d4300586840d2b9299affc72b8ad55a729) - 2025-08-24
* [Commit] [fix forkid test](https://github.com/erigontech/erigon/commit/d28df02db03b676b7192074e9972127f73ebd406) - 2025-08-25
* [Commit] [updated boot node](https://github.com/erigontech/erigon/commit/46b540b97924426a87a8a5664ea5e03b6290cb02) - 2025-08-25
* [Commit] [gofmt](https://github.com/erigontech/erigon/commit/ba66ec9f0afc06a5219792dee9c56fc54063ccd9) - 2025-08-25
* [Commit] [add commit logging](https://github.com/erigontech/erigon/commit/58aef5ad9b4933611c2cbc1aba6878b37e6b8a86) - 2025-08-26
* [Commit] [metrics on timer](https://github.com/erigontech/erigon/commit/416caaa15b39f7754d50e5e12ac8a6cb6d634c97) - 2025-08-28
* [Commit] [add buf as cachesize  to commit](https://github.com/erigontech/erigon/commit/2de35ac62e671014fa192fd4b9e5b3a513670c6f) - 2025-08-28
* [Commit] [add progress to commit log](https://github.com/erigontech/erigon/commit/03c0e895d17e24b94ecdbdcf6a48071bb248bd94) - 2025-08-28
* [Commit] [[r32] rebuild_commitment: add `--squeeze=false`, improve logs (#16696)](https://github.com/erigontech/erigon/commit/801d8182ffc17e6e4628541d6203038617fdf562) - 2025-08-28
* [Commit] [disble get cache](https://github.com/erigontech/erigon/commit/de5bf15bcecb54718e75fe929c8fa439ec784541) - 2025-08-30
* [Commit] [exteded account component validation](https://github.com/erigontech/erigon/commit/04f36094a5e87bdb3651857311720f48f559ade6) - 2025-08-30
* [Commit] [drop `observer` component  (#16857)](https://github.com/erigontech/erigon/commit/5e82286ff5c5e5a8bff7e9df7b8de20c3b593888) - 2025-08-31
* [Commit] [remove counter](https://github.com/erigontech/erigon/commit/456f60db7a39e771d59a77ed3534e5f5be69f243) - 2025-08-31
* [Pull Request] [Parallel ExecV3 Processing](https://github.com/erigontech/erigon/pull/16922) - 2025-08-31
* [Commit] [add commit counters](https://github.com/erigontech/erigon/commit/6b7546ae40185d91f86e99d294bf7d15adcac528) - 2025-09-01
* [Commit] [update B->G for 'gigagas'](https://github.com/erigontech/erigon/commit/b6f378ae78ee799cc1ff4c851b27315b69e4cc8b) - 2025-09-01
* [Commit] [fix compile error](https://github.com/erigontech/erigon/commit/8fb9e4441d47e661c2cc6a3d8cb69c42963bab83) - 2025-09-01
* [Commit] [fix compile error](https://github.com/erigontech/erigon/commit/a61d943ab82d1e6b56674316d834d1850a1062cc) - 2025-09-01
* [Commit] [fix compile error](https://github.com/erigontech/erigon/commit/9d52ef65b121bc89c94ad1c5fffe4b53f11d4bcd) - 2025-09-01
* [Commit] [updated to main version + wasCommited](https://github.com/erigontech/erigon/commit/8d4e6b83f42ceae681f4c32a5008f03362063a17) - 2025-09-01
* [Commit] [rpcdaemon: fix to avoid panic()  on receipts log index when ASSERT_ERIGON is enabled (#16908)](https://github.com/erigontech/erigon/commit/02bf5dc30abd4325586241ed7fa5f44f3fa321a8) - 2025-09-01
* [Commit] [env: simplify and support non-lower-case (#16923)](https://github.com/erigontech/erigon/commit/4f7b81680821dd1405ae2c961594c17dcc478137) - 2025-09-01
* [Commit] [agg: writers to not create etl collectors if `discard = true`  (#16974)](https://github.com/erigontech/erigon/commit/1041d49d740c68e0b412839fea839e098b261b42) - 2025-09-03
* [Commit] [fix task logger and q locks](https://github.com/erigontech/erigon/commit/384e057f280d6709bbf8c27a86027381d404b87c) - 2025-09-03
* [Commit] [fix compile errors](https://github.com/erigontech/erigon/commit/05902f06eb2a916c1fd1a8413c01efadfb5c1c12) - 2025-09-03
* [Commit] [core/vm: add one more modexp benchmark (#16950)](https://github.com/erigontech/erigon/commit/b24c80641f67adb9cf781e1071eb9685df0959b8) - 2025-09-03
* [Commit] [add state root to files](https://github.com/erigontech/erigon/commit/3391b0efe76806ca4f3c22b6e11750684672ac26) - 2025-09-03
* [Commit] [fixed test internal deps](https://github.com/erigontech/erigon/commit/0ff34738026fdc5483d81837556fe4d02eaff80d) - 2025-09-04
* [Commit] [Engine API: more info in invalid blobsBundle error (#17028)](https://github.com/erigontech/erigon/commit/26f8169fec240b2219bf3a48448677b367d3513b) - 2025-09-06
* [Commit] [update agg constructor](https://github.com/erigontech/erigon/commit/4f470b950a598e89631ec91f13b140e777374dc6) - 2025-09-06
* [Commit] [re add state root to fies after merge](https://github.com/erigontech/erigon/commit/2bc7af8b629a6af03c05203aaf315e198cae4b6d) - 2025-09-06
* [Commit] [fix genesis initilization for block 0](https://github.com/erigontech/erigon/commit/685ae4759bbd393c27d6bae818bc829b6d664e88) - 2025-09-06
* [Commit] [fixed temporal tx passing](https://github.com/erigontech/erigon/commit/5db7da8d4ad9509a58f07288f3bb20fc0764257d) - 2025-09-06
* [Commit] [add handle trie root error to parallel flow](https://github.com/erigontech/erigon/commit/393d3eb9be93a2e4ab5aa97c2ad7c79c52a95eee) - 2025-09-08
* [Commit] [don't commit on error](https://github.com/erigontech/erigon/commit/439e7926d7cd4cbc244c480c8760e03e4570c195) - 2025-09-08
* [Commit] [fixed compile errors](https://github.com/erigontech/erigon/commit/c16bcc0d869b4321495fe794d73122dab514e28a) - 2025-09-16
* [Commit] [cherry-pick  polygon: download blocks asynchronously during tip processing (#17050)](https://github.com/erigontech/erigon/commit/a40c6ffa03bb06f5ed71f944de69e09a9f75ce12) - 2025-09-16
* [Commit] [add recent logs notifications](https://github.com/erigontech/erigon/commit/dd54ad703cb81662428ef18d4241289c3d35915e) - 2025-09-16
* [Commit] [return error after finalize](https://github.com/erigontech/erigon/commit/7adb82bc2f3d31a0b0462cf172e07178cb7f7c90) - 2025-09-17
* [Commit] [skip flakey test](https://github.com/erigontech/erigon/commit/848c99a319357528f2eacb5d147ef6083fba7484) - 2025-09-18
* [Commit] [added lock for pe.blockExecutors](https://github.com/erigontech/erigon/commit/feae9ecb93111577db92ffa500f3ed2cf38ba047) - 2025-09-18
* [Commit] [added blockExecutors access locks](https://github.com/erigontech/erigon/commit/f879061cb75f08302885ccf1dc0a5bd6f47387a6) - 2025-09-18
* [Commit] [add statusFlag type](https://github.com/erigontech/erigon/commit/c54ca0c9ca52d244476f8decf8a66d7cc872bab9) - 2025-09-19
* [Commit] [don't ignore item on drain](https://github.com/erigontech/erigon/commit/2a0a12aab33e59f2941e717c321d0a4ce69fb52d) - 2025-09-19
* [Commit] [small refactorings (#17145)](https://github.com/erigontech/erigon/commit/391e0b63898ba8db6f76bdedc32fe05bebc64750) - 2025-09-19
* [Commit] [check queue for ctx close](https://github.com/erigontech/erigon/commit/b346de796458059e1ff802ac1650ae106b600d0a) - 2025-09-20
* [Commit] [log processed tx](https://github.com/erigontech/erigon/commit/43908e3aae64b086f4617099d16d1a481ad6fae3) - 2025-09-20
* [Commit] [log reduce](https://github.com/erigontech/erigon/commit/292d82cae419d23d5e435e41e6c1d49cbb23fba4) - 2025-09-20
* [Commit] [print to info](https://github.com/erigontech/erigon/commit/b6c14f42ea554a6a054eee7a1266598d0ffc40cc) - 2025-09-20
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/4056d6bebd27f44c01f66387d701cf1c5684471c) - 2025-09-20
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/0f8910abc2b1de0bca51632c370faf6278e52578) - 2025-09-20
* [Commit] [disable windows tests - db cleanup fails](https://github.com/erigontech/erigon/commit/ae6451542cfe00c5f95e29a1371a5af2dfedf330) - 2025-09-21
* [Commit] [rpcdaemon: fix eth create access list (#17106)](https://github.com/erigontech/erigon/commit/418c82ef28d138fbd5d0810203f750f6e42bdcce) - 2025-09-21
* [Commit] [check close on nil](https://github.com/erigontech/erigon/commit/e2b96b1b0d495da880bc4a23cbb50a376057dac8) - 2025-09-21
* [Commit] [q resultsch close on empty](https://github.com/erigontech/erigon/commit/f99d366a4eaf5adf426690f495183144438281bb) - 2025-09-21
* [Commit] [q resultsch close on empty](https://github.com/erigontech/erigon/commit/e065390a904368db9ce27d3960d2ada8046da404) - 2025-09-21
* [Commit] [count q adds](https://github.com/erigontech/erigon/commit/d1e9fb6e67ff807b0a54e78e2a2e59d7e36f641f) - 2025-09-21
* [Commit] [reslen on close](https://github.com/erigontech/erigon/commit/61cd753a37e84c6fe49b628cdb1dbe9f9360a556) - 2025-09-21
* [Commit] [q closed printer](https://github.com/erigontech/erigon/commit/b7eb9a125e0f35102d13ab89130869c9316c446d) - 2025-09-21
* [Commit] [make add to closed queue error](https://github.com/erigontech/erigon/commit/88972f9fab865a9ee402790b0002c3429bc3cc25) - 2025-09-21
* [Commit] [revert domain test check](https://github.com/erigontech/erigon/commit/bb423b2a6d3ddcdf1f7b88ebfce87bcf21de137d) - 2025-09-22
* [Commit] [revert cursor map](https://github.com/erigontech/erigon/commit/ae0db76894765f3745b748a1c63c7fbd873170e2) - 2025-09-22
* [Commit] [p2p: Support sideprotocols in sentry_client (#16723)](https://github.com/erigontech/erigon/commit/8ea16149e192734e6f2b8bf35d07be8355141f09) - 2025-09-23
* [Commit] [make integration test](https://github.com/erigontech/erigon/commit/6f80f5ab8841e40b935b2cf4ee6c1c9f03bf5adc) - 2025-09-23
* [Commit] [select apply receipts per tx](https://github.com/erigontech/erigon/commit/5ec8b1f58146af2f2900d6e75edb924c0ef3acdb) - 2025-09-23
* [Commit] [review fixes](https://github.com/erigontech/erigon/commit/b53265b2fdc2d7bab0ea574af732f457102e82e4) - 2025-09-24
* [Commit] [apply state per tx](https://github.com/erigontech/erigon/commit/e00eb78280e1d4e527621e064ed86d4bc0394b38) - 2025-09-24
* [Commit] [metrics fixes](https://github.com/erigontech/erigon/commit/b6316b5e68e9b918e742b19c9282073a4498ef6e) - 2025-09-24
* [Commit] [polygon: Set Rio Hard Fork Block for bor-mainnet (#17254)](https://github.com/erigontech/erigon/commit/f8d7c73c35c06dc1abf741ff6e1d659478401476) - 2025-09-26
* [Commit] [use local tx for commit calculations](https://github.com/erigontech/erigon/commit/16f9c749c10466a45ce339671a3db2870507a0a4) - 2025-09-29
* [Pull Request] [Fix EEST error returns](https://github.com/erigontech/erigon/pull/17300) - 2025-09-30
* [Commit] [update test skip processing](https://github.com/erigontech/erigon/commit/4d22f7d1a686957845fdc004d3a294991f613728) - 2025-09-30
* [Commit] [don't flush on execErr](https://github.com/erigontech/erigon/commit/e8561b8c2db13636f20a084ea1c6273a5b648b55) - 2025-09-30
* [Commit] [remove duplicate code](https://github.com/erigontech/erigon/commit/ff09750dd1e317b7992f895107316d771e41685b) - 2025-09-30
## Q2 2025


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Commit] [remove printers](https://github.com/erigontech/erigon/commit/8b11eec712ad93b03fb107e57004c59d9bc34bf7) - 2025-04-01
* [Commit] [remove printers](https://github.com/erigontech/erigon/commit/40026f7398d21ecc0b7da747a744e9fa4346c0a7) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/f07388e57cc54f5d911c4e1a15dd03ff8d42850d) - 2025-04-01
* [Commit] [use viewid not pointer](https://github.com/erigontech/erigon/commit/53cb616acc2b23ae0691e5d6ef60a4e53402c31d) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/34401a3b898ed772f39ecab5470ee477186d6852) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/db6ea88e1cd1ec4a8721b7ff3eaeba9fdf517c47) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/f1931769f73d7115c31df51ade90a8bc43ec3230) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/d129e1c70754a4430170f808a4d44b34a8df8f9c) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/3fbb297346d12936271bc6db35dc214973355d67) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/0da2c49ea5a7c6c1746fe4972dfbf64b2dd94dd8) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/e4f67a1ad2e09096b1b52e7cc05f7505de7cd2f8) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/55077152e0d0338e290b3ad03322193474772f49) - 2025-04-01
* [Commit] [reorder locks](https://github.com/erigontech/erigon/commit/b7174c0272e9c3b2d9721f68925e591a5f68e501) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/6849f198a6be9e4d5181cedc83700f6ce30e7a00) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/37a517d19b15dce2b6120ed374cbcacc06395948) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/97a544933fad52c2a98deca5d9adfabaf6fd0a52) - 2025-04-01
* [Commit] [add printers](https://github.com/erigontech/erigon/commit/847d003053bdd5bd59f3e8ee700d2723e6f0118f) - 2025-04-01
* [Commit] [add paused query](https://github.com/erigontech/erigon/commit/de5e1b3745a46d73b12897e119da9dc6b09790c6) - 2025-04-02
* [Commit] [enable serial calc root](https://github.com/erigontech/erigon/commit/047856a3dcf501dfb649012e6a29bfe91589a6bc) - 2025-04-03
* [Commit] [fixed serial comitment trace](https://github.com/erigontech/erigon/commit/c040e49995887bcbf6b20d8705ddfe3299e3a6bf) - 2025-04-03
* [Commit] [fix serial exec](https://github.com/erigontech/erigon/commit/b4ccf0f4fb763475f41a1893f246df8d1fdbdda3) - 2025-04-03
* [Commit] [added active counter](https://github.com/erigontech/erigon/commit/edf99ec5dd644e3c2724e4728ea3c92bb5721ed5) - 2025-04-09
* [Commit] [add total activations](https://github.com/erigontech/erigon/commit/9115e8204f3f138e4e72ffbce3dd5c27764776e9) - 2025-04-12
* [Commit] [dur format](https://github.com/erigontech/erigon/commit/83aadc13b5bd76af43d084e2337f147f648bb5c0) - 2025-04-12
* [Commit] [duration format](https://github.com/erigontech/erigon/commit/cf7754ddbf5e9ddb225138d0992a3790d9c847cd) - 2025-04-12
* [Commit] [duration format](https://github.com/erigontech/erigon/commit/24aaa1189cc5282603810346ff957f5de3194930) - 2025-04-12
* [Commit] [duration format](https://github.com/erigontech/erigon/commit/690f385060dc6cabe47b41f207bf211a16abe394) - 2025-04-12
* [Commit] [dur -> microsecs](https://github.com/erigontech/erigon/commit/e51f4d47abdb9694817260c4ec88bdaf9874c1aa) - 2025-04-12
* [Commit] [dur -> milisecs](https://github.com/erigontech/erigon/commit/5afce638285361d46235d23f41a95ec6f86ef1d6) - 2025-04-12
* [Commit] [use merge not remove](https://github.com/erigontech/erigon/commit/92a45c6f904a236bd88e89a4476b3a83f5d6f132) - 2025-04-12
* [Commit] [added task + read duration metrics](https://github.com/erigontech/erigon/commit/56bb74651e38b3ea80880a586bd7ab6de40c6204) - 2025-04-12
* [Commit] [added task gas](https://github.com/erigontech/erigon/commit/31a1f580ccef602aa04f219a785d13d9ac1e88e8) - 2025-04-13
* [Commit] [call ordering](https://github.com/erigontech/erigon/commit/2691c9aff97acf0cc9ee8bfc53fefdc8b2dcf04a) - 2025-04-13
* [Commit] [added task gas](https://github.com/erigontech/erigon/commit/34a7092df8494634d0a4ad0e60ba1e03d4620725) - 2025-04-13
* [Commit] [add serial metrics](https://github.com/erigontech/erigon/commit/9bbd05352ecd0663281bc81277a4359264840874) - 2025-04-13
* [Commit] [worker calcs](https://github.com/erigontech/erigon/commit/7aca4917de84a22744a5dc350543c2c7e3ba7f15) - 2025-04-13
* [Commit] [worker calcs](https://github.com/erigontech/erigon/commit/f9e3d5d3758b5fbfe7e60084bf3636b1ca9f8ce6) - 2025-04-13
* [Commit] [worker calcs](https://github.com/erigontech/erigon/commit/ed3964e19effd066ca8451eefcd89dd702ed5343) - 2025-04-13
* [Commit] [worker calcs](https://github.com/erigontech/erigon/commit/c6b97cc4383d90b85c0158932dbbb30cb7c8d62e) - 2025-04-13
* [Commit] [worker calcs](https://github.com/erigontech/erigon/commit/6e04c9c7fcb74a36a1e11b001c47307479944b90) - 2025-04-13
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/27667ed3902924d5148e6a42a25713832693f767) - 2025-04-14
* [Commit] [revert tx loop](https://github.com/erigontech/erigon/commit/d0698a11307d20a058238f5681c07f9607cf8465) - 2025-04-16
* [Commit] [seg blocks: cleanup garbage even if nothing to merge (#14650)](https://github.com/erigontech/erigon/commit/9d0f23ae087c01e62f1941fb8ee5ea1cb8c689d1) - 2025-04-17
* [Commit] [standardize gasused vs usedgas](https://github.com/erigontech/erigon/commit/e2b09152957cb5e94b9d7d543579bee832d1cf86) - 2025-04-17
* [Commit] [add header deps](https://github.com/erigontech/erigon/commit/2fff254a282d70861ab22c40822afbb1018b893b) - 2025-04-18
* [Commit] [add header deps](https://github.com/erigontech/erigon/commit/b18cab718486ab73f323f58914c72c837fc27ae3) - 2025-04-18
* [Commit] [metrics rationalization](https://github.com/erigontech/erigon/commit/f81d7697c81591a33fdac9a53f365b57fa3a61bb) - 2025-04-18
* [Commit] [metrics rationalization](https://github.com/erigontech/erigon/commit/280eb3d524c3277f75cb4a02c56628294f300450) - 2025-04-18
* [Commit] [metrics rationalization](https://github.com/erigontech/erigon/commit/17b33a8e71789dd03d79c24eec94ce8a82ce6863) - 2025-04-18
* [Commit] [metrics rationalization](https://github.com/erigontech/erigon/commit/5802bb3d9519fed1693cbd3babbd8bc958c63f40) - 2025-04-18
* [Commit] [tidy gas rate testing vars](https://github.com/erigontech/erigon/commit/ff26a51d83206b772dcf3c7180d830c86c488200) - 2025-04-18
* [Commit] [invert dep flag](https://github.com/erigontech/erigon/commit/03ccd2d20819a691aea62ce33cca5e3eb437dbc7) - 2025-04-19
* [Commit] [adjust index](https://github.com/erigontech/erigon/commit/9898b5db072f1345879cb380635f30c3fd64ab52) - 2025-04-19
* [Commit] [remove printer](https://github.com/erigontech/erigon/commit/d85c50ca6106b285db0a32105a5ca942b6bf06c3) - 2025-04-19
* [Commit] [print deps](https://github.com/erigontech/erigon/commit/339ea3f04e2635deb53c694058f5b958e5bccf84) - 2025-04-19
* [Commit] [generalize get dependencies](https://github.com/erigontech/erigon/commit/ce15a6178f62fd81f5aeda31467e8c42132cacfe) - 2025-04-19
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/fee46f9de8e0bdb851ce089a7cbeb81962a41530) - 2025-04-22
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/225b04ffd31cf8d91a0b90e2a2866553bf762e97) - 2025-04-22
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/de764ba630b33d04574399693be09da4f5861527) - 2025-04-22
* [Commit] [adjust dependency for txindex offset](https://github.com/erigontech/erigon/commit/9afa2dee33c8f4056b02c5c47658395fd44b2b4c) - 2025-04-23
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/b0a5c3fec88182ba6ecc34138023f2d356618d37) - 2025-04-23
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/639fe60b387d3eb686cbf394808a061a14ddd1d3) - 2025-04-23
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/f168e58a0a25714d3906c600a0e84d3c1d4f484b) - 2025-04-23
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/e8092355c2915d87ce2101dbd1fb01d2d4bdf372) - 2025-04-23
* [Commit] [adjust loggers](https://github.com/erigontech/erigon/commit/1326129755fd090284720ded1258787cc86f4704) - 2025-04-23
* [Commit] [added cache%](https://github.com/erigontech/erigon/commit/ac02ed9462560c3a463d486327449ffabbbbc761) - 2025-04-25
* [Commit] [nonce decrease check](https://github.com/erigontech/erigon/commit/ffb7f0ddb03b936bfa3516f8ff7cef9940418cd7) - 2025-04-27
* [Commit] [coinbase printer](https://github.com/erigontech/erigon/commit/6be73103ed2529a56f6296bd4ca49770ef8924ce) - 2025-04-28
* [Commit] [coinbase printer](https://github.com/erigontech/erigon/commit/34ca5f4fcaf0cecf294471cd3e92a15576415290) - 2025-04-28
* [Commit] [coinbase printer](https://github.com/erigontech/erigon/commit/9e8e656b541d51a0525d3554afac34d6720d9d6a) - 2025-04-28
* [Commit] [print cb bal](https://github.com/erigontech/erigon/commit/0c902c0132b986a1f54e6191a3d859f0bae15d86) - 2025-04-29
* [Commit] [remove coinbase print](https://github.com/erigontech/erigon/commit/0eb06e219c4c75c154ac8141718c06a27829fd84) - 2025-04-29
* [Commit] [print cb bal](https://github.com/erigontech/erigon/commit/af72d0703a8cbd64499f7acfd4ceb47eec44e808) - 2025-04-29
* [Commit] [cb nonce](https://github.com/erigontech/erigon/commit/460a3ceb3c5af41ce01e8414b8247debc3198163) - 2025-05-01
* [Pull Request] [Use transaction index](https://github.com/erigontech/erigon/pull/14842) - 2025-05-01
* [Commit] [local interface update](https://github.com/erigontech/erigon/commit/94541824c375d68628d6d0245660443709d74ded) - 2025-05-01
* [Commit] [add final writes to map](https://github.com/erigontech/erigon/commit/03472b51889a95f92da442999039c771aec88628) - 2025-05-01
* [Commit] [remove printer](https://github.com/erigontech/erigon/commit/4ffa8fce24c1a9140fd61c80afdbaf0bd4d96424) - 2025-05-02
* [Commit] [reset statereader](https://github.com/erigontech/erigon/commit/731de31991affffdf1cc3620452ed3a8feb3fff7) - 2025-05-02
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/924664ba6874622fba70633504223e9fdb1244a8) - 2025-05-03
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/4ac518a6c368fe78908368b8e3a2b51458c80b9c) - 2025-05-03
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/442c564af43b84e2388432f1ccec949e6fd12880) - 2025-05-03
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/e29c1ca1636ba6e91e86ddff946fab563993ae29) - 2025-05-03
* [Commit] [optimize FindMergeRange (#13491)](https://github.com/erigontech/erigon/commit/6822a48a8547e27bb3fb26253e984e5005b92e79) - 2025-05-03
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/b7374ea3ddf467b62fd4fae3c25b52c0a83c02fa) - 2025-05-04
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/e74e91ae53ffcf92e00335914707ddad9a5c10f0) - 2025-05-05
* [Commit] [collect commitment processing data (#14490)](https://github.com/erigontech/erigon/commit/0ed84bb234e27481e6fd4608eafba58e1a58f827) - 2025-05-05
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/0e88cce75f8e18c572bf45d5cfb633a1575bb421) - 2025-05-05
* [Commit] [remove unwanted files](https://github.com/erigontech/erigon/commit/91d1040bddb5adce305591c0bc2427c98ef994e5) - 2025-05-07
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/e741147c7dd7cf614b5d4b0face76060b53f78e3) - 2025-05-07
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/bd5e1b2231d700c52f905310b9da4b13d2300340) - 2025-05-07
* [Commit] [use exec context in execute](https://github.com/erigontech/erigon/commit/8c957f9e5acb7c9e4b6eaec704b6a64ad318cd1a) - 2025-05-10
* [Commit] [rationalize create receipt](https://github.com/erigontech/erigon/commit/02e04dd35545b7271a91a0f771702aef31a5b9e0) - 2025-05-11
* [Commit] [add receipt printer](https://github.com/erigontech/erigon/commit/391e3751c52efb1b1504b273678dd52418981407) - 2025-05-11
* [Commit] [fixed duplicate transfer logs](https://github.com/erigontech/erigon/commit/4222696d8823f82ca3711c662844b7486b1041b7) - 2025-05-13
* [Commit] [add gas to instruction trace](https://github.com/erigontech/erigon/commit/37f8f720b9e05803f305305a10f85cd85a250b7e) - 2025-05-18
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/05a959c24f7e32cb3e97d9dcc9e2350d4169ac68) - 2025-05-19
* [Commit] [start work on aggregator for forkables (#14671)](https://github.com/erigontech/erigon/commit/9ec1d669898052da712d91fda48318b47878daf1) - 2025-05-19
* [Commit] [remove accumulator from executor](https://github.com/erigontech/erigon/commit/8878458a6ff503310ff17a49cbaf330fd2a027e1) - 2025-05-19
* [Commit] [Rationlize task config/engine setting](https://github.com/erigontech/erigon/commit/ccde82152c4705a785527770b5d5d803b5d08439) - 2025-05-19
* [Commit] [Rationlize task config/engine setting](https://github.com/erigontech/erigon/commit/36e4c0e7b16f62766270273c88a7ca7b4809ecc8) - 2025-05-19
* [Commit] [fixed lint issues](https://github.com/erigontech/erigon/commit/9fed0f6b88bde1faddc6992ade50c2d53277e56f) - 2025-05-21
* [Commit] [add intrablock state methods](https://github.com/erigontech/erigon/commit/918104dd874e5d81e4405fe54c66540b372cec6e) - 2025-05-21
* [Commit] [add dag dependency](https://github.com/erigontech/erigon/commit/6f69d1c15ceedb874e979e60c2025bb6927f2146) - 2025-05-21
* [Pull Request] [Add Instruction printer](https://github.com/erigontech/erigon/pull/15203) - 2025-05-21
* [Commit] [Add times to future block errors (#15184)](https://github.com/erigontech/erigon/commit/e39e3cf47f60ee1d1fcea56c9c70df6513c508cb) - 2025-05-21
* [Pull Request] [Add versioned txn io](https://github.com/erigontech/erigon/pull/15202) - 2025-05-21
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/2fd58add345ccd8d5e1266a694bc56f614591bcb) - 2025-05-21
* [Commit] [temporal: remove `2 keys` feature  (#15193)](https://github.com/erigontech/erigon/commit/de3e2b7b24a9e44a29a6a42cc81fb5202222f879) - 2025-05-21
* [Commit] [non-ptr `OnBalanceChange` hook (#15199)](https://github.com/erigontech/erigon/commit/4e942f7cca45dfe44367948a518d71e6d2d91d5a) - 2025-05-23
* [Commit] [eip-2935 config](https://github.com/erigontech/erigon/commit/f3f3400f55d832b777ea6a55d1475d88d8537574) - 2025-05-24
* [Commit] [eip-2537 config](https://github.com/erigontech/erigon/commit/1ab5f9b0df2985cd67acf5511098e8cb527655bb) - 2025-05-24
* [Commit] [Env vars to manage parallel execution and block tracing (#15188)](https://github.com/erigontech/erigon/commit/cd15bd02b45dfe3d30589d798a639e40022e7748) - 2025-05-24
* [Commit] [post merge fixes](https://github.com/erigontech/erigon/commit/de9e27d310bd11ee15ccda6da33a7f1e63f511f5) - 2025-05-24
* [Commit] [rpcdaemon: Fix issue 13238 ots get transaction by sender and nonce (#15207)](https://github.com/erigontech/erigon/commit/6c36378d4d00e9d6fe8a1c7d2736f0559bb995d4) - 2025-05-24
* [Commit] [use aggtx for files](https://github.com/erigontech/erigon/commit/9a96a4e47f1bf1b799501f74cf436e200b450311) - 2025-05-24
* [Pull Request] [Mutli goroutine Shared Domains with external tx's ](https://github.com/erigontech/erigon/pull/15240) - 2025-05-24
* [Commit] [fix lint issues](https://github.com/erigontech/erigon/commit/9b0ec8bfd1e72fc2f7f7e497b65ad38584c89026) - 2025-05-24
* [Commit] [fix test compilation](https://github.com/erigontech/erigon/commit/70a67f2efc53c0dbb47c50920c94997428baf84f) - 2025-05-24
* [Commit] [fix multiple cursor test to reflect multi dbtx model for DomainRoTx](https://github.com/erigontech/erigon/commit/f5c43020887d0b9ae2c757e307dcfff51a704d21) - 2025-05-24
* [Commit] [pip-66 (rfc-255) changes](https://github.com/erigontech/erigon/commit/a216d1feafc97cc0c05871061d361bfd229f4c56) - 2025-05-25
* [Commit] [pip-60 config](https://github.com/erigontech/erigon/commit/99192dae4c0a9b9ee806fcd2d08429a8d23f67f3) - 2025-05-25
* [Commit] [pip-58 config](https://github.com/erigontech/erigon/commit/ae8af517c97ecdc43a9258b86ca16bfb7be77419) - 2025-05-25
* [Commit] [eip-7632 config](https://github.com/erigontech/erigon/commit/b4618e92b0d5163d818a97d05221e6619fb4346f) - 2025-05-25
* [Commit] [Sentinel: Ignore goodbye err (#15244)](https://github.com/erigontech/erigon/commit/b92eada1c1fd5a789a96ad94b406f86281677967) - 2025-05-26
* [Pull Request] [Remove polygon sync stage](https://github.com/erigontech/erigon/pull/15276) - 2025-05-26
* [Commit] [set write timeout infinite (#13108)](https://github.com/erigontech/erigon/commit/b865ae492bc8ec82754380c8258676fc0617983c) - 2025-05-27
* [Commit] [Remove redundant stage test](https://github.com/erigontech/erigon/commit/33f009b6c6da0664e6d1c7e8bca243dac180c38a) - 2025-05-27
* [Pull Request] [Remove Bor Heimdall stage](https://github.com/erigontech/erigon/pull/15280) - 2025-05-27
* [Commit] [remove stage progress](https://github.com/erigontech/erigon/commit/403df8da1cf5695f9bc5390dd25816018e5304cb) - 2025-05-27
* [Pull Request] [Remove BorEventReader from BlockReader ](https://github.com/erigontech/erigon/pull/15303) - 2025-05-28
* [Commit] [moved p256Verify to end of precompiles](https://github.com/erigontech/erigon/commit/fbd4aac49a1eb733870b08d9135d94d54d096994) - 2025-05-28
* [Commit] [add explicit check for MinerGasLimitFlag](https://github.com/erigontech/erigon/commit/a8d32b90e4a1dc02e7ba02d62492aa7297702705) - 2025-05-28
* [Commit] [remotedb: add HasPrefix support (#14845)](https://github.com/erigontech/erigon/commit/a80f34246392636042039ffa5151bf9fc28aa52e) - 2025-05-28
* [Commit] [removed BorEventReader from FullBlockReader](https://github.com/erigontech/erigon/commit/cf9ab7718d9d3da13dca4ea59154e965e6049c8d) - 2025-05-28
* [Commit] [Sentinel: Ignore goodbye err (#15244)](https://github.com/erigontech/erigon/commit/b92eada1c1fd5a789a96ad94b406f86281677967) - 2025-05-29
* [Commit] [poset merge fixes](https://github.com/erigontech/erigon/commit/d53554241c9aa5ca5dedb8dd72f2e1465ed3cd42) - 2025-05-29
* [Commit] [fix lint issues](https://github.com/erigontech/erigon/commit/f4f3cf848a895bfe3706a3956d6195b21e87b0a2) - 2025-05-30
* [Pull Request] [Add error to GetHashFn & GetHeaderFn](https://github.com/erigontech/erigon/pull/15344) - 2025-05-30
* [Commit] [fix lint](https://github.com/erigontech/erigon/commit/492634db879ecf35177196b8fe5c82aa6b646dc6) - 2025-05-31
* [Commit] [rpcdaemon: stack-based json stream (#14994)](https://github.com/erigontech/erigon/commit/3d9e86635bae4ed25edf69e528fc4e482786c0f3) - 2025-05-31
* [Commit] [fix committed state](https://github.com/erigontech/erigon/commit/29c12433eb87bab6f283c6cdeb7437bdbc5408c5) - 2025-05-31
* [Commit] [fix complie](https://github.com/erigontech/erigon/commit/35ea97415ebe198c05b92ff969113c977de59624) - 2025-05-31
* [Commit] [Add mutex to gas pool (#15372)](https://github.com/erigontech/erigon/commit/eb1badb4f07401ab37e728406d648ab7d8385a72) - 2025-05-31
* [Commit] [fix lint](https://github.com/erigontech/erigon/commit/e0f844fe6b2d9488a251c5106efee06099f72f8f) - 2025-06-01
* [Commit] [add needed](https://github.com/erigontech/erigon/commit/dc1414b1d03e66d11bfbc9236993c0b48326aa6f) - 2025-06-02
* [Commit] [move conflicted lines](https://github.com/erigontech/erigon/commit/dbcee709b267422728ff6fceeedafa4a7a1309e7) - 2025-06-02
* [Commit] [remove unneeded](https://github.com/erigontech/erigon/commit/07b304feea1a827037c4baa8f257f30c21af00a6) - 2025-06-02
* [Commit] [remove unneeded](https://github.com/erigontech/erigon/commit/ec24472a0f07fda30c86f370da4e6fcf7eee2e38) - 2025-06-02
* [Commit] [remove unneeded](https://github.com/erigontech/erigon/commit/95c2479acaa12d93a28b553051f0d556da056314) - 2025-06-02
* [Commit] [prints performance](https://github.com/erigontech/erigon/commit/084cdb9faf9f8cffdeebc80f484de863e757b1ef) - 2025-06-02
* [Pull Request] [Use temporal dv + views rather than cast tx](https://github.com/erigontech/erigon/pull/15411) - 2025-06-02
* [Commit] [remove unneeded domains](https://github.com/erigontech/erigon/commit/a16e8e7993d7ed622ab846ec62916bc73481a3b4) - 2025-06-02
* [Commit] [remove unneeded](https://github.com/erigontech/erigon/commit/9aceda8d5ada59ab5b592618bac1bbbd142dfd94) - 2025-06-02
* [Commit] [remove unwanted](https://github.com/erigontech/erigon/commit/2a2e9a660d7318c658135a95a37f1e87a132b276) - 2025-06-02
* [Commit] [remove unneeded domains](https://github.com/erigontech/erigon/commit/e248f039c8da50fb487d7d0952dc10481324fd44) - 2025-06-02
* [Commit] [change var](https://github.com/erigontech/erigon/commit/528b0e3baa08f8297aa090b5e2d9e41fe9e2ca81) - 2025-06-02
* [Commit] [remove unwanted](https://github.com/erigontech/erigon/commit/49706d481e69d506e573dac4fd81d35e490fc38d) - 2025-06-02
* [Commit] [rpcdaemon: stack-based json stream (#14994)](https://github.com/erigontech/erigon/commit/3d9e86635bae4ed25edf69e528fc4e482786c0f3) - 2025-06-02
* [Commit] [Versioned IBS Implementation (#15387)](https://github.com/erigontech/erigon/commit/7c81a1d411b4a802ea5887c810590b9ea97bfa27) - 2025-06-02
* [Commit] [make trace static](https://github.com/erigontech/erigon/commit/bf293c19948ead1dd7b05370d71b74ce7764fdd4) - 2025-06-02
* [Commit] [Update CI hive-eest with latest fixtures (#15329)](https://github.com/erigontech/erigon/commit/4c3b4407fdcc7ca22da42fe0032d56f77d7e4125) - 2025-06-03
* [Commit] [fix lint](https://github.com/erigontech/erigon/commit/5504c66dc8a207c19a3e42826e45e9b2bd2ca4c5) - 2025-06-03
* [Commit] [use locals](https://github.com/erigontech/erigon/commit/e061bf7d3d0c7f47300a4970065dd028e21f81a6) - 2025-06-03
* [Commit] [revert unneeded](https://github.com/erigontech/erigon/commit/4b2519f6fa1bf5b5c89c9d5811c47c9163f29ce2) - 2025-06-03
* [Commit] [remove unwanted](https://github.com/erigontech/erigon/commit/f9be62725b90b0136a44e9c4796cc5c515ad1e61) - 2025-06-03
* [Commit] [use external tx](https://github.com/erigontech/erigon/commit/fe6d5b4db01675c67234988a83b6a3427b2014f6) - 2025-06-03
* [Commit] [fix testdata](https://github.com/erigontech/erigon/commit/cb1e88d9b2f17a9bf1b16d86d7cffcf276c668eb) - 2025-06-03
* [Commit] [fix lint](https://github.com/erigontech/erigon/commit/91d1434343bc29b772dbeac7a265f0916f992af1) - 2025-06-04
* [Commit] [update rlp to support +ve int values](https://github.com/erigontech/erigon/commit/0dad8380bc3d576c91b5a26946a594f27fed328c) - 2025-06-04
* [Commit] [revert logging filter](https://github.com/erigontech/erigon/commit/3ea0ee6757bd6eabc6206e259705cb1a7fc4057f) - 2025-06-04
* [Commit] [Bhilai fork number update (#15459)](https://github.com/erigontech/erigon/commit/577b81b06d8d6a745150ce14bf72ed61b1af7686) - 2025-06-05
* [Commit] [fix compile error](https://github.com/erigontech/erigon/commit/775bda2b554b68f8f84308973308d958fb070772) - 2025-06-07
* [Commit] [add printer](https://github.com/erigontech/erigon/commit/c937fe96aeac834832720629b440c282c75ecd02) - 2025-06-07
* [Commit] [add printer](https://github.com/erigontech/erigon/commit/6e2bc052a39a4c49d687168e5e5c0dc28d04cbf2) - 2025-06-07
* [Commit] [added changes sets](https://github.com/erigontech/erigon/commit/3437a47a925ec6fa8f234c490d9d7aadff54ddf2) - 2025-06-08
* [Commit] [diagnostics - sender info (#14794)](https://github.com/erigontech/erigon/commit/7a428435b4edf0256334adad635d8a984d5c6cd4) - 2025-06-09
* [Commit] [fix compile error](https://github.com/erigontech/erigon/commit/3341b9ee3656366fd3a135dbf66615a1b0308edc) - 2025-06-12
* [Commit] [post merge fix](https://github.com/erigontech/erigon/commit/9c5416366faa2a778f116190ede4e4b242825d87) - 2025-06-14
* [Commit] [reenable tracing](https://github.com/erigontech/erigon/commit/e95c93bc9646dadd70d13d7b4bb91be2d28ffca2) - 2025-06-14
* [Commit] [core/state: fix missed part in test, for failing linter (#15421)](https://github.com/erigontech/erigon/commit/c8b8921b2037e9eafc4f0da4cd045ad9927e7787) - 2025-06-14
* [Pull Request] [Remove hidden malloc calls](https://github.com/erigontech/erigon/pull/15579) - 2025-06-14
* [Pull Request] [Cherry Pick: Set code signer to handle bhilai code signing](https://github.com/erigontech/erigon/pull/15578) - 2025-06-14
* [Pull Request] [Set code signer bhilaiases to hanlde bhilai code signing](https://github.com/erigontech/erigon/pull/15577) - 2025-06-14
* [Pull Request] [Set code signer bhilai](https://github.com/erigontech/erigon/pull/15576) - 2025-06-14
* [Commit] [add BorMaxSyncLookback](https://github.com/erigontech/erigon/commit/3c82110b29efd051898a89ec4f38b089cd939fbc) - 2025-06-21
* [Commit] [dir improvements: revert turning `p2p` into a module (#15675)](https://github.com/erigontech/erigon/commit/166011068c6c4ffbc44036b18d23315e2a1dfcb5) - 2025-06-21
* [Commit] [Cherry-pick Heimdall V2 related commits (#15697)](https://github.com/erigontech/erigon/commit/0c95cb5d26fffd786bc6561e4834dd60c525fe24) - 2025-06-22
* [Commit] [Fix no valid record error on Bor Event Purge (#15717)](https://github.com/erigontech/erigon/commit/5feb81c78bc35853ad315a237e432baa1c93b161) - 2025-06-23
* [Pull Request] [Fix no valid record error on Bor Event Purge](https://github.com/erigontech/erigon/pull/15717) - 2025-06-23
* [Commit] [[30] Fixed issue with gaps in checkpoint snapshots when heimdall publish them too late (#15692)](https://github.com/erigontech/erigon/commit/28691659ec35c1fc6e8c3d6fe86366de6d3b30bc) - 2025-06-23
* [Commit] [Fixed offset in pagination request (#15715)](https://github.com/erigontech/erigon/commit/052efb25c874844f562de4f8dd8ba8b40cec7cf4) - 2025-06-24
* [Commit] [add small prune timeout (not 10 mins) (#15744)](https://github.com/erigontech/erigon/commit/836fce7535e1af44173cdb99030c11d00f64a392) - 2025-06-25
* [Pull Request] [add small prune timeout (not 10 mins)](https://github.com/erigontech/erigon/pull/15744) - 2025-06-25
* [Pull Request] [Set exec prune timeout](https://github.com/erigontech/erigon/pull/15743) - 2025-06-25
## Q1 2025

[erigontech/erigon](https://github.com/erigontech/erigon)
* [Commit] [remove printer](https://github.com/erigontech/erigon/commit/83dc7b7fb10e6cfa91f32329f4552809da7bab55) - 2025-03-20
* [Commit] [print account update](https://github.com/erigontech/erigon/commit/ca7ced1aa735755d567d11a2ceca05e3ded68636) - 2025-03-20
* [Commit] [set balance trace on finalize](https://github.com/erigontech/erigon/commit/2740b9668a22e9efe5e7e03fccd753fafab4c221) - 2025-03-20
* [Commit] [remove valid/invalid logging](https://github.com/erigontech/erigon/commit/ba3645daafc650993aa2eaa331b2ad6c65fa1d83) - 2025-03-21
* [Commit] [remove valid/invalid logging](https://github.com/erigontech/erigon/commit/5be8fa20d23e1adfca94ca93982e58e2d4d9e4c5) - 2025-03-21
* [Commit] [remove valid/invalid logging](https://github.com/erigontech/erigon/commit/a8bd53edd6b0a715da21aa058b61625817a0795d) - 2025-03-21
* [Commit] [remove update trace](https://github.com/erigontech/erigon/commit/b16692ba66ba5e776ee298856b48312cc0179e5e) - 2025-03-21
* [Commit] [panic on type fail](https://github.com/erigontech/erigon/commit/765d9240dfaf7bb4a381fd0074e2b2f5e0d7ba5b) - 2025-03-22
* [Commit] [fix update balance type](https://github.com/erigontech/erigon/commit/6cc125f7c85ea7114743eaca20541690e3c3aa3b) - 2025-03-22
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/5de6702dfedc339ff15e0299a395ce2bfabefd23) - 2025-03-22
* [Commit] [remove update printer](https://github.com/erigontech/erigon/commit/722876b1352208061a69bd6932039a8e1f243e09) - 2025-03-23
* [Commit] [no prune processing](https://github.com/erigontech/erigon/commit/7cc1a875a9cde5f7b3b926d4d47cadd0e192bcde) - 2025-03-24
* [Commit] [consolidate commit call location](https://github.com/erigontech/erigon/commit/98181d14330628e4cf735176284076dbd02a8b26) - 2025-03-24
* [Commit] [retstore](https://github.com/erigontech/erigon/commit/b20a0b12a166c3087442a78e3c4617b111b421ba) - 2025-03-28
* [Commit] [no close](https://github.com/erigontech/erigon/commit/d52f0a0623fd37fd60b469530a0fa3fe3c24a353) - 2025-03-28
* [Commit] [no write](https://github.com/erigontech/erigon/commit/1247e0994cc01258bdb8dc1e690f638d3831312f) - 2025-03-28
* [Commit] [print flush tracel](https://github.com/erigontech/erigon/commit/de63d05f72bb2d5e6788c59ce05c8172f7179efe) - 2025-03-28
* [Commit] [remove duplicate prune call](https://github.com/erigontech/erigon/commit/ac57e56195ba8f9a0e4052e5aee0a6891e215f0c) - 2025-03-28
* [Commit] [remove duplicate prune call](https://github.com/erigontech/erigon/commit/e4ae7807aa52c64da2d62eaf3aced2d4a7efa962) - 2025-03-28
* [Commit] [remove rlock](https://github.com/erigontech/erigon/commit/1eca090a339a8ea65381ddaf2fb472e840222e6a) - 2025-03-29
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/b5e3ba53bf40aa9a6fa0f1a3d1d0a55d75944c93) - 2025-03-29
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/cface1a243064e37831b117cff2317070590e2bd) - 2025-03-29
* [Commit] [adjust printers](https://github.com/erigontech/erigon/commit/50d4493ee7fdcc444686c8455f2ce724ae752846) - 2025-03-29
* [Commit] [flush printers](https://github.com/erigontech/erigon/commit/3e8517491312d45d668ea915e64d5c6b18c36e8b) - 2025-03-29
* [Commit] [fix alloc return](https://github.com/erigontech/erigon/commit/0d94e60e018164286ce01b9dff0cb5a851148ca5) - 2025-03-29
* [Commit] [don't reset parallel task state](https://github.com/erigontech/erigon/commit/e75fa5115f777927116ee5711486013ed722a81b) - 2025-03-29
* [Commit] [pass pruneTimeout directly](https://github.com/erigontech/erigon/commit/1aa4f53c0b88f98f10b16df2d09e4a935be2e275) - 2025-03-29
* [Commit] [rationalized commit](https://github.com/erigontech/erigon/commit/7813cde11237d9975e1fe6c9c26da30246e7be5c) - 2025-03-29
* [Commit] [add tx/cursor map to remove domain ambiguity](https://github.com/erigontech/erigon/commit/447e889b02bd5b3d626e248a10566e35dba7968e) - 2025-03-30
* [Issue] [Improve Native Torrent Network Performance](https://github.com/erigontech/erigon/issues/14365) - 2025-03-30
* [Commit] [remove shared worker lock](https://github.com/erigontech/erigon/commit/d59777a98ab6c646be8ecef086f25690c3972145) - 2025-03-30
* [Commit] [sync update tx and state in workers](https://github.com/erigontech/erigon/commit/c3ed36f87a1875cc74322a0d8726d56600463c00) - 2025-03-31
* [Commit] [copy mutex as well as map](https://github.com/erigontech/erigon/commit/aace0e76ea5b1b4a9bf208f6432143a05bdceb93) - 2025-03-31
* [Commit] [lock resettx](https://github.com/erigontech/erigon/commit/3cf6669c3cd48105fa2690707a54d5d3ef5bdc5c) - 2025-03-31
* [Commit] [nil tx error](https://github.com/erigontech/erigon/commit/86b21b795e2541a21d6dc67eeb251c5ee2a1dfd1) - 2025-03-31