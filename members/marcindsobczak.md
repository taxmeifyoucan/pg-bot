
## Marcin Sobczak
Multiplier: 1

Github: [@marcindsobczak](https://github.com/marcindsobczak)

Team: [NethermindEth contributions](https://github.com/marcindsobczak?org=NethermindEth), [NethermindEth/nethermind

## Contributions

## Q4 2026


[NethermindEth/nethermind](https://github.com/NethermindEth/nethermind)
* [Pull Request] [perf(runner): stop idle thread-pool workers from spinning](https://github.com/NethermindEth/nethermind/pull/14162) - 2026-10-01
* [Pull Request] [perf(rpc): cut state-override code allocations in eth_call](https://github.com/NethermindEth/nethermind/pull/14159) - 2026-10-01
* [Review] [Review on: perf(rpc): cut state-override code allocations in eth_call](https://github.com/NethermindEth/nethermind/pull/14159#pullrequestreview-5386275242) - 2026-10-01
* [Pull Request] [perf(evm): reuse child call frames per depth instead of the thread-static pools](https://github.com/NethermindEth/nethermind/pull/14139) - 2026-10-01
* [Review] [Review on: perf(evm): reuse child call frames per depth instead of the thread-static pools](https://github.com/NethermindEth/nethermind/pull/14139#pullrequestreview-5376464662) - 2026-10-01
* [Commit] [fix(rpc): code written during a call replaces a stateOverride code override (#14114)](https://github.com/NethermindEth/nethermind/commit/26b784fdca15e25f95e210fa190477e4b056fd7d) - 2026-10-01
* [Pull Request] [Reduce access-list journal and repeated-account lookup costs](https://github.com/NethermindEth/nethermind/pull/14199) - 2026-10-02
* [Pull Request] [Reuse pooled scratch for large nested EVM return data](https://github.com/NethermindEth/nethermind/pull/14200) - 2026-10-02
* [Commit] [fix(state): a code override ends when its account is destroyed before Cancun (#14125)](https://github.com/NethermindEth/nethermind/commit/be77c772ceb2faf0b257f717be6d908e5804b5ef) - 2026-10-02
* [Commit] [perf(evm): reuse child call frames per depth instead of the thread-static pools (#14139)](https://github.com/NethermindEth/nethermind/commit/1fa9b82921f244bfccfca347ca6e5ea07ae36e51) - 2026-10-02
* [Commit] [test(rpc): cover the resolved-code memo of eth_call end to end (#14121)](https://github.com/NethermindEth/nethermind/commit/ef2c6c52017ff3023023d002e74baa45133c14ca) - 2026-10-02
* [Pull Request] [test(evm): read the frame cache directly and share the cached/uncached observation](https://github.com/NethermindEth/nethermind/pull/14174) - 2026-10-04
* [Commit] [test(evm): read the frame cache directly and share the cached/uncached observation (#14174)](https://github.com/NethermindEth/nethermind/commit/b60cca5fc72e16714ec65fdf5739a6f55b3b4648) - 2026-10-04
* [Commit] [perf(evm): let SUB call UInt256.Subtract again now that it inlines (#14042)](https://github.com/NethermindEth/nethermind/commit/d22b6eb80aa2048e4bae33e3a227e89a0108255e) - 2026-10-05
* [Commit] [perf(flat): skip the in-memory layers for slot reads that none of them has, in read-only execution (#14094)](https://github.com/NethermindEth/nethermind/commit/347d8319e2f1de3116a2321c6ed292c55fedbb4d) - 2026-10-05
* [Review] [Review on: test(txpool): re-enable parallel nonce reservation test](https://github.com/NethermindEth/nethermind/pull/14298#pullrequestreview-5425099948) - 2026-10-06
* [Review] [Review on: test(blockchain): make FileLocalDataSource retries_loading_file deterministic](https://github.com/NethermindEth/nethermind/pull/14303#pullrequestreview-5426798907) - 2026-10-06
* [Review] [Review on: test(aura): wait for the produced block in AuRaBlockProducerTests instead of a fixed window](https://github.com/NethermindEth/nethermind/pull/14306#pullrequestreview-5426793673) - 2026-10-06
* [Review] [Review on: fix(sync): stop old bodies and receipts progress overshooting the total on finish](https://github.com/NethermindEth/nethermind/pull/14286#pullrequestreview-5428795555) - 2026-10-06
* [Pull Request] [test(merge): keep decoders swapped into the Rlp registry invisible to other tests](https://github.com/NethermindEth/nethermind/pull/14433) - 2026-10-07
* [Review] [Review on: perf(evm): leave checked opcodes straight from host dispatch when it carries gas](https://github.com/NethermindEth/nethermind/pull/14427#pullrequestreview-5449088321) - 2026-10-07
* [Commit] [test(evm): cover access-list journal rollback across nested frames (#14395)](https://github.com/NethermindEth/nethermind/commit/4e2fcb7a171bcf55c141d92e8094f143da2d8939) - 2026-10-07
* [Pull Request] [perf(merge): enter the no-GC region on engine_getBlobs, take it over in engine_newPayload](https://github.com/NethermindEth/nethermind/pull/14447) - 2026-10-08
* [Review] [Review on: perf(merge): enter the no-GC region on engine_getBlobs, take it over in engine_newPayload](https://github.com/NethermindEth/nethermind/pull/14447#pullrequestreview-5459150621) - 2026-10-08
* [Pull Request] [perf(rpc): give Kestrel 64 KiB transport blocks so a large request body arrives in a few reads](https://github.com/NethermindEth/nethermind/pull/14443) - 2026-10-08
* [Pull Request] [perf(merge): re-commit the no-GC region budget right after a decommit](https://github.com/NethermindEth/nethermind/pull/14481) - 2026-10-09
* [Review] [Review on: perf(merge): re-commit the no-GC region budget right after a decommit](https://github.com/NethermindEth/nethermind/pull/14481#pullrequestreview-5476175537) - 2026-10-09
* [Review] [Review on: perf(rpc): give Kestrel 64 KiB transport blocks so a large request body arrives in a few reads](https://github.com/NethermindEth/nethermind/pull/14443#pullrequestreview-5467658986) - 2026-10-09
* [Commit] [perf(rpc): give Kestrel 64 KiB transport blocks so a large request body arrives in a few reads (#14443)](https://github.com/NethermindEth/nethermind/commit/d0f3fb6b5fcf98d627d753eba0266dc191a80e32) - 2026-10-09
* [Commit] [test(merge): fix flaky ExecutionPayloadTests by scoping the swapped tx decoder (#14433)](https://github.com/NethermindEth/nethermind/commit/2e942baf682079984b95f05ea7be25db8ab12cf6) - 2026-10-09
* [Review] [Review on: perf(txpool): reject underpriced replacements before recovering signatures](https://github.com/NethermindEth/nethermind/pull/14577#pullrequestreview-5493594617) - 2026-10-12
* [Commit] [perf(merge): re-commit the no-GC region budget right after a decommit (#14481)](https://github.com/NethermindEth/nethermind/commit/cd1b07667d5f4e8ca10ff9e9cd4d5b1620b5f26c) - 2026-10-12

* [Review] [Review on: perf(merge): decommit only under memory pressure, with a long safety net](https://github.com/NethermindEth/nethermind/pull/14718#pullrequestreview-5553789038) - 2026-10-16
* [Review] [Review on: ci(hive): tolerate the new eth_simulateV1 -32602 override fixtures until simulate rejects them](https://github.com/NethermindEth/nethermind/pull/14802#pullrequestreview-5553760268) - 2026-10-16
* [Pull Request] [perf(prewarm): start a block's warm workers without waiting for the mempool runs](https://github.com/NethermindEth/nethermind/pull/14803) - 2026-10-16
* [Review] [Review on: perf(prewarm): start a block's warm workers without waiting for the mempool runs](https://github.com/NethermindEth/nethermind/pull/14803#pullrequestreview-5552584139) - 2026-10-16
* [Pull Request] [perf(flat): warm the trie with more workers on machines with few cores](https://github.com/NethermindEth/nethermind/pull/14773) - 2026-10-16
* [Pull Request] [test(runner): keep the smoke test's port probes open until every port is picked](https://github.com/NethermindEth/nethermind/pull/14934) - 2026-10-19
* [Review] [Review on: perf(db): decode chain-level batches directly](https://github.com/NethermindEth/nethermind/pull/14818#pullrequestreview-5571040749) - 2026-10-19
* [Commit] [perf(prewarm): start a block's warm workers without waiting for the mempool runs (#14803)](https://github.com/NethermindEth/nethermind/commit/4c700670b2514c291f2b394f6bd6ab7e34d4aaa0) - 2026-10-20
* [Commit] [perf(prewarm): read ahead the storage of the transaction block processing is executing (#14693)](https://github.com/NethermindEth/nethermind/commit/1d871b81bd92ad074adab24ae145922f00e999e7) - 2026-10-20
* [Pull Request] [test(blockchain): fix flaky Blockchain tests](https://github.com/NethermindEth/nethermind/pull/15044) - 2026-10-22
* [Review] [Review on: test(blockchain): fix flaky Blockchain tests](https://github.com/NethermindEth/nethermind/pull/15044#pullrequestreview-5608077853) - 2026-10-22
* [Pull Request] [test(network): fix flaky Network tests](https://github.com/NethermindEth/nethermind/pull/15043) - 2026-10-22
* [Review] [Review on: test(network): fix flaky Network tests](https://github.com/NethermindEth/nethermind/pull/15043#pullrequestreview-5607981431) - 2026-10-22
* [Pull Request] [test(merge): fix flaky Merge.Plugin tests](https://github.com/NethermindEth/nethermind/pull/15039) - 2026-10-21
* [Pull Request] [test(rpc): fix flaky JsonRpc tests](https://github.com/NethermindEth/nethermind/pull/15038) - 2026-10-21
* [Review] [Review on: test(rpc): fix flaky JsonRpc tests](https://github.com/NethermindEth/nethermind/pull/15038#pullrequestreview-5607469527) - 2026-10-21
* [Pull Request] [test(txpool): fix flaky TxPool tests](https://github.com/NethermindEth/nethermind/pull/15032) - 2026-10-21
* [Review] [Review on: test(network): cover privileged-peer socket reset handling](https://github.com/NethermindEth/nethermind/pull/14974#pullrequestreview-5598897589) - 2026-10-21
* [Review] [Review on: perf(rpc): share serialized logs and receipts among subscriptions that can reuse them](https://github.com/NethermindEth/nethermind/pull/15018#pullrequestreview-5612923271) - 2026-10-22
* [Review] [Review on: feat(rpc): let plugins observe streamed response results](https://github.com/NethermindEth/nethermind/pull/15013#pullrequestreview-5612914381) - 2026-10-22
* [Review] [Review on: fix(docgen): document block transactions as hashes or full objects](https://github.com/NethermindEth/nethermind/pull/15056#pullrequestreview-5618991685) - 2026-10-22
* [Review] [Review on: feat(rpc): add debug_storageRangeAt](https://github.com/NethermindEth/nethermind/pull/15061#pullrequestreview-5620874159) - 2026-10-22
* [Review] [Review on: feat(rpc): add allowed hosts for JSON-RPC and Engine API](https://github.com/NethermindEth/nethermind/pull/15059#pullrequestreview-5620873550) - 2026-10-22
* [Review] [Review on: feat(log-index): halve default backfill parallelism and document the settings](https://github.com/NethermindEth/nethermind/pull/15053#pullrequestreview-5620873083) - 2026-10-22
* [Review] [Review on: fix(nethdev): do not produce empty blocks for txs the producer cannot include](https://github.com/NethermindEth/nethermind/pull/15065#pullrequestreview-5620773452) - 2026-10-22
* [Review] [Review on: perf(zkevm): hash whole SSZ merkle trees in one ZisK SHA-256 loop](https://github.com/NethermindEth/nethermind/pull/15103#pullrequestreview-5620772630) - 2026-10-22
* [Review] [Review on: fix(docgen): document response members written as null](https://github.com/NethermindEth/nethermind/pull/15058#pullrequestreview-5619373437) - 2026-10-22
* [Review] [Review on: fix(runner): sign each startup warmup request with a new token](https://github.com/NethermindEth/nethermind/pull/15035#pullrequestreview-5615887312) - 2026-10-22
* [Review] [Review on: refactor(rpc): enable JavaScript error capture in the block-trace path](https://github.com/NethermindEth/nethermind/pull/15029#pullrequestreview-5614992077) - 2026-10-22
* [Review] [Review on: test(network): give the first peer fill more time on slow runners](https://github.com/NethermindEth/nethermind/pull/15036#pullrequestreview-5617305114) - 2026-10-22
* [Commit] [test(network): fix flaky Network tests (#15043)](https://github.com/NethermindEth/nethermind/commit/190cf5aa6e00ce5c8d910a1e1a8364eb925349b6) - 2026-10-22
* [Commit] [test(sync): fix flaky Synchronization tests (#15049)](https://github.com/NethermindEth/nethermind/commit/77090708e0e5e27818bc329dd8b295be8c93ec34) - 2026-10-22
* [Commit] [test(blockchain): fix flaky Blockchain tests (#15044)](https://github.com/NethermindEth/nethermind/commit/6f33b649b92d282373f08d6ae110f5f359b32968) - 2026-10-22
* [Commit] [test(txpool): fix flaky TxPool tests (#15032)](https://github.com/NethermindEth/nethermind/commit/8bceee84a233bd69b1ede7b6864658b35504add2) - 2026-10-22
* [Commit] [test(rpc): fix flaky JsonRpc tests (#15038)](https://github.com/NethermindEth/nethermind/commit/69e22bcbc468a6959c77f3f1af5d0c259a2c8553) - 2026-10-22
* [Commit] [test: fix flaky Shutter and Runner tests (#15050)](https://github.com/NethermindEth/nethermind/commit/c407e8ddcae17336e0de302da867884799750e5c) - 2026-10-22
* [Review] [Review on: refactor(consensus): remove IRewardCalculatorSource](https://github.com/NethermindEth/nethermind/pull/15165#pullrequestreview-5632769225) - 2026-10-23
* [Review] [Review on: fix(rpc): send pending responses after an IPC client closes its send side](https://github.com/NethermindEth/nethermind/pull/15162#pullrequestreview-5633243275) - 2026-10-23
* [Review] [Review on: refactor(monitoring): make Nethermind.Monitoring a plugin](https://github.com/NethermindEth/nethermind/pull/15174#pullrequestreview-5633389471) - 2026-10-23
* [Review] [Review on: feat(config)!: embed built-in configs as resources](https://github.com/NethermindEth/nethermind/pull/15171#pullrequestreview-5633379844) - 2026-10-23
* [Review] [Review on: feat(rpc): report snap sync progress in eth_syncing](https://github.com/NethermindEth/nethermind/pull/15176#pullrequestreview-5632647204) - 2026-10-23
* [Review] [Review on: refactor(network)!: remove Discovery.Bootnodes](https://github.com/NethermindEth/nethermind/pull/15167#pullrequestreview-5630243488) - 2026-10-23
* [Review] [Review on: fix(docgen): document block transactions as hashes or full objects](https://github.com/NethermindEth/nethermind/pull/15178#pullrequestreview-5634334305) - 2026-10-23
* [Review] [Review on: feat(logging): add option to mask IP addresses and enodes in logs](https://github.com/NethermindEth/nethermind/pull/15168#pullrequestreview-5632672118) - 2026-10-23
* [Review] [Review on: fix(snapshot): probe range support with bytes=0-1](https://github.com/NethermindEth/nethermind/pull/15164#pullrequestreview-5630191750) - 2026-10-23
* [Review] [Review on: perf(tracing): skip stack push reports for a prestate trace](https://github.com/NethermindEth/nethermind/pull/15183#pullrequestreview-5634344090) - 2026-10-23
* [Review] [Review on: perf(tracing): apply debug_traceCall state overrides at the call without merkleizing them](https://github.com/NethermindEth/nethermind/pull/15182#pullrequestreview-5634326968) - 2026-10-23
* [Review] [Review on: fix(merge): return the payload id before the empty block is built](https://github.com/NethermindEth/nethermind/pull/15180#pullrequestreview-5635257434) - 2026-10-23
* [Review] [Review on: perf(evm): resolve the per-opcode gas cost tracers once per transaction](https://github.com/NethermindEth/nethermind/pull/15185#pullrequestreview-5634348250) - 2026-10-23
* [Review] [Review on: fix(network): fetch full blobs when too few eth/72 peers to sample](https://github.com/NethermindEth/nethermind/pull/15179#pullrequestreview-5634356290) - 2026-10-23
* [Review] [Review on: EIP-8253: read the targeted account list from the chain configuration](https://github.com/NethermindEth/nethermind/pull/15175#pullrequestreview-5632665804) - 2026-10-23
* [Review] [Review on: perf(flat): hash each trie-warmer node lookup once across the caches](https://github.com/NethermindEth/nethermind/pull/15121#pullrequestreview-5632695514) - 2026-10-23
* [Pull Request] [test(merge): fix flaky engine module tests in Merge.Plugin and Merge.AuRa](https://github.com/NethermindEth/nethermind/pull/15143) - 2026-10-23
* [Pull Request] [perf(merge): write the newPayload Received line after the block is queued](https://github.com/NethermindEth/nethermind/pull/15153) - 2026-10-23
* [Review] [Review on: perf(merge): write the newPayload Received line after the block is queued](https://github.com/NethermindEth/nethermind/pull/15153#pullrequestreview-5628302813) - 2026-10-23
* [Pull Request] [fix(rpc): check the Origin of WebSocket requests against CorsOrigins](https://github.com/NethermindEth/nethermind/pull/15155) - 2026-10-23
* [Review] [Review on: fix(rpc): check the Origin of WebSocket requests against CorsOrigins](https://github.com/NethermindEth/nethermind/pull/15155#pullrequestreview-5626733893) - 2026-10-23
* [Commit] [test(prewarm): fix flaky ConsumerScope_Opening pre-warmer tests (#15144)](https://github.com/NethermindEth/nethermind/commit/2da902d4fd1255e842d1629948e7ce3474981577) - 2026-10-23
* [Review] [Review on: perf(consensus)!: pass the next block's base fee to the tx filters with the call](https://github.com/NethermindEth/nethermind/pull/15442#pullrequestreview-5744404615) - 2026-11-02
* [Review] [Review on: fix(sync): cap the GetNodeData response size](https://github.com/NethermindEth/nethermind/pull/15467#pullrequestreview-5742060737) - 2026-11-02
* [Review] [Review on: refactor(network)!: serialize eth request and response messages into spans instead of DotNetty buffers](https://github.com/NethermindEth/nethermind/pull/15470#pullrequestreview-5744236766) - 2026-11-02
* [Pull Request] [fix(rpc): render JavaScript tracer results without recursion](https://github.com/NethermindEth/nethermind/pull/15482) - 2026-11-02
* [Review] [Review on: fix(txpool): let another copy replace a blob tx rejected for its sidecar](https://github.com/NethermindEth/nethermind/pull/15466#pullrequestreview-5742036979) - 2026-11-02
* [Review] [Review on: perf(evm): trace only inspected opcodes in the frame validation prefix](https://github.com/NethermindEth/nethermind/pull/15448#pullrequestreview-5734168335) - 2026-11-02
* [Review] [Review on: refactor(json-rpc): decouple deferred errors and test batch item rollback](https://github.com/NethermindEth/nethermind/pull/15335#pullrequestreview-5743218804) - 2026-11-02
* [Commit] [perf(producers): format the block-production picker's gas and nonce skip reasons only when read (#15444)](https://github.com/NethermindEth/nethermind/commit/3e7effa9c7fcd58771cc9b19972042d918985b1f) - 2026-11-02
* [Commit] [test(state-tests): check the fixture's logs hash next to the post-state root (#15443)](https://github.com/NethermindEth/nethermind/commit/c6d0763370b54526f3d9a752f2267367de44942f) - 2026-11-02
* [Commit] [test(merge): wait for commits in the V7 empty-block helper and bound WaitForCommitted by the test timeout (#15441)](https://github.com/NethermindEth/nethermind/commit/2e7b78b737ee7fb29f849d4c58dc29db450429b6) - 2026-11-02
* [Review] [Review on: fix(tracing): report pre-execution opcode failures from the JavaScript step, as in Geth](https://github.com/NethermindEth/nethermind/pull/15495#pullrequestreview-5753304994) - 2026-11-03
* [Review] [Review on: fix(txpool): judge head drops against one head and read each sender's nonce once](https://github.com/NethermindEth/nethermind/pull/15562#pullrequestreview-5757960841) - 2026-11-03
* [Review] [Review on: fix(txpool): surface transactions the fork revalidation pass drops as evicted](https://github.com/NethermindEth/nethermind/pull/15560#pullrequestreview-5758883748) - 2026-11-03
* [Review] [Review on: fix(merge): reject forkchoiceUpdatedV3+ with a null or missing forkchoice state hash](https://github.com/NethermindEth/nethermind/pull/15515#pullrequestreview-5756447952) - 2026-11-03
* [Review] [Review on: fix(era): reject era headers whose number differs from their slot](https://github.com/NethermindEth/nethermind/pull/15523#pullrequestreview-5758856016) - 2026-11-03
* [Review] [Review on: perf(flat): serve snap ranges with readahead iterators that skip the block cache](https://github.com/NethermindEth/nethermind/pull/15521#pullrequestreview-5757985746) - 2026-11-03
* [Review] [Review on: refactor(rlp): replace the old RLP core with FluentRlp](https://github.com/NethermindEth/nethermind/pull/15458#pullrequestreview-5769231431) - 2026-11-04
* [Review] [Review on: fix(sync): keep old bodies sync open until the barrier block is inserted](https://github.com/NethermindEth/nethermind/pull/15348#pullrequestreview-5766947893) - 2026-11-04
* [Review] [Review on: fix(era): reject era headers whose number differs from their slot](https://github.com/NethermindEth/nethermind/pull/15523#pullrequestreview-5765919866) - 2026-11-04
* [Review] [Review on: fix(crypto): keep protection keys under the resolved keystore directory](https://github.com/NethermindEth/nethermind/pull/15572#pullrequestreview-5774573749) - 2026-11-04
* [Review] [Review on: fix(era): keep earlier manifest entries when exporting into a directory with an earlier export](https://github.com/NethermindEth/nethermind/pull/15532#pullrequestreview-5767935996) - 2026-11-04
* [Review] [Review on: fix(logindex): index only canonical blocks at or below the finalized block](https://github.com/NethermindEth/nethermind/pull/15549#pullrequestreview-5771785197) - 2026-11-04
* [Review] [Review on: perf(flat): serve snap ranges with readahead iterators that skip the block cache](https://github.com/NethermindEth/nethermind/pull/15521#pullrequestreview-5765903736) - 2026-11-04
* [Review] [Review on: fix(blockchain): serve only descendants of a side-chain origin in FindHeaders](https://github.com/NethermindEth/nethermind/pull/15530#pullrequestreview-5767329753) - 2026-11-04
* [Review] [Review on: fix(rpc): report the active P256VERIFY and system contract addresses in eth_config](https://github.com/NethermindEth/nethermind/pull/15557#pullrequestreview-5771496540) - 2026-11-04
* [Review] [Review on: fix(receipts): resume the receipt tx-hash pass below the ancient barrier](https://github.com/NethermindEth/nethermind/pull/15591#pullrequestreview-5774564758) - 2026-11-04
* [Commit] [test(rpc): expect a cyclic JavaScript mux result to fail the block trace (#15616)](https://github.com/NethermindEth/nethermind/commit/8a49ab720159c2cb80d45c7247bade70d061b455) - 2026-11-04
* [Commit] [fix(db): count a native-slice read once (#15610)](https://github.com/NethermindEth/nethermind/commit/231db6f882d4b6b8a1e3458f1d2313a51b581b0b) - 2026-11-04
* [Commit] [fix(rpc): render JavaScript tracer results without recursion (#15482)](https://github.com/NethermindEth/nethermind/commit/d1d3b326a3a7bf599a4478833f3a0f7719a6f683) - 2026-11-04
* [Review] [Review on: refactor(trie): move EOA compression from the state db to node storage](https://github.com/NethermindEth/nethermind/pull/15632#pullrequestreview-5783497638) - 2026-11-05
* [Review] [Review on: perf(db): honor HintReadAhead on span-action reads](https://github.com/NethermindEth/nethermind/pull/15631#pullrequestreview-5782551732) - 2026-11-05
* [Pull Request] [test(fixtures): report unreadable fixture files as failing cases](https://github.com/NethermindEth/nethermind/pull/15640) - 2026-11-05
* [Review] [Review on: test(fixtures): report unreadable fixture files as failing cases](https://github.com/NethermindEth/nethermind/pull/15640#pullrequestreview-5783110673) - 2026-11-05
* [Pull Request] [fix(era): replace incomplete epoch exports and reject ambiguous era1 files](https://github.com/NethermindEth/nethermind/pull/15651) - 2026-11-05
* [Review] [Review on: fix(era): replace incomplete epoch exports and reject ambiguous era1 files](https://github.com/NethermindEth/nethermind/pull/15651#pullrequestreview-5788934100) - 2026-11-05
* [Pull Request] [fix(monitoring): isolate failures in periodic metric updates](https://github.com/NethermindEth/nethermind/pull/15650) - 2026-11-05
* [Review] [Review on: fix(monitoring): isolate failures in periodic metric updates](https://github.com/NethermindEth/nethermind/pull/15650#pullrequestreview-5787428296) - 2026-11-05
* [Review] [Review on: Preserve named block pruning, temporary status and genesis lookup precedence](https://github.com/NethermindEth/nethermind/pull/15628#pullrequestreview-5787755748) - 2026-11-05
* [Pull Request] [fix(optimism): report and fill pending nonces on a node that forwards to the sequencer](https://github.com/NethermindEth/nethermind/pull/15655) - 2026-11-05
* [Review] [Review on: fix(optimism): report and fill pending nonces on a node that forwards to the sequencer](https://github.com/NethermindEth/nethermind/pull/15655#pullrequestreview-5788869847) - 2026-11-05
* [Pull Request] [fix(logindex): rebuild indexes predating canonical-only indexing](https://github.com/NethermindEth/nethermind/pull/15649) - 2026-11-05
* [Pull Request] [fix(tracing): keep the JavaScript tracer V8 heap limit fixed](https://github.com/NethermindEth/nethermind/pull/15636) - 2026-11-05
* [Pull Request] [fix(merge): check the parent of a proof-of-stake header even when its total difficulty is unknown](https://github.com/NethermindEth/nethermind/pull/15656) - 2026-11-05
* [Pull Request] [fix(sync): count only stored snap bytecodes](https://github.com/NethermindEth/nethermind/pull/15654) - 2026-11-05
* [Pull Request] [fix(rpc): reject ignored trace options and conflicting storage overrides](https://github.com/NethermindEth/nethermind/pull/15653) - 2026-11-05
* [Pull Request] [test(fixtures): read over-wide transaction values in state tests](https://github.com/NethermindEth/nethermind/pull/15644) - 2026-11-05
* [Review] [Review on: test(fixtures): read over-wide transaction values in state tests](https://github.com/NethermindEth/nethermind/pull/15644#pullrequestreview-5785351276) - 2026-11-05
* [Review] [Review on: fix(evm): pay a destroyed gas beneficiary before destruction regardless of EIP-7708](https://github.com/NethermindEth/nethermind/pull/15598#pullrequestreview-5782268532) - 2026-11-05
* [Review] [Review on: fix(specs): keep absent pre-merge forks off in geth genesis](https://github.com/NethermindEth/nethermind/pull/15553#pullrequestreview-5783510217) - 2026-11-05
* [Review] [Review on: fix(debug): report transaction indexing during receipt backfill](https://github.com/NethermindEth/nethermind/pull/15612#pullrequestreview-5784272648) - 2026-11-05
* [Review] [Review on: fix(debug): distinguish unavailable ByNumber trace tags](https://github.com/NethermindEth/nethermind/pull/15608#pullrequestreview-5785772507) - 2026-11-05
* [Pull Request] [perf(rlp): stop boxing in generic null checks in Debug builds and Tier0](https://github.com/NethermindEth/nethermind/pull/15639) - 2026-11-05
* [Review] [Review on: perf(rlp): stop boxing in generic null checks in Debug builds and Tier0](https://github.com/NethermindEth/nethermind/pull/15639#pullrequestreview-5782824171) - 2026-11-05
* [Pull Request] [test(fixtures): fail when a fixture class finds no cases, and run or remove the classes that found none](https://github.com/NethermindEth/nethermind/pull/15645) - 2026-11-05
* [Review] [Review on: test(fixtures): fail when a fixture class finds no cases, and run or remove the classes that found none](https://github.com/NethermindEth/nethermind/pull/15645#pullrequestreview-5785351788) - 2026-11-05
* [Pull Request] [test(fixtures): run the legacy transition and VM fixture classes that found no files](https://github.com/NethermindEth/nethermind/pull/15641) - 2026-11-05
* [Pull Request] [test(state): witness a warmed retirement before the warmer churn](https://github.com/NethermindEth/nethermind/pull/15633) - 2026-11-05
* [Review] [Review on: test(state): witness a warmed retirement before the warmer churn](https://github.com/NethermindEth/nethermind/pull/15633#pullrequestreview-5781397511) - 2026-11-05
* [Review] [Review on: fix(debug): suppress JS faults on depth-rejected CALL opcodes](https://github.com/NethermindEth/nethermind/pull/15622#pullrequestreview-5785598044) - 2026-11-05
* [Commit] [perf(rlp): stop boxing in generic null checks in Debug builds and Tier0 (#15639)](https://github.com/NethermindEth/nethermind/commit/61928f4f8cdede002291c596f9fc97604923e26a) - 2026-11-05
* [Commit] [test(state): witness a warmed retirement before the warmer churn (#15633)](https://github.com/NethermindEth/nethermind/commit/d3c532b94fdd6884848ca217f13f78e4f35f42a5) - 2026-11-05
* [Commit] [fix(optimism): fill eth_sendTransaction nonces on a node that forwards to the sequencer (#15446)](https://github.com/NethermindEth/nethermind/commit/9192819f694a36ebc7d0ed3a9dcd4843c6b937a0) - 2026-11-05
* [Commit] [perf(consensus)!: pass the next block's base fee to the tx filters with the call (#15442)](https://github.com/NethermindEth/nethermind/commit/f7ea09b117b91629f4bd943a753325bc75dfb409) - 2026-11-05
* [Commit] [fix(rlp): stop boxing value-type elements in generic list null checks (#15613)](https://github.com/NethermindEth/nethermind/commit/3987c48d562b91b2b8b12626e1493e1636248489) - 2026-11-05
* [Review] [Review on: perf(ssz): decode span-built byte list items straight into their slot](https://github.com/NethermindEth/nethermind/pull/15668#pullrequestreview-5805300166) - 2026-11-06
* [Pull Request] [test(ots): check index worker catch-up order on the worker thread](https://github.com/NethermindEth/nethermind/pull/15672) - 2026-11-06
* [Review] [Review on: test(ots): check index worker catch-up order on the worker thread](https://github.com/NethermindEth/nethermind/pull/15672#pullrequestreview-5806640994) - 2026-11-06
* [Pull Request] [fix(tracing): let the request timeout interrupt JavaScript tracer creation](https://github.com/NethermindEth/nethermind/pull/15669) - 2026-11-06
* [Review] [Review on: fix(tracing): let the request timeout interrupt JavaScript tracer creation](https://github.com/NethermindEth/nethermind/pull/15669#pullrequestreview-5803183120) - 2026-11-06
* [Review] [Review on: fix(sync): do not hold back a block on a withheld optional block access list](https://github.com/NethermindEth/nethermind/pull/15658#pullrequestreview-5797582508) - 2026-11-06
* [Review] [Review on: refactor(network)!: remove the DotNetty message serializer interfaces](https://github.com/NethermindEth/nethermind/pull/15670#pullrequestreview-5804871774) - 2026-11-06
* [Review] [Review on: fix(rpc): return the absolute data directory from admin_dataDir](https://github.com/NethermindEth/nethermind/pull/15468#pullrequestreview-5798661196) - 2026-11-06
* [Review] [Review on: ci(frame-tx): build the measurement harness with ICU on GCE runners](https://github.com/NethermindEth/nethermind/pull/15647#pullrequestreview-5797023672) - 2026-11-06
* [Review] [Review on: fix(merge): check the parent of a proof-of-stake header even when its total difficulty is unknown](https://github.com/NethermindEth/nethermind/pull/15656#pullrequestreview-5798419420) - 2026-11-06
* [Review] [Review on: fix(era): replace incomplete epoch exports and reject ambiguous era1 files](https://github.com/NethermindEth/nethermind/pull/15651#pullrequestreview-5798782689) - 2026-11-06
* [Review] [Review on: perf(receipts): read transaction-index entries through releasable spans](https://github.com/NethermindEth/nethermind/pull/15352#pullrequestreview-5798684773) - 2026-11-06
* [Commit] [fix(rpc): reject ignored trace options and conflicting storage overrides (#15653)](https://github.com/NethermindEth/nethermind/commit/a0d04988e28e14f1f41809e17ba99de065440c3f) - 2026-11-06
* [Commit] [fix(merge): check the parent of a proof-of-stake header even when its total difficulty is unknown (#15656)](https://github.com/NethermindEth/nethermind/commit/53c266f374f833054859efbfb7c1ca3015cdee6b) - 2026-11-06
* [Commit] [test(fixtures): run the legacy transition and VM fixture classes that found no files (#15641)](https://github.com/NethermindEth/nethermind/commit/6e9d7a7f020a71b2b8ba73dc3822b85eef2d69df) - 2026-11-06
* [Commit] [test(fixtures): read over-wide transaction values in state tests (#15644)](https://github.com/NethermindEth/nethermind/commit/1723b2446c1ab53bec9885f19d68128500a21710) - 2026-11-06
* [Commit] [fix(optimism): report and fill pending nonces on a node that forwards to the sequencer (#15655)](https://github.com/NethermindEth/nethermind/commit/e1b88f75d953c15e34e24c1476a60dc44d55beb8) - 2026-11-06
* [Commit] [fix(logindex): rebuild indexes predating canonical-only indexing (#15649)](https://github.com/NethermindEth/nethermind/commit/26a07d0de862d86d378da63f7906627e51170984) - 2026-11-06
* [Commit] [fix(sync): count only stored snap bytecodes (#15654)](https://github.com/NethermindEth/nethermind/commit/d5ff28eaace37c0915bc748bf4608d5514f22cc7) - 2026-11-06
* [Commit] [fix(monitoring): isolate failures in periodic metric updates (#15650)](https://github.com/NethermindEth/nethermind/commit/ccaf757aea112511914a63a58582a8388d89f8b5) - 2026-11-06
* [Commit] [test(fixtures): report unreadable fixture files as failing cases (#15640)](https://github.com/NethermindEth/nethermind/commit/ac7d9b8fd673daf117d341cd78b49f298a4d48a9) - 2026-11-06
* [Review] [Review on: fix(debug): allow empty ordinary creation in traceCall](https://github.com/NethermindEth/nethermind/pull/15745#pullrequestreview-5829640608) - 2026-11-09
* [Review] [Review on: fix(debug): align traceCall field-inferred fork validation](https://github.com/NethermindEth/nethermind/pull/15746#pullrequestreview-5831884815) - 2026-11-09
* [Review] [Review on: perf(flat): serve snap ranges with a node record visitor](https://github.com/NethermindEth/nethermind/pull/15742#pullrequestreview-5829685330) - 2026-11-09
* [Review] [Review on: feat(trie): add node record trie visitors](https://github.com/NethermindEth/nethermind/pull/15735#pullrequestreview-5825734138) - 2026-11-09
* [Review] [Review on: fix(eip8288): stop implicitly enabling EIP-7843 on Prague devnets](https://github.com/NethermindEth/nethermind/pull/15721#pullrequestreview-5825658071) - 2026-11-09
* [Review] [Review on: fix(txpool): accept a self-sponsored set-code tx that replaces the authority's only pending tx](https://github.com/NethermindEth/nethermind/pull/15686#pullrequestreview-5824394870) - 2026-11-09
* [Review] [Review on: fix(simulate): resolve an omitted nonce when the call executes](https://github.com/NethermindEth/nethermind/pull/15680#pullrequestreview-5824465445) - 2026-11-09
* [Review] [Review on: fix(tracing): report SELFDESTRUCT and static LOG costs and underflow counts as Geth does](https://github.com/NethermindEth/nethermind/pull/15679#pullrequestreview-5825011904) - 2026-11-09
* [Review] [Review on: fix(logindex): revert indexed blocks replaced by a reorg](https://github.com/NethermindEth/nethermind/pull/15678#pullrequestreview-5825038406) - 2026-11-09
* [Pull Request] [fix(rpc): log the cause of internal errors at Debug](https://github.com/NethermindEth/nethermind/pull/15755) - 2026-11-09
* [Review] [Review on: fix(rpc): log the cause of internal errors at Debug](https://github.com/NethermindEth/nethermind/pull/15755#pullrequestreview-5829262247) - 2026-11-09
* [Pull Request] [test(fixtures): run blockchain tests that switch to proof of stake at a total difficulty](https://github.com/NethermindEth/nethermind/pull/15750) - 2026-11-09
* [Review] [Review on: fix(rpc): checksum invalid precompile move source errors](https://github.com/NethermindEth/nethermind/pull/15737#pullrequestreview-5827001767) - 2026-11-09
* [Commit] [fix(tracing): let the request timeout interrupt JavaScript tracer creation (#15669)](https://github.com/NethermindEth/nethermind/commit/d3a57bf6c2a52003811f2bb5c1a870097a6bb974) - 2026-11-09
* [Commit] [test(ots): check index worker catch-up order on the worker thread (#15672)](https://github.com/NethermindEth/nethermind/commit/1f09a64e7bb68fee1396a368bddf5a999a8feecd) - 2026-11-09
* [Commit] [test(fixtures): fail when a fixture class finds no cases, and run or remove the classes that found none (#15645)](https://github.com/NethermindEth/nethermind/commit/44917242595a5a25e592da4b1e8ddb5f6ed05ca6) - 2026-11-09
* [Review] [Review on: perf(evm): leave failed checked-opcode checks through a tail call](https://github.com/NethermindEth/nethermind/pull/15773#pullrequestreview-5847601658) - 2026-11-10
* [Review] [Review on: fix(eip8288): stop implicitly enabling EIP-7843 on Prague devnets](https://github.com/NethermindEth/nethermind/pull/15721#pullrequestreview-5843368413) - 2026-11-10
* [Review] [Review on: perf(flat): serve snap ranges with a node record visitor](https://github.com/NethermindEth/nethermind/pull/15742#pullrequestreview-5844668746) - 2026-11-10
* [Review] [Review on: fix(rpc): report the EIP-8141 GASPRICE as a frame tx's gas price](https://github.com/NethermindEth/nethermind/pull/15760#pullrequestreview-5840723829) - 2026-11-10
* [Review] [Review on: test(rpc): check the log blockHash of a re-hashed simulated block](https://github.com/NethermindEth/nethermind/pull/15771#pullrequestreview-5847580960) - 2026-11-10
* [Review] [Review on: test(evm): cover the frame cache past depth 16 and the unfused JUMPI failure exits](https://github.com/NethermindEth/nethermind/pull/15772#pullrequestreview-5845971469) - 2026-11-10
* [Pull Request] [fix(discovery): keep a node at the endpoint it was verified at](https://github.com/NethermindEth/nethermind/pull/15781) - 2026-11-10
* [Review] [Review on: test(fixtures): run blockchain tests that switch to proof of stake at a total difficulty](https://github.com/NethermindEth/nethermind/pull/15750#pullrequestreview-5843974204) - 2026-11-10
* [Review] [Review on: fix(rpc): report frame tx gas as intrinsic gas plus frame limits](https://github.com/NethermindEth/nethermind/pull/15761#pullrequestreview-5840845993) - 2026-11-10
* [Review] [Review on: fix(tracing): report execution gas only for frames in callTracer and trace_*](https://github.com/NethermindEth/nethermind/pull/15756#pullrequestreview-5840098174) - 2026-11-10
* [Pull Request] [fix(crypto): key the sender cache by the signing hash and signature](https://github.com/NethermindEth/nethermind/pull/15776) - 2026-11-10
* [Review] [Review on: fix(eip8141): raise the shared MAX_VERIFY_GAS floor to 300_000](https://github.com/NethermindEth/nethermind/pull/15764#pullrequestreview-5840607344) - 2026-11-10
* [Pull Request] [fix(rpc): cancel queued module rentals on transport abort](https://github.com/NethermindEth/nethermind/pull/15777) - 2026-11-10
* [Review] [Review on: fix(rpc): cancel queued module rentals on transport abort](https://github.com/NethermindEth/nethermind/pull/15777#pullrequestreview-5845999478) - 2026-11-10
* [Review] [Review on: refactor(network)!: hand received packets to the protocol handlers as memory instead of DotNetty buffers](https://github.com/NethermindEth/nethermind/pull/15775#pullrequestreview-5845902883) - 2026-11-10
* [Review] [Review on: perf(zkevm): use ZisK's library routines for BN254, KZG and BLS12-381](https://github.com/NethermindEth/nethermind/pull/15340#pullrequestreview-5842042755) - 2026-11-10
* [Commit] [fix(rpc): log the cause of internal errors at Debug (#15755)](https://github.com/NethermindEth/nethermind/commit/d0c0eb0ff3cef79282d1be84a3648df1c1c04e94) - 2026-11-10
* [Commit] [fix(tracing): keep the JavaScript tracer V8 heap limit fixed (#15636)](https://github.com/NethermindEth/nethermind/commit/727e4c5e8a9fbd692b25f425f2a58a9ff00c6854) - 2026-11-10
* [Commit] [fix(rpc)!: return 4444 for pruned history in eth block methods (#15609)](https://github.com/NethermindEth/nethermind/commit/3672b9b01962b899f2037f85d31ea5ed1fc9e304) - 2026-11-10
* [Review] [Review on: perf(zkevm): check a witness node with native-width arithmetic](https://github.com/NethermindEth/nethermind/pull/15788#pullrequestreview-5858134484) - 2026-11-11
* [Review] [Review on: perf(evm): fuse common branch and POP opcode sequences into one dispatch](https://github.com/NethermindEth/nethermind/pull/15791#pullrequestreview-5859684637) - 2026-11-11
* [Review] [Review on: feat(zkevm): adopt tests-zkevm@v21.0.7](https://github.com/NethermindEth/nethermind/pull/15782#pullrequestreview-5858122498) - 2026-11-11
* [Review] [Review on: perf(rlp): skip the header hash on database reads keyed by it](https://github.com/NethermindEth/nethermind/pull/15789#pullrequestreview-5857694537) - 2026-11-11
* [Review] [Review on: refactor(evm): record the EIP-7906 ASSERT diff in the transaction processor](https://github.com/NethermindEth/nethermind/pull/15783#pullrequestreview-5857300549) - 2026-11-11
* [Pull Request] [fix(rpc)!: return 4444 from eth_getTransactionReceipt for pruned history](https://github.com/NethermindEth/nethermind/pull/15796) - 2026-11-11
* [Review] [Review on: fix(discovery): keep a node at the endpoint it was verified at](https://github.com/NethermindEth/nethermind/pull/15781#pullrequestreview-5864622619) - 2026-11-11
* [Review] [Review on: fix(debug): keep PREVRANDAO of post-merge headers in debug_traceCall blob fee path](https://github.com/NethermindEth/nethermind/pull/15621#pullrequestreview-5858821002) - 2026-11-11
* [Review] [Review on: chore: Update Dockerfiles](https://github.com/NethermindEth/nethermind/pull/15787#pullrequestreview-5856233237) - 2026-11-11
* [Review] [Review on: fix(rpc): report a pending frame tx's gas at the next block's spec](https://github.com/NethermindEth/nethermind/pull/15780#pullrequestreview-5857707427) - 2026-11-11
* [Review] [Review on: perf(evm): read ADDMOD and MULMOD operands in place and write the result into the slot](https://github.com/NethermindEth/nethermind/pull/15790#pullrequestreview-5859673839) - 2026-11-11
* [Commit] [fix(rpc): cancel queued module rentals on transport abort (#15777)](https://github.com/NethermindEth/nethermind/commit/5f96acbc5b5ae36a217cabb43b21b5684904a500) - 2026-11-11
* [Commit] [fix(crypto): key the sender cache by the signing hash and signature (#15776)](https://github.com/NethermindEth/nethermind/commit/c10a4dbb35d27dd4e07bcbf18457e47e5d96a2f6) - 2026-11-11
* [Commit] [feat(rpc): add eth_feeHistory concurrency and block count limits (#15769)](https://github.com/NethermindEth/nethermind/commit/30572758acba8ef0f1d3fc309cb3e3762f453d07) - 2026-11-11
* [Commit] [fix(era): replace incomplete epoch exports and reject ambiguous era1 files (#15651)](https://github.com/NethermindEth/nethermind/commit/f2de5af3818a05dbae4d4f617c5541e4132cb93e) - 2026-11-11
* [Commit] [test(fixtures): run blockchain tests that switch to proof of stake at a total difficulty (#15750)](https://github.com/NethermindEth/nethermind/commit/09d90320afcf126fbfbd6545481596c6d268a02f) - 2026-11-11
* [Review] [Review on: perf(zkevm): fuse MCOPY and trim the guest data-copy handler](https://github.com/NethermindEth/nethermind/pull/15818#pullrequestreview-5874571535) - 2026-11-12
* [Review] [Review on: fix(runner): register the receipt converter only once](https://github.com/NethermindEth/nethermind/pull/15822#pullrequestreview-5878242847) - 2026-11-12
* [Review] [Review on: perf(zkevm): push the frame and transaction context words with fused guest handlers](https://github.com/NethermindEth/nethermind/pull/15827#pullrequestreview-5879928887) - 2026-11-12
* [Review] [Review on: perf(zkevm): fuse the BLOBHASH guest handler](https://github.com/NethermindEth/nethermind/pull/15817#pullrequestreview-5873868737) - 2026-11-12
* [Review] [Review on: perf(zkevm): replace the BLOCKHASH number with its hash in a fused guest handler](https://github.com/NethermindEth/nethermind/pull/15828#pullrequestreview-5879939203) - 2026-11-12
* [Review] [Review on: fix(zkevm): run frames with less gas than code on handlers that test every charge](https://github.com/NethermindEth/nethermind/pull/15824#pullrequestreview-5878234649) - 2026-11-12
* [Pull Request] [test(flat): move the shared-bloom tests into the compactor and loader fixtures](https://github.com/NethermindEth/nethermind/pull/15832) - 2026-11-12
* [Review] [Review on: test(flat): move the shared-bloom tests into the compactor and loader fixtures](https://github.com/NethermindEth/nethermind/pull/15832#pullrequestreview-5877925702) - 2026-11-12
* [Review] [Review on: perf(zkevm): run the fused SLOAD and SSTORE guest handlers under EIP-8038](https://github.com/NethermindEth/nethermind/pull/15808#pullrequestreview-5872379130) - 2026-11-12
* [Review] [Review on: fix(tracing): run block replays on copies of the block's transactions](https://github.com/NethermindEth/nethermind/pull/15770#pullrequestreview-5874274517) - 2026-11-12
* [Review] [Review on: perf(zkevm): rent the inline precompile frame from the per-depth frame cache](https://github.com/NethermindEth/nethermind/pull/15819#pullrequestreview-5876372713) - 2026-11-12
* [Review] [Review on: perf(bal): resolve a storage write's change and prestate with one slot lookup](https://github.com/NethermindEth/nethermind/pull/15820#pullrequestreview-5875822801) - 2026-11-12
* [Review] [Review on: perf(zkevm): fuse SELFBALANCE and write the DIV quotient in place on ZisK](https://github.com/NethermindEth/nethermind/pull/15807#pullrequestreview-5872073118) - 2026-11-12
* [Review] [Review on: refactor(rlp): replace the Rlp wrapper object with byte arrays](https://github.com/NethermindEth/nethermind/pull/15805#pullrequestreview-5876118267) - 2026-11-12
* [Commit] [fix(history): decode the blob compaction pointer with DecodePointer (FIX MASTER) (#15825)](https://github.com/NethermindEth/nethermind/commit/302b3b16f88b6b4b09dc210f0439dd8dabe8da94) - 2026-11-12
* [Commit] [fix(flat): share a persisted-snapshot bloom only over ranges without a storage clear (#15812)](https://github.com/NethermindEth/nethermind/commit/d94e0c27cb1e06a3e08352a45b7b9cfe6c9fd927) - 2026-11-12
* [Commit] [fix(rpc)!: return 4444 from eth_getTransactionReceipt for pruned history (#15796)](https://github.com/NethermindEth/nethermind/commit/7d789ec7787481f467901b246f187548d92ce547) - 2026-11-12
* [Commit] [fix(discovery): keep a node at the endpoint it was verified at (#15781)](https://github.com/NethermindEth/nethermind/commit/21624a8ad1c17d9abe7775df26a020ac5fab004b) - 2026-11-12
* [Review] [Review on: perf(evm): skip the access tracker copy when a cached call frame is reused](https://github.com/NethermindEth/nethermind/pull/15867#pullrequestreview-5895476629) - 2026-11-13
* [Pull Request] [fix(rpc)!: let the stored block decide 4444 for a missing transaction receipt](https://github.com/NethermindEth/nethermind/pull/15857) - 2026-11-13
* [Review] [Review on: fix(rpc)!: let the stored block decide 4444 for a missing transaction receipt](https://github.com/NethermindEth/nethermind/pull/15857#pullrequestreview-5889060804) - 2026-11-13
* [Pull Request] [fix(flat): guard each CompactSized boundary and observe a stop between them](https://github.com/NethermindEth/nethermind/pull/15869) - 2026-11-13
* [Review] [Review on: fix(rpc): accept a block hash as newestBlock in eth_feeHistory](https://github.com/NethermindEth/nethermind/pull/15837#pullrequestreview-5889944661) - 2026-11-13
* [Review] [Review on: ci(zkevm): raise the ZisK guest job timeout to 8 minutes](https://github.com/NethermindEth/nethermind/pull/15863#pullrequestreview-5893190253) - 2026-11-13
* [Review] [Review on: perf(evm): encode a 64-bit nonce directly when deriving a CREATE address](https://github.com/NethermindEth/nethermind/pull/15846#pullrequestreview-5889143695) - 2026-11-13
* [Review] [Review on: chore: update Nethermind.Numerics.Int256 to 1.14.0](https://github.com/NethermindEth/nethermind/pull/15866#pullrequestreview-5894471471) - 2026-11-13
* [Pull Request] [fix(rpc): run a signed eth_sendTransaction request as its signer](https://github.com/NethermindEth/nethermind/pull/15823) - 2026-11-13
* [Review] [Review on: fix(rpc): run a signed eth_sendTransaction request as its signer](https://github.com/NethermindEth/nethermind/pull/15823#pullrequestreview-5891667773) - 2026-11-13
* [Review] [Review on: perf(rpc): read a transaction request in one pass per nesting level](https://github.com/NethermindEth/nethermind/pull/15864#pullrequestreview-5894820212) - 2026-11-13
* [Commit] [fix(rpc): run a signed eth_sendTransaction request as its signer (#15823)](https://github.com/NethermindEth/nethermind/commit/633b4b868b013fc99574d71cc77588567e88eab7) - 2026-11-13
* [Commit] [test(mcp): wait for the module return after a cancelled ENS lookup (#15861)](https://github.com/NethermindEth/nethermind/commit/405fcbb0960659fe56d2e74b576639179c29274a) - 2026-11-13
* [Commit] [fix(tracing): run block replays on copies of the block's transactions (#15770)](https://github.com/NethermindEth/nethermind/commit/59813e138d9d401ad0e03bf7b27484a4a31b7733) - 2026-11-13
* [Commit] [perf(flat): compact the persisted snapshots a restart reloads (#15858)](https://github.com/NethermindEth/nethermind/commit/dce158631373e23c1feddbc26739d497f3d15b46) - 2026-11-13
* [Commit] [test(flat): move the shared-bloom tests into the compactor and loader fixtures (#15832)](https://github.com/NethermindEth/nethermind/commit/8cd019e0ba635578f6c23320ab2d5195b1b341f3) - 2026-11-13
* [Review] [Review on: perf(tracing): hash KECCAK256 preimages into ValueHash256 in the preimage tracer](https://github.com/NethermindEth/nethermind/pull/15948#pullrequestreview-5922050088) - 2026-11-16
* [Review] [Review on: perf(zkevm): verify the block access list without building it in the stateless executor](https://github.com/NethermindEth/nethermind/pull/15952#pullrequestreview-5925759042) - 2026-11-16
* [Review] [Review on: perf(snap): create each hash once when serving storage ranges](https://github.com/NethermindEth/nethermind/pull/15940#pullrequestreview-5926070801) - 2026-11-16
* [Review] [Review on: perf(network): pass value hashes through the eth/72 sparse blob pool registry](https://github.com/NethermindEth/nethermind/pull/15939#pullrequestreview-5920195249) - 2026-11-16
* [Pull Request] [test(evm): cover cached call frames across transactions with different tracers](https://github.com/NethermindEth/nethermind/pull/15992) - 2026-11-16
* [Pull Request] [test(trie): check SecuredTrieNodeValidator against a reference written from the spec](https://github.com/NethermindEth/nethermind/pull/15991) - 2026-11-16
* [Pull Request] [fix(trie): finish the batched trie walk past a missing node and stop every worker when one fails](https://github.com/NethermindEth/nethermind/pull/15986) - 2026-11-16
* [Review] [Review on: fix(trie): finish the batched trie walk past a missing node and stop every worker when one fails](https://github.com/NethermindEth/nethermind/pull/15986#pullrequestreview-5927322953) - 2026-11-16
* [Review] [Review on: perf(txpool): hold the blob proofs of a sidecar in one contiguous buffer](https://github.com/NethermindEth/nethermind/pull/15981#pullrequestreview-5927333152) - 2026-11-16
* [Commit] [test(sync): run the non-Flat E2E sync fixtures on Patricia storage (#15960)](https://github.com/NethermindEth/nethermind/commit/8ca675e7ad3940b9f5fea88e10767554be519b4e) - 2026-11-16
* [Commit] [fix(flat): guard each CompactSized boundary and observe a stop between them (#15869)](https://github.com/NethermindEth/nethermind/commit/89edb709e6da0d75cf1bfacb9f0a24bf80afe559) - 2026-11-16
* [Commit] [fix(rpc)!: let the stored block decide 4444 for a missing transaction receipt (#15857)](https://github.com/NethermindEth/nethermind/commit/0901a792fb6cd05c8e0830f90cbb62b78b6911b6) - 2026-11-16
* [Review] [Review on: fix(tracing): preserve empty-account existence in JavaScript tracers](https://github.com/NethermindEth/nethermind/pull/15834#pullrequestreview-5936437922) - 2026-11-17
* [Pull Request] [fix(optimism): match op-node's snappy decoding in the CL gossip message ID and validator](https://github.com/NethermindEth/nethermind/pull/16040) - 2026-11-17
* [Review] [Review on: fix(optimism): match op-node's snappy decoding in the CL gossip message ID and validator](https://github.com/NethermindEth/nethermind/pull/16040#pullrequestreview-5943592015) - 2026-11-17
* [Review] [Review on: fix(ci): reclaim EXPB runner disk and pin master images per commit](https://github.com/NethermindEth/nethermind/pull/16004#pullrequestreview-5934549126) - 2026-11-17
* [Commit] [fix(evm): report the code of an account at a precompile address in EXTCODESIZE and EXTCODECOPY (#15988)](https://github.com/NethermindEth/nethermind/commit/e78c9e57d6bb24e8e65f237e67d0e043f280a191) - 2026-11-17
* [Review] [Review on: perf(zkevm): skip flattening empty SSZ execution requests](https://github.com/NethermindEth/nethermind/pull/16086#pullrequestreview-5960347518) - 2026-11-18
* [Pull Request] [fix(sync): resume header sync at the pivot and reject an unexpected first header](https://github.com/NethermindEth/nethermind/pull/16112) - 2026-11-18
* [Review] [Review on: fix(sync): resume header sync at the pivot and reject an unexpected first header](https://github.com/NethermindEth/nethermind/pull/16112#pullrequestreview-5965048058) - 2026-11-18
* [Pull Request] [fix(trie): uncount a cached persisted node when a committed node replaces it](https://github.com/NethermindEth/nethermind/pull/16111) - 2026-11-18
* [Pull Request] [test(merge): make Engine API tests test what they name](https://github.com/NethermindEth/nethermind/pull/16098) - 2026-11-18
* [Review] [Review on: test(merge): make Engine API tests test what they name](https://github.com/NethermindEth/nethermind/pull/16098#pullrequestreview-5961675794) - 2026-11-18
* [Pull Request] [fix(runner): exit 143 on SIGTERM and fix shutdown edge cases](https://github.com/NethermindEth/nethermind/pull/16113) - 2026-11-18
* [Pull Request] [fix(keystore): write only the KDF the key was derived with](https://github.com/NethermindEth/nethermind/pull/16066) - 2026-11-18
* [Review] [Review on: fix(keystore): write only the KDF the key was derived with](https://github.com/NethermindEth/nethermind/pull/16066#pullrequestreview-5954406827) - 2026-11-18
* [Pull Request] [ci(hive): fail the job when the client launch test fails](https://github.com/NethermindEth/nethermind/pull/16073) - 2026-11-18
* [Review] [Review on: ci(hive): fail the job when the client launch test fails](https://github.com/NethermindEth/nethermind/pull/16073#pullrequestreview-5961689801) - 2026-11-18
* [Review] [Review on: perf(zkevm): look up verified recovery hints in execution order](https://github.com/NethermindEth/nethermind/pull/16081#pullrequestreview-5960723067) - 2026-11-18
* [Review] [Review on: perf(zkevm): allow trusted input conversion without recovery hints](https://github.com/NethermindEth/nethermind/pull/16078#pullrequestreview-5960713047) - 2026-11-18
* [Pull Request] [fix(merge): small Engine API, payload preparation and beacon sync fixes](https://github.com/NethermindEth/nethermind/pull/16094) - 2026-11-18
* [Pull Request] [fix(sync): state sync progress, counters and storage node priority](https://github.com/NethermindEth/nethermind/pull/16074) - 2026-11-18
* [Review] [Review on: fix(sync): state sync progress, counters and storage node priority](https://github.com/NethermindEth/nethermind/pull/16074#pullrequestreview-5955315965) - 2026-11-18
* [Pull Request] [fix(rpc): correct the batch response limit error, accessor methods and recorder rotation](https://github.com/NethermindEth/nethermind/pull/16068) - 2026-11-18
* [Pull Request] [fix(db): monitor symlinked database disks and parse key files per line](https://github.com/NethermindEth/nethermind/pull/16071) - 2026-11-18
* [Review] [Review on: fix(db): monitor symlinked database disks and parse key files per line](https://github.com/NethermindEth/nethermind/pull/16071#pullrequestreview-5954913516) - 2026-11-18
* [Pull Request] [fix(sync): pooled list disposal and pre-merge peer choice](https://github.com/NethermindEth/nethermind/pull/16088) - 2026-11-18
* [Review] [Review on: fix(sync): pooled list disposal and pre-merge peer choice](https://github.com/NethermindEth/nethermind/pull/16088#pullrequestreview-5961675280) - 2026-11-18
* [Pull Request] [fix(rpc): trace_call with reward types, relay client retries, receipts span leak](https://github.com/NethermindEth/nethermind/pull/16070) - 2026-11-18
* [Review] [Review on: fix(rpc): trace_call with reward types, relay client retries, receipts span leak](https://github.com/NethermindEth/nethermind/pull/16070#pullrequestreview-5954408210) - 2026-11-18
* [Review] [Review on: fix(rpc): stop debug_getBadBlocks file writes on timeout and document the relative path difference from Geth](https://github.com/NethermindEth/nethermind/pull/16052#pullrequestreview-5956659660) - 2026-11-18
* [Pull Request] [fix(rpc): gas price cache race, signature input errors, subscription and node info fixes](https://github.com/NethermindEth/nethermind/pull/16069) - 2026-11-18
* [Review] [Review on: fix(rpc): gas price cache race, signature input errors, subscription and node info fixes](https://github.com/NethermindEth/nethermind/pull/16069#pullrequestreview-5957291592) - 2026-11-18
* [Issue] [`trace_replayBlockTransactions` with `all` returns invalid JSON in stream mode on a block that pays a reward](https://github.com/NethermindEth/nethermind/issues/16085) - 2026-11-18
* [Issue] [Tests: `TestBlockchain` transfer builders sign transactions before setting their fields](https://github.com/NethermindEth/nethermind/issues/16084) - 2026-11-18
* [Issue] [Ethash: `Mining.Enabled` starts no block producer on an Ethash chain](https://github.com/NethermindEth/nethermind/issues/16082) - 2026-11-18
* [Commit] [fix(merge): small Engine API, payload preparation and beacon sync fixes (#16094)](https://github.com/NethermindEth/nethermind/commit/634a8534e223134eb0ebf68e8a3fdb95c89bf243) - 2026-11-18
* [Commit] [fix(sync): state sync progress, counters and storage node priority (#16074)](https://github.com/NethermindEth/nethermind/commit/88934b6ea2c54202c1356691d4399b23d1eadd63) - 2026-11-18
* [Commit] [fix(rpc): correct the batch response limit error, accessor methods and recorder rotation (#16068)](https://github.com/NethermindEth/nethermind/commit/3703f4719b5c6539eda5325aa21e9ee855eafcca) - 2026-11-18
* [Commit] [fix(db): monitor symlinked database disks and parse key files per line (#16071)](https://github.com/NethermindEth/nethermind/commit/76ef4a82e0304cedea20164833acad8ff428004f) - 2026-11-18
* [Commit] [fix(network): deliver static and trusted nodes exactly once, create bare-named node files, keep short version suffixes (#16076)](https://github.com/NethermindEth/nethermind/commit/6cb2d5038e0da5eb9ccb11d986edcc1a7157db66) - 2026-11-18
* [Commit] [fix(rpc): keep the eth_feeHistory cache cleanup running (#16065)](https://github.com/NethermindEth/nethermind/commit/97fa6afcddcabaf75cd1401e54d14b236235feb6) - 2026-11-18
* [Commit] [fix(rpc): honour prevRandao block overrides on pre-merge blocks from London on (#16064)](https://github.com/NethermindEth/nethermind/commit/291cb7208fbda02ec979e167efa28e33c9f1c0d0) - 2026-11-18
* [Commit] [fix(optimism): match op-node's snappy decoding in the CL gossip message ID and validator (#16040)](https://github.com/NethermindEth/nethermind/commit/6f9f9f1d0eafd6e443887fbfc5c8b096cf8313e7) - 2026-11-18
* [Review] [Review on: refactor(txpool)!: split the mempool form out of Transaction into MempoolTransaction](https://github.com/NethermindEth/nethermind/pull/16006#pullrequestreview-5986867082) - 2026-11-20
* [Review] [Review on: fix(tracing): accept the full JavaScript tracer timeout range](https://github.com/NethermindEth/nethermind/pull/16107#pullrequestreview-5976706500) - 2026-11-19
* [Review] [Review on: fix(tracing): preserve JavaScript callback error envelopes](https://github.com/NethermindEth/nethermind/pull/16095#pullrequestreview-5976528130) - 2026-11-19
* [Review] [Review on: docs: clarify permissive trace timeout input formats](https://github.com/NethermindEth/nethermind/pull/16099#pullrequestreview-5979506465) - 2026-11-19
* [Review] [Review on: Plugins can ship named configurations](https://github.com/NethermindEth/nethermind/pull/16130#pullrequestreview-5978895803) - 2026-11-19
* [Review] [Review on: perf(zkevm): push the empty-input digest for a zero-length KECCAK256 in the guest handler](https://github.com/NethermindEth/nethermind/pull/16148#pullrequestreview-5984230113) - 2026-11-19
* [Pull Request] [fix(consensus): dev block withdrawals, Ethash cache and sealer, dev wallet, Hive runner](https://github.com/NethermindEth/nethermind/pull/16129) - 2026-11-19
* [Review] [Review on: fix(consensus): dev block withdrawals, Ethash cache and sealer, dev wallet, Hive runner](https://github.com/NethermindEth/nethermind/pull/16129#pullrequestreview-5974913478) - 2026-11-19
* [Review] [Review on: fix(sync): persist snap storage nodes only within the ranges of one root](https://github.com/NethermindEth/nethermind/pull/16014#pullrequestreview-5975795491) - 2026-11-19
* [Pull Request] [fix(keystore): derive scrypt keys on one thread and bound their resources](https://github.com/NethermindEth/nethermind/pull/16154) - 2026-11-19
* [Review] [Review on: perf(zkevm): run 256-bit ADD, SUB, shifts and comparisons on OpenVM's bigint extension on RV32](https://github.com/NethermindEth/nethermind/pull/16106#pullrequestreview-5975400903) - 2026-11-19
* [Review] [Review on: test(trace-store): hold concurrent window readers until the cancellation stops the loop](https://github.com/NethermindEth/nethermind/pull/16149#pullrequestreview-5984522874) - 2026-11-19
* [Review] [Review on: perf(zkevm): compare trie key prefixes and hashes by words on SP1](https://github.com/NethermindEth/nethermind/pull/16123#pullrequestreview-5974574989) - 2026-11-19
* [Review] [Review on: perf(zkevm): copy the Keccak state lane by lane on OpenVM](https://github.com/NethermindEth/nethermind/pull/16105#pullrequestreview-5975727359) - 2026-11-19
* [Review] [Review on: fix(tracing): align 4byteTracer and callTracer rejected-call, stack-overflow and SELFDESTRUCT diagnostics with Geth](https://github.com/NethermindEth/nethermind/pull/16023#pullrequestreview-5979752883) - 2026-11-19
* [Review] [Review on: fix(txpool): request a blob tx again after another copy failed its sidecar or nonce checks](https://github.com/NethermindEth/nethermind/pull/16137#pullrequestreview-5978908463) - 2026-11-19
* [Pull Request] [fix(config, init): follow-ups to the config and init fixes](https://github.com/NethermindEth/nethermind/pull/16151) - 2026-11-19
* [Pull Request] [fix(snapshot): keep a database the snapshot did not write and keep linked database directories](https://github.com/NethermindEth/nethermind/pull/16152) - 2026-11-19
* [Review] [Review on: fix(snapshot): keep a database the snapshot did not write and keep linked database directories](https://github.com/NethermindEth/nethermind/pull/16152#pullrequestreview-5984251202) - 2026-11-19
* [Review] [Review on: perf(consensus): lock-free GasValidationResultSlot](https://github.com/NethermindEth/nethermind/pull/16092#pullrequestreview-5978630619) - 2026-11-19
* [Pull Request] [fix(merge): forward GenesisStateUnavailable in spec wrappers and fix beacon sync and payload Trace lines](https://github.com/NethermindEth/nethermind/pull/16150) - 2026-11-19
* [Review] [Review on: build: enable CA2016 analyzer](https://github.com/NethermindEth/nethermind/pull/16122#pullrequestreview-5983373284) - 2026-11-19
* [Review] [Review on: fix(sync): reject block bodies replies with more bodies than requested before decoding](https://github.com/NethermindEth/nethermind/pull/16136#pullrequestreview-5978705219) - 2026-11-19
* [Review] [Review on: perf(prewarm): cap the effects a hand-off footprint records per transaction](https://github.com/NethermindEth/nethermind/pull/16134#pullrequestreview-5978531819) - 2026-11-19
* [Review] [Review on: perf(prewarm): bound the gas the mempool pre-warmer executes per pass and per session](https://github.com/NethermindEth/nethermind/pull/16131#pullrequestreview-5979143536) - 2026-11-19
* [Review] [Review on: fix(debug): native tracerConfig and timeout errors on traceCall, InBlockByHash and BadBlock](https://github.com/NethermindEth/nethermind/pull/16016#pullrequestreview-5979265270) - 2026-11-19
* [Review] [Review on: ci(zkevm): test the guests on invalid tests-zkevm blocks nightly and before releases](https://github.com/NethermindEth/nethermind/pull/16109#pullrequestreview-5978976738) - 2026-11-19
* [Review] [Review on: fix(sync): resume header sync at the pivot and reject an unexpected first header](https://github.com/NethermindEth/nethermind/pull/16112#pullrequestreview-5973852779) - 2026-11-19
* [Review] [Review on: fix(runner): exit 143 on SIGTERM and fix shutdown edge cases](https://github.com/NethermindEth/nethermind/pull/16113#pullrequestreview-5975310179) - 2026-11-19
* [Review] [Review on: fix(state): persist a flat base snapshot wider than CompactSize](https://github.com/NethermindEth/nethermind/pull/16132#pullrequestreview-5977857821) - 2026-11-19
* [Commit] [ci(hive): fail the job when the client launch test fails (#16073)](https://github.com/NethermindEth/nethermind/commit/7dc14c239d9e135f8fead27f53a72744a34196ac) - 2026-11-19
* [Commit] [fix(trie): uncount a cached persisted node when a committed node replaces it (#16111)](https://github.com/NethermindEth/nethermind/commit/8110bde39127ca431f330e0a0e6452834a04f32b) - 2026-11-19
* [Commit] [fix(config, init): config parsing, plugin order and init step defects (#16128)](https://github.com/NethermindEth/nethermind/commit/b856d730d68de10b6f9e8ea556abc91ff9654edf) - 2026-11-19
* [Commit] [fix(sync): pooled list disposal and pre-merge peer choice (#16088)](https://github.com/NethermindEth/nethermind/commit/cb0b2f847806986558e0f0c45ba84c859ca4c0ee) - 2026-11-19
* [Commit] [fix(rpc): trace_call with reward types, relay client retries, receipts span leak (#16070)](https://github.com/NethermindEth/nethermind/commit/59e4a6ba88d0d6e5858a69672f1720ce6d91ab69) - 2026-11-19
* [Commit] [fix(keystore): write only the KDF the key was derived with (#16066)](https://github.com/NethermindEth/nethermind/commit/3c8c357b6bdf9566d6fe5827fdb63dda4cf4a21f) - 2026-11-19
* [Commit] [test(merge): make Engine API tests test what they name (#16098)](https://github.com/NethermindEth/nethermind/commit/a317ad005865603dbc5789bd0f11fad521eb568a) - 2026-11-19
* [Commit] [fix(sync): keep a peer whose head request faults with a timeout, plus small sync fixes (#16072)](https://github.com/NethermindEth/nethermind/commit/22f6711374095a36c1fd33e2e7d040630847fb56) - 2026-11-19
* [Commit] [fix(rpc): gas price cache race, signature input errors, subscription and node info fixes (#16069)](https://github.com/NethermindEth/nethermind/commit/0f81a91d779cc3923da8567bd159252ce81ca98e) - 2026-11-19
* [Commit] [fix(txpool): stop SortedPool.RemoveLast from spinning when no worst value is left (#16067)](https://github.com/NethermindEth/nethermind/commit/b71f2c5a798718b04e81c618e1d11d7ed4743658) - 2026-11-19
* [Review] [Review on: perf(zkevm): read and write a slot through the BAL state's slot store on SSTORE](https://github.com/NethermindEth/nethermind/pull/16199#pullrequestreview-5995509454) - 2026-11-20
* [Review] [Review on: fix(tracing): report the struct-log refund before the step and stop the state gas gasCost overflow](https://github.com/NethermindEth/nethermind/pull/16175#pullrequestreview-5994047042) - 2026-11-20
* [Review] [Review on: perf(bal): resolve a repeated storage write's slot without the index](https://github.com/NethermindEth/nethermind/pull/16198#pullrequestreview-5995420872) - 2026-11-20
* [Review] [Review on: fix(network): accept an incoming peer only after its Hello](https://github.com/NethermindEth/nethermind/pull/16173#pullrequestreview-5993725460) - 2026-11-20
* [Review] [Review on: perf(evm): skip a frame's zero credit under EIP-7928 too](https://github.com/NethermindEth/nethermind/pull/16160#pullrequestreview-5992370744) - 2026-11-20
* [Review] [Review on: fix(sync): reset the beacon pivot on forkchoice restart](https://github.com/NethermindEth/nethermind/pull/16158#pullrequestreview-5992358357) - 2026-11-20
* [Review] [Review on: fix(metrics): scope block transaction timing](https://github.com/NethermindEth/nethermind/pull/16172#pullrequestreview-5993233363) - 2026-11-20
* [Review] [Review on: fix(sync): forget nodes found saved when healing moves to a new root](https://github.com/NethermindEth/nethermind/pull/16127#pullrequestreview-5992378071) - 2026-11-20
* [Pull Request] [fix: AnyTopicsFilter on stored logs, BlockModel.ToBlock fee fields, snap result log trim and session event node](https://github.com/NethermindEth/nethermind/pull/16219) - 2026-11-20
* [Review] [Review on: fix: AnyTopicsFilter on stored logs, BlockModel.ToBlock fee fields, snap result log trim and session event node](https://github.com/NethermindEth/nethermind/pull/16219#pullrequestreview-5996633421) - 2026-11-20
* [Pull Request] [perf(rpc): share concurrent gas price scans for the same head](https://github.com/NethermindEth/nethermind/pull/16208) - 2026-11-20
* [Review] [Review on: fix(config, init): follow-ups to the config and init fixes](https://github.com/NethermindEth/nethermind/pull/16151#pullrequestreview-5988904031) - 2026-11-20
* [Review] [Review on: perf(zkevm): take the empty-input digest for an empty KECCAK256 range inside memory](https://github.com/NethermindEth/nethermind/pull/16197#pullrequestreview-5994930764) - 2026-11-20
* [Review] [Review on: build(bootnode): use the chiseled ASP.NET runtime image](https://github.com/NethermindEth/nethermind/pull/16171#pullrequestreview-5993021271) - 2026-11-20
* [Pull Request] [fix(consensus): derive ExcessBlobGas for dev-produced blocks](https://github.com/NethermindEth/nethermind/pull/16202) - 2026-11-20
* [Issue] [Trie store: a node created by FindCachedOrUnknown can be counted twice when two threads race](https://github.com/NethermindEth/nethermind/issues/16170) - 2026-11-20
* [Issue] [Trie store: dirty memory reads low after a commit-buffer flush, so the dirty prune starts late](https://github.com/NethermindEth/nethermind/issues/16169) - 2026-11-20
* [Commit] [fix(keystore): derive scrypt keys on one thread and bound their resources (#16154)](https://github.com/NethermindEth/nethermind/commit/624493633838c4047026b6866699d2ad72e2314c) - 2026-11-20
* [Commit] [fix(init): stop at start-up when a native precompile library cannot be loaded (#16146)](https://github.com/NethermindEth/nethermind/commit/e325c745a6a185218bb62a42121d37e6937d5781) - 2026-11-20
* [Commit] [fix(runner): exit 143 on SIGTERM and fix shutdown edge cases (#16113)](https://github.com/NethermindEth/nethermind/commit/34711bbb3257b26aa62c6fd3eb3d9aee4086364c) - 2026-11-20
* [Commit] [fix(sync): resume header sync at the pivot and reject an unexpected first header (#16112)](https://github.com/NethermindEth/nethermind/commit/d7d994421994aa469bee0134efd5a3aa4a9c24dc) - 2026-11-20
* [Commit] [fix(consensus): dev block withdrawals, Ethash cache and sealer, dev wallet, Hive runner (#16129)](https://github.com/NethermindEth/nethermind/commit/6912ac355305b32180d22957a87cfbbaaf6c9c07) - 2026-11-20
* [Review] [Review on: fix(optimism): check blob sidecars against the batcher transaction's versioned hashes](https://github.com/NethermindEth/nethermind/pull/16266#pullrequestreview-6023897581) - 2026-11-23
* [Review] [Review on: fix(rpc): keep chain receipts in proofs](https://github.com/NethermindEth/nethermind/pull/16262#pullrequestreview-6022308195) - 2026-11-23
* [Review] [Review on: fix(state): match flat reads to the persisted state](https://github.com/NethermindEth/nethermind/pull/16252#pullrequestreview-6022708306) - 2026-11-23
* [Pull Request] [fix(evm): end the node when a precompile's native library cannot be used](https://github.com/NethermindEth/nethermind/pull/16297) - 2026-11-23
* [Review] [Review on: fix(evm): end the node when a precompile's native library cannot be used](https://github.com/NethermindEth/nethermind/pull/16297#pullrequestreview-6027552631) - 2026-11-23
* [Pull Request] [fix(sync): do not hint the Ethash cache for post-merge headers](https://github.com/NethermindEth/nethermind/pull/16296) - 2026-11-23
* [Review] [Review on: fix(rpc): poll logs from canonical blocks](https://github.com/NethermindEth/nethermind/pull/16260#pullrequestreview-6020514133) - 2026-11-23
* [Review] [Review on: perf(evm): credit a value-less precompile call only to an existing empty account](https://github.com/NethermindEth/nethermind/pull/16238#pullrequestreview-6020661981) - 2026-11-23
* [Review] [Review on: fix(sync): flush block bodies before saving old bodies progress](https://github.com/NethermindEth/nethermind/pull/16284#pullrequestreview-6020466534) - 2026-11-23
* [Review] [Review on: fix(optimism): use the L1 blob fee update fraction in force at the L1 origin](https://github.com/NethermindEth/nethermind/pull/16267#pullrequestreview-6025432647) - 2026-11-23
* [Review] [Review on: fix(focil): offer skipped inclusion list transactions again at the end of the block](https://github.com/NethermindEth/nethermind/pull/16263#pullrequestreview-6023907233) - 2026-11-23
* [Review] [Review on: fix(optimism): execute deposits marked as system transactions with the deposit rules](https://github.com/NethermindEth/nethermind/pull/16268#pullrequestreview-6024890194) - 2026-11-23
* [Review] [Review on: Set a minimum capacity for recent connection history](https://github.com/NethermindEth/nethermind/pull/16250#pullrequestreview-6019393680) - 2026-11-23
* [Review] [Review on: test(eest): run blockchain_tests_engine_x fixtures per pre-allocation group](https://github.com/NethermindEth/nethermind/pull/16223#pullrequestreview-6020421568) - 2026-11-23
* [Review] [Review on: fix(era): check that an era file's start block matches its epoch](https://github.com/NethermindEth/nethermind/pull/16270#pullrequestreview-6025445388) - 2026-11-23
* [Review] [Review on: test(eest): run blockchain_tests_engine_reorg fixtures natively](https://github.com/NethermindEth/nethermind/pull/16210#pullrequestreview-6020402940) - 2026-11-23
* [Commit] [fix(consensus): derive ExcessBlobGas for dev-produced blocks (#16202)](https://github.com/NethermindEth/nethermind/commit/f7bdf0711caad3b2c18de359e1ce7a5611c6c5cd) - 2026-11-23
* [Commit] [perf(rpc): queue admin peer events without a closure per p2p message (#16182)](https://github.com/NethermindEth/nethermind/commit/026b00fb4c48ceb3683c7734e8a072c8c66ccbe8) - 2026-11-23
* [Commit] [fix(merge): forward GenesisStateUnavailable in spec wrappers and fix beacon sync and payload Trace lines (#16150)](https://github.com/NethermindEth/nethermind/commit/2d8b55c4f14698f685471c646398be6f64ab9faf) - 2026-11-23
* [Review] [Review on: fix(optimism): use the L1 blob fee update fraction in force at the L1 origin](https://github.com/NethermindEth/nethermind/pull/16267#pullrequestreview-6037032972) - 2026-11-24
* [Pull Request] [fix(keystore): bound pbkdf2 work when reading a key file](https://github.com/NethermindEth/nethermind/pull/16312) - 2026-11-24
* [Commit] [fix: match stored log topics, copy block fee fields and trim the snap result log under lock (#16219)](https://github.com/NethermindEth/nethermind/commit/bdf234fa71d46368b5ce65b466be6f2b4ba3feed) - 2026-11-24
* [Commit] [perf(rpc): share concurrent gas price scans for the same head (#16208)](https://github.com/NethermindEth/nethermind/commit/24d6bfa3a85f3a9ae45940aa053c42e661ed0d67) - 2026-11-24
* [Commit] [fix(config, init): follow-ups to the config and init fixes (#16151)](https://github.com/NethermindEth/nethermind/commit/8496289e87a7426416102a9597668c7c6dfc5893) - 2026-11-24
* [Pull Request] [fix(sync): delete the storage trie nodes when flat healing empties a storage](https://github.com/NethermindEth/nethermind/pull/16408) - 2026-11-25
* [Review] [Review on: fix(merge): return null blockAccessList for V2 bodies without a stored access list](https://github.com/NethermindEth/nethermind/pull/16399#pullrequestreview-6059510704) - 2026-11-25
* [Review] [Review on: perf(light-client): reduce memory and metrics traffic](https://github.com/NethermindEth/nethermind/pull/16396#pullrequestreview-6055732953) - 2026-11-25
* [Review] [Review on: build(beacon): read fork template list from a build property](https://github.com/NethermindEth/nethermind/pull/16381#pullrequestreview-6054297040) - 2026-11-25
* [Review] [Review on: ci(hive): stop hung Hive runs with their results and tighten the result checks](https://github.com/NethermindEth/nethermind/pull/16215#pullrequestreview-6058396841) - 2026-11-25
* [Review] [Review on: fix(light-client): accept large HTTP batches for EVM calls](https://github.com/NethermindEth/nethermind/pull/16313#pullrequestreview-6054577721) - 2026-11-25
* [Review] [Review on: feat(evm): add settled-gas adjustment hook to transaction processor](https://github.com/NethermindEth/nethermind/pull/16410#pullrequestreview-6071976305) - 2026-11-26
* [Review] [Review on: test(network): keep the update loop from dialing the IN peer in the hello displacement test](https://github.com/NethermindEth/nethermind/pull/16420#pullrequestreview-6073823781) - 2026-11-26
* [Review] [Review on: fix(network): attribute wrong sparse blob cells after an ambiguous proof failure](https://github.com/NethermindEth/nethermind/pull/16385#pullrequestreview-6069949404) - 2026-11-26
* [Pull Request] [fix(flat): abort a persistence write batch whose body throws](https://github.com/NethermindEth/nethermind/pull/16419) - 2026-11-26
* [Review] [Review on: fix(flat): abort a persistence write batch whose body throws](https://github.com/NethermindEth/nethermind/pull/16419#pullrequestreview-6070423505) - 2026-11-26
* [Review] [Review on: fix(tracing): report Geth's precompile and code-deposit errors in callTracer frames](https://github.com/NethermindEth/nethermind/pull/16141#pullrequestreview-6070793013) - 2026-11-26
* [Pull Request] [fix(sync): bound header skips and node data lookups of peer requests](https://github.com/NethermindEth/nethermind/pull/16418) - 2026-11-26
* [Review] [Review on: fix(sync): bound header skips and node data lookups of peer requests](https://github.com/NethermindEth/nethermind/pull/16418#pullrequestreview-6074210165) - 2026-11-26
* [Review] [Review on: perf(txpool): let block production read the pool without waiting for a bucket update](https://github.com/NethermindEth/nethermind/pull/16407#pullrequestreview-6075730056) - 2026-11-26
* [Review] [Review on: refactor(init)!: register the block producer and runner in the container](https://github.com/NethermindEth/nethermind/pull/16363#pullrequestreview-6075750678) - 2026-11-26
* [Review] [Review on: perf(core): accelerate single and batched Keccak on ARM64](https://github.com/NethermindEth/nethermind/pull/16415#pullrequestreview-6071777226) - 2026-11-26
* [Commit] [fix(sync): do not hint the Ethash cache for post-merge headers (#16296)](https://github.com/NethermindEth/nethermind/commit/5c62bba1f7188381ca3f4157ac8c5f1c5d510895) - 2026-11-26
* [Commit] [fix(sync): delete the storage trie nodes when flat healing empties a storage (#16408)](https://github.com/NethermindEth/nethermind/commit/d60dd841f44252369de2b5d8e971829f8172b30d) - 2026-11-26
* [Commit] [fix(stateless): record the precompile account access in the cached code-info repository (#16382)](https://github.com/NethermindEth/nethermind/commit/4fa3f28be3ce2460396beda260ff17d848666867) - 2026-11-26
* [Commit] [fix(tracing): show the pushed CREATE2 salt to JavaScript tracers (#16383)](https://github.com/NethermindEth/nethermind/commit/8dd4322d7345780a614e70d1bb13a7288a20e689) - 2026-11-26
* [Commit] [fix(evm): end the node when a precompile's native library cannot be used (#16297)](https://github.com/NethermindEth/nethermind/commit/f7644b2a00a966499f05e32a3a3ff6ca50feca59) - 2026-11-26
* [Review] [Review on: fix(beacon): size the libp2p pubsub send and receive limits for max-size gossip](https://github.com/NethermindEth/nethermind/pull/16422#pullrequestreview-6086815627) - 2026-11-27
* [Review] [Review on: fix(docgen): generate database-size tabs only for JSON reports](https://github.com/NethermindEth/nethermind/pull/16437#pullrequestreview-6085616257) - 2026-11-27
* [Review] [Review on: fix(snapshot)!: preserve existing databases and require manual recovery after interrupted extraction](https://github.com/NethermindEth/nethermind/pull/16152#pullrequestreview-6087442251) - 2026-11-27
* [Review] [Review on: fix(ci): reject version bumps without a declared prefix](https://github.com/NethermindEth/nethermind/pull/16439#pullrequestreview-6085638676) - 2026-11-27
* [Review] [Review on: feat(specs): schedule Hoodi Amsterdam fork](https://github.com/NethermindEth/nethermind/pull/16447#pullrequestreview-6085578550) - 2026-11-27
* [Review] [Review on: perf(trie): parallelize bulk set on branch levels with missing children](https://github.com/NethermindEth/nethermind/pull/16454#pullrequestreview-6089125641) - 2026-11-27
* [Pull Request] [fix(sync): apply the newPayload encoding checks to block access lists from peers](https://github.com/NethermindEth/nethermind/pull/16451) - 2026-11-27
* [Pull Request] [test(sync): verify flat healing across moving pivots and both layouts](https://github.com/NethermindEth/nethermind/pull/16450) - 2026-11-27
* [Review] [Review on: test(sync): verify flat healing across moving pivots and both layouts](https://github.com/NethermindEth/nethermind/pull/16450#pullrequestreview-6086836696) - 2026-11-27
* [Review] [Review on: refactor(beacon): share a thread-safe committee cache singleton](https://github.com/NethermindEth/nethermind/pull/16452#pullrequestreview-6088942450) - 2026-11-27
* [Commit] [fix(sync): apply the newPayload encoding checks to block access lists from peers (#16451)](https://github.com/NethermindEth/nethermind/commit/19cd50529577dff8a7a07ef9e955bd88c9ee335b) - 2026-11-27
* [Commit] [test(sync): verify flat healing across moving pivots and both layouts (#16450)](https://github.com/NethermindEth/nethermind/commit/fd5a696e6f5fd4d926259201bfc1b3847aa3fef4) - 2026-11-27
* [Commit] [ci(hive): stop hung Hive runs with their results and tighten the result checks (#16215)](https://github.com/NethermindEth/nethermind/commit/9f7193e51602998742c2dae5bdea6dfc464cfd1e) - 2026-11-27
* [Commit] [fix(sync): bound header skips and node data lookups of peer requests (#16418)](https://github.com/NethermindEth/nethermind/commit/d740e1280a08f5d42c3e1b19058e7ee9764079f8) - 2026-11-27
* [Commit] [fix(flat): abort a persistence write batch whose body throws (#16419)](https://github.com/NethermindEth/nethermind/commit/f9c4d31dfbd7be9d2997c5110744b254a535d6b9) - 2026-11-27
* [Commit] [fix(network): attribute wrong sparse blob cells after an ambiguous proof failure (#16385)](https://github.com/NethermindEth/nethermind/commit/b4987d2392852842037e51d0c5ffd80256793a85) - 2026-11-27
* [Review] [Review on: perf(blockchain): track highest canonical level and batch stale marker sweeps](https://github.com/NethermindEth/nethermind/pull/16530#pullrequestreview-6127566750) - 2026-12-01
* [Review] [Review on: fix: stabilize A_session_closed_during_identify_is_not_an_identify_timeout](https://github.com/NethermindEth/nethermind/pull/16525#pullrequestreview-6131858691) - 2026-12-01
* [Review] [Review on: fix(evm): guard null resolved signer in FrameTxSignatureValidator.P256ShapeError](https://github.com/NethermindEth/nethermind/pull/16548#pullrequestreview-6131842429) - 2026-12-01
* [Pull Request] [fix(merge): gate engine_getBlobsV2/V3/V4 on reported head lag during beacon control](https://github.com/NethermindEth/nethermind/pull/16547) - 2026-12-01
* [Review] [Review on: fix(rpc): report block filter hashes when blocks become canonical](https://github.com/NethermindEth/nethermind/pull/16508#pullrequestreview-6116755758) - 2026-11-30
* [Review] [Review on: perf(consensus): let block processing claim unclaimed senders instead of recovering a held one](https://github.com/NethermindEth/nethermind/pull/16520#pullrequestreview-6118886570) - 2026-11-30
* [Pull Request] [fix(optimism): charge no rollup fees to eth_call, debug_traceCall, eth_simulateV1 and trace_call](https://github.com/NethermindEth/nethermind/pull/16546) - 2026-12-01
* [Review] [Review on: fix(optimism): charge no rollup fees to eth_call, debug_traceCall, eth_simulateV1 and trace_call](https://github.com/NethermindEth/nethermind/pull/16546#pullrequestreview-6128173810) - 2026-12-01
* [Review] [Review on: perf(prewarm): replace per-tx TryClaimLate scans with single-worker wave regrouping](https://github.com/NethermindEth/nethermind/pull/16529#pullrequestreview-6121064327) - 2026-11-30
* [Review] [Review on: fix(rpc): return the next block's blob base fee from eth_blobBaseFee](https://github.com/NethermindEth/nethermind/pull/16507#pullrequestreview-6116764753) - 2026-11-30
* [Review] [Review on: test(light-client): stop the checkpoint timeout racing the console-signal test](https://github.com/NethermindEth/nethermind/pull/16517#pullrequestreview-6116744468) - 2026-11-30
* [Review] [Review on: perf(rpc): prove stored receipts without block replay and stream indexed trie proofs](https://github.com/NethermindEth/nethermind/pull/16543#pullrequestreview-6128580344) - 2026-12-01
* [Commit] [fix(optimism): charge no rollup fees to eth_call, debug_traceCall, eth_simulateV1 and trace_call (#16546)](https://github.com/NethermindEth/nethermind/commit/71f6f240f5ee7bea5b9b65aa0895fd5eb47bd9dc) - 2026-12-01
* [Commit] [fix(merge): align the engine_getBlobsV4 sync gate with V2 and V3 (#16519)](https://github.com/NethermindEth/nethermind/commit/5749235655b20d8908cca2b0a51a13862f09bd3b) - 2026-12-01
* [Review] [Review on: perf(producer): build payload improvements incrementally](https://github.com/NethermindEth/nethermind/pull/16586#pullrequestreview-6157596329) - 2026-12-02
* [Review] [Review on: perf(bal): key, sort and size the generated access list without interface calls](https://github.com/NethermindEth/nethermind/pull/16590#pullrequestreview-6157587292) - 2026-12-02
* [Pull Request] [fix(rpc): apply precompile state overrides on EIP-7928 blocks in debug and trace calls](https://github.com/NethermindEth/nethermind/pull/16600) - 2026-12-02
* [Review] [Review on: fix(sync): use the local total difficulty for a peer head that is already known](https://github.com/NethermindEth/nethermind/pull/16594#pullrequestreview-6157579229) - 2026-12-02
* [Review] [Review on: refactor(state): share StorageSlotKey with the storage provider's slot maps](https://github.com/NethermindEth/nethermind/pull/16593#pullrequestreview-6157571224) - 2026-12-02
* [Review] [Review on: perf(zkvm): copy DUP words with one ZisK DMA memcpy](https://github.com/NethermindEth/nethermind/pull/16591#pullrequestreview-6157561495) - 2026-12-02
* [Review] [Review on: feat(network): make sockets the default RLPx transport](https://github.com/NethermindEth/nethermind/pull/16587#pullrequestreview-6155012974) - 2026-12-02
* [Review] [Review on: perf(snap): size served access list batches by the largest list and read repeated hashes once](https://github.com/NethermindEth/nethermind/pull/16595#pullrequestreview-6155996146) - 2026-12-02
* [Review] [Review on: perf(zisk): raise the inliner's profitability multiplier to 6](https://github.com/NethermindEth/nethermind/pull/16592#pullrequestreview-6155018851) - 2026-12-02
* [Review] [Review on: perf(tracing): seed indexed calls and storage ranges from transaction prefixes](https://github.com/NethermindEth/nethermind/pull/16573#pullrequestreview-6151823878) - 2026-12-02
* [Review] [Review on: perf(txpool): reuse sender snapshots and cache RPC status counts](https://github.com/NethermindEth/nethermind/pull/16569#pullrequestreview-6153781574) - 2026-12-02
* [Review] [Review on: feat(config): add archive snapshot to mainnet and gnosis presets (opt-in)](https://github.com/NethermindEth/nethermind/pull/16566#pullrequestreview-6152166888) - 2026-12-02
* [Review] [Review on: fix(trie): count dirty memory when flushing the commit buffer](https://github.com/NethermindEth/nethermind/pull/16550#pullrequestreview-6138817231) - 2026-12-01
* [Review] [Review on: perf(zkevm): charge context pushes, SELFBALANCE and comparison results untested](https://github.com/NethermindEth/nethermind/pull/16585#pullrequestreview-6154289244) - 2026-12-02
* [Review] [Review on: perf(bal): find a written slot's record through a hint kept per guest slot](https://github.com/NethermindEth/nethermind/pull/16582#pullrequestreview-6154089156) - 2026-12-02
* [Review] [Review on: perf(zkevm): push CALLER, ADDRESS and COINBASE from kept limbs](https://github.com/NethermindEth/nethermind/pull/16559#pullrequestreview-6147283289) - 2026-12-02
* [Pull Request] [fix(evm): cache frame P256 verification results only from the protocol verifier](https://github.com/NethermindEth/nethermind/pull/16575) - 2026-12-02
* [Review] [Review on: fix(evm): cache frame P256 verification results only from the protocol verifier](https://github.com/NethermindEth/nethermind/pull/16575#pullrequestreview-6149813500) - 2026-12-02
* [Review] [Review on: fix(flat): do not advise FlatInTrie when flat history is on](https://github.com/NethermindEth/nethermind/pull/16581#pullrequestreview-6151844015) - 2026-12-02
* [Review] [Review on: perf(bal): resolve the last two accounts of a slice without the map](https://github.com/NethermindEth/nethermind/pull/16564#pullrequestreview-6149796077) - 2026-12-02
* [Review] [Review on: perf(zkevm): run RIPEMD-160 calls in the caller](https://github.com/NethermindEth/nethermind/pull/16563#pullrequestreview-6149753673) - 2026-12-02
* [Review] [Review on: perf(zkevm): run DELEGATECALL and CALLCODE to a precompile in the caller](https://github.com/NethermindEth/nethermind/pull/16558#pullrequestreview-6147372226) - 2026-12-02
* [Review] [Review on: fix(rpc): reject unknown and case-duplicate block override keys](https://github.com/NethermindEth/nethermind/pull/16549#pullrequestreview-6138838519) - 2026-12-01
* [Review] [Review on: perf(zkevm): skip the entry gas sign test before an untraced checked body](https://github.com/NethermindEth/nethermind/pull/16557#pullrequestreview-6148689833) - 2026-12-02
* [Commit] [fix(evm): cache frame P256 verification results only from the protocol verifier (#16575)](https://github.com/NethermindEth/nethermind/commit/2ff7d0269add8e4ffddeb0875d3cc8b77ec69673) - 2026-12-02
* [Review] [Review on: refactor(zkevm): move the OpenVM guest to develop-v2.x.0 and drop the MULMOD division hint](https://github.com/NethermindEth/nethermind/pull/16598#pullrequestreview-6165766852) - 2026-12-03
* [Review] [Review on: perf(zkevm): compute EXP on the bigint multiplication in the OpenVM guest](https://github.com/NethermindEth/nethermind/pull/16622#pullrequestreview-6169610131) - 2026-12-03
* [Review] [Review on: perf(zkevm): compute EXP on arith256 in the ZisK guest](https://github.com/NethermindEth/nethermind/pull/16613#pullrequestreview-6168496187) - 2026-12-03
* [Commit] [fix(txpool): do not cache an account read that overlaps an eviction (#16611)](https://github.com/NethermindEth/nethermind/commit/f7db1cbf01a6409014a946671f5472b4018421a7) - 2026-12-03
* [Commit] [fix(rpc): apply precompile state overrides on EIP-7928 blocks in debug and trace calls (#16600)](https://github.com/NethermindEth/nethermind/commit/4f5cddbe11b91534063dba9f5bf053d4821336eb) - 2026-12-03
* [Review] [Review on: perf(evm): reduce storage lookups for SLOAD and SSTORE](https://github.com/NethermindEth/nethermind/pull/16634#pullrequestreview-6187154642) - 2026-12-04
* [Review] [Review on: fix(auth): handle JWT timestamp edge cases in the HS256 fast path](https://github.com/NethermindEth/nethermind/pull/16628#pullrequestreview-6185981213) - 2026-12-04
* [Review] [Review on: perf(bal): encode an account that was only touched without sizing or sorting its lists](https://github.com/NethermindEth/nethermind/pull/16621#pullrequestreview-6171180513) - 2026-12-03
* [Review] [Review on: fix(tracing): decode callTracer revert reasons from the revert data](https://github.com/NethermindEth/nethermind/pull/16638#pullrequestreview-6186388069) - 2026-12-04
* [Pull Request] [fix(rpc): resolve an overridden precompile without recording an account access](https://github.com/NethermindEth/nethermind/pull/16637) - 2026-12-04
* [Review] [Review on: fix(evm): saturate the pre-EIP-2565 MODEXP price instead of wrapping](https://github.com/NethermindEth/nethermind/pull/16471#pullrequestreview-6187862082) - 2026-12-04
* [Review] [Review on: fix(healthchecks): prevent startup disk threshold from falling below shutdown threshold](https://github.com/NethermindEth/nethermind/pull/16475#pullrequestreview-6187860664) - 2026-12-04
* [Review] [Review on: fix(txpool): size the sidecar rejection markers like the current block cache](https://github.com/NethermindEth/nethermind/pull/16639#pullrequestreview-6187605268) - 2026-12-04
* [Review] [Review on: feat(rpc): opt-in compressed HTTP request bodies and response compression for trusted clients](https://github.com/NethermindEth/nethermind/pull/16629#pullrequestreview-6186363104) - 2026-12-04
* [Review] [Review on: perf(zkevm): compute EXP on the bigint delegation in the Airbender guest](https://github.com/NethermindEth/nethermind/pull/16620#pullrequestreview-6187341253) - 2026-12-04
* [Review] [Review on: fix: stabilize DefaultListener_FallsBackToIpv4WhenWidenedBindFails](https://github.com/NethermindEth/nethermind/pull/16635#pullrequestreview-6185534872) - 2026-12-04
* [Review] [Review on: fix(rule-bot): let headless Claude actually edit, and fail loud when it doesn't](https://github.com/NethermindEth/nethermind/pull/16643#pullrequestreview-6189863101) - 2026-12-04
* [Review] [Review on: perf(evm): add an untraced fast path for MCOPY](https://github.com/NethermindEth/nethermind/pull/16641#pullrequestreview-6190163995) - 2026-12-04
* [Review] [Review on: test(txpool): run the blocked receipt on a dedicated thread in the dispose test](https://github.com/NethermindEth/nethermind/pull/16642#pullrequestreview-6190452590) - 2026-12-04
* [Review] [Review on: fix: stabilize EndpointCheck_ShouldAdmitValidatedNode_WhenBucketPromotesUnvalidatedReplacement](https://github.com/NethermindEth/nethermind/pull/16645#pullrequestreview-6190626760) - 2026-12-04
* [Review] [Review on: ci(rpc): restore rpc-comparison nodes from a snapshot when one applies](https://github.com/NethermindEth/nethermind/pull/16650#pullrequestreview-6192348725) - 2026-12-04
* [Review] [Review on: ci(release): publish the light client image with each Nethermind release](https://github.com/NethermindEth/nethermind/pull/16644#pullrequestreview-6190296727) - 2026-12-04
* [Review] [Review on: perf(bal): encode an account that was only touched without sizing or sorting its lists](https://github.com/NethermindEth/nethermind/pull/16621#pullrequestreview-6187344568) - 2026-12-04
* [Commit] [fix(rpc): resolve an overridden precompile without recording an account access (#16637)](https://github.com/NethermindEth/nethermind/commit/cee21f525b448299745b70164614be443200c615) - 2026-12-04
* [Review] [Review on: perf(network): reject p2p messages by id and size before decompressing](https://github.com/NethermindEth/nethermind/pull/16747#pullrequestreview-6237329494) - 2026-12-08
* [Review] [Review on: Route the genesis bogotaTime label to the bogota-devnet fork](https://github.com/NethermindEth/nethermind/pull/16730#pullrequestreview-6224604210) - 2026-12-07
* [Review] [Review on: fix(core): compute EIP-1559 fee delta without wrapping the product](https://github.com/NethermindEth/nethermind/pull/16693#pullrequestreview-6223521509) - 2026-12-07
* [Review] [Review on: perf(zkevm): compress both SSZ Merkle blocks in one native call](https://github.com/NethermindEth/nethermind/pull/16725#pullrequestreview-6237106647) - 2026-12-08
* [Review] [Review on: perf(sp1): hash each SSZ Merkle pair in one native call](https://github.com/NethermindEth/nethermind/pull/16729#pullrequestreview-6223311547) - 2026-12-07
* [Review] [Review on: perf(trie): reduce indexed leaf and ZisK child hash work](https://github.com/NethermindEth/nethermind/pull/16709#pullrequestreview-6221060541) - 2026-12-07
* [Review] [Review on: perf(state): precompute low storage slot keys in zkVM guests](https://github.com/NethermindEth/nethermind/pull/16717#pullrequestreview-6224525427) - 2026-12-07
* [Review] [Review on: perf(trie): patch same-width branch children in place in the guest](https://github.com/NethermindEth/nethermind/pull/16740#pullrequestreview-6225348826) - 2026-12-07
* [Review] [Review on: perf(zkevm): write the trie node hash straight into its Hash256](https://github.com/NethermindEth/nethermind/pull/16738#pullrequestreview-6226093919) - 2026-12-07
* [Review] [Review on: fix(rpc): report eth_simulateV1 gasLimit above long max as -38026](https://github.com/NethermindEth/nethermind/pull/16694#pullrequestreview-6223301398) - 2026-12-07
* [Review] [Review on: fix(rpc): reject eth_simulateV1 default time that overflows uint64](https://github.com/NethermindEth/nethermind/pull/16692#pullrequestreview-6224553895) - 2026-12-07
* [Review] [Review on: fix(core): count the first skipped block correctly in ProgressLogger](https://github.com/NethermindEth/nethermind/pull/16696#pullrequestreview-6224569192) - 2026-12-07
* [Review] [Review on: refactor(network): merge protocol handler RegisterWith into Init](https://github.com/NethermindEth/nethermind/pull/16705#pullrequestreview-6220090704) - 2026-12-07
* [Review] [Review on: refactor(network): remove dead virtual members from protocol handlers](https://github.com/NethermindEth/nethermind/pull/16704#pullrequestreview-6218707256) - 2026-12-07
* [Review] [Review on: perf(zkevm): collapse constant-cost additive gas loops](https://github.com/NethermindEth/nethermind/pull/16708#pullrequestreview-6221013224) - 2026-12-07
* [Review] [Review on: fix(sync): reject committed blocks with invalid wide legacy signatures](https://github.com/NethermindEth/nethermind/pull/16781#pullrequestreview-6257169342) - 2026-12-09
* [Pull Request] [perf(evm): remove the EXP power-of-two path and count exponent bytes from the limbs](https://github.com/NethermindEth/nethermind/pull/16766) - 2026-12-08
* [Review] [Review on: feat(rpc): add a hook for millisecond block timestamps](https://github.com/NethermindEth/nethermind/pull/16749#pullrequestreview-6239245148) - 2026-12-08
* [Review] [Review on: perf(txpool): warm the best blob transactions after each head](https://github.com/NethermindEth/nethermind/pull/16770#pullrequestreview-6257183995) - 2026-12-09
* [Review] [Review on: fix(snap): keep the repeat-offender guard when several peers fail in turn](https://github.com/NethermindEth/nethermind/pull/16761#pullrequestreview-6244072583) - 2026-12-08
* [Commit] [perf(evm): remove the EXP power-of-two path and count exponent bytes from the limbs (#16766)](https://github.com/NethermindEth/nethermind/commit/1d7075bbc65cb4024be5ffa09d89a2d938d38f0a) - 2026-12-09
* [Review] [Review on: fix(kute): release progress semaphore only after successful acquisition](https://github.com/NethermindEth/nethermind/pull/16808#pullrequestreview-6279823197) - 2026-12-10
* [Review] [Review on: chore(deps): update Snappier to 1.3.3](https://github.com/NethermindEth/nethermind/pull/16782#pullrequestreview-6266433980) - 2026-12-09
* [Review] [Review on: fix(beaconchain): own discv5 resources before publishing pending attnets](https://github.com/NethermindEth/nethermind/pull/16815#pullrequestreview-6278748921) - 2026-12-10
* [Review] [Review on: feat(beaconchain): accept SSZ request bodies on the beacon API](https://github.com/NethermindEth/nethermind/pull/16816#pullrequestreview-6277039502) - 2026-12-10
* [Review] [Review on: feat(monitoring): expose thread pool metrics as detailed metrics](https://github.com/NethermindEth/nethermind/pull/16814#pullrequestreview-6276996053) - 2026-12-10
* [Review] [Review on: feat(rpc): let the call processor decorator opt into each call-family method](https://github.com/NethermindEth/nethermind/pull/16788#pullrequestreview-6276619928) - 2026-12-10
* [Review] [Review on: fix(rpc): reject a priority fee above the fee cap in eth_simulateV1 as geth does](https://github.com/NethermindEth/nethermind/pull/16787#pullrequestreview-6276590126) - 2026-12-10
* [Review] [Review on: fix(deps): pin Microsoft.Bcl.Cryptography to 11.0.1 (GHSA-jhxf-6qff-p2jg)](https://github.com/NethermindEth/nethermind/pull/16818#pullrequestreview-6276582665) - 2026-12-10
* [Review] [Review on: fix(erae): find receipts and total difficulty by entry type in the index](https://github.com/NethermindEth/nethermind/pull/16608#pullrequestreview-6275667457) - 2026-12-10
* [Review] [Review on: fix: resolve resources next to the executable when started through a link](https://github.com/NethermindEth/nethermind/pull/16811#pullrequestreview-6275761719) - 2026-12-10
* [Review] [Review on: feat(eip8483): sync #16667 into hegota-devnet-0](https://github.com/NethermindEth/nethermind/pull/16773#pullrequestreview-6260843930) - 2026-12-09
* [Review] [Review on: feat(evm): EIP-7851 code-controlled EOA delegation (SETSELFDELEGATE)](https://github.com/NethermindEth/nethermind/pull/12239#pullrequestreview-6287332166) - 2026-12-10
* [Review] [Review on: fix(rpc): unhook the client Closed handler when its subscriptions are removed](https://github.com/NethermindEth/nethermind/pull/16838#pullrequestreview-6297804604) - 2026-12-11
* [Review] [Review on: fix(specs): read unprefixed geth genesis alloc keys under strict hex format](https://github.com/NethermindEth/nethermind/pull/16819#pullrequestreview-6280797219) - 2026-12-10
* [Review] [Review on: fix(eip8141): ignore delegations at protocol verifiers on hegota-devnet-0](https://github.com/NethermindEth/nethermind/pull/16845#pullrequestreview-6296489078) - 2026-12-11
* [Review] [Review on: fix(db): forward Compact from FullPruningDb to the current DB](https://github.com/NethermindEth/nethermind/pull/16834#pullrequestreview-6295610402) - 2026-12-11
* [Review] [Review on: fix(history): persist the delete pointer found on the first load](https://github.com/NethermindEth/nethermind/pull/16840#pullrequestreview-6295848498) - 2026-12-11
* [Review] [Review on: fix(state): withdraw stale cached levels after a delete or update lands](https://github.com/NethermindEth/nethermind/pull/16848#pullrequestreview-6297798000) - 2026-12-11
* [Review] [Review on: docs(xdc): state V2-only scope upfront in the README](https://github.com/NethermindEth/nethermind/pull/16821#pullrequestreview-6283162292) - 2026-12-10
* [Review] [Review on: refactor(merge): remove dead terminal total difficulty check](https://github.com/NethermindEth/nethermind/pull/16846#pullrequestreview-6297435069) - 2026-12-11
* [Review] [Review on: feat(eip8483): sync #16667 up to 2934ea7ee into hegota-devnet-0](https://github.com/NethermindEth/nethermind/pull/16844#pullrequestreview-6297215083) - 2026-12-11
* [Pull Request] [feat(processing): add commit-time trie counters to the slow-block log](https://github.com/NethermindEth/nethermind/pull/16828) - 2026-12-10
* [Review] [Review on: feat(processing): add commit-time trie counters to the slow-block log](https://github.com/NethermindEth/nethermind/pull/16828#pullrequestreview-6295236153) - 2026-12-11
* [Pull Request] [test(tracing): pin seeded transaction traces on deleted, destroyed and deployed accounts](https://github.com/NethermindEth/nethermind/pull/16822) - 2026-12-10
* [Review] [Review on: test(tracing): pin seeded transaction traces on deleted, destroyed and deployed accounts](https://github.com/NethermindEth/nethermind/pull/16822#pullrequestreview-6281755456) - 2026-12-10
* [Review] [Review on: refactor(sync): remove the unread _barrierWhenStarted field](https://github.com/NethermindEth/nethermind/pull/16842#pullrequestreview-6295380638) - 2026-12-11
* [Review] [Review on: refactor(sync): remove the unused tickTime parameter of SyncReport](https://github.com/NethermindEth/nethermind/pull/16841#pullrequestreview-6295604478) - 2026-12-11
* [Review] [Review on: fix(sync): return no beacon pivot parent hash when there is no beacon pivot](https://github.com/NethermindEth/nethermind/pull/16837#pullrequestreview-6296217117) - 2026-12-11
* [Review] [Review on: fix(config): parse hex values at the width of the target type](https://github.com/NethermindEth/nethermind/pull/16835#pullrequestreview-6295241396) - 2026-12-11
* [Review] [Review on: fix(db): include RocksDB error message in fatal DB warnings](https://github.com/NethermindEth/nethermind/pull/16833#pullrequestreview-6296261360) - 2026-12-11
* [Review] [Review on: feat(rpc): raise the default JsonRpc.GasCap to 200M](https://github.com/NethermindEth/nethermind/pull/16827#pullrequestreview-6287355199) - 2026-12-10
* [Review] [Review on: fix(rpc): skip EIP-2935 write under a mismatched number override](https://github.com/NethermindEth/nethermind/pull/16791#pullrequestreview-6280958408) - 2026-12-10
* [Commit] [test(tracing): pin seeded transaction traces on deleted, destroyed and deployed accounts (#16822)](https://github.com/NethermindEth/nethermind/commit/c9fc6e4dbefd76abe2a8a321c4abfa023bac4cbf) - 2026-12-11
* [Review] [Review on: hegota-devnet-0: move the EIP-8483 validator registration predeploy to sys-asm fa4dbd6](https://github.com/NethermindEth/nethermind/pull/16850#pullrequestreview-6306016782) - 2026-12-11
* [Review] [Review on: fix(config): exclude the mining signer URL from configuration output](https://github.com/NethermindEth/nethermind/pull/16891#pullrequestreview-6329776180) - 2026-12-14
* [Review] [Review on: fix(jsonrpc): grow the request body buffer with the bytes received](https://github.com/NethermindEth/nethermind/pull/16880#pullrequestreview-6329763588) - 2026-12-14
* [Review] [Review on: fix(engine-api-proxy): record request data only after the execution client accepts it](https://github.com/NethermindEth/nethermind/pull/16879#pullrequestreview-6329748617) - 2026-12-14
* [Review] [Review on: fix(rpc): reject null withdrawals and null bundle transactions in simulate and traceCallMany](https://github.com/NethermindEth/nethermind/pull/16876#pullrequestreview-6329756949) - 2026-12-14
* [Review] [Review on: fix(tracing): bound the nesting depth of JS tracer results](https://github.com/NethermindEth/nethermind/pull/16875#pullrequestreview-6329769729) - 2026-12-14
* [Review] [Review on: fix(producers): keep blob knapsack fees in 256 bits](https://github.com/NethermindEth/nethermind/pull/16874#pullrequestreview-6329739900) - 2026-12-14
* [Pull Request] [fix(beaconchain): count attestation gossip under the canonical subnet topic name](https://github.com/NethermindEth/nethermind/pull/16969) - 2026-12-14
* [Review] [Review on: refactor(txpool)!: move Timestamp from Transaction to MempoolTransaction](https://github.com/NethermindEth/nethermind/pull/16962#pullrequestreview-6327952135) - 2026-12-14
* [Review] [Review on: perf(trie): batch short and long encoded leaves by padded length](https://github.com/NethermindEth/nethermind/pull/16964#pullrequestreview-6328994407) - 2026-12-14
* [Review] [Review on: refactor(sync): remove unused FixedTotalDifficultyStrategy](https://github.com/NethermindEth/nethermind/pull/16963#pullrequestreview-6328721793) - 2026-12-14
* [Review] [Review on: perf(merge): compute withdrawals while the transaction trie is running](https://github.com/NethermindEth/nethermind/pull/16947#pullrequestreview-6328823607) - 2026-12-14
* [Review] [Review on: perf(engine): prepare a served block access list for one import](https://github.com/NethermindEth/nethermind/pull/16953#pullrequestreview-6328746046) - 2026-12-14
* [Review] [Review on: perf(state): cache repeated reads of alternating mapping slots](https://github.com/NethermindEth/nethermind/pull/16943#pullrequestreview-6328188788) - 2026-12-14
* [Review] [Review on: perf(consensus): batch transaction hashing and sender recovery claims](https://github.com/NethermindEth/nethermind/pull/16952#pullrequestreview-6328139489) - 2026-12-14
* [Review] [Review on: perf(keccak): keep the AVX2 4-way state in an aligned stack buffer](https://github.com/NethermindEth/nethermind/pull/16868#pullrequestreview-6327750728) - 2026-12-14
* [Review] [Review on: perf(core): allocate frame fields only for transactions that use them](https://github.com/NethermindEth/nethermind/pull/16946#pullrequestreview-6327739771) - 2026-12-14
* [Review] [Review on: perf(precompiles): reuse per-thread GMP integers in MODEXP for small operands](https://github.com/NethermindEth/nethermind/pull/16869#pullrequestreview-6327257785) - 2026-12-14
* [Review] [Review on: fix(txpool): refuse the sidecar wrapper on a frame transaction without blobs](https://github.com/NethermindEth/nethermind/pull/16997#pullrequestreview-6357019394) - 2026-12-15
* [Review] [Review on: fix(tracing): limit collection sizes in JavaScript tracer built-ins](https://github.com/NethermindEth/nethermind/pull/16996#pullrequestreview-6357013990) - 2026-12-15
* [Review] [Review on: EIP-8141: price every encoded frame byte at the calldata floor](https://github.com/NethermindEth/nethermind/pull/16983#pullrequestreview-6347720492) - 2026-12-15
* [Review] [Review on: fix(rule-bot): exempt only .Test projects under tools/](https://github.com/NethermindEth/nethermind/pull/16986#pullrequestreview-6346683924) - 2026-12-15
* [Review] [Review on: fix(debug): validate mux children before malformed timeout](https://github.com/NethermindEth/nethermind/pull/16484#pullrequestreview-6351841774) - 2026-12-15
* [Review] [Review on: fix(bal): run blocks touching empty accounts with storage sequentially](https://github.com/NethermindEth/nethermind/pull/16981#pullrequestreview-6347590678) - 2026-12-15
* [Review] [Review on: fix: preserve Amsterdam Engine API compatibility in Bogota](https://github.com/NethermindEth/nethermind/pull/16861#pullrequestreview-6348864837) - 2026-12-15
* [Review] [Review on: test(beaconchain): fix the range sync tests not compiling on master](https://github.com/NethermindEth/nethermind/pull/16995#pullrequestreview-6354978505) - 2026-12-15
* [Review] [Review on: fix(evm): remove accounts left empty by each block-building transaction](https://github.com/NethermindEth/nethermind/pull/16979#pullrequestreview-6350512833) - 2026-12-15
* [Review] [Review on: fix(sync): fill a beacon header gap after an unclean shutdown](https://github.com/NethermindEth/nethermind/pull/16978#pullrequestreview-6349332122) - 2026-12-15
* [Review] [Review on: fix(merge): do not write a chain level when forkchoice looks up the head parent](https://github.com/NethermindEth/nethermind/pull/16994#pullrequestreview-6354954884) - 2026-12-15
* [Review] [Review on: fix(merge): reject an orphan payload numbered as genesis](https://github.com/NethermindEth/nethermind/pull/16872#pullrequestreview-6350404400) - 2026-12-15
* [Review] [Review on: fix(blockchain): do not re-execute beacon blocks in the startup block tree fixer](https://github.com/NethermindEth/nethermind/pull/16871#pullrequestreview-6350062117) - 2026-12-15
* [Review] [Review on: fix(tracing): distinguish rejected precompile input from out of gas in Parity traces](https://github.com/NethermindEth/nethermind/pull/16991#pullrequestreview-6353493628) - 2026-12-15
* [Review] [Review on: perf(consensus): check footprint reads in first-touch order](https://github.com/NethermindEth/nethermind/pull/16910#pullrequestreview-6350404465) - 2026-12-15
* [Review] [Review on: build(deps): upgrade NLog to 6.2.2](https://github.com/NethermindEth/nethermind/pull/16801#pullrequestreview-6351794138) - 2026-12-15
* [Review] [Review on: perf(state): skip trie and cache work in read-only env scopes](https://github.com/NethermindEth/nethermind/pull/16847#pullrequestreview-6349054414) - 2026-12-15
* [Review] [Review on: Check transaction rollback during block production and payload improvement](https://github.com/NethermindEth/nethermind/pull/16974#pullrequestreview-6351244915) - 2026-12-15
* [Review] [Review on: fix: stabilize Concurrent_add_unsubscribe_and_client_close_do_not_corrupt_the_bag](https://github.com/NethermindEth/nethermind/pull/16989#pullrequestreview-6347529175) - 2026-12-15
* [Review] [Review on: perf(runner): raise the thread-pool worker minimum at startup](https://github.com/NethermindEth/nethermind/pull/17005#pullrequestreview-6367496611) - 2026-12-16
* [Review] [Review on: refactor(beaconchain): make GossipRouter's dependencies and surface explicit](https://github.com/NethermindEth/nethermind/pull/17013#pullrequestreview-6369561531) - 2026-12-16
* [Review] [Review on: perf(evm): fuse MUL with adjacent ADD, POP and PUSH32 sequences](https://github.com/NethermindEth/nethermind/pull/16956#pullrequestreview-6351782942) - 2026-12-15
* [Review] [Review on: perf(sync): let the snap and state request limit follow processing](https://github.com/NethermindEth/nethermind/pull/17012#pullrequestreview-6367529510) - 2026-12-16
* [Review] [Review on: EIP-8151: lower the ecRecover base cost to 2800](https://github.com/NethermindEth/nethermind/pull/17009#pullrequestreview-6368300696) - 2026-12-16
* [Review] [Review on: fix(simulate): compute the blob base fee without validation](https://github.com/NethermindEth/nethermind/pull/17001#pullrequestreview-6368122173) - 2026-12-16
* [Review] [Review on: fix(sync): fill a beacon header gap after an unclean shutdown](https://github.com/NethermindEth/nethermind/pull/16978#pullrequestreview-6354962562) - 2026-12-15
* [Review] [Review on: refactor(sync): move headers sync to the simple dispatcher](https://github.com/NethermindEth/nethermind/pull/16990#pullrequestreview-6352254342) - 2026-12-15
* [Review] [Review on: fix(bal): keep blocks parallel when they remove pre-block storage](https://github.com/NethermindEth/nethermind/pull/17019#pullrequestreview-6376552085) - 2026-12-16
* [Review] [Review on: fix(discovery): refresh the remote ENR after a bond off the lookup path](https://github.com/NethermindEth/nethermind/pull/17021#pullrequestreview-6379345031) - 2026-12-16
* [Review] [Review on: fix(memory): keep collecting while a decommit waits for an idle gap](https://github.com/NethermindEth/nethermind/pull/16881#pullrequestreview-6374562223) - 2026-12-16
* [Review] [Review on: fix(txpool): forget a blob tx hash as soon as a copy fails its sidecar checks](https://github.com/NethermindEth/nethermind/pull/17023#pullrequestreview-6374529246) - 2026-12-16
* [Review] [Review on: refactor: enable nullable checks in KeyStore, Network.Core and Wallet](https://github.com/NethermindEth/nethermind/pull/17027#pullrequestreview-6376504367) - 2026-12-16
* [Review] [Review on: fix(eip8141): correct PROOF execution, gas estimates and pending transaction restore](https://github.com/NethermindEth/nethermind/pull/17028#pullrequestreview-6376189759) - 2026-12-16
* [Review] [Review on: fix(xdc): ignore trailing partial address in header penalties](https://github.com/NethermindEth/nethermind/pull/17022#pullrequestreview-6378777232) - 2026-12-16
* [Review] [Review on: fix(history): attach the inline changeset capture only to blocks its policy captures](https://github.com/NethermindEth/nethermind/pull/17029#pullrequestreview-6378767774) - 2026-12-16
* [Review] [Review on: feat(processing): add commit-time trie counters to the slow-block log](https://github.com/NethermindEth/nethermind/pull/16828#pullrequestreview-6374611342) - 2026-12-16
* [Review] [Review on: fix(history): keep the discovered oldest block off disk](https://github.com/NethermindEth/nethermind/pull/17033#pullrequestreview-6389857748) - 2026-12-17
* [Review] [Review on: fix(zkevm): trim unused guest formatting methods](https://github.com/NethermindEth/nethermind/pull/17030#pullrequestreview-6387349302) - 2026-12-17
* [Review] [Review on: refactor(consensus): enable nullable reference types](https://github.com/NethermindEth/nethermind/pull/17043#pullrequestreview-6390230297) - 2026-12-17
* [Review] [Review on: build(zkevm): update the ZisK runtime to 1.4.0-alpha.163](https://github.com/NethermindEth/nethermind/pull/17048#pullrequestreview-6394532009) - 2026-12-17
* [Review] [Review on: fix(rpc): return invalid params for conflicting storage overrides](https://github.com/NethermindEth/nethermind/pull/17050#pullrequestreview-6396902676) - 2026-12-17
* [Review] [Review on: feat(xdc): match XDPoS_* RPC response structure to XDPoSChain](https://github.com/NethermindEth/nethermind/pull/17047#pullrequestreview-6396156223) - 2026-12-17
* [Review] [Review on: EIP-8141: remove the P256_VERIFIER protocol verifier](https://github.com/NethermindEth/nethermind/pull/17010#pullrequestreview-6387847738) - 2026-12-17
* [Review] [Review on: fix: stabilize A_read_only_query_module_for_every_kind_reaches_no_engine_path](https://github.com/NethermindEth/nethermind/pull/17034#pullrequestreview-6388464731) - 2026-12-17
* [Review] [Review on: fix(tracing): correct proof-frame traces](https://github.com/NethermindEth/nethermind/pull/17020#pullrequestreview-6387772764) - 2026-12-17
* [Review] [Review on: refactor(sync)!: merge the full and fast forward sync feeds and modes](https://github.com/NethermindEth/nethermind/pull/17039#pullrequestreview-6390300523) - 2026-12-17
* [Review] [Review on: perf(flat): rebuild trie leaves from flat instead of storing them](https://github.com/NethermindEth/nethermind/pull/17068#pullrequestreview-6410137851) - 2026-12-18
* [Review] [Review on: EIP-8141: SHAKE256 signature hash, 40 bytes wide](https://github.com/NethermindEth/nethermind/pull/17037#pullrequestreview-6408973992) - 2026-12-18
* [Review] [Review on: feat(eip8141): drop the signature hash from TXPARAM](https://github.com/NethermindEth/nethermind/pull/17051#pullrequestreview-6408897295) - 2026-12-18
* [Review] [Review on: feat(eip8141): revert SELFDESTRUCT inside a frame transaction](https://github.com/NethermindEth/nethermind/pull/17065#pullrequestreview-6417345643) - 2026-12-18
* [Review] [Review on: perf(rpc): add JsonRpc.PreferInlineScheduling for public JSON-RPC endpoints](https://github.com/NethermindEth/nethermind/pull/17078#pullrequestreview-6411136135) - 2026-12-18
* [Review] [Review on: perf(prewarm): leave transactions the seeding will take over to their mempool runs](https://github.com/NethermindEth/nethermind/pull/17056#pullrequestreview-6408882299) - 2026-12-18
* [Review] [Review on: perf(prewarm): hint the writes of a mempool run when it is taken over](https://github.com/NethermindEth/nethermind/pull/17069#pullrequestreview-6410151994) - 2026-12-18
* [Review] [Review on: perf(newpayload): leave a core free while senders are recovered](https://github.com/NethermindEth/nethermind/pull/17057#pullrequestreview-6409733932) - 2026-12-18
* [Review] [Review on: perf(receipts): cache recent transaction locations and size the receipts cache by config](https://github.com/NethermindEth/nethermind/pull/17076#pullrequestreview-6411207114) - 2026-12-18
* [Commit] [test(eip8141): drop the P256 verifier floor case to fix the master build (#17080)](https://github.com/NethermindEth/nethermind/commit/e72b58ae6458efd9c85fdb36816f163c70c9c88d) - 2026-12-18
* [Review] [Review on: perf(flat): split snap SST files by account range](https://github.com/NethermindEth/nethermind/pull/17116#pullrequestreview-6437452606) - 2026-12-21
* [Review] [Review on: fix(merge): report SSZ-REST engine calls in the JSON RPC report and per-method metrics](https://github.com/NethermindEth/nethermind/pull/17113#pullrequestreview-6438339845) - 2026-12-21
* [Review] [Review on: feat: EIP-8565 VOUCH instruction](https://github.com/NethermindEth/nethermind/pull/17072#pullrequestreview-6444288289) - 2026-12-21
* [Review] [Review on: test(txpool): evict on revalidation when a new pay-frame recovery is over the cap](https://github.com/NethermindEth/nethermind/pull/17115#pullrequestreview-6438703428) - 2026-12-21
* [Review] [Review on: fix(beaconchain): reject a non-numeric slot in the headers query](https://github.com/NethermindEth/nethermind/pull/17098#pullrequestreview-6439808386) - 2026-12-21
* [Review] [Review on: EIP-8141: keep sponsored frame transactions out of the mempool](https://github.com/NethermindEth/nethermind/pull/17122#pullrequestreview-6439225814) - 2026-12-21
* [Review] [Review on: feat: add EIP-8483's BAL_SYSTEM_ITEMS to the block access list item limit](https://github.com/NethermindEth/nethermind/pull/17107#pullrequestreview-6439891131) - 2026-12-21
* [Review] [Review on: perf(flat): storage trie buckets rebuilt from flat, on by default for new DBs](https://github.com/NethermindEth/nethermind/pull/17082#pullrequestreview-6459515236) - 2026-12-22
* [Review] [Review on: fix(merge): count SSZ-REST engine requests atomically](https://github.com/NethermindEth/nethermind/pull/17143#pullrequestreview-6459745563) - 2026-12-22
* [Review] [Review on: feat(specs): schedule Mainnet Amsterdam fork](https://github.com/NethermindEth/nethermind/pull/17128#pullrequestreview-6459844166) - 2026-12-22
* [Review] [Review on: perf(engine): parallelize block access list imports from 16 KiB](https://github.com/NethermindEth/nethermind/pull/17152#pullrequestreview-6467833955) - 2026-12-22
* [Review] [Review on: fix(db): refuse to start on a block-tree DB that RocksDB auto-repair cut](https://github.com/NethermindEth/nethermind/pull/17144#pullrequestreview-6458713588) - 2026-12-22
* [Review] [Review on: refactor(sync): run fast sync from a single runner](https://github.com/NethermindEth/nethermind/pull/17007#pullrequestreview-6458970424) - 2026-12-22
* [Review] [Review on: feat(tracing): report EIP-8037 state gas fields in callTracer and struct logs](https://github.com/NethermindEth/nethermind/pull/16743#pullrequestreview-6464856392) - 2026-12-22
* [Review] [Review on: fix(evm): run empty code for EIP-7702 delegation to a precompile](https://github.com/NethermindEth/nethermind/pull/17145#pullrequestreview-6458730268) - 2026-12-22
* [Review] [Review on: fix(eip8141): reject frame txs with max_fee or max_priority_fee_per_gas at or above 2^128](https://github.com/NethermindEth/nethermind/pull/17141#pullrequestreview-6461542814) - 2026-12-22
* [Review] [Review on: build(zkevm): move the ZisK guest to ZisK 1.5.0-alpha](https://github.com/NethermindEth/nethermind/pull/17163#pullrequestreview-6478813956) - 2026-12-23
* [Review] [Review on: fix: stabilize Trace_filter_OnAnIndexedBlock_WhoseClientStopsReading_HoldsNoProcessingPermit](https://github.com/NethermindEth/nethermind/pull/17175#pullrequestreview-6486018356) - 2026-12-23
* [Review] [Review on: EIP-8141: bound a frame transaction's max_gas by TX_MAX_TOTAL_GAS_LIMIT](https://github.com/NethermindEth/nethermind/pull/17170#pullrequestreview-6480095146) - 2026-12-23
* [Review] [Review on: fix(eip8141): check the frame fee cap before the frame loop and keep RPC budgets under 2^128](https://github.com/NethermindEth/nethermind/pull/17168#pullrequestreview-6478775235) - 2026-12-23
* [Review] [Review on: fix(sync): read the bodies of a receipts batch concurrently](https://github.com/NethermindEth/nethermind/pull/17177#pullrequestreview-6486008799) - 2026-12-23
* [Review] [Review on: fix(sync): mark an invalid block whose required access list is withheld on hegota-devnet-1](https://github.com/NethermindEth/nethermind/pull/17176#pullrequestreview-6486001971) - 2026-12-23
* [Review] [Review on: fix(ci): fail packaging when listing files fails](https://github.com/NethermindEth/nethermind/pull/17156#pullrequestreview-6477613042) - 2026-12-23
* [Review] [Review on: fix(eip8141): halt APPROVE in a static context outside a VERIFY frame](https://github.com/NethermindEth/nethermind/pull/17167#pullrequestreview-6478725459) - 2026-12-23
* [Review] [Review on: fix(beacon): align the embedded driver with consensus-specs v1.7.1](https://github.com/NethermindEth/nethermind/pull/17166#pullrequestreview-6478731015) - 2026-12-23
[protocolguild/documentation](https://github.com/protocolguild/documentation)
* [Review] [Review on: Update Marcos Maceo's contribution from 0.5 to 1](https://github.com/protocolguild/documentation/pull/584#pullrequestreview-5540159463) - 2026-10-15

[ethereum/go-ethereum](https://github.com/ethereum/go-ethereum)
* [Pull Request] [cmd/devp2p/internal/ethtest: bound the cell test waits and give BlobTxWithInvalidCells its own sender](https://github.com/ethereum/go-ethereum/pull/36187) - 2026-11-20
* [Issue] [cmd/devp2p/internal/ethtest: BlobTxWithInvalidCells hangs when it runs after GetCells](https://github.com/ethereum/go-ethereum/issues/36185) - 2026-11-20
## Q3 2026


[NethermindEth/nethermind](https://github.com/NethermindEth/nethermind)
* [Review] [Review on: fix(txpool): single-source pending-delegation accounting through pool events](https://github.com/NethermindEth/nethermind/pull/12205#pullrequestreview-4624470802) - 2026-07-03

* [Review] [Review on: fix(rpc): stop unauthenticated input causing unhandled exceptions, empty 500s, leaked traces and WARN floods (#13194, #13195, #13197, #13198, #13156)](https://github.com/NethermindEth/nethermind/pull/13251#pullrequestreview-5139384433) - 2026-09-08
* [Review] [Review on: Reserve one receipt slot per parallel worker tracer](https://github.com/NethermindEth/nethermind/pull/13267#pullrequestreview-5141022229) - 2026-09-08
* [Pull Request] [Add FlatDb.DropPruningTrieState to reclaim the patricia trie after conversion](https://github.com/NethermindEth/nethermind/pull/13572) - 2026-09-18
* [Review] [Review on: ci: allow collaborators to request OCR reviews in PR comments](https://github.com/NethermindEth/nethermind/pull/13580#pullrequestreview-5249052186) - 2026-09-18
* [Pull Request] [fix(rpc): wake eth_sendRawTransactionSync after the tx index is published](https://github.com/NethermindEth/nethermind/pull/13736) - 2026-09-23
* [Pull Request] [fix(rpc): isolate synchronous transaction concurrency](https://github.com/NethermindEth/nethermind/pull/13735) - 2026-09-23
* [Review] [Review on: fix(rpc): isolate synchronous transaction concurrency](https://github.com/NethermindEth/nethermind/pull/13735#pullrequestreview-5295600164) - 2026-09-23
* [Review] [Review on: Add FlatDb.DropPruningTrieState to reclaim the patricia trie after conversion](https://github.com/NethermindEth/nethermind/pull/13572#pullrequestreview-5291271149) - 2026-09-23
* [Commit] [fix(rpc): wake eth_sendRawTransactionSync after the tx index is published (#13736)](https://github.com/NethermindEth/nethermind/commit/54a768b21371b298e59d84d6d886bec0439e532f) - 2026-09-23
* [Commit] [Add FlatDb.DropPruningTrieState to reclaim the patricia trie after conversion (#13572)](https://github.com/NethermindEth/nethermind/commit/0f088e7585368ec266b167ead90119887d33d39c) - 2026-09-23
* [Pull Request] [perf(rpc): stop hashing the transaction on every eth_call](https://github.com/NethermindEth/nethermind/pull/13804) - 2026-09-25
* [Pull Request] [perf(rpc): remember resolved code for the rest of an eth_call scope](https://github.com/NethermindEth/nethermind/pull/13805) - 2026-09-25
* [Pull Request] [perf(evm): resolve the jump-destination bitmap when the stack is built](https://github.com/NethermindEth/nethermind/pull/13803) - 2026-09-24
* [Pull Request] [perf(evm): keep SUB, SHL and SHR handlers free of out-of-line calls](https://github.com/NethermindEth/nethermind/pull/13802) - 2026-09-24
* [Commit] [fix(flat): retry a gather whose state was just persisted instead of refusing it (#13763)](https://github.com/NethermindEth/nethermind/commit/be3cbf9072d1704e20a39b85bb7734d8dd07e30a) - 2026-09-24
* [Review] [Review on: perf(rpc): stop hashing the transaction on every eth_call](https://github.com/NethermindEth/nethermind/pull/13804#pullrequestreview-5319857574) - 2026-09-25
* [Pull Request] [Report flat import progress at Info level on a 60 s heartbeat](https://github.com/NethermindEth/nethermind/pull/13724) - 2026-09-25
* [Commit] [perf(rpc): stop hashing the transaction on every eth_call (#13804)](https://github.com/NethermindEth/nethermind/commit/18758238869175329065ec3005b36e63d039a497) - 2026-09-26
* [Commit] [Report flat import progress at Info level on a 60 s heartbeat (#13724)](https://github.com/NethermindEth/nethermind/commit/4e9d3c135deb22297ce23bf5ad7e8abd5c367591) - 2026-09-25
* [Commit] [perf(evm): keep SUB, SHL and SHR handlers free of out-of-line calls (#13802)](https://github.com/NethermindEth/nethermind/commit/4b6d8edffef2c12dba1eab94b33f8a8eaf445ec0) - 2026-09-25
* [Commit] [perf(rpc): reuse the hash and CodeInfo of repeated state-override code (#13808)](https://github.com/NethermindEth/nethermind/commit/86680b389b4c8179a3009e8417055b0e08bcb879) - 2026-09-25
* [Commit] [test(engine): return from SendNewBlockV2 only once the block is committed (#13764)](https://github.com/NethermindEth/nethermind/commit/4295b7ffc80cfd2935c678aaad3b007a173ef814) - 2026-09-25
* [Pull Request] [perf(evm): run MLOAD and MSTORE frameless in the untraced dispatch](https://github.com/NethermindEth/nethermind/pull/14028) - 2026-09-29
* [Review] [Review on: perf(evm): run MLOAD and MSTORE frameless in the untraced dispatch](https://github.com/NethermindEth/nethermind/pull/14028#pullrequestreview-5346233750) - 2026-09-29
* [Pull Request] [perf(flat): hold carry-forward slot reads in a fixed set-associative table](https://github.com/NethermindEth/nethermind/pull/14027) - 2026-09-28
* [Review] [Review on: perf(flat): hold carry-forward slot reads in a fixed set-associative table](https://github.com/NethermindEth/nethermind/pull/14027#pullrequestreview-5346186847) - 2026-09-29
* [Pull Request] [fix(flat): recheck the carry-forward generation after a cache hit](https://github.com/NethermindEth/nethermind/pull/14026) - 2026-09-28
* [Review] [Review on: fix(flat): recheck the carry-forward generation after a cache hit](https://github.com/NethermindEth/nethermind/pull/14026#pullrequestreview-5345952297) - 2026-09-28
* [Review] [Review on: ci(focil): pin EEST fixtures to tests-focil-devnet@v0.3.0](https://github.com/NethermindEth/nethermind/pull/13909#pullrequestreview-5354949858) - 2026-09-29
* [Commit] [fix(flat): recheck the carry-forward generation after a cache hit (#14026)](https://github.com/NethermindEth/nethermind/commit/579aaf0fc1b7a23bf3909322f479f92d71d0cf9f) - 2026-09-29
* [Commit] [perf(evm): run MLOAD and MSTORE frameless in the untraced dispatch (#14028)](https://github.com/NethermindEth/nethermind/commit/d648d3fb79162c2c255f03c37d15ff6ae1a1680f) - 2026-09-29
* [Pull Request] [fix(state): a code override ends when its account is destroyed before Cancun](https://github.com/NethermindEth/nethermind/pull/14125) - 2026-09-30
* [Review] [Review on: fix(state): a code override ends when its account is destroyed before Cancun](https://github.com/NethermindEth/nethermind/pull/14125#pullrequestreview-5372432894) - 2026-09-30
* [Pull Request] [perf(flat): skip the in-memory layers for slot reads that none of them has, in read-only execution](https://github.com/NethermindEth/nethermind/pull/14094) - 2026-09-30
* [Review] [Review on: perf(flat): skip the in-memory layers for slot reads that none of them has, in read-only execution](https://github.com/NethermindEth/nethermind/pull/14094#pullrequestreview-5368446846) - 2026-09-30
* [Pull Request] [test(rpc): cover the resolved-code memo of eth_call end to end](https://github.com/NethermindEth/nethermind/pull/14121) - 2026-09-30
* [Review] [Review on: test(rpc): cover the resolved-code memo of eth_call end to end](https://github.com/NethermindEth/nethermind/pull/14121#pullrequestreview-5370799377) - 2026-09-30
* [Pull Request] [fix(rpc): code written during a call replaces a stateOverride code override](https://github.com/NethermindEth/nethermind/pull/14114) - 2026-09-30
* [Review] [Review on: fix(rpc): code written during a call replaces a stateOverride code override](https://github.com/NethermindEth/nethermind/pull/14114#pullrequestreview-5368448363) - 2026-09-30
* [Commit] [perf(rpc): remember resolved code for the rest of an eth_call scope (#13805)](https://github.com/NethermindEth/nethermind/commit/828bbd74ea383c2c7bbc175e2010936b29beb182) - 2026-09-30
* [Commit] [perf(flat): hold carry-forward slot reads in a fixed set-associative table (#14027)](https://github.com/NethermindEth/nethermind/commit/577517a93c68a52d8b979288a72ded215490b4aa) - 2026-09-30
[protocolguild/documentation](https://github.com/protocolguild/documentation)
* [Review] [Review on: Add Stavros Vlachakis from Nethermind](https://github.com/protocolguild/documentation/pull/516#pullrequestreview-4652992370) - 2026-07-08
* [Review] [Review on: Add Daniil Ankushin from Nethermind](https://github.com/protocolguild/documentation/pull/517#pullrequestreview-4652988229) - 2026-07-08
## Q2 2026


[NethermindEth/nethermind](https://github.com/NethermindEth/nethermind)
* [Pull Request] [feat: Add testing_buildBlockV1 RPC endpoint and make IBlockProducerEnv IAsyncDisposable](https://github.com/NethermindEth/nethermind/pull/9901) - 2026-04-13
* [Commit] [feat: Add testing_buildBlockV1 RPC endpoint and make IBlockProducerEnv IAsyncDisposable (#9901)](https://github.com/NethermindEth/nethermind/commit/104176a316aae8d0e5fbc69efe9e946a02df9b8d) - 2026-04-13

* [Review] [Review on: fix: serialize testing_commitBlockV1 payload with EthereumJsonSerializer](https://github.com/NethermindEth/nethermind/pull/11280#pullrequestreview-4161643047) - 2026-04-23
* [Review] [Review on: refactor: remove NodeData satellite protocol](https://github.com/NethermindEth/nethermind/pull/11359#pullrequestreview-4186621941) - 2026-04-28
* [Review] [Review on: feat(merge): add testing_commitBlockV1 to commit a block on the chain head](https://github.com/NethermindEth/nethermind/pull/11385#pullrequestreview-4195799909) - 2026-04-29
* [Review] [Review on: feat: add `proof_getProofWithMeta` JSON-RPC method](https://github.com/NethermindEth/nethermind/pull/11498#pullrequestreview-4237685652) - 2026-05-06
* [Review] [Review on: feat(sync): support infinite pivot-update attempts via -1 (#5992)](https://github.com/NethermindEth/nethermind/pull/11600#pullrequestreview-4296453435) - 2026-05-15
* [Pull Request] [Fix FCU validation order](https://github.com/NethermindEth/nethermind/pull/11681) - 2026-05-19
* [Commit] [Fix FCU validation order (#11681)](https://github.com/NethermindEth/nethermind/commit/49e3e292d1681774eaf0ee15f5fe61ccda8df29c) - 2026-05-19
* [Review] [Review on: StateComposition: chunk persisted tracker maps so they don't overflow](https://github.com/NethermindEth/nethermind/pull/11588#pullrequestreview-4336070533) - 2026-05-21
* [Review] [Review on: StateComposition: refuse to publish a partial-scan baseline](https://github.com/NethermindEth/nethermind/pull/11586#pullrequestreview-4335760837) - 2026-05-21
* [Review] [Review on: StateComposition: scope read-only trie store before incremental diff](https://github.com/NethermindEth/nethermind/pull/11585#pullrequestreview-4335674816) - 2026-05-21
* [Review] [Review on: Add recovery of missing code](https://github.com/NethermindEth/nethermind/pull/9417#pullrequestreview-4343868335) - 2026-05-22
* [Pull Request] [Validate FCU safe/finalized by ancestry when main-chain markers are outdated](https://github.com/NethermindEth/nethermind/pull/11746) - 2026-05-25
* [Commit] [Validate FCU safe/finalized by ancestry when main-chain markers are outdated (#11746)](https://github.com/NethermindEth/nethermind/commit/0c2017f250ea63693891ff76bbfc999239802858) - 2026-05-25
* [Review] [Review on: Disconnect on unknown protocol message type](https://github.com/NethermindEth/nethermind/pull/11266#pullrequestreview-4361625612) - 2026-05-26
* [Review] [Review on: JSONRPC csproj fix](https://github.com/NethermindEth/nethermind/pull/11773#pullrequestreview-4370364445) - 2026-05-27
* [Review] [Review on: Merge.Plugin: produce testing_commitBlockV1 blocks on the main world state](https://github.com/NethermindEth/nethermind/pull/11981#pullrequestreview-4498721660) - 2026-06-15
* [Review] [Review on: fix(sync): recover header sync after a lost chain level on unclean shutdown (#8029)](https://github.com/NethermindEth/nethermind/pull/11994#pullrequestreview-4497380291) - 2026-06-15
* [Review] [Review on: fix(json): stop CountingStreamPipeWriter.Advance from flushing mid-write](https://github.com/NethermindEth/nethermind/pull/12002#pullrequestreview-4504583959) - 2026-06-16
* [Review] [Review on: Centralize the local node identity in IEnode via EnodeProvider](https://github.com/NethermindEth/nethermind/pull/12051#pullrequestreview-4522891147) - 2026-06-18
* [Review] [Review on: fix: guard ForkChoiceUpdated against null safe/finalized hash](https://github.com/NethermindEth/nethermind/pull/12110#pullrequestreview-4561700806) - 2026-06-24
* [Review] [Review on: fix(shutter): validate encrypted message length before decoding](https://github.com/NethermindEth/nethermind/pull/12134#pullrequestreview-4568808072) - 2026-06-25
* [Review] [Review on: fix(simulate): return 0 for unresolvable BLOCKHASH in eth_simulateV1 instead of throwing](https://github.com/NethermindEth/nethermind/pull/12037#pullrequestreview-4578641454) - 2026-06-26
* [Review] [Review on: fix(test): reduce BAL e2e sync chain length to avoid macOS CI timeout flakiness](https://github.com/NethermindEth/nethermind/pull/12139#pullrequestreview-4578650209) - 2026-06-26
* [Review] [Review on: fix(txpool): fix data race that broadcasts a null transaction](https://github.com/NethermindEth/nethermind/pull/12162#pullrequestreview-4590322094) - 2026-06-29
* [Review] [Review on: Auto-update fast sync settings](https://github.com/NethermindEth/nethermind/pull/12159#pullrequestreview-4590307460) - 2026-06-29
[ethereum/execution-apis](https://github.com/ethereum/execution-apis)
* [Pull Request] [Add testing_commitBlockV1 RPC Method](https://github.com/ethereum/execution-apis/pull/787) - 2026-04-23
## Q1 2026


[nethermindeth/nethermind](https://github.com/nethermindeth/nethermind)
* [Pull Request] [Optimize success response of engine_getBlobsV2 (and slow down non-success)](https://github.com/NethermindEth/nethermind/pull/10159) - 2026-01-09

[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Update EIP-8096: change reprice to double](https://github.com/ethereum/EIPs/pull/11063) - 2026-01-12
## Q4 2025


[nethermindeth/nethermind](https://github.com/nethermindeth/nethermind)
* [Commit] [selective gas limit increase hack](https://github.com/NethermindEth/nethermind/commit/ab9c68c18b585382e6c0656888054bf37c245df1) - 2025-10-01
* [Commit] [tracing custom forks](https://github.com/NethermindEth/nethermind/commit/0c4c59410e2e8472e7560b0b6c1c93296fae551a) - 2025-10-01
* [Commit] [disable annoying logs](https://github.com/NethermindEth/nethermind/commit/959952cf3b39ec449ec7535157b6da5961b65c62) - 2025-10-03
* [Commit] [debug endpoint](https://github.com/NethermindEth/nethermind/commit/cc4c4e47f4c8c438927d006164df38fa760a1045) - 2025-10-03

[ethereum/execution-apis](https://github.com/ethereum/execution-apis)
* [Pull Request] [Add RPC endpoint testing_buildBlockV1](https://github.com/ethereum/execution-apis/pull/710) - 2025-12-01

[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Add EIP: Increase Gas Cost of Point Evaluation](https://github.com/ethereum/EIPs/pull/10864) - 2025-12-23
## Q3 2025


[nethermindeth/nethermind](https://github.com/nethermindeth/nethermind)
* [Commit] [add 3x pricing](https://github.com/NethermindEth/nethermind/commit/4dc7e5b9f738d498e4608e8b33028064e8544cfd) - 2025-07-07
* [Commit] [review comment](https://github.com/NethermindEth/nethermind/commit/9c51d448d83be9dca0bb8fc7dff42c2435c81d0b) - 2025-07-09
* [Commit] [cosmetics](https://github.com/NethermindEth/nethermind/commit/25ba24fa2b454483ef6c317b9d6617156a0d568d) - 2025-07-09
* [Commit] [whitespaces](https://github.com/NethermindEth/nethermind/commit/1079eaf007f54e8d5c2aae56c7fedd15ae1f45d2) - 2025-07-09
* [Commit] [adjust test cases and add new ones](https://github.com/NethermindEth/nethermind/commit/3d56c62637aa724cfda26f72dde28e23572f17c8) - 2025-07-09
* [Pull Request] [Update `ModExp` precompile to the newest version of EIP-7883 (triple pricing)](https://github.com/NethermindEth/nethermind/pull/8964) - 2025-07-09
* [Issue] [Update EIP-7883 to the newest version (triple modexp pricing)](https://github.com/NethermindEth/nethermind/issues/8963) - 2025-07-09

* [Pull Request] [Fix naming of data cost in ExecutePrecompile](https://github.com/NethermindEth/nethermind/pull/8994) - 2025-07-16
* [Commit] [Fix/Aura hive test (#8932)](https://github.com/NethermindEth/nethermind/commit/3d08d7cca49146962e76b6f3dee620005f9065a9) - 2025-07-18
* [Issue] [Fix unsafe pivot updator](https://github.com/NethermindEth/nethermind/issues/9031) - 2025-07-24
* [Commit] [fix a bug](https://github.com/NethermindEth/nethermind/commit/d452ada3689ab600f914ad79d483fa7ba46b3bd9) - 2025-08-13
[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Update EIP-7883: Fix typo in pricing of one test case](https://github.com/ethereum/EIPs/pull/10005) - 2025-07-14
## Q2 2025


[nethermindeth/nethermind](https://github.com/nethermindeth/nethermind)
* [Commit] [cosmetic](https://github.com/NethermindEth/nethermind/commit/dcde3bcbde4ac82f9986c2ae7adb28d6304328ee) - 2025-04-07
* [Commit] [fix blobs bundle v2](https://github.com/NethermindEth/nethermind/commit/ee46950aba7d4f2c224987b8e7e4ad1480ae4464) - 2025-04-07
* [Commit] [whitespaces](https://github.com/NethermindEth/nethermind/commit/7fe9169cb294c9e87d59a2d1aa14c332def419c4) - 2025-04-07
* [Commit] [Volta bootnodes adjusted (#8463)](https://github.com/NethermindEth/nethermind/commit/9011fc55afc6ccf36c534954d8ebc18b924cbca0) - 2025-04-07
* [Commit] [extend test for blobs bundle v1](https://github.com/NethermindEth/nethermind/commit/0d320247c70f83eda58f14e21e2f555b70700e3b) - 2025-04-07

* [Commit] [Add metrics for `engine_getBlobsV1` full and partial responses (#8495)](https://github.com/NethermindEth/nethermind/commit/265d04b30f16d68705bfdd419badd902a3ffd302) - 2025-04-15
* [Commit] [Adjust names of engine_getBlobs metrics (#8589)](https://github.com/NethermindEth/nethermind/commit/953c407f510f10c2a94c95b183893d853dd65289) - 2025-05-05
* [Pull Request] [Adjust names of engine_getBlobs metrics](https://github.com/NethermindEth/nethermind/pull/8589) - 2025-05-05
* [Commit] [fix](https://github.com/NethermindEth/nethermind/commit/fd6f6f3ee8b3b032a41e5f19cd718c7d6f6b01ca) - 2025-05-05
* [Commit] [Feature/better dicovery metrics (#8531)](https://github.com/NethermindEth/nethermind/commit/bf2bf5125998b505a48ccefd83451602f69a3f96) - 2025-05-05
* [Commit] [Rename peerdas getBlobsV2 metrics (#8579)](https://github.com/NethermindEth/nethermind/commit/6f59d97bdbf4108ec10e1dc24671ddacf5ab0996) - 2025-05-05
* [Issue] [Adjust grafana dashboard for updated engine_getBlobsV2 metrics](https://github.com/NethermindEth/nethermind/issues/8585) - 2025-05-05
* [Commit] [readd proof version validation](https://github.com/NethermindEth/nethermind/commit/0409e073767eb6a8b9bcdc9b42699888a0e89da7) - 2025-05-06
* [Commit] [fix test](https://github.com/NethermindEth/nethermind/commit/7f6e366b305f0b42037230195e047ee1daa38e04) - 2025-05-06
* [Commit] [fix build](https://github.com/NethermindEth/nethermind/commit/efe29f07f8ba99a6400a6a250a229562ed0565f4) - 2025-05-06
* [Issue] [Support EIP-7892 - Blob Parameter Only Hardforks](https://github.com/NethermindEth/nethermind/issues/8618) - 2025-05-12
* [Issue] [Implement EIP-7823 - Set upper bounds for MODEXP](https://github.com/NethermindEth/nethermind/issues/8617) - 2025-05-12
* [Commit] [add modexp vulnerability test cases](https://github.com/NethermindEth/nethermind/commit/4be132d62b68a2913d4dd1557ff7044eb7dc26f1) - 2025-06-05
* [Commit] [cleaning](https://github.com/NethermindEth/nethermind/commit/ceb8d57b8530ce8181d7427c115ca593386909d6) - 2025-06-06
* [Commit] [Cleanup/make sync test slightly faster (#7715)](https://github.com/NethermindEth/nethermind/commit/6409179a1e9844af21b697f0bd90f4c76248414f) - 2025-06-06
* [Commit] [Improve JumpDest analysis (#8725)](https://github.com/NethermindEth/nethermind/commit/445670827c427ad21d4a174fbe42805c2ad654d2) - 2025-06-06
* [Commit] [fix](https://github.com/NethermindEth/nethermind/commit/8be50023d649ff1d65bfeba4755bd1e561fbd779) - 2025-06-10
* [Pull Request] [Add flag for persistent broadcast](https://github.com/NethermindEth/nethermind/pull/8752) - 2025-06-10
* [Commit] [disable precompile cache](https://github.com/NethermindEth/nethermind/commit/9a657609b6885c6c5030b392b438c9d5c72db515) - 2025-06-16
* [Commit] [Test/performance secp256k1 (#8795)](https://github.com/NethermindEth/nethermind/commit/7d3c1fc868fc68b30520da59a797c93d314780fd) - 2025-06-17
* [Commit] [Dispose EvmState on warmup (#8771)](https://github.com/NethermindEth/nethermind/commit/eb4a682f62768ec3270aad05ce62f7087822ae07) - 2025-06-17
* [Pull Request] [Test/performance secp256k1](https://github.com/NethermindEth/nethermind/pull/8795) - 2025-06-17
* [Commit] [Test/performance gmp bindings (#8784)](https://github.com/NethermindEth/nethermind/commit/e2ce0769fa3687bdce2f1ebbd256e37be35e22cc) - 2025-06-17
* [Pull Request] [[DO NOT MERGE] Performance](https://github.com/NethermindEth/nethermind/pull/8792) - 2025-06-17
* [Commit] [fix now?](https://github.com/NethermindEth/nethermind/commit/c065df253cf3f6ae7a12ddff22b833cd3ba6a923) - 2025-06-17
* [Commit] [fix build?](https://github.com/NethermindEth/nethermind/commit/d18c45f68bf1782a399a451118c9879b7dfb9718) - 2025-06-17
* [Pull Request] [[DO NOT MERGE] Performance](https://github.com/NethermindEth/nethermind/pull/8791) - 2025-06-17
* [Commit] [Replace GMP package](https://github.com/NethermindEth/nethermind/commit/1b744a65594ac541bed00ce40c06c45e68b4dbca) - 2025-06-17
* [Commit] [one more nitpick](https://github.com/NethermindEth/nethermind/commit/1b2438cb1f1c45c6dd2cb86c0d955190b33c1629) - 2025-06-20
* [Commit] [cosmetic](https://github.com/NethermindEth/nethermind/commit/c6b3106379910bd79ec07f0e0e2131f8ef1abb74) - 2025-06-20
* [Commit] [Change Ethereum mainet gaslimit default to 45M (#8793)](https://github.com/NethermindEth/nethermind/commit/652b5a75ce6b279903771e56ee003594323b48d5) - 2025-06-20
* [Commit] [enable 7883](https://github.com/NethermindEth/nethermind/commit/ff20968a413fb40f2f8119b499d5a17b621b8bc6) - 2025-06-20
[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Update EIP-7883: Add reference implementation](https://github.com/ethereum/EIPs/pull/9645) - 2025-04-15
## Q1 2025

[nethermindeth/nethermind](https://github.com/nethermindeth/nethermind)
* [Commit] [Add message with exact error to `AcceptTxResult.Invalid` (#8240)](https://github.com/NethermindEth/nethermind/commit/3cbe1fbf286c3c83413af8591fa9d2be8ad0fc9c) - 2025-03-24
* [Commit] [Fix block production](https://github.com/NethermindEth/nethermind/commit/f29ddcd1ae8f92af7ca3423e72101ab80494487e) - 2025-03-24
* [Commit] [undo remaining blob sender changes](https://github.com/NethermindEth/nethermind/commit/9d7654822a89a467e37a534757feaecf67f963ec) - 2025-03-24
* [Commit] [Fix encoding](https://github.com/NethermindEth/nethermind/commit/a574a1c43ea7560d97823a276d3a6089ffd4fbd9) - 2025-03-24
* [Commit] [Fix 7702 metrics (#8341)](https://github.com/NethermindEth/nethermind/commit/ec1c1efa8821cd7261d3b26ca8b4771ffcaf3183) - 2025-03-24
* [Commit] [fix](https://github.com/NethermindEth/nethermind/commit/1442523f14f994e6afdda5ce8878be9214ba6c7a) - 2025-03-26
* [Commit] [whitespace](https://github.com/NethermindEth/nethermind/commit/5491fab7c685f87dd4a7655c80873bad35b33e61) - 2025-03-26
* [Commit] [bring back Alexey's BlobSender changes](https://github.com/NethermindEth/nethermind/commit/cdd36692a964ce22f9c0ff26a26e17903abbc8d6) - 2025-03-26
* [Commit] [fix proofs validation](https://github.com/NethermindEth/nethermind/commit/3267fe2ece3ed82b217b787f4addbec296ddc3c9) - 2025-03-26
* [Commit] [fix test](https://github.com/NethermindEth/nethermind/commit/aba1316f651970a864ee4c64833974b225452a85) - 2025-03-26
* [Commit] [add getBlobsV2 to engine rpc capabilities](https://github.com/NethermindEth/nethermind/commit/a2dcf32fe7f85db41610251a1741689d3089e62c) - 2025-03-26
* [Commit] [whitespaces, encoding](https://github.com/NethermindEth/nethermind/commit/215ad972338fcc5afd80b8263f1d4e111e88d38f) - 2025-03-26
* [Pull Request] [[WIP] EIP-7594: PeerDAS](https://github.com/NethermindEth/nethermind/pull/8417) - 2025-03-26
* [Commit] [fix blob tx decoder](https://github.com/NethermindEth/nethermind/commit/a1f003740125856d5c24cbeb52cf20aca8925461) - 2025-03-26
* [Commit] [Refactor/move sync pivot to blocktree (#8390)](https://github.com/NethermindEth/nethermind/commit/bd46958bad1b0282be4db6434a550a0020b95523) - 2025-03-26
* [Commit] [cleaning](https://github.com/NethermindEth/nethermind/commit/fbb5d617e422890c425e24a469018e2480e6e94a) - 2025-03-26
* [Commit] [add test OsakaSpecProvider](https://github.com/NethermindEth/nethermind/commit/8d7239954fb8df8286b216e56d3eafef54eb2ac8) - 2025-03-27
* [Commit] [add error InvalidProofVersion](https://github.com/NethermindEth/nethermind/commit/f52c9a24117e25adcd1ecc1a9fd5c27cc35ed336) - 2025-03-27
* [Commit] [fix file encoding](https://github.com/NethermindEth/nethermind/commit/abf7c8cd499f80f2f0ff69b73bcad846bf0e009d) - 2025-03-27
* [Commit] [add ProofVersion to ChainHeadInfoProvider and add SpecDrivenTxGossipPolicy](https://github.com/NethermindEth/nethermind/commit/ae4a58ab35a3f53e9b27c8c86123ced829878bce) - 2025-03-27
* [Commit] [Shutter: fix shutdown dispose (#8418)](https://github.com/NethermindEth/nethermind/commit/ca8afe50fb838315fef9c88659d86ac0555075e3) - 2025-03-31