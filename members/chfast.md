
## Paweł Bylica
Multiplier: 1

Github: [@chfast](https://github.com/chfast)

Team: [ethereum/evmone](https://github.com/ethereum/evmone/commits?author=chfast)

## Contributions

## Q1 2027


[ethereum/evmone](https://github.com/ethereum/evmone)
* [Pull Request] [ci: Don't install GMP in the CodSpeed workflow](https://github.com/ipsilon/evmone/pull/1968) - 2027-01-01
* [Commit] [ci: Don't install GMP in the CodSpeed workflow (#1968)](https://github.com/ipsilon/evmone/commit/1abcd21c27c33143955a30c6cda852bbeca47e30) - 2027-01-01
## Q4 2026


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Commit] [execution/state, execution/vm: read callee code and code hash together (#24429)](https://github.com/erigontech/erigon/commit/b7a17e7df0ffbc5266a7d494068123580365bf10) - 2026-10-01
* [Pull Request] [execution: system calls do not touch SystemAddress, drop its BAL filter](https://github.com/erigontech/erigon/pull/24504) - 2026-10-02
* [Review] [Review on: execution/vm: JUMPDEST analysis with `simd`](https://github.com/erigontech/erigon/pull/24411#pullrequestreview-5390632125) - 2026-10-02
* [Pull Request] [execution: system calls do not touch SystemAddress, drop its BAL filter](https://github.com/erigontech/erigon/pull/24503) - 2026-10-02
* [Commit] [execution: system calls do not touch SystemAddress, drop its BAL filter (#24504)](https://github.com/erigontech/erigon/commit/a5c6f2dc24032570aae4416e7665e639f65b05d4) - 2026-10-02
* [Commit] [execution/vm: NEON JUMPDEST analysis (#24438)](https://github.com/erigontech/erigon/commit/4b1a39d76bb1d8cab1050718d59e8632529469cb) - 2026-10-02
* [Commit] [execution/vm: SSE4 JUMPDEST analysis (#24364)](https://github.com/erigontech/erigon/commit/b240007fb930491f8a37aca859c3d1b7967a865a) - 2026-10-02
* [Commit] [execution/vm: JUMPDEST analysis bitmap marks jump destinations (#24363)](https://github.com/erigontech/erigon/commit/20110ae69c647bdedf82fc7331a588bae54c254b) - 2026-10-02
* [Commit] [build: give C++ deps the same cgo flags as C (#23874)](https://github.com/erigontech/erigon/commit/61dc400807488e5d9082dec02c413b1bdbe55826) - 2026-10-02

* [Pull Request] [execution/vm: count JUMPDEST cache bitmap size in bytes](https://github.com/erigontech/erigon/pull/24578) - 2026-10-05
* [Review] [Review on: execution/state: refreshCode returns accounts.Code](https://github.com/erigontech/erigon/pull/24430#pullrequestreview-5412353231) - 2026-10-05
* [Pull Request] [execution/state, execution/tests: restore newlyCreated for accounts created in the tx](https://github.com/erigontech/erigon/pull/24624) - 2026-10-06
* [Pull Request] [execution/state: look up the dirty set once in reconstructCellFlags](https://github.com/erigontech/erigon/pull/24625) - 2026-10-06
* [Pull Request] [execution/state: attribute the SelfDestructPath=false write to CreateAccount](https://github.com/erigontech/erigon/pull/24621) - 2026-10-06
* [Commit] [execution/state, execution/tests: restore newlyCreated for accounts created in the tx (#24624)](https://github.com/erigontech/erigon/commit/e15cca7be9cd40238b24002a13490df924b8412a) - 2026-10-07
* [Commit] [execution/state: refreshCode returns accounts.Code (#24430)](https://github.com/erigontech/erigon/commit/2261146ec1a3007c4ba6ac072e463934db912c60) - 2026-10-07
* [Commit] [execution/vm: count JUMPDEST cache bitmap size in bytes (#24578)](https://github.com/erigontech/erigon/commit/0ce232fdd049f241449fe6683d138e4ec55ce81c) - 2026-10-06
* [Commit] [execution/state: carry the balance of a credit-revived account in CreateAccount (#24654)](https://github.com/erigontech/erigon/commit/e6dff208c92471c66ec141a5adc4b6529bcdab73) - 2026-10-07
* [Commit] [execution/state: record the pre-tx balance in CreateAccount (#24653)](https://github.com/erigontech/erigon/commit/32087fc7a7d28fe893530a32e629ab70a23217db) - 2026-10-07
* [Commit] [execution/state: remove unused commited flag from code reads (#24431)](https://github.com/erigontech/erigon/commit/7e8140ed2fb72bc07bea84a62f0c4bdc1e5adfd6) - 2026-10-07
* [Commit] [execution/state: attribute the SelfDestructPath=false write to CreateAccount (#24621)](https://github.com/erigontech/erigon/commit/cf082a8595f5403ecd0b6aceb44c7e31798b537d) - 2026-10-07
* [Pull Request] [execution: don't take a destroyed account's nonce for a value-transfer revival](https://github.com/erigontech/erigon/pull/24705) - 2026-10-08
* [Pull Request] [execution/state, execution/stagedsync: record incarnation 0 for a destroyed account](https://github.com/erigontech/erigon/pull/24696) - 2026-10-08
* [Pull Request] [execution/state: keep a cached object's balance in step with a versioned write](https://github.com/erigontech/erigon/pull/24695) - 2026-10-08
* [Pull Request] [execution/state, execution/tests: keep the nonce of a self-destructed account across a revert](https://github.com/erigontech/erigon/pull/24701) - 2026-10-08
* [Commit] [execution/state: look up the dirty set once in reconstructCellFlags (#24625)](https://github.com/erigontech/erigon/commit/6d412173eff900d26a1ecc22508e5b8a4127a474) - 2026-10-08
* [Pull Request] [execution/state: treat slots written by the destroying tx as wiped](https://github.com/erigontech/erigon/pull/24742) - 2026-10-09
* [Review] [Review on: execution: don't revive a destroyed account with its old nonce or code hash](https://github.com/erigontech/erigon/pull/24705#pullrequestreview-5468177568) - 2026-10-09
* [Commit] [execution/state, execution/stagedsync: record incarnation 0 for a destroyed account (#24696)](https://github.com/erigontech/erigon/commit/5f5156f3cd63f27c2d185cc79ad7cbf6c764f3b1) - 2026-10-09
* [Commit] [execution/state, execution/tests: keep the nonce of a self-destructed account across a revert (#24701)](https://github.com/erigontech/erigon/commit/f6073c39668b9bd728c3f0f7615b256208fd45eb) - 2026-10-09
* [Commit] [execution/state: keep a cached object's balance in step with a versioned write (#24695)](https://github.com/erigontech/erigon/commit/0bccf35bfb5db398b9dba563d240c25603dd1ace) - 2026-10-09
* [Commit] [execution/state: keep code hash in sync with code read from version map (#24432)](https://github.com/erigontech/erigon/commit/76167d7987af908e88391a40dfd054c275c6e04d) - 2026-10-09
* [Commit] [execution/state: treat slots written by the destroying tx as wiped (#24742)](https://github.com/erigontech/erigon/commit/ec8ca9d0100fad1ff40324431e7dbecf42978d4c) - 2026-10-12
* [Commit] [execution: don't revive a destroyed account with its old nonce or code hash (#24705)](https://github.com/erigontech/erigon/commit/d9bc27f368d3d9ba05adf3deb0c37ae264207946) - 2026-10-12
* [Pull Request] [execution/state: re-read an account field whose cell appears during the record fallback](https://github.com/erigontech/erigon/pull/24874) - 2026-10-13
* [Pull Request] [execution/state: invalidate committed field reads wiped by an in-range destruct](https://github.com/erigontech/erigon/pull/24866) - 2026-10-13
* [Pull Request] [execution/cache: let a closed budgeted ByteLRU be collected](https://github.com/erigontech/erigon/pull/24867) - 2026-10-13
* [Pull Request] [execution/state: zero the burned balance in CreateAccount's synthetic read](https://github.com/erigontech/erigon/pull/24876) - 2026-10-13
* [Pull Request] [execution/stagedsync: credit both fees when the coinbase is the burnt-fee recipient](https://github.com/erigontech/erigon/pull/24879) - 2026-10-14
* [Pull Request] [execution/state, execution/stagedsync: read an EIP-8246-preserved coinbase as live in calcFees](https://github.com/erigontech/erigon/pull/24880) - 2026-10-14
* [Commit] [execution/state: let a code hash read of a fee-revived account pass validation (#24810)](https://github.com/erigontech/erigon/commit/8adf9ccd8763991419022f51d78685d4ff72c4fe) - 2026-10-13
* [Commit] [execution/stagedsync: don't keep the incarnation of a removed empty account (#24806)](https://github.com/erigontech/erigon/commit/50313d2b85d25f65b6b9f032dd939e43d6097e7b) - 2026-10-13
* [Commit] [execution/state: keep the cached account when a contract creation reverts (#24805)](https://github.com/erigontech/erigon/commit/927fdc7f4ff503248368a61d533f69f049388055) - 2026-10-13
* [Issue] [Parallel exec: keep a same-transaction create + SELFDESTRUCT internal to the transaction](https://github.com/erigontech/erigon/issues/24906) - 2026-10-14
* [Commit] [execution/stagedsync: credit both fees when the coinbase is the burnt-fee recipient (#24879)](https://github.com/erigontech/erigon/commit/362e903341f1bd32f4bbbc5150e716808d93393e) - 2026-10-14
* [Commit] [execution/cache: let a closed budgeted ByteLRU be collected (#24867)](https://github.com/erigontech/erigon/commit/6132d85b1bda91f1961e60bbd93ec440e8b46cfe) - 2026-10-14
* [Commit] [execution/state: zero the burned balance in CreateAccount's synthetic read (#24876)](https://github.com/erigontech/erigon/commit/e9fe8e7c3b95ec2c8127e9614ad650b3614ea457) - 2026-10-14
* [Commit] [execution/state: invalidate committed field reads wiped by an in-range destruct (#24866)](https://github.com/erigontech/erigon/commit/020dfe2caf33e1ca706777d23cad2b6d5003490c) - 2026-10-14
* [Commit] [execution/state, execution/stagedsync: read an EIP-8246-preserved coinbase as live in calcFees (#24880)](https://github.com/erigontech/erigon/commit/f572b3b2ac5dc0429cd84045cd6896ef67cd4b93) - 2026-10-14
* [Review] [Review on: execution/stagedsync: schedule transfers after recipient validation](https://github.com/erigontech/erigon/pull/25040#pullrequestreview-5570865955) - 2026-10-19
* [Review] [Review on: execution/vm: reuse the MULMOD reciprocal for a repeated modulus](https://github.com/erigontech/erigon/pull/25146#pullrequestreview-5596571744) - 2026-10-21
* [Review] [Review on: execution/bal, execution/stagedsync: validate the block access list of a block resumed mid-block](https://github.com/erigontech/erigon/pull/25169#pullrequestreview-5621689307) - 2026-10-22
* [Review] [Review on: execution/engineapi, execution/protocol/mdgas: reject a payload with more transactions than its gas limit allows](https://github.com/erigontech/erigon/pull/25176#pullrequestreview-5616935113) - 2026-10-22
* [Pull Request] [execution/exec, execution/state, execution/tests: remove a touched empty account before the next tx](https://github.com/erigontech/erigon/pull/25240) - 2026-10-22
* [Issue] [execution/stagedsync: the fee re-merge rewrites the coinbase balance cell at an unchanged version](https://github.com/erigontech/erigon/issues/25229) - 2026-10-22
* [Issue] [execution/state: the validator accepts a MapRead record on version equality alone](https://github.com/erigontech/erigon/issues/25228) - 2026-10-22
* [Pull Request] [execution/engineapi: check the payload header against its parent before the transaction work](https://github.com/erigontech/erigon/pull/25299) - 2026-10-24
* [Pull Request] [execution/engineapi, execution/protocol/mdgas: reject a payload with more transactions than its gas limit allows](https://github.com/erigontech/erigon/pull/25176) - 2026-10-24
* [Pull Request] [execution/bal, execution/stagedsync: validate the block access list of a block resumed mid-block](https://github.com/erigontech/erigon/pull/25169) - 2026-10-23
* [Review] [Review on: execution/exec, execution/state, execution/tests: remove a touched empty account before the next tx](https://github.com/erigontech/erigon/pull/25240#pullrequestreview-5630490382) - 2026-10-23
* [Commit] [execution/engineapi, execution/protocol/mdgas: reject a payload with more transactions than its gas limit allows (#25176)](https://github.com/erigontech/erigon/commit/5be144180858a8da5537f3037b212a74961d0711) - 2026-10-23
* [Commit] [execution/bal, execution/stagedsync: validate the block access list of a block resumed mid-block (#25169)](https://github.com/erigontech/erigon/commit/0a7733e2a8d4d5b4f4353e11fe09871a97577004) - 2026-10-23
* [Commit] [execution/state: re-read an account field whose cell appears during a fallback probe (#24874)](https://github.com/erigontech/erigon/commit/c50745e7159117d3124c7076e028b400feb13044) - 2026-10-23
* [Pull Request] [.github: build release binaries with GCC 14.2](https://github.com/erigontech/erigon/pull/25742) - 2026-11-03
* [Pull Request] [execution/state: release the account lock when a version map flush panics](https://github.com/erigontech/erigon/pull/25827) - 2026-11-06
* [Pull Request] [execution/commitment: sync an account cell's navigation path on a propagate fold](https://github.com/erigontech/erigon/pull/25814) - 2026-11-05
* [Pull Request] [execution/commitment: test fold paths that no test covered](https://github.com/erigontech/erigon/pull/25815) - 2026-11-05
* [Commit] [execution/protocol/misc: treat an overflowing blob base fee as above the reserve price (#25797)](https://github.com/erigontech/erigon/commit/603a50888a0647c79854768de28ad7d2246ae1d4) - 2026-11-05
* [Pull Request] [execution: fail a BLOCKHASH lookup that finds no ancestor header](https://github.com/erigontech/erigon/pull/25835) - 2026-11-06
* [Pull Request] [execution, node/privateapi: record a failed BLOCKHASH header read as a state read error](https://github.com/erigontech/erigon/pull/25834) - 2026-11-06
* [Review] [Review on: execution, node/privateapi: record a failed BLOCKHASH header read as a state read error](https://github.com/erigontech/erigon/pull/25834#pullrequestreview-5797894902) - 2026-11-06
* [Review] [Review on: .github: build release binaries with GCC 14.2](https://github.com/erigontech/erigon/pull/25742#pullrequestreview-5798035172) - 2026-11-06
* [Pull Request] [execution/engineapi: do not serve the body of a known bad block](https://github.com/erigontech/erigon/pull/25914) - 2026-11-08
* [Pull Request] [execution/types: remove the 10 MiB BAL RLP size cap](https://github.com/erigontech/erigon/pull/25912) - 2026-11-07
* [Pull Request] [[r3.8] execution/state: release the account lock when a version map flush panics](https://github.com/erigontech/erigon/pull/25910) - 2026-11-07
* [Pull Request] [[r3.8] execution/commitment: sync an account cell's navigation path on a propagate fold](https://github.com/erigontech/erigon/pull/25847) - 2026-11-07
* [Review] [Review on: execution/vm: route MODEXP to evmone for a 256-bit modulus and an exponent above 255](https://github.com/erigontech/erigon/pull/25859#pullrequestreview-5812458836) - 2026-11-07
* [Commit] [execution/types: remove the 10 MiB BAL RLP size cap (#25912)](https://github.com/erigontech/erigon/commit/7f5c39eaff7dfd545eed3c99a7c638e1e6a10a04) - 2026-11-08
* [Commit] [execution: fail a BLOCKHASH lookup that finds no ancestor header (#25835)](https://github.com/erigontech/erigon/commit/a9cd7f3998151a67dacd56374aea24aef1512d02) - 2026-11-07
* [Commit] [execution/state: release the account lock when a version map flush panics (#25827)](https://github.com/erigontech/erigon/commit/9509c3da6f04f9c3999c964ba2a8996bf7e85919) - 2026-11-07
* [Commit] [db/snapshotsync: keep the history of the block that execution resumes in (#25833)](https://github.com/erigontech/erigon/commit/e5a409968f13c0c58cec28d213149875843713d4) - 2026-11-07
* [Commit] [.github: build release binaries with GCC 14.2 (#25742)](https://github.com/erigontech/erigon/commit/29541b56d4b7ad2ceb9bdabf42f5c3459109bdee) - 2026-11-07
* [Commit] [execution/commitment: load the root cell's state before hashing it (#25832)](https://github.com/erigontech/erigon/commit/0a95beceeb2f783d579a62d92ec571846b70f5cb) - 2026-11-07
* [Commit] [execution, node/privateapi: record a failed BLOCKHASH header read as a state read error (#25834)](https://github.com/erigontech/erigon/commit/f1e5d3d9b2cc00756d92f0c045500d5b89de2679) - 2026-11-07
* [Commit] [execution/engineapi: do not serve the body of a known bad block (#25914)](https://github.com/erigontech/erigon/commit/362930da40926745b07732193ec0d62b9f68b034) - 2026-11-08
* [Pull Request] [execution/state: keep a BAL-seeded Done cell Done when its tx is validated](https://github.com/erigontech/erigon/pull/26087) - 2026-11-10
* [Pull Request] [execution/stagedsync: fold a block from its results when its BAL may hide a removal](https://github.com/erigontech/erigon/pull/26086) - 2026-11-10
* [Pull Request] [execution/state: keep every cell of the fee recipient Estimate until the seal](https://github.com/erigontech/erigon/pull/26089) - 2026-11-10
* [Pull Request] [execution/state: publish a same-tx create and destroy as its kept balance under EIP-8246](https://github.com/erigontech/erigon/pull/26095) - 2026-11-11
* [Pull Request] [execution/stagedsync: dispatch a bounded window for blocks without a BAL too](https://github.com/erigontech/erigon/pull/26081) - 2026-11-10
* [Commit] [execution/stagedsync: fold a block from its results when its BAL may hide a removal (#26086)](https://github.com/erigontech/erigon/commit/2eb537819404138b08c879863c2147cc54e454de) - 2026-11-11
* [Commit] [execution/state: keep a BAL-seeded Done cell Done when its tx is validated (#26087)](https://github.com/erigontech/erigon/commit/3c0a1872d3d8fd67d4a3c2281ce6f6faf046a998) - 2026-11-11
* [Commit] [execution/state: keep every cell of the fee recipient Estimate until the seal (#26089)](https://github.com/erigontech/erigon/commit/84c09c9b39838c4e1eadf257c75651f2bb3a3a4f) - 2026-11-11
* [Commit] [execution/state: write the balance of every account created from an absent base (#26018)](https://github.com/erigontech/erigon/commit/5d857bfcd6a821c980409e1b4ce10cf413155295) - 2026-11-10
* [Pull Request] [execution/state: drop the net-zero code change of an authority removed earlier in the block](https://github.com/erigontech/erigon/pull/26019) - 2026-11-13
* [Review] [Review on: execution/state: drop the net-zero code change of an authority removed earlier in the block](https://github.com/erigontech/erigon/pull/26019#pullrequestreview-5888374819) - 2026-11-13
* [Pull Request] [execution/state: keep an account absent once the tx has read its destruct](https://github.com/erigontech/erigon/pull/26009) - 2026-11-13
* [Issue] [execution/state: the in-flight flush of a destroying tx turns the seeded removal into Estimate cells](https://github.com/erigontech/erigon/issues/26286) - 2026-11-13
* [Issue] [execution/state: an absent AddressPath read stays valid after its destruct is withdrawn](https://github.com/erigontech/erigon/issues/26285) - 2026-11-13
* [Commit] [execution/state: drop the net-zero code change of an authority removed earlier in the block (#26019)](https://github.com/erigontech/erigon/commit/449bc3ff6a2c11051f70a323ce1ec1fc35d770ed) - 2026-11-13
* [Commit] [execution/state: keep an account absent once the tx has read its destruct (#26009)](https://github.com/erigontech/erigon/commit/982bb2a306935db529f1604450cd77010a12155e) - 2026-11-13
* [Pull Request] [execution/stagedsync, execution/state: reset the storage of a contract created over an account with storage](https://github.com/erigontech/erigon/pull/26324) - 2026-11-14
* [Pull Request] [execution/state: keep the seeded removal Done when the destroying tx flushes it](https://github.com/erigontech/erigon/pull/26326) - 2026-11-14
* [Commit] [execution/stagedsync, execution/state: reset the storage of a contract created over an account with storage (#26324)](https://github.com/erigontech/erigon/commit/9376313e21d96b7faeb71506b902355b023b67f1) - 2026-11-15
* [Commit] [execution/engineapi: check the payload header against its parent before the sender recovery (#25299)](https://github.com/erigontech/erigon/commit/eeb01a475f47160f59bda9e8eb65d3909653350f) - 2026-11-14
* [Commit] [execution/state: keep the seeded removal Done when the destroying tx flushes it (#26326)](https://github.com/erigontech/erigon/commit/83efdf9adaf3c701ba4f69e8ce99eca9230f9acb) - 2026-11-15
* [Commit] [execution/state: validate account reads at the BAL existence marker against the destruct (#26380)](https://github.com/erigontech/erigon/commit/203c88474d4d04488c85a91424d6662a9bac9c61) - 2026-11-16
* [Pull Request] [execution/state: skip the marker check for an account without a destruct](https://github.com/erigontech/erigon/pull/26430) - 2026-11-17
* [Review] [Review on: execution/state: skip the marker check for an account without a destruct](https://github.com/erigontech/erigon/pull/26430#pullrequestreview-5937907901) - 2026-11-17
* [Pull Request] [execution/state: read slots older than a contract creation as zero](https://github.com/erigontech/erigon/pull/26356) - 2026-11-18
* [Review] [Review on: execution/state: read slots older than a contract creation as zero](https://github.com/erigontech/erigon/pull/26356#pullrequestreview-5936188296) - 2026-11-17
* [Pull Request] [execution/state: put back the cells that seeding derives when a re-run drops a write](https://github.com/erigontech/erigon/pull/26447) - 2026-11-17
* [Review] [Review on: execution/state: put back the cells that seeding derives when a re-run drops a write](https://github.com/erigontech/erigon/pull/26447#pullrequestreview-5941089635) - 2026-11-17
* [Pull Request] [execution/state: check a non-zero balance read at a destruct against the balance cell](https://github.com/erigontech/erigon/pull/26477) - 2026-11-17
* [Issue] [execution/state: a Balance or Nonce read at a withdrawn destruct validates on its own](https://github.com/erigontech/erigon/issues/26429) - 2026-11-17
* [Issue] [execution/state: an existence read at a seeded destruct stays valid once a re-run removes the account](https://github.com/erigontech/erigon/issues/26476) - 2026-11-17
* [Issue] [execution/stagedsync: an interrupt during the commitment reports a wrong trie root or panics](https://github.com/erigontech/erigon/issues/26448) - 2026-11-17
* [Commit] [execution/state: read slots older than a contract creation as zero (#26356)](https://github.com/erigontech/erigon/commit/1677eb814b2dd19752453ee1119373b82499cedf) - 2026-11-18
* [Commit] [execution/state: skip the marker check for an account without a destruct (#26430)](https://github.com/erigontech/erigon/commit/ede283812644642aef47b592ccb63d5a6489aaa8) - 2026-11-18
* [Commit] [execution/state: check a non-zero balance read at a destruct against the balance cell (#26477)](https://github.com/erigontech/erigon/commit/079c0fac477cd4b378b1bb6d8d9993916faab928) - 2026-11-18
* [Commit] [execution/state, execution/stagedsync: keep the access list's value of a write that a re-run drops (#26395)](https://github.com/erigontech/erigon/commit/44962a3b3fddea3b29e0d7f99a363d6da2dfbb68) - 2026-11-17
* [Pull Request] [execution/state: publish the net effect of a create and destruct over an existing account](https://github.com/erigontech/erigon/pull/26491) - 2026-11-18
* [Issue] [execution/state: keep a same-tx create and destroy internal before EIP-8246, and trim the reader-side handling](https://github.com/erigontech/erigon/issues/26515) - 2026-11-18
* [Issue] [execution/state: an equal-value flush keeps a seeded cell Done and rewrites its status](https://github.com/erigontech/erigon/issues/26514) - 2026-11-18
* [Commit] [execution/state: publish the net effect of a create and destruct over an existing account (#26491)](https://github.com/erigontech/erigon/commit/e4a847f68fbb992d2b6739eead9b372d42460963) - 2026-11-19
* [Commit] [execution/state: merge the creation's storage checks and extract validateBalanceAtDestruct (#26492)](https://github.com/erigontech/erigon/commit/9df95f25f47ba9c216cd6f90413b4778d55cb0ab) - 2026-11-18
* [Review] [Review on: execution/state: fix the genesis root of allocs with a constructor](https://github.com/erigontech/erigon/pull/26595#pullrequestreview-5991581041) - 2026-11-20
* [Commit] [execution/state: put back the deleted balance of a derived removal when a re-run drops a write (#26447)](https://github.com/erigontech/erigon/commit/dc3f34f36c65c56b34daa3cf56d7046614524efa) - 2026-11-21
* [Pull Request] [execution/state: test that a drop at a revival keeps the revived account](https://github.com/erigontech/erigon/pull/26655) - 2026-11-21
* [Pull Request] [execution/engineapi, txnprovider/txpool: test the rejection of blob transactions without blob hashes](https://github.com/erigontech/erigon/pull/26745) - 2026-11-23
* [Review] [Review on: execution/engineapi, txnprovider/txpool: test the rejection of blob transactions without blob hashes](https://github.com/erigontech/erigon/pull/26745#pullrequestreview-6035340355) - 2026-11-24
* [Pull Request] [execution/state: check the re-creation behind an existence read at a seeded destruct](https://github.com/erigontech/erigon/pull/26734) - 2026-11-23
* [Pull Request] [execution/state: write no nonce for a fresh account](https://github.com/erigontech/erigon/pull/26742) - 2026-11-23
* [Review] [Review on: execution/state: keep read-only accounts flat in the BAL builder](https://github.com/erigontech/erigon/pull/26157#pullrequestreview-6030769278) - 2026-11-23
* [Commit] [execution/state: write no nonce for a fresh account (#26742)](https://github.com/erigontech/erigon/commit/4f9d99a5505bd824fdaf541b1b57cafed18758f7) - 2026-11-24
* [Commit] [execution/state: test that a drop at a revival keeps the revived account (#26655)](https://github.com/erigontech/erigon/commit/37c3cea0c8f7dc1edcd3e861c9f239ecb430fcbe) - 2026-11-23
* [Review] [Review on: execution/state: avoid repeated BAL scans for empty-account removals](https://github.com/erigontech/erigon/pull/26717#pullrequestreview-6037557468) - 2026-11-24
* [Commit] [execution/state: check the re-creation behind an existence read at a seeded destruct (#26734)](https://github.com/erigontech/erigon/commit/1916a2c03d60b8b6f0d29833002ed819de183ea0) - 2026-11-24
* [Pull Request] [go.mod: bump fastkeccak to the 2-round BMI2 loop kernel](https://github.com/erigontech/erigon/pull/26839) - 2026-11-25
* [Commit] [execution/engineapi, txnprovider/txpool: test the rejection of blob transactions without blob hashes (#26745)](https://github.com/erigontech/erigon/commit/ad82469384ac429148dab926d1d45e0a8dcb4659) - 2026-11-25
* [Commit] [go.mod: bump fastkeccak to v1.1.0 (#26929)](https://github.com/erigontech/erigon/commit/bb867db342292c231e43a2af319824eb348683a2) - 2026-11-27
* [Commit] [go.mod: bump fastkeccak to the 2-round BMI2 loop kernel (#26839)](https://github.com/erigontech/erigon/commit/8d597b12784c6c5873f9532c9860c5e1db6715b3) - 2026-11-27
* [Pull Request] [[stacked on #27056] execution/vm: send MODEXP with small exponents and 33-192-byte moduli to evmone](https://github.com/erigontech/erigon/pull/27057) - 2026-11-29
* [Pull Request] [go.mod, Makefile, docs: bump evmone to v0.26.0, build C++ deps with NDEBUG](https://github.com/erigontech/erigon/pull/27056) - 2026-11-29
* [Pull Request] [execution/state: invalidate a field read whose cell a re-run drops](https://github.com/erigontech/erigon/pull/27103) - 2026-11-30
* [Issue] [Parallel execution: make validation follow the read path](https://github.com/erigontech/erigon/issues/27105) - 2026-11-30
* [Commit] [go.mod, Makefile, docs: bump evmone to v0.26.0, build C++ deps with NDEBUG (#27056)](https://github.com/erigontech/erigon/commit/e84ea483ea0b6b6e402bf2b3d87732399c6bd33c) - 2026-12-01
* [Review] [Review on: execution/state: publish no storage origin for a contract the tx created](https://github.com/erigontech/erigon/pull/26823#pullrequestreview-6151912562) - 2026-12-02
* [Issue] [execution/stagedsync: the read-set parent state can take a created contract's fresh storage as a slot's pre-block value](https://github.com/erigontech/erigon/issues/27208) - 2026-12-02
* [Issue] [execution/state: a storage read before CreateAccount, or inside a reverted create frame, keeps serving the tx](https://github.com/erigontech/erigon/issues/27207) - 2026-12-02
* [Issue] [cl/phase1/network: flaky TestBackwardBeaconDownloaderRefetchesPrefetchedRangeFromAnotherFork depends on ticker timing](https://github.com/erigontech/erigon/issues/27201) - 2026-12-02
* [Issue] [execution/execmodule: TestValidateChainAcceptsPayloadBeyondBatchSize depends on goroutine scheduling (fails with -cpu=1)](https://github.com/erigontech/erigon/issues/27199) - 2026-12-02
* [Commit] [execution/state: invalidate a field read whose cell a re-run drops (#27103)](https://github.com/erigontech/erigon/commit/65ee2024e061ca3396b5c4c89d8976a3f5417f2f) - 2026-12-02
* [Commit] [execution/vm: send MODEXP with small exponents and 33-192-byte moduli to evmone (#27057)](https://github.com/erigontech/erigon/commit/37ec9dc2b011bb05a30e248c7109b4cb5768d9e9) - 2026-12-02
* [Review] [Review on: execution/state: re-version an equal balance write with another status](https://github.com/erigontech/erigon/pull/26784#pullrequestreview-6168964095) - 2026-12-03
* [Pull Request] [execution/state: publish no storage origin for a contract the tx created](https://github.com/erigontech/erigon/pull/26823) - 2026-12-03
* [Commit] [execution/state: publish no storage origin for a contract the tx created (#26823)](https://github.com/erigontech/erigon/commit/0094f11822774b23ed51270021d486f30f291134) - 2026-12-03
* [Commit] [execution/state: re-version an equal balance write with another status (#26784)](https://github.com/erigontech/erigon/commit/4c9a24eec7773c05d50bee306ed653eec1b64b24) - 2026-12-06
* [Pull Request] [ci: build with GCC 14 or newer on Linux](https://github.com/erigontech/erigon/pull/27194) - 2026-12-13
* [Commit] [ci: build with GCC 14 or newer on Linux (#27194)](https://github.com/erigontech/erigon/commit/e616a968a16378a6aff13aea20e93ea2e0d8ea6e) - 2026-12-13
[ethereum/eips](https://github.com/ethereum/eips)
* [Commit] [Update EIP-8037: add Gary Rong as co-author](https://github.com/ethereum/EIPs/commit/5d012887e611d295d800a2031f6af9119f4f0737) - 2026-10-02
* [Commit] [Update EIP-8037: add Spencer Taylor-Brown as co-author](https://github.com/ethereum/EIPs/commit/eb9f828d6d80800c9823b34d47b0c8e46e06c463) - 2026-10-02

* [Pull Request] [Update EIP-8141: name the zero scope APPROVE_SCOPE_NONE](https://github.com/ethereum/EIPs/pull/12909) - 2026-12-11
* [Pull Request] [Update EIP-8141: approve only in VERIFY frames](https://github.com/ethereum/EIPs/pull/12907) - 2026-12-11
* [Pull Request] [Update EIP-8141: apply EIP-6780 per frame](https://github.com/ethereum/EIPs/pull/12898) - 2026-12-10
* [Review] [Review on: Update EIP-8141: ban SELFDESTRUCT in frame transactions](https://github.com/ethereum/EIPs/pull/12946#pullrequestreview-6387399992) - 2026-12-17
* [Pull Request] [Update EIP-8141: document replay through an address collision](https://github.com/ethereum/EIPs/pull/12951) - 2026-12-17
[ethereum/evmone](https://github.com/ethereum/evmone)
* [Pull Request] [Implement EIP-8037 transaction gas limit cap](https://github.com/ipsilon/evmone/pull/1744) - 2026-10-05
* [Pull Request] [state: Revert a failed block-start system call](https://github.com/ipsilon/evmone/pull/1745) - 2026-10-05
* [Commit] [Implement EIP-2780: "Resource-based intrinsic transaction gas" (#1733)](https://github.com/ipsilon/evmone/commit/9c6f891709c9fe983a2bf552bbf64c8da69e9fde) - 2026-10-05
* [Pull Request] [state: Use designated initializers for the transaction context](https://github.com/ipsilon/evmone/pull/1749) - 2026-10-06
* [Pull Request] [state: Fix comments of the transaction gas accounting](https://github.com/ipsilon/evmone/pull/1748) - 2026-10-06
* [Pull Request] [Implement EIP-8282: "Builder Execution Requests"](https://github.com/ipsilon/evmone/pull/1747) - 2026-10-06
* [Pull Request] [ci: Run only the tests@v21.0.0 execution-specs tests](https://github.com/ipsilon/evmone/pull/1746) - 2026-10-06
* [Issue] [state: Don't load a storage slot whose cold access is not paid](https://github.com/ipsilon/evmone/issues/1750) - 2026-10-06
* [Commit] [state: Use designated initializers for the transaction context (#1749)](https://github.com/ipsilon/evmone/commit/937d4530c7bb4c6f37eb88e1e0f9e2ce79479dc9) - 2026-10-06
* [Commit] [state: Fix comments of the transaction gas accounting (#1748)](https://github.com/ipsilon/evmone/commit/df9578652bd117d242d2599ab9d37ccbb6ab6709) - 2026-10-06
* [Commit] [Implement EIP-8282: "Builder Execution Requests" (#1747)](https://github.com/ipsilon/evmone/commit/b47bdefc1484c7b458b856c61c7c6210645868ce) - 2026-10-06
* [Commit] [state: Revert a failed block-start system call (#1745)](https://github.com/ipsilon/evmone/commit/fd502791c6aeef32ab24aaa3101795577c990069) - 2026-10-06
* [Commit] [Implement EIP-8037 transaction gas limit limit (#1744)](https://github.com/ipsilon/evmone/commit/25193cba2363fc8da7748a1c6b268ae6ff09a0cc) - 2026-10-06
* [Commit] [ci: Run only the tests@v21.0.0 execution-specs tests (#1746)](https://github.com/ipsilon/evmone/commit/ffd3a311fa39c15c599eb9d64389497b35904c97) - 2026-10-06
* [Pull Request] [Implement EIP-7928: "Block-Level Access Lists"](https://github.com/ipsilon/evmone/pull/1752) - 2026-10-07
* [Pull Request] [state: Journal account creation in State::get_or_create()](https://github.com/ipsilon/evmone/pull/1751) - 2026-10-07
* [Commit] [state: Replace State::find() with the nonexistent account flag (#1712)](https://github.com/ipsilon/evmone/commit/39425f364d67b6d0ab17fdaa325d807258bf3ed7) - 2026-10-07
* [Commit] [state: Journal account creation in State::get_or_create() (#1751)](https://github.com/ipsilon/evmone/commit/f282290eaaf4138924a44de1a43c9a91f3f3042d) - 2026-10-07
* [Pull Request] [ci: Upgrade execution-specs tests to tests@v21.0.1](https://github.com/ipsilon/evmone/pull/1754) - 2026-10-08
* [Pull Request] [evm: Read the account also for a 0-byte EXTCODECOPY](https://github.com/ipsilon/evmone/pull/1753) - 2026-10-08
* [Commit] [ci: Upgrade execution-specs tests to tests@v21.0.1 (#1754)](https://github.com/ipsilon/evmone/commit/abdddefab4e45bf7233aad5d7c8a66b567d66b63) - 2026-10-08
* [Pull Request] [state: Warm accounts and storage slots without loading them](https://github.com/ipsilon/evmone/pull/1757) - 2026-10-12
* [Pull Request] [state: Read the system contract code through the State](https://github.com/ipsilon/evmone/pull/1756) - 2026-10-12
* [Pull Request] [test: Apply the withdrawals before the block-end system calls](https://github.com/ipsilon/evmone/pull/1755) - 2026-10-12
* [Commit] [state: Read the system contract code through the State (#1756)](https://github.com/ipsilon/evmone/commit/201a8f3d8991d1fbbc9c530ed099f5c43fdf1ae6) - 2026-10-12
* [Commit] [test: Apply the withdrawals before the block-end system calls (#1755)](https://github.com/ipsilon/evmone/commit/fff0e98245c558c1a98fd25ac8dcb945bf2faa93) - 2026-10-12
* [Commit] [evm: Read the account also for a 0-byte EXTCODECOPY (#1753)](https://github.com/ipsilon/evmone/commit/c2d54b02f2ecb5e5340c018a943baf20e2614f4f) - 2026-10-12
* [Pull Request] [t8n: Output the block access list](https://github.com/ipsilon/evmone/pull/1758) - 2026-10-13
* [Review] [Review on: t8n: Output the block access list](https://github.com/ipsilon/evmone/pull/1758#pullrequestreview-5510118176) - 2026-10-13
* [Pull Request] [state: Avoid the journal size division in rollback()](https://github.com/ipsilon/evmone/pull/1763) - 2026-10-13
* [Pull Request] [state: Clear the create flags in the create rollback](https://github.com/ipsilon/evmone/pull/1762) - 2026-10-13
* [Pull Request] [build: Drop the AppleClang 15 workarounds](https://github.com/ipsilon/evmone/pull/1764) - 2026-10-13
* [Pull Request] [test: Cache the code hash in TestAccount](https://github.com/ipsilon/evmone/pull/1761) - 2026-10-13
* [Pull Request] [state: Journal accounts by pointer](https://github.com/ipsilon/evmone/pull/1760) - 2026-10-13
* [Pull Request] [test: Fuzz the execution-specs state tests](https://github.com/ipsilon/evmone/pull/1759) - 2026-10-13
* [Review] [Review on: Implement EIP-7928: "Block-Level Access Lists"](https://github.com/ipsilon/evmone/pull/1752#pullrequestreview-5502828646) - 2026-10-13
* [Review] [Review on: state: Warm accounts and storage slots without loading them](https://github.com/ipsilon/evmone/pull/1757#pullrequestreview-5500179437) - 2026-10-13
* [Commit] [state: Avoid the journal size division in rollback() (#1763)](https://github.com/ipsilon/evmone/commit/273b09a809b1161d0ba05ef2a2698c9c84d8aace) - 2026-10-13
* [Commit] [state: Clear the create flags in the create rollback (#1762)](https://github.com/ipsilon/evmone/commit/e18dd126b1375a6af8d10691f01b94e542ca3891) - 2026-10-13
* [Commit] [build: Drop the AppleClang 15 workarounds (#1764)](https://github.com/ipsilon/evmone/commit/80f4e520f82d266d0e6bcb3ed8c56ed09e944ecb) - 2026-10-13
* [Commit] [test: Cache the code hash in TestAccount (#1761)](https://github.com/ipsilon/evmone/commit/48be562838fcbf2a86a960d1ee429136422bf567) - 2026-10-13
* [Commit] [state: Journal accounts by pointer (#1760)](https://github.com/ipsilon/evmone/commit/0b0551064b5228a527dddbf4a39fa52231301bc6) - 2026-10-13
* [Commit] [Implement EIP-7928: "Block-Level Access Lists" (#1752)](https://github.com/ipsilon/evmone/commit/e0a1a725cae90081b9d213799a06fe1a83b6808d) - 2026-10-13
* [Commit] [state: Warm accounts and storage slots without loading them (#1757)](https://github.com/ipsilon/evmone/commit/d5c371af821c4d00cea0c95aced748f38aa282d7) - 2026-10-13

* [Pull Request] [bench: Add shift benchmarks with mainnet shift amounts](https://github.com/ipsilon/evmone/pull/1768) - 2026-10-14
* [Pull Request] [changelog: List changes for the 0.25.0 release](https://github.com/ipsilon/evmone/pull/1766) - 2026-10-14
* [Review] [Review on: changelog: List changes for the 0.25.0 release](https://github.com/ipsilon/evmone/pull/1766#pullrequestreview-5515906436) - 2026-10-14
* [Pull Request] [state: Keep the block-end system calls diff on a request failure](https://github.com/ipsilon/evmone/pull/1767) - 2026-10-14
* [Review] [Review on: t8n: Output the block access list](https://github.com/ipsilon/evmone/pull/1758#pullrequestreview-5513887835) - 2026-10-14
* [Issue] [state: a failed block-end system call keeps its state changes in the returned diff](https://github.com/ipsilon/evmone/issues/1765) - 2026-10-14
* [Commit] [evmone 0.25.0](https://github.com/ipsilon/evmone/commit/e675712b0ce3c908f873dcc4e8944efbaedd0d07) - 2026-10-14
* [Commit] [changelog: List changes for the 0.25.0 release (#1766)](https://github.com/ipsilon/evmone/commit/3de543645fb71e25d669a407bff9ea3f1a946638) - 2026-10-14
* [Commit] [t8n: Output the block access list (#1758)](https://github.com/ipsilon/evmone/commit/c084c0bcf9bb78ab27f824c689d0fcde48fccfc5) - 2026-10-14
* [Pull Request] [keccak: Use Armv8.2 SHA3 instructions on Apple silicon](https://github.com/ipsilon/evmone/pull/1773) - 2026-10-21
* [Pull Request] [ci: Add native riscv64 build on GitHub Actions](https://github.com/ipsilon/evmone/pull/1772) - 2026-10-21
* [Pull Request] [keccak: Compute theta column parities inside chi](https://github.com/ipsilon/evmone/pull/1771) - 2026-10-21
* [Pull Request] [evm: Pass the execution context to execute()](https://github.com/ipsilon/evmone/pull/1770) - 2026-10-21
* [Commit] [Convert keccak.c to C++ (#1696)](https://github.com/ipsilon/evmone/commit/e0bb527ef10d0c078b3f8c9593a9ce5136edb04d) - 2026-10-21
* [Commit] [keccak: Compute theta column parities inside chi (#1771)](https://github.com/ipsilon/evmone/commit/7699a50c637f67ef696c6b9eac3c7131d1f2642a) - 2026-10-21
* [Pull Request] [keccak: Use shared int_bytes.hpp helpers and constexpr dispatch](https://github.com/ipsilon/evmone/pull/1775) - 2026-10-22
* [Pull Request] [keccak: Use std::rotl](https://github.com/ipsilon/evmone/pull/1774) - 2026-10-22
* [Commit] [keccak: Use shared int_bytes.hpp helpers and constexpr dispatch (#1775)](https://github.com/ipsilon/evmone/commit/04128677cc460742a13057c83d68e132c8b212ee) - 2026-10-22
* [Commit] [keccak: Use Armv8.2 SHA3 instructions on Apple silicon (#1773)](https://github.com/ipsilon/evmone/commit/763bb899d8d2088cc2f346f4c4be6c6e69dde94e) - 2026-10-22
* [Commit] [keccak: Use std::rotl (#1774)](https://github.com/ipsilon/evmone/commit/2e98da43913a02f467956e8ac3099d87edd136bf) - 2026-10-22
* [Commit] [ci: Add native riscv64 build on GitHub Actions (#1772)](https://github.com/ipsilon/evmone/commit/f977b199657957577c8370427342a52b719b8ce1) - 2026-10-22
* [Pull Request] [cmake: Build with -fcf-protection=return on Linux x86-64](https://github.com/ipsilon/evmone/pull/649) - 2026-10-23
* [Commit] [cmake: Build with -fcf-protection=return on Linux x86-64 (#649)](https://github.com/ipsilon/evmone/commit/ffb01f26a0c29e7a7e88e598f4fcd94c8460fb6f) - 2026-10-23
* [Pull Request] [ci: Run CodSpeed with GCC 15 on Ubuntu 26.04](https://github.com/ipsilon/evmone/pull/1798) - 2026-11-01
* [Pull Request] [AGENTS: Keep compiler behavior out of doc comments](https://github.com/ipsilon/evmone/pull/1802) - 2026-11-01
* [Pull Request] [crypto: Refactor RIPEMD-160 functions for inlining](https://github.com/ipsilon/evmone/pull/1800) - 2026-11-01
* [Pull Request] [evm: Push 64-bit values to the stack without a temporary](https://github.com/ipsilon/evmone/pull/1799) - 2026-11-01
* [Pull Request] [crypto: Fix the modexp AMM comment and explain the bound](https://github.com/ipsilon/evmone/pull/1797) - 2026-11-01
* [Issue] [modexp: GCC 15 and 16 keep the addmul() product in a stack slot](https://github.com/ipsilon/evmone/issues/1801) - 2026-11-01
* [Commit] [crypto: Refactor RIPEMD-160 functions for inlining (#1800)](https://github.com/ipsilon/evmone/commit/8411c60e9c70d4c36653f8d1f2886cd3adcacac6) - 2026-11-01
* [Commit] [evm: Push 64-bit values to the stack without a temporary (#1799)](https://github.com/ipsilon/evmone/commit/f73ca7745d41f1668d0bb36bfc0e1aa08b5e6ef4) - 2026-11-01
* [Commit] [crypto: Fix the modexp AMM comment and explain the bound (#1797)](https://github.com/ipsilon/evmone/commit/1775e4d5f3fed19a94b37343b5a9bf2ef21b6b7e) - 2026-11-01
* [Pull Request] [crypto: Use unsigned __int128 in multiply-accumulate with GCC](https://github.com/ipsilon/evmone/pull/1803) - 2026-11-02
* [Commit] [AGENTS: Extend review, writing, commit and build guidelines (#1802)](https://github.com/ipsilon/evmone/commit/e0ce62b0f7bdbeffb61ca3d58c13de17257a2fe6) - 2026-11-02
* [Pull Request] [crypto: Multiply by 9 with a single reduction in the ksi product](https://github.com/ipsilon/evmone/pull/1804) - 2026-11-03
* [Pull Request] [crypto: Use INTX_REQUIRE for modexp preconditions](https://github.com/ipsilon/evmone/pull/1794) - 2026-11-03
* [Commit] [crypto: Specialize the Fq2 multiplication by ksi (#1648)](https://github.com/ipsilon/evmone/commit/d018ceebb24da8571e29b85ec51899085c2245f7) - 2026-11-03
* [Commit] [crypto: Use INTX_REQUIRE for modexp preconditions (#1794)](https://github.com/ipsilon/evmone/commit/291889f49e7e99e27472d88e330b42fc38358a48) - 2026-11-03
* [Commit] [ci: Run CodSpeed with GCC 15 on Ubuntu 26.04 (#1798)](https://github.com/ipsilon/evmone/commit/7ca3b5a014c748e10640d26c104206865838da7c) - 2026-11-03
* [Commit] [crypto: Use unsigned __int128 in multiply-accumulate with GCC (#1803)](https://github.com/ipsilon/evmone/commit/07f5d5a2f9362f411398f73153ce920c10af9108) - 2026-11-03
* [Commit] [crypto: Share the seed addchain between the point and Fq12 powers (#1640)](https://github.com/ipsilon/evmone/commit/7c237c3d292dbc981bc9eec8f77d5db6e1e35e0c) - 2026-11-04
* [Pull Request] [crypto: Compute modular inverses with safegcd](https://github.com/ipsilon/evmone/pull/1806) - 2026-11-06
* [Pull Request] [EXP: use the 2-power modulus structure (exponent reduction + 2-adic log/exp)](https://github.com/ipsilon/evmone/pull/1805) - 2026-11-06
* [Review] [Review on: Fix set_option for opcode.count](https://github.com/ipsilon/evmone/pull/1810#pullrequestreview-5814539435) - 2026-11-07
* [Pull Request] [test: Compute the RLP length prefix in a 64-bit word](https://github.com/ipsilon/evmone/pull/1811) - 2026-11-07
* [Pull Request] [AGENTS: Extend review guidelines](https://github.com/ipsilon/evmone/pull/1809) - 2026-11-07
* [Pull Request] [test: Encode RLP lengths above 16 MiB](https://github.com/ipsilon/evmone/pull/1807) - 2026-11-07
* [Issue] [crypto: Keep the safegcd 128-bit sums out of intx::uint128](https://github.com/ipsilon/evmone/issues/1808) - 2026-11-07
* [Pull Request] [test: Add modular inversion tests](https://github.com/ipsilon/evmone/pull/1812) - 2026-11-09
* [Commit] [test: Add modular inversion tests (#1812)](https://github.com/ipsilon/evmone/commit/6fb712f3035cb2aa29e810728f11dfb3d786b81e) - 2026-11-09
* [Issue] [baseline: Decide which instruction implementations to inline into the dispatch loop](https://github.com/ipsilon/evmone/issues/1813) - 2026-11-13
* [Pull Request] [test: Avoid copying JSON strings in the test loaders](https://github.com/ipsilon/evmone/pull/1817) - 2026-11-16
* [Pull Request] [test: Avoid copying RLP-encoded strings](https://github.com/ipsilon/evmone/pull/1816) - 2026-11-16
* [Pull Request] [cmake: Align the Baseline interpreter's labels to 32 bytes with GCC](https://github.com/ipsilon/evmone/pull/1815) - 2026-11-16
* [Pull Request] [cmake: Raise GCC's inline budget for the Baseline interpreter](https://github.com/ipsilon/evmone/pull/1814) - 2026-11-16
* [Commit] [cmake: Raise GCC's inline budget for the Baseline interpreter (#1814)](https://github.com/ipsilon/evmone/commit/ba92871e91a749651adbc69927a6eac8a090dbb2) - 2026-11-16
* [Pull Request] [crypto: Make the secp256r1 order arithmetic static constexpr](https://github.com/ipsilon/evmone/pull/1821) - 2026-11-17
* [Issue] [secp256r1: verify() computes R² mod n at run time](https://github.com/ipsilon/evmone/issues/1819) - 2026-11-17
* [Issue] [modexp: use intx::shl() and intx::shr()](https://github.com/ipsilon/evmone/issues/1820) - 2026-11-17
* [Issue] [SIGNEXTEND: branches on the byte index](https://github.com/ipsilon/evmone/issues/1818) - 2026-11-17
* [Commit] [test: Avoid copying RLP-encoded strings (#1816)](https://github.com/ipsilon/evmone/commit/0a50c913b5bf862553a93c0b9b81b2ef96cfb6ff) - 2026-11-17
* [Commit] [crypto: Make the secp256r1 order arithmetic static constexpr (#1821)](https://github.com/ipsilon/evmone/commit/815edd7f137c579ce6794c222a1f8887c8a73455) - 2026-11-17
* [Pull Request] [evmone: Require exact size of EIP-7702 delegation designator](https://github.com/ipsilon/evmone/pull/1822) - 2026-11-18
* [Pull Request] [evm: Drop the zero divisor checks of the division instructions](https://github.com/ipsilon/evmone/pull/1826) - 2026-11-19
* [Pull Request] [ci: Run the CodSpeed fixtures of tests-benchmark@v0.0.11](https://github.com/ipsilon/evmone/pull/1823) - 2026-11-19
* [Issue] [state: EIP-3607 sender check exempts delegation designations before Prague](https://github.com/ipsilon/evmone/issues/1825) - 2026-11-19
* [Issue] [state: Transaction destination is delegated before Prague](https://github.com/ipsilon/evmone/issues/1824) - 2026-11-19
* [Commit] [ci: Run the CodSpeed fixtures of tests-benchmark@v0.0.11 (#1823)](https://github.com/ipsilon/evmone/commit/848e1f02308ab3d04e89bb8f519fedbf0228291c) - 2026-11-19
* [Pull Request] [cmake: Align the JUMPDEST analysis loop to 64 bytes with clang](https://github.com/ipsilon/evmone/pull/1827) - 2026-11-22
* [Issue] [Code alignment of the Baseline dispatch and the JUMPDEST analysis loop](https://github.com/ipsilon/evmone/issues/1828) - 2026-11-22
* [Pull Request] [build: Upgrade intx to 0.16.0](https://github.com/ipsilon/evmone/pull/1834) - 2026-11-23
* [Pull Request] [ci: Unpack only the execution-specs test formats that evmone runs](https://github.com/ipsilon/evmone/pull/1835) - 2026-11-23
* [Pull Request] [crypto: Compute only the high word of the Montgomery reduction product](https://github.com/ipsilon/evmone/pull/1833) - 2026-11-23
* [Pull Request] [build: Raise the minimum GCC version to 12](https://github.com/ipsilon/evmone/pull/1832) - 2026-11-23
* [Pull Request] [ci: Upgrade execution-specs tests to tests@v21.0.3](https://github.com/ipsilon/evmone/pull/1831) - 2026-11-23
* [Pull Request] [test: Load legacy transactions with chain ids over 64 bits](https://github.com/ipsilon/evmone/pull/1829) - 2026-11-23
* [Review] [Review on: test: Load legacy transactions with chain ids over 64 bits](https://github.com/ipsilon/evmone/pull/1829#pullrequestreview-6025553359) - 2026-11-23
* [Pull Request] [ci: Add the self-hosted runner's pod configuration](https://github.com/ipsilon/evmone/pull/1830) - 2026-11-23
* [Commit] [build: Upgrade intx to 0.16.0 (#1834)](https://github.com/ipsilon/evmone/commit/176986402a96b50d83ee4aea5d861849240d5cab) - 2026-11-24
* [Commit] [crypto: Compute only the high word of the Montgomery reduction product (#1833)](https://github.com/ipsilon/evmone/commit/4b3a0fbc03c99816f21824b6c2a0528a370b5364) - 2026-11-23
* [Commit] [ci: Unpack only the execution-specs test formats that evmone runs (#1835)](https://github.com/ipsilon/evmone/commit/5ab2fc25d6c2135aa930b39ec0025ff1e3c628f9) - 2026-11-23
* [Commit] [build: Raise the minimum GCC version to 12 (#1832)](https://github.com/ipsilon/evmone/commit/99a712625c9da7a9ed467c76b71c4085391e93be) - 2026-11-23
* [Commit] [ci: Upgrade execution-specs tests to tests@v21.0.3 (#1831)](https://github.com/ipsilon/evmone/commit/461597e53e33daa0e23f92da336ab334bc7da545) - 2026-11-23
* [Commit] [test: Load legacy transactions with chain ids over 64 bits (#1829)](https://github.com/ipsilon/evmone/commit/79d6fa83057f4fed5f15417f6cfe9520cc7175eb) - 2026-11-23
* [Commit] [ci: Add the self-hosted runner's pod configuration (#1830)](https://github.com/ipsilon/evmone/commit/5d0fe39f8cb6e6e7315f13e683dcb567148fa7c1) - 2026-11-23
* [Issue] [Review the GCC inlining limits of all source files](https://github.com/ipsilon/evmone/issues/1836) - 2026-11-24
* [Pull Request] [crypto: Check the p256verify signature without inverting Z](https://github.com/ipsilon/evmone/pull/1838) - 2026-11-25
* [Review] [Review on: docs: update the README usage and precompiles sections](https://github.com/ipsilon/evmone/pull/1837#pullrequestreview-6055656110) - 2026-11-25
* [Review] [Review on: crypto: Compute modular inverses with safegcd](https://github.com/ipsilon/evmone/pull/1806#pullrequestreview-6056484876) - 2026-11-25
* [Commit] [AGENTS: Extend review, writing, commit and testing guidelines (#1809)](https://github.com/ipsilon/evmone/commit/ba22a659174e6121c0be3de2fcdcd26c50616867) - 2026-11-25
* [Commit] [crypto: Compute modular inverses with safegcd (#1806)](https://github.com/ipsilon/evmone/commit/682d674b03281130dc632dcf4ab4e8601ea1ee08) - 2026-11-25
* [Pull Request] [tidy: Remove redundant typename and lambda parameter list](https://github.com/ipsilon/evmone/pull/1843) - 2026-11-26
* [Pull Request] [build: Keep the sanitizer flags for Google Benchmark](https://github.com/ipsilon/evmone/pull/1841) - 2026-11-26
* [Pull Request] [tidy: Replace C-style casts](https://github.com/ipsilon/evmone/pull/1842) - 2026-11-26
* [Review] [Review on: docs: Update the README usage, precompiles and Docker sections](https://github.com/ipsilon/evmone/pull/1837#pullrequestreview-6080008021) - 2026-11-26
* [Review] [Review on: crypto: Check the p256verify signature without inverting Z](https://github.com/ipsilon/evmone/pull/1838#pullrequestreview-6076834195) - 2026-11-26
* [Pull Request] [crypto: Add a P-256 test with Q = −G and update TODOs](https://github.com/ipsilon/evmone/pull/1840) - 2026-11-26
* [Pull Request] [keccak: Reorder the chi outputs for better scheduling](https://github.com/ipsilon/evmone/pull/1839) - 2026-11-26
* [Commit] [crypto: Check the p256verify signature without inverting Z (#1838)](https://github.com/ipsilon/evmone/commit/f547b13b17a9e34c34a839f2a3c7241decca9330) - 2026-11-26
* [Commit] [crypto: Add a P-256 test with Q = −G and update TODOs (#1840)](https://github.com/ipsilon/evmone/commit/d20e6fd2efa6040b071724570591fa706ac6e72a) - 2026-11-26
* [Commit] [evmone: Require exact size of EIP-7702 delegation designation (#1822)](https://github.com/ipsilon/evmone/commit/5d7c430c6fd3c69c9a7fd9a80ee06bdf4ce503bb) - 2026-11-26
* [Commit] [test: Encode RLP lengths above 16 MiB (#1807)](https://github.com/ipsilon/evmone/commit/e7b348b728b2c2b9512fba69e145a9911263a093) - 2026-11-26
* [Commit] [keccak: Reorder the chi outputs for better scheduling (#1839)](https://github.com/ipsilon/evmone/commit/5a062cd821640b561e99d8aedc8aa6010023ac46) - 2026-11-26
* [Pull Request] [Use C++23 library features](https://github.com/ipsilon/evmone/pull/1854) - 2026-11-27
* [Pull Request] [cmake: Build with C++23](https://github.com/ipsilon/evmone/pull/1852) - 2026-11-27
* [Pull Request] [Use C++23 library features](https://github.com/ipsilon/evmone/pull/1853) - 2026-11-27
* [Pull Request] [ci: Change main git branch master→main](https://github.com/ipsilon/evmone/pull/1851) - 2026-11-27
* [Pull Request] [ci: Upgrade cpp-build-env images to version 26](https://github.com/ipsilon/evmone/pull/1848) - 2026-11-27
* [Issue] [Report code size and assembly changes on PRs](https://github.com/ipsilon/evmone/issues/1849) - 2026-11-27
* [Issue] [Enable Clang 23 lifetime safety warnings](https://github.com/ipsilon/evmone/issues/1846) - 2026-11-27
* [Issue] [Run clang-tidy on all project headers](https://github.com/ipsilon/evmone/issues/1844) - 2026-11-27
* [Commit] [ci: Change main git branch master→main (#1851)](https://github.com/ipsilon/evmone/commit/e7b340cf1025fafa6237b4c07e7c2f0b5ae8ed8b) - 2026-11-27
* [Commit] [evmone 0.26.0](https://github.com/ipsilon/evmone/commit/ec946179872b3b9827b855e52b0840c4ea4cb165) - 2026-11-27
* [Commit] [changelog: List changes for the 0.26.0 release (#1850)](https://github.com/ipsilon/evmone/commit/1fd02e5b767e7f2cb68ce2513337596267459f5b) - 2026-11-27
* [Commit] [tidy: Declare the local auto variables const (#1847)](https://github.com/ipsilon/evmone/commit/780999d20437674604c64f38b1a821c0d9395e63) - 2026-11-27
* [Commit] [tidy: Move file-local definitions to anonymous namespaces (#1845)](https://github.com/ipsilon/evmone/commit/35fdfde27617d95f1e22e4a16f7ec41098999923) - 2026-11-27
* [Commit] [tidy: Remove redundant typename and lambda parameter list (#1843)](https://github.com/ipsilon/evmone/commit/91992f355342494408531a27be2174ed28cbd657) - 2026-11-27
* [Commit] [tidy: Replace C-style casts (#1842)](https://github.com/ipsilon/evmone/commit/cfcf797d84d31e0c4759f041f1947d2620e27743) - 2026-11-27
* [Commit] [build: Keep the sanitizer flags for Google Benchmark (#1841)](https://github.com/ipsilon/evmone/commit/f149ba6986ac3c25b31d3735f784238a71dfdd9f) - 2026-11-27
* [Pull Request] [ci: Minimize the fuzzing corpus before caching it](https://github.com/ipsilon/evmone/pull/1856) - 2026-11-28
* [Issue] [MSVC Debug build fails unit tests](https://github.com/ipsilon/evmone/issues/1855) - 2026-11-28
* [Commit] [Use C++23 library features (#1854)](https://github.com/ipsilon/evmone/commit/0e5336a836eb88a95d843e31166c7e85584d3502) - 2026-11-28
* [Commit] [cmake: Build with C++23 (#1852)](https://github.com/ipsilon/evmone/commit/a1de7e719c273fe5215dff97064ea8077fd9dfde) - 2026-11-28
* [Pull Request] [cmake: Enable the Clang lifetime safety warnings](https://github.com/ipsilon/evmone/pull/1859) - 2026-11-29
* [Review] [Review on: cmake: Enable the Clang lifetime safety warnings](https://github.com/ipsilon/evmone/pull/1859#pullrequestreview-6104763767) - 2026-11-29
* [Pull Request] [ci: Test the MSVC Debug build on GitHub Actions](https://github.com/ipsilon/evmone/pull/1860) - 2026-11-29
* [Pull Request] [crypto: Copy the modexp input through the span it fills](https://github.com/ipsilon/evmone/pull/1863) - 2026-11-29
* [Pull Request] [cmake: Upgrade Hunter to v0.26.12](https://github.com/ipsilon/evmone/pull/1861) - 2026-11-29
* [Pull Request] [tidy: Check all project headers](https://github.com/ipsilon/evmone/pull/1862) - 2026-11-29
* [Pull Request] [ci: Run clang-tidy on GitHub Actions](https://github.com/ipsilon/evmone/pull/1858) - 2026-11-29
* [Pull Request] [test: Drop the clang-analyzer ignores of the benchmarks](https://github.com/ipsilon/evmone/pull/1383) - 2026-11-29
* [Commit] [cmake: Upgrade Hunter to v0.26.12 (#1861)](https://github.com/ipsilon/evmone/commit/91cbfd0e8787fb6e295620cc320ce989b76f4ad0) - 2026-11-29
* [Commit] [test: Drop the clang-analyzer ignores of the benchmarks (#1383)](https://github.com/ipsilon/evmone/commit/1cf62166bb4ac04cc062a916f0b72773da5073af) - 2026-11-29
* [Commit] [ci: Align the fuzzing job with intx (#1856)](https://github.com/ipsilon/evmone/commit/62caf652c08e3356f5f74f9b009318f9dd11384e) - 2026-11-29
* [Commit] [ci: Upgrade cpp-build-env images to version 26 (#1848)](https://github.com/ipsilon/evmone/commit/5e579ecf3e1b842677e6613959f9ba045316d05e) - 2026-11-29
* [Pull Request] [test: Create the unit test VMs once per test suite](https://github.com/ipsilon/evmone/pull/1871) - 2026-12-01
* [Review] [Review on: test: Create the unit test VMs once per test suite](https://github.com/ipsilon/evmone/pull/1871#pullrequestreview-6131578744) - 2026-12-01
* [Review] [Review on: evm: Introduce VM context](https://github.com/ipsilon/evmone/pull/1770#pullrequestreview-6115760419) - 2026-11-30
* [Pull Request] [Use C++23 static call operators](https://github.com/ipsilon/evmone/pull/1870) - 2026-12-01
* [Pull Request] [evm: Find the execution state by comparing pointers](https://github.com/ipsilon/evmone/pull/1787) - 2026-11-30
* [Commit] [test: Create the unit test VMs once per test suite (#1871)](https://github.com/ipsilon/evmone/commit/8417554ff41ce33d918aee5505777ce7f39bac83) - 2026-12-01
* [Commit] [evm: Find the execution state by comparing pointers (#1787)](https://github.com/ipsilon/evmone/commit/d1b35e52dfd9ed57c8e3707f8ee922475244acf1) - 2026-11-30
* [Commit] [ci: Test the MSVC Debug build on GitHub Actions (#1860)](https://github.com/ipsilon/evmone/commit/44c8543752ffe774cd2a3a55135b94f98d9628ef) - 2026-11-30
* [Pull Request] [evm: Place the EVM stacks and memories in segments of the VM context](https://github.com/ipsilon/evmone/pull/1878) - 2026-12-02
* [Pull Request] [evm: Reset the execution state in the VM context](https://github.com/ipsilon/evmone/pull/1877) - 2026-12-02
* [Pull Request] [advanced: Execute with the execution states of the VM context](https://github.com/ipsilon/evmone/pull/1874) - 2026-12-02
* [Review] [Review on: evm: Introduce VM context](https://github.com/ipsilon/evmone/pull/1770#pullrequestreview-6140143899) - 2026-12-01
* [Issue] [Advanced does not implement DUPN, SWAPN and EXCHANGE (EIP-8024)](https://github.com/ipsilon/evmone/issues/1876) - 2026-12-02
* [Issue] [Advanced skips state accesses that the block access list records (Amsterdam)](https://github.com/ipsilon/evmone/issues/1875) - 2026-12-02
* [Issue] [Undefined behavior when evmc::bytes32 arrays cross the C API](https://github.com/ipsilon/evmone/issues/1873) - 2026-12-01
* [Commit] [advanced: Execute with the execution states of the VM context (#1874)](https://github.com/ipsilon/evmone/commit/f46d16df2c6af14af697a200a60880d2ccf23d6c) - 2026-12-02
* [Commit] [evm: Introduce VM context (#1770)](https://github.com/ipsilon/evmone/commit/2722e281fb251f8d9f6bc5caf670724df39005e2) - 2026-12-02
* [Pull Request] [evm: Add abort_unless() for API contract violations in all builds](https://github.com/ipsilon/evmone/pull/1884) - 2026-12-03
* [Review] [Review on: evm: Add abort_unless() for API contract violations in all builds](https://github.com/ipsilon/evmone/pull/1884#pullrequestreview-6172094506) - 2026-12-03
* [Pull Request] [crypto: Rename ProjPoint to JacobianPoint](https://github.com/ipsilon/evmone/pull/1882) - 2026-12-03
* [Pull Request] [ci: Run fuzzing on a 4-CPU CircleCI machine and collect its coverage](https://github.com/ipsilon/evmone/pull/1883) - 2026-12-03
* [Review] [Review on: ci: Run fuzzing on a 4-CPU CircleCI machine and collect its coverage](https://github.com/ipsilon/evmone/pull/1883#pullrequestreview-6170868833) - 2026-12-03
* [Issue] [test: State tests of the BPO forks get the Osaka or Amsterdam blob parameters](https://github.com/ipsilon/evmone/issues/1881) - 2026-12-03
* [Issue] [t8n: The hash of a transaction with a chain id over 64 bits is computed from the substituted values](https://github.com/ipsilon/evmone/issues/1880) - 2026-12-03
* [Issue] [t8n: A legacy transaction with v over 64 bits and no chainId is executed](https://github.com/ipsilon/evmone/issues/1879) - 2026-12-03
* [Commit] [evm: Add abort_unless() for API contract violations in all builds (#1884)](https://github.com/ipsilon/evmone/commit/455496193705d8f5274a479188fccba59a50e76f) - 2026-12-03
* [Commit] [crypto: Rename ProjPoint to JacobianPoint (#1882)](https://github.com/ipsilon/evmone/commit/04408c0c882f218c8f5915a77b85e7c96e958860) - 2026-12-03
* [Commit] [ci: Run fuzzing on a 4-CPU CircleCI machine and collect its coverage (#1883)](https://github.com/ipsilon/evmone/commit/6c755ee16d37e5a145938c0bd58cd3112314920b) - 2026-12-03
* [Commit] [crypto: Rename ModArith conversions to to_internal() and from_internal() (#1666)](https://github.com/ipsilon/evmone/commit/2dca512a884196c2c6eb897239f2f52ec17592c1) - 2026-12-03
* [Pull Request] [crypto: Multiply Fq6 elements by gamma with one operator](https://github.com/ipsilon/evmone/pull/1886) - 2026-12-04
* [Pull Request] [crypto: Index extension field elements and build them from coefficients](https://github.com/ipsilon/evmone/pull/1885) - 2026-12-04
* [Commit] [crypto: Index extension field elements and build them from coefficients (#1885)](https://github.com/ipsilon/evmone/commit/bffb7c446830134d333db0624798c37846e43bb3) - 2026-12-04
* [Pull Request] [evm: Check the call depth against a constant](https://github.com/ipsilon/evmone/pull/1889) - 2026-12-04
* [Pull Request] [crypto: Add G2 points with the generic ecc::add()](https://github.com/ipsilon/evmone/pull/1892) - 2026-12-04
* [Pull Request] [crypto: Evaluate the Miller loop doubling lines at P](https://github.com/ipsilon/evmone/pull/1891) - 2026-12-04
* [Pull Request] [ci: Build only the tested targets on RISC-V](https://github.com/ipsilon/evmone/pull/1890) - 2026-12-04
* [Pull Request] [crypto: Return the Miller loop lines as values](https://github.com/ipsilon/evmone/pull/1888) - 2026-12-04
* [Pull Request] [build: Disable the GCC IPA-CP cloning in pairing.cpp](https://github.com/ipsilon/evmone/pull/1887) - 2026-12-04
* [Commit] [evm: Check the call depth against a constant (#1889)](https://github.com/ipsilon/evmone/commit/d97e95ca1707a77ff6a8b564cb81ced4f5c3236c) - 2026-12-04
* [Commit] [crypto: Add G2 points with the generic ecc::add() (#1892)](https://github.com/ipsilon/evmone/commit/bdd69127cdb60e97d2f4a0855688857747619b75) - 2026-12-04
* [Commit] [crypto: Evaluate the Miller loop doubling lines at P (#1891)](https://github.com/ipsilon/evmone/commit/4d707c0baa795b48f3cf04b36eb3630eeb55135a) - 2026-12-04
* [Commit] [ci: Build only the tested targets on RISC-V (#1890)](https://github.com/ipsilon/evmone/commit/06467e2bc603f1333fc14febedcefe1d63cd3192) - 2026-12-04
* [Commit] [crypto: Return the Miller loop lines as values (#1888)](https://github.com/ipsilon/evmone/commit/fc70b97f829b7a8d24217479dd3a848dc81496b4) - 2026-12-04
* [Commit] [build: Disable the GCC IPA-CP cloning in pairing.cpp (#1887)](https://github.com/ipsilon/evmone/commit/454148b13f1d51fd6461950dfb7f940f7fb0c5e9) - 2026-12-04
* [Commit] [crypto: Multiply Fq6 elements by gamma with one operator (#1886)](https://github.com/ipsilon/evmone/commit/34a362e56b90ba557888dfe6c0062571e93b6f6a) - 2026-12-04
* [Pull Request] [evm: Inline the execution state lookup](https://github.com/ipsilon/evmone/pull/1893) - 2026-12-05
* [Commit] [evm: Inline the execution state lookup (#1893)](https://github.com/ipsilon/evmone/commit/ea69f36751081f2d4de619c1a27aab89beeb8199) - 2026-12-05
* [Pull Request] [evm: Poison the segments for AddressSanitizer](https://github.com/ipsilon/evmone/pull/1895) - 2026-12-06
* [Issue] [Try the optimizations from the pairing and elliptic curve papers](https://github.com/ipsilon/evmone/issues/1894) - 2026-12-06
* [Pull Request] [crypto: Compute the BLS12-381 pairing check in one Miller loop](https://github.com/ipsilon/evmone/pull/1901) - 2026-12-07
* [Pull Request] [crypto: Reduce BLS12-381 multiplication scalars modulo the group order](https://github.com/ipsilon/evmone/pull/1900) - 2026-12-07
* [Pull Request] [evmc: Return the output as a view](https://github.com/ipsilon/evmone/pull/1899) - 2026-12-07
* [Pull Request] [state: Keep the precompile output in the VM context](https://github.com/ipsilon/evmone/pull/1898) - 2026-12-07
* [Pull Request] [bench: Execute the benchmarks with 500M gas](https://github.com/ipsilon/evmone/pull/1897) - 2026-12-07
* [Commit] [evmc: Return the output as a view (#1899)](https://github.com/ipsilon/evmone/commit/a6894ecd891851a1d9f282f600507983b04ce57a) - 2026-12-07
* [Commit] [state: Keep the precompile output in the VM context (#1898)](https://github.com/ipsilon/evmone/commit/02f6dfccb192e5e5369cc3fdef40fff0a44d1638) - 2026-12-07
* [Commit] [bench: Execute the benchmarks with 500M gas (#1897)](https://github.com/ipsilon/evmone/commit/173941b3569b18c78825b33b7efe6a17fbab5491) - 2026-12-07
* [Pull Request] [state: Add the Revision type to the public API](https://github.com/ipsilon/evmone/pull/1902) - 2026-12-08
* [Pull Request] [state: Use the Revision type in test/state](https://github.com/ipsilon/evmone/pull/1904) - 2026-12-08
* [Pull Request] [build: Select the blst ADX code at run time](https://github.com/ipsilon/evmone/pull/1906) - 2026-12-09
* [Pull Request] [precompiles: Fix the modexp modulus offset for long inputs](https://github.com/ipsilon/evmone/pull/1905) - 2026-12-09
* [Pull Request] [crypto: Decode the BN254 precompile inputs in the library](https://github.com/ipsilon/evmone/pull/1903) - 2026-12-08
* [Commit] [crypto: Decode the BN254 precompile inputs in the library (#1903)](https://github.com/ipsilon/evmone/commit/f1c279a70b88fecb53a6858e8f58e475fbde295a) - 2026-12-08
* [Commit] [crypto: Compute the BLS12-381 pairing check in one Miller loop (#1901)](https://github.com/ipsilon/evmone/commit/d684433572611c435de5c71df359b5855298487e) - 2026-12-08
* [Commit] [crypto: Reduce BLS12-381 multiplication scalars modulo the group order (#1900)](https://github.com/ipsilon/evmone/commit/67a815bb8cde5f93755cb0e8adea3a51d2d248ff) - 2026-12-08
* [Pull Request] [test: Configure the VM through its C++ interface](https://github.com/ipsilon/evmone/pull/1921) - 2026-12-10
* [Pull Request] [evmc: Remove evmc::VM](https://github.com/ipsilon/evmone/pull/1920) - 2026-12-10
* [Pull Request] [crypto: Copy the 4-word modexp multiplication result word by word](https://github.com/ipsilon/evmone/pull/1911) - 2026-12-09
* [Pull Request] [evm: Declare the VM in the public API](https://github.com/ipsilon/evmone/pull/1919) - 2026-12-10
* [Pull Request] [evm: Add the EVMONE_EXPORT macro](https://github.com/ipsilon/evmone/pull/1918) - 2026-12-10
* [Pull Request] [build: Raise the minimum Clang version to 19](https://github.com/ipsilon/evmone/pull/1914) - 2026-12-09
* [Pull Request] [evm: Make Amsterdam the latest stable revision](https://github.com/ipsilon/evmone/pull/1917) - 2026-12-10
* [Pull Request] [evmc: Replace evmc_revision with Revision](https://github.com/ipsilon/evmone/pull/1913) - 2026-12-09
* [Pull Request] [test: Name the revisions in the test utilities](https://github.com/ipsilon/evmone/pull/1910) - 2026-12-09
* [Pull Request] [test: Export the state tests with the current fork names](https://github.com/ipsilon/evmone/pull/1912) - 2026-12-09
* [Pull Request] [test: Use the Revision type in the VM tests](https://github.com/ipsilon/evmone/pull/1909) - 2026-12-09
* [Pull Request] [evm: Use the Revision type in the VM](https://github.com/ipsilon/evmone/pull/1908) - 2026-12-09
* [Commit] [test: Configure the VM through its C++ interface (#1921)](https://github.com/ipsilon/evmone/commit/12825d8454c5f1ee1d73a8107883b229ebb82795) - 2026-12-10
* [Commit] [evmc: Remove evmc::VM (#1920)](https://github.com/ipsilon/evmone/commit/723992672c8fd0ad08bc6fd3da4bd122605fafd0) - 2026-12-10
* [Commit] [crypto: Copy the 4-word modexp multiplication result word by word (#1911)](https://github.com/ipsilon/evmone/commit/1e55377640abb0ba7f623a17e0ccc7a0c8bf1c71) - 2026-12-10
* [Commit] [evm: Declare the VM in the public API (#1919)](https://github.com/ipsilon/evmone/commit/ebdfa0718f101ab6af9ca04729b44ea87f86ad1c) - 2026-12-10
* [Commit] [evm: Add the EVMONE_EXPORT macro (#1918)](https://github.com/ipsilon/evmone/commit/a40bea3cf65d1e2d1d6be708581122f1e034557f) - 2026-12-10
* [Commit] [evm: Make Amsterdam the latest stable revision (#1917)](https://github.com/ipsilon/evmone/commit/4e64a2a0a6125d4ccb0c9b6208296173aea0cf81) - 2026-12-10
* [Commit] [build: Raise the minimum Clang version to 19 (#1914)](https://github.com/ipsilon/evmone/commit/3f0dcdaf75231875b580b9f3aa39d75068edad5a) - 2026-12-10
* [Commit] [evmc: Replace evmc_revision with Revision (#1913)](https://github.com/ipsilon/evmone/commit/75231a8f57a544fea8311a242e3bdb85a14e67ce) - 2026-12-09
* [Commit] [test: Name the revisions in the test utilities (#1910)](https://github.com/ipsilon/evmone/commit/3b44b1697d60f917e3526fc184d0a4036d49a542) - 2026-12-09
* [Commit] [test: Export the state tests with the current fork names (#1912)](https://github.com/ipsilon/evmone/commit/6a70ebed5f76e36d82ebdb1ea5e0a4559c7b8215) - 2026-12-09
* [Commit] [test: Use the Revision type in the VM tests (#1909)](https://github.com/ipsilon/evmone/commit/4bb861cb67ca56729db90918c88793c42f7c4d95) - 2026-12-09
* [Commit] [evm: Use the Revision type in the VM (#1908)](https://github.com/ipsilon/evmone/commit/856d656bc2a9bcefe8953f40203cfafddd3ef93b) - 2026-12-09
* [Pull Request] [crypto: Unroll the modexp multiplication of 1 to 4 words](https://github.com/ipsilon/evmone/pull/1922) - 2026-12-11
* [Pull Request] [state: Add the Address type to the public API](https://github.com/ipsilon/evmone/pull/1923) - 2026-12-11
* [Pull Request] [state: Use the Address type in the state code](https://github.com/ipsilon/evmone/pull/1924) - 2026-12-16
* [Review] [Review on: state: Add the Address type to the public API](https://github.com/ipsilon/evmone/pull/1923#pullrequestreview-6367539837) - 2026-12-16
* [Commit] [state: Add the Address type to the public API (#1923)](https://github.com/ipsilon/evmone/commit/e5eb0df89182f4bc86fcae9723e15f0c6bab21c4) - 2026-12-16
* [Pull Request] [state: Compare addresses by words, as EVMC does](https://github.com/ipsilon/evmone/pull/1925) - 2026-12-16
* [Commit] [state: Compare addresses by words, as EVMC does (#1925)](https://github.com/ipsilon/evmone/commit/d48a42a6985eb6d185a4c474fa9c2ad17dc716be) - 2026-12-16
* [Pull Request] [evm: Add version() to the public API](https://github.com/ipsilon/evmone/pull/1938) - 2026-12-18
* [Pull Request] [crypto: Multiply the modexp values of 5+ words in 4-word blocks](https://github.com/ipsilon/evmone/pull/1935) - 2026-12-17
* [Review] [Review on: crypto: Multiply the modexp values of 5+ words in 4-word blocks](https://github.com/ipsilon/evmone/pull/1935#pullrequestreview-6402101067) - 2026-12-17
* [Pull Request] [state: Use the Bytes32 and Hash types in the state code](https://github.com/ipsilon/evmone/pull/1936) - 2026-12-17
* [Review] [Review on: state: Use the Bytes32 and Hash types in the state code](https://github.com/ipsilon/evmone/pull/1936#pullrequestreview-6401751515) - 2026-12-17
* [Pull Request] [state: Load the CALL value once and compare it with zero as a number](https://github.com/ipsilon/evmone/pull/1937) - 2026-12-17
* [Pull Request] [state: Deduplicate the address padding helper as pad_to_bytes32()](https://github.com/ipsilon/evmone/pull/1934) - 2026-12-17
* [Review] [Review on: state: Deduplicate the address padding helper as pad_to_bytes32()](https://github.com/ipsilon/evmone/pull/1934#pullrequestreview-6397766188) - 2026-12-17
* [Pull Request] [evmc: Delete byte_traits::length() to stop strlen() on byte arrays](https://github.com/ipsilon/evmone/pull/1933) - 2026-12-17
* [Pull Request] [crypto: Always inline the 1- to 4-word modexp multiplication in Clang](https://github.com/ipsilon/evmone/pull/1931) - 2026-12-17
* [Pull Request] [state: Take byte spans in keccak256() and the trie helpers](https://github.com/ipsilon/evmone/pull/1932) - 2026-12-17
* [Pull Request] [state: Add the Bytes32 and Hash types to the public API](https://github.com/ipsilon/evmone/pull/1929) - 2026-12-17
* [Pull Request] [crypto: Unroll the RIPEMD-160 lines with a new unroll<N>() helper](https://github.com/ipsilon/evmone/pull/1928) - 2026-12-17
* [Pull Request] [state: Check the precompile address range by words](https://github.com/ipsilon/evmone/pull/1927) - 2026-12-17
* [Pull Request] [Use C++23 std::to_underlying()](https://github.com/ipsilon/evmone/pull/1926) - 2026-12-17
* [Issue] [state: The hashes of storage keys and addresses collide for small and chosen values](https://github.com/ipsilon/evmone/issues/1930) - 2026-12-17
* [Commit] [state: Use the Bytes32 and Hash types in the state code (#1936)](https://github.com/ipsilon/evmone/commit/0ea08b8f98faa6048af6b966208a40a4e52232c6) - 2026-12-17
* [Commit] [state: Load the CALL value once and compare it with zero as a number (#1937)](https://github.com/ipsilon/evmone/commit/a6b34640b86a892757cc0e1403910be35b8339d6) - 2026-12-17
* [Commit] [state: Deduplicate the address padding helper as pad_to_bytes32() (#1934)](https://github.com/ipsilon/evmone/commit/296614964185ce5d515d4270e61c273c16b954d1) - 2026-12-17
* [Commit] [evmc: Delete byte_traits::length() to stop strlen() on byte arrays (#1933)](https://github.com/ipsilon/evmone/commit/9b769e2bf98dd6286bb21f41481f1339f50dd1e6) - 2026-12-17
* [Commit] [crypto: Always inline the 1- to 4-word modexp multiplication in Clang (#1931)](https://github.com/ipsilon/evmone/commit/c4a3ca8f6a9e24623e501b7702be56f14d839bda) - 2026-12-17
* [Commit] [state: Take byte spans in keccak256() and the trie helpers (#1932)](https://github.com/ipsilon/evmone/commit/5d6b6d25eb6b0c0b6906fee378885d06583f04d6) - 2026-12-17
* [Commit] [state: Add the Bytes32 and Hash types to the public API (#1929)](https://github.com/ipsilon/evmone/commit/93c491b0e68ab8fcc8812e6109e4258d0af175f0) - 2026-12-17
* [Commit] [crypto: Unroll the modexp multiplication of 1 to 4 words (#1922)](https://github.com/ipsilon/evmone/commit/ae0672ef77ab38582541dda7cbb6ba9ec5c9b3fd) - 2026-12-17
* [Commit] [state: Use the Address type in the state code (#1924)](https://github.com/ipsilon/evmone/commit/12f590456fddea0d073cf1da739b2e1ba92cf3d2) - 2026-12-17
* [Commit] [crypto: Unroll the RIPEMD-160 lines with a new unroll<N>() helper (#1928)](https://github.com/ipsilon/evmone/commit/ac70edae0326ef23a274a54bebbe6b91ec5c7186) - 2026-12-17
* [Commit] [state: Check the precompile address range by words (#1927)](https://github.com/ipsilon/evmone/commit/171aaf71a02e2a80fa0402de2c9313aa2c80bcf6) - 2026-12-17
* [Commit] [Use C++23 std::to_underlying() (#1926)](https://github.com/ipsilon/evmone/commit/c5acbcc30effa7bb83a8ffbb5a9fdb5e820d289b) - 2026-12-17
* [Pull Request] [crypto: Multiply the modexp values of 5+ words with BMI2 and ADX](https://github.com/ipsilon/evmone/pull/1945) - 2026-12-18
* [Pull Request] [evm: Keep the execution state on the native stack](https://github.com/ipsilon/evmone/pull/1943) - 2026-12-18
* [Pull Request] [evm: Pass the instruction function to invoke() as a template argument](https://github.com/ipsilon/evmone/pull/1944) - 2026-12-18
* [Pull Request] [evm: Read the return data from the call result](https://github.com/ipsilon/evmone/pull/1942) - 2026-12-18
* [Pull Request] [crypto: Add in place in the span addmul()](https://github.com/ipsilon/evmone/pull/1941) - 2026-12-18
* [Pull Request] [build: Remove the unused evmone-buildinfo library](https://github.com/ipsilon/evmone/pull/1940) - 2026-12-18
* [Pull Request] [build: Remove stale main.cpp from unittests' version define](https://github.com/ipsilon/evmone/pull/1939) - 2026-12-18
* [Commit] [evm: Pass the instruction function to invoke() as a template argument (#1944)](https://github.com/ipsilon/evmone/commit/297b48f6cfeefab51e77251c0fbce1c25a995018) - 2026-12-18
* [Commit] [evm: Read the return data from the call result (#1942)](https://github.com/ipsilon/evmone/commit/bebeb0aedb8b9b3a03d3d75030efce659e0199d8) - 2026-12-18
* [Commit] [crypto: Add in place in the span addmul() (#1941)](https://github.com/ipsilon/evmone/commit/73c5a105b11197baea1848268573d24e6b7ef095) - 2026-12-18
* [Commit] [crypto: Multiply the modexp values of 5+ words in 4-word blocks (#1935)](https://github.com/ipsilon/evmone/commit/3d0ae79b8a7b80808cf122f8789a32d5845b74d1) - 2026-12-18
* [Commit] [build: Remove the unused evmone-buildinfo library (#1940)](https://github.com/ipsilon/evmone/commit/037d940501364974275f981b4801c26d2301808d) - 2026-12-18
* [Commit] [build: Remove stale main.cpp from unittests' version define (#1939)](https://github.com/ipsilon/evmone/commit/ab90e8fbf2c6c6bc9e3ae08550f8af9820e084d0) - 2026-12-18
* [Commit] [evm: Add version() to the public API (#1938)](https://github.com/ipsilon/evmone/commit/88d9da7b563e3fb81cf34dd74a652c850fe14775) - 2026-12-18
* [Pull Request] [ci: Run the modexp execution-specs tests without ADX](https://github.com/ipsilon/evmone/pull/1951) - 2026-12-21
* [Pull Request] [evm: Cache the transaction context in the VM context](https://github.com/ipsilon/evmone/pull/1949) - 2026-12-21
* [Pull Request] [test: Check the return data after a large memory expansion](https://github.com/ipsilon/evmone/pull/1948) - 2026-12-21
* [Commit] [evm: Cache the transaction context in the VM context (#1949)](https://github.com/ipsilon/evmone/commit/a23f7e3147a2d292c99b906a0218b24b1feea0e6) - 2026-12-21
* [Commit] [test: Check the return data after a large memory expansion (#1948)](https://github.com/ipsilon/evmone/commit/230fe15fc245aeffb4d6cd5861e79ce0f93e1720) - 2026-12-21
* [Commit] [evm: Keep the execution state on the native stack (#1943)](https://github.com/ipsilon/evmone/commit/532bb18db6747c31372f0e537b5461283544c9fc) - 2026-12-21
* [Review] [Review on: evm: Place the EVM stacks and memories in segments of the VM context](https://github.com/ipsilon/evmone/pull/1878#pullrequestreview-6462506607) - 2026-12-22
* [Pull Request] [crypto: Use the intx shr() to load the modulus of modexp](https://github.com/ipsilon/evmone/pull/1960) - 2026-12-22
* [Pull Request] [crypto: Correct the input size limits of modexp](https://github.com/ipsilon/evmone/pull/1959) - 2026-12-22
* [Pull Request] [state: Return the top-level call output in the transaction receipt](https://github.com/ipsilon/evmone/pull/1958) - 2026-12-22
* [Pull Request] [crypto: Speed up modexp for even moduli](https://github.com/ipsilon/evmone/pull/1952) - 2026-12-22
* [Pull Request] [crypto: Remove invalid assertion from ecc::add()](https://github.com/ipsilon/evmone/pull/1957) - 2026-12-22
* [Pull Request] [build: Disable scanning for C++ modules](https://github.com/ipsilon/evmone/pull/1956) - 2026-12-22
* [Review] [Review on: build: Require CMake 3.28](https://github.com/ipsilon/evmone/pull/1954#pullrequestreview-6463030151) - 2026-12-22
* [Pull Request] [ci: Report the execution-specs tests coverage of all VM files](https://github.com/ipsilon/evmone/pull/1953) - 2026-12-22
* [Commit] [crypto: Correct the input size limits of modexp (#1959)](https://github.com/ipsilon/evmone/commit/2666ad322f4cc331034e636a4d38a5035f1d706c) - 2026-12-22
* [Commit] [crypto: Remove invalid assertion from ecc::add() (#1957)](https://github.com/ipsilon/evmone/commit/b5260d1c7527541af1bd476c549c1f0409682794) - 2026-12-22
* [Commit] [build: Disable scanning for C++ modules (#1956)](https://github.com/ipsilon/evmone/commit/f757dbd1ef402cf8e95d32f94e646157b0b4dd06) - 2026-12-22
* [Commit] [ci: Report the execution-specs tests coverage of all VM files (#1953)](https://github.com/ipsilon/evmone/commit/534c51003e7f4f1950a46f9f90177ab7934b421f) - 2026-12-22
* [Pull Request] [crypto: Swap the operands in the upper chunks of modexp](https://github.com/ipsilon/evmone/pull/1963) - 2026-12-23
* [Review] [Review on: build: Add the EVMONE_TOOLING_LIBS option](https://github.com/ipsilon/evmone/pull/1955#pullrequestreview-6479191790) - 2026-12-23
* [Pull Request] [build: Upgrade intx to 0.16.1](https://github.com/ipsilon/evmone/pull/1962) - 2026-12-23
* [Pull Request] [bench: Remove the standalone realloc() benchmark](https://github.com/ipsilon/evmone/pull/1961) - 2026-12-23
* [Commit] [state: Return the top-level call output in the transaction receipt (#1958)](https://github.com/ipsilon/evmone/commit/be2bba83c76e1caabbdbfa239e2c5580e06be60a) - 2026-12-23
* [Commit] [crypto: Speed up modexp for even moduli (#1952)](https://github.com/ipsilon/evmone/commit/d78522b552ab84fbaee8c572b8d926f805637264) - 2026-12-23
* [Commit] [build: Upgrade intx to 0.16.1 (#1962)](https://github.com/ipsilon/evmone/commit/aeac8c3ff3755665fc40ff2d4e01d30b4b1e29c8) - 2026-12-23
* [Commit] [bench: Remove the standalone realloc() benchmark (#1961)](https://github.com/ipsilon/evmone/commit/38eeaed0613eea46f7236528137b8f72d0d39264) - 2026-12-23
* [Commit] [crypto: Use the intx shr() to load the modulus of modexp (#1960)](https://github.com/ipsilon/evmone/commit/ab6e10a705623d956469db538bb16bc67a6c5f18) - 2026-12-23
* [Commit] [evm: Place the EVM stacks and memories in segments of the VM context (#1878)](https://github.com/ipsilon/evmone/commit/2eb34abfcc3fa431b4727a6c6c2bd09f6dc0a199) - 2026-12-23
* [Pull Request] [ci: Pin and verify the downloads and actions used in CI](https://github.com/ipsilon/evmone/pull/1966) - 2026-12-27
* [Pull Request] [state: Default the code hash in StateView::Account to the empty code](https://github.com/ipsilon/evmone/pull/1965) - 2026-12-27
* [Pull Request] [ci: Enable ADX in CodSpeed's Valgrind](https://github.com/ipsilon/evmone/pull/1967) - 2026-12-31
* [Commit] [ci: Pin and verify the downloads and actions used in CI (#1966)](https://github.com/ipsilon/evmone/commit/70614f9dc52ce2c1c8f061b6e58452420cb8799c) - 2026-12-31
[ethereum/execution-specs](https://github.com/ethereum/execution-specs)
* [Pull Request] [feat(test-benchmark): add stacked storage commit benchmark](https://github.com/ethereum/execution-specs/pull/3811) - 2026-10-13

* [Commit] [feat(test-benchmark): add stacked storage commit benchmark (#3811)](https://github.com/ethereum/execution-specs/commit/30418b707cf32ce03823224a5717f4d09da6eaef) - 2026-10-19
* [Pull Request] [feat(test-benchmark): fill test_mod with distinct MOD chains](https://github.com/ethereum/execution-specs/pull/3963) - 2026-11-06
* [Pull Request] [fix(spec-specs,test-evm-tools,test-specs,test-types,tests): skip IL txs that would exceed the block size limit](https://github.com/ethereum/execution-specs/pull/4041) - 2026-11-20
* [Pull Request] [fix(tests): let only the invalid immediate abort DUPN and SWAPN](https://github.com/ethereum/execution-specs/pull/4062) - 2026-11-24
* [Pull Request] [feat(tests): test deposit log layout words with high bits set](https://github.com/ethereum/execution-specs/pull/4063) - 2026-11-24
* [Pull Request] [feat(tests): test SIGNEXTEND from every byte position](https://github.com/ethereum/execution-specs/pull/4061) - 2026-11-24
* [Pull Request] [feat(tests): test CALLDATALOAD at offsets of 2^64 and above](https://github.com/ethereum/execution-specs/pull/4059) - 2026-11-24
* [Pull Request] [feat(tests): test CALLDATACOPY past the calldata end keeps later memory](https://github.com/ethereum/execution-specs/pull/4060) - 2026-11-24
* [Pull Request] [feat(tests): test the code size limit from its activation](https://github.com/ethereum/execution-specs/pull/4058) - 2026-11-24
* [Pull Request] [feat(tests): test a touch after a failed create over an empty account](https://github.com/ethereum/execution-specs/pull/4055) - 2026-11-24
* [Issue] [spec: limit the RIPEMD-160 (0x03) touch exception to Spurious Dragon](https://github.com/ethereum/execution-specs/issues/4057) - 2026-11-24
* [Issue] [fix(test-specs): fill errors on non-EIP modules when the checkout path contains eip<N>](https://github.com/ethereum/execution-specs/issues/4054) - 2026-11-24
* [Issue] [fix(test-forks): param-level valid_from with a fork-covariant marker drops earlier forks for all params](https://github.com/ethereum/execution-specs/issues/4053) - 2026-11-24
* [Commit] [fix(tests): let only the invalid immediate abort DUPN and SWAPN (#4062)](https://github.com/ethereum/execution-specs/commit/1041d13f2f35b46d4c004678314ed3de3378c562) - 2026-11-25
* [Commit] [feat(tests): test deposit log layout words with high bits set (#4063)](https://github.com/ethereum/execution-specs/commit/2fedc2ed5acf4edd95e70dace9d18fee2596f5a1) - 2026-11-25
* [Pull Request] [fix(test-benchmark): compare same-sign operands in the SLT/SGT benchmarks](https://github.com/ethereum/execution-specs/pull/4065) - 2026-11-25
* [Pull Request] [feat(tests): test p256verify r with r + n at or above p](https://github.com/ethereum/execution-specs/pull/4072) - 2026-11-25
* [Pull Request] [feat(test-benchmark): take the comparison benchmark operand from PUSH31](https://github.com/ethereum/execution-specs/pull/4067) - 2026-11-25
* [Pull Request] [feat(test-benchmark): benchmark comparisons with varying operands](https://github.com/ethereum/execution-specs/pull/4066) - 2026-11-25
* [Issue] [p256verify: no test catches a missing or off-by-one r + n < p check](https://github.com/ethereum/execution-specs/issues/4071) - 2026-11-25
* [Commit] [feat(tests): test CALLDATALOAD at offsets of 2^64 and above (#4059)](https://github.com/ethereum/execution-specs/commit/b7e5b4bda2e1e62004b491dd74f119fe6622f0b3) - 2026-11-25
* [Commit] [feat(tests): test CALLDATACOPY past the calldata end keeps later memory (#4060)](https://github.com/ethereum/execution-specs/commit/f7c70ecdd1319f169cebe43bf0b9fe0cf3a33d46) - 2026-11-25
* [Commit] [feat(tests): test SIGNEXTEND from every byte position (#4061)](https://github.com/ethereum/execution-specs/commit/858d77ab144bfb33bdd0f59918f3680272a0b592) - 2026-11-25
* [Commit] [fix(test-benchmark): compare same-sign operands in the SLT/SGT benchmarks (#4065)](https://github.com/ethereum/execution-specs/commit/dbfd33f3e7ef96102990f54918e0d262f99ef14a) - 2026-11-26
* [Commit] [feat(tests): test the code size limit from its activation (#4058)](https://github.com/ethereum/execution-specs/commit/088f8b0e4f1d4b60422b8c2d4465db8e98ce25d1) - 2026-11-27
* [Pull Request] [fix(test-benchmark): benchmark MCOPY with overlapping ranges](https://github.com/ethereum/execution-specs/pull/4122) - 2026-12-03
* [Pull Request] [fix(test-benchmark): benchmark EXP with chained dense exponents](https://github.com/ethereum/execution-specs/pull/4119) - 2026-12-03
* [Pull Request] [fix(test-benchmark): benchmark shifts with random values](https://github.com/ethereum/execution-specs/pull/4116) - 2026-12-03
* [Commit] [fix(test-benchmark): benchmark shifts with random values (#4116)](https://github.com/ethereum/execution-specs/commit/2d92885e23f40070289dbc69a4720d207850428f) - 2026-12-03
* [Pull Request] [feat(test-benchmark): let attack_block be an iterable of blocks](https://github.com/ethereum/execution-specs/pull/4129) - 2026-12-04
* [Pull Request] [fix(test-benchmark): benchmark memory access at stepping offsets](https://github.com/ethereum/execution-specs/pull/4126) - 2026-12-04
* [Commit] [fix(test-benchmark): benchmark MCOPY with overlapping ranges (#4122)](https://github.com/ethereum/execution-specs/commit/34746b506b84d656a709c09cd7d23d0ef9e749f8) - 2026-12-04
* [Commit] [fix(test-benchmark): benchmark EXP with chained dense exponents (#4119)](https://github.com/ethereum/execution-specs/commit/5f14b1fb9d0599c4064ea59d61e4144d7a20204a) - 2026-12-07
* [Commit] [fix(test-benchmark): benchmark memory access at stepping offsets (#4126)](https://github.com/ethereum/execution-specs/commit/46d8e06bef9d41095009ee2eafddd0df7cd35a74) - 2026-12-07
* [Pull Request] [refactor(test-benchmark): build two more benchmark loops with JumpLoopGenerator](https://github.com/ethereum/execution-specs/pull/4136) - 2026-12-07
* [Commit] [feat(test-benchmark): make the GT benchmark results unpredictable (#4067)](https://github.com/ethereum/execution-specs/commit/a2584a14c0dc05403d5a1837695cc14ecad9feb2) - 2026-12-07
* [Pull Request] [fix(test-benchmark): use constant offsets in copy benchmarks](https://github.com/ethereum/execution-specs/pull/4153) - 2026-12-09
* [Pull Request] [feat(tests): add BLS12_PAIRING cases with 18 pairs not at infinity](https://github.com/ethereum/execution-specs/pull/4143) - 2026-12-08
* [Pull Request] [fix(test-benchmark): benchmark LOG with logs that reach the receipts](https://github.com/ethereum/execution-specs/pull/4150) - 2026-12-08
* [Commit] [fix(test-benchmark): benchmark LOG with logs that reach the receipts (#4150)](https://github.com/ethereum/execution-specs/commit/5e9eadf171b401b0d82b0010ef0369fb9d30ec5f) - 2026-12-09
* [Commit] [refactor(test-benchmark): build two more benchmark loops with JumpLoopGenerator (#4136)](https://github.com/ethereum/execution-specs/commit/cb01385c0df6d46915f5facea1e6d52e4c4f5a1c) - 2026-12-08
* [Pull Request] [fix(test-benchmark): read past the code end in EXTCODECOPY benchmark](https://github.com/ethereum/execution-specs/pull/4160) - 2026-12-09
* [Pull Request] [fix(test-benchmark): merge CODECOPY benchmarks and read past the code end](https://github.com/ethereum/execution-specs/pull/4157) - 2026-12-09
* [Pull Request] [fix(test-benchmark): use constant offsets in CALLDATACOPY from-call benchmark](https://github.com/ethereum/execution-specs/pull/4155) - 2026-12-09
* [Commit] [fix(test-benchmark): read past the code end in EXTCODECOPY benchmark (#4160)](https://github.com/ethereum/execution-specs/commit/ff8319abe6efbc25d9af8dd9c7067d2323bfbd7e) - 2026-12-10
* [Commit] [fix(test-benchmark): merge CODECOPY benchmarks and read past the code end (#4157)](https://github.com/ethereum/execution-specs/commit/c53067621fac3e7d16646c3aabb4882340e00c91) - 2026-12-10
* [Commit] [fix(test-benchmark): use constant offsets in CALLDATACOPY from-call benchmark (#4155)](https://github.com/ethereum/execution-specs/commit/641968492b87531b1845ac6530865863e54a81ff) - 2026-12-09
* [Commit] [fix(test-benchmark): use constant offsets in copy benchmarks (#4153)](https://github.com/ethereum/execution-specs/commit/f0ec1cff006236925e1235df70d769760f980f31) - 2026-12-09
* [Commit] [feat(tests): add BLS12_PAIRING cases with 18 pairs not at infinity (#4143)](https://github.com/ethereum/execution-specs/commit/a14aff22752dd8d43c42ef717d9c3191744dca00) - 2026-12-09
* [Pull Request] [feat(tests): add modexp cases with mostly all-ones words](https://github.com/ethereum/execution-specs/pull/4171) - 2026-12-11
* [Pull Request] [feat(tests): EIP-8141 - replay a self-destructed sender's sponsored transaction](https://github.com/ethereum/execution-specs/pull/4166) - 2026-12-10
* [Pull Request] [fix(test-benchmark): merge KECCAK256 benchmarks and hash whole blocks](https://github.com/ethereum/execution-specs/pull/4174) - 2026-12-11
* [Commit] [feat(tests): add modexp cases with mostly all-ones words (#4171)](https://github.com/ethereum/execution-specs/commit/404b3b9fe695a3d4c6d0cccdce379c00ec105e4f) - 2026-12-14
* [Review] [Review on: feat(tests): EIP-8141 - replay a self-destructed sender's sponsored transaction](https://github.com/ethereum/execution-specs/pull/4166#pullrequestreview-6349943660) - 2026-12-15
* [Commit] [fix(test-benchmark): merge KECCAK256 benchmarks and hash whole blocks (#4174)](https://github.com/ethereum/execution-specs/commit/7577049e27dc1fb9bd1ea645e5df1cb584c72a50) - 2026-12-15
* [Commit] [feat(tests): EIP-8141 - replay a self-destructed sender's sponsored transaction (#4166)](https://github.com/ethereum/execution-specs/commit/0d08aba26f67e851c38615cc081c637dee8cca71) - 2026-12-16
* [Pull Request] [fix(test-benchmark): drop zero-value ether transfers to precompiles](https://github.com/ethereum/execution-specs/pull/4212) - 2026-12-17
* [Pull Request] [fix(test-benchmark): drop duplicate ether transfer benchmark cases](https://github.com/ethereum/execution-specs/pull/4215) - 2026-12-18
* [Pull Request] [feat(tests): add a modexp case with a carry into a nonzero word](https://github.com/ethereum/execution-specs/pull/4218) - 2026-12-18
* [Pull Request] [fix(test-benchmark): drop dead call context benchmark cases](https://github.com/ethereum/execution-specs/pull/4217) - 2026-12-18
* [Commit] [fix(test-benchmark): drop zero-value ether transfers to precompiles (#4212)](https://github.com/ethereum/execution-specs/commit/10b6ce9c664e44099bca63387faf88504fa68e1f) - 2026-12-18
* [Pull Request] [feat(tests): add an ecpairing case with a G2 point of order 10069](https://github.com/ethereum/execution-specs/pull/4258) - 2026-12-22
* [Pull Request] [fix(test-benchmark): merge SHA256, RIPEMD-160, identity and BLAKE2F benchmarks](https://github.com/ethereum/execution-specs/pull/4244) - 2026-12-22
* [Pull Request] [fix(test-benchmark): merge BN254 benchmarks and change the input per call](https://github.com/ethereum/execution-specs/pull/4241) - 2026-12-22
* [Commit] [fix(test-benchmark): drop dead call context benchmark cases (#4217)](https://github.com/ethereum/execution-specs/commit/656e7373a3817cf75f2cd25ff412ded67d43631a) - 2026-12-22
* [Commit] [feat(tests): add a modexp case with a carry into a nonzero word (#4218)](https://github.com/ethereum/execution-specs/commit/ac1a7215ee13e7d22bfa8e388aea2ed39b712dcf) - 2026-12-22
* [Commit] [fix(test-benchmark): drop duplicate ether transfer benchmark cases (#4215)](https://github.com/ethereum/execution-specs/commit/7028f590be5d949a3d404f5576fbe0e232d1ed7e) - 2026-12-22
* [Pull Request] [fix(test-benchmark): merge point evaluation benchmarks and chain the input](https://github.com/ethereum/execution-specs/pull/4265) - 2026-12-23
* [Pull Request] [fix(test-benchmark): merge BLS12-381 benchmarks and change the input per call](https://github.com/ethereum/execution-specs/pull/4260) - 2026-12-23
* [Pull Request] [fix(test-benchmark): merge CREATE benchmarks and avoid the state gas limit](https://github.com/ethereum/execution-specs/pull/4259) - 2026-12-23
* [Pull Request] [fix(test-benchmark): merge authorization and contract creation benchmarks](https://github.com/ethereum/execution-specs/pull/4281) - 2026-12-29
* [Commit] [fix(test-benchmark): merge point evaluation benchmarks and chain the input (#4265)](https://github.com/ethereum/execution-specs/commit/0e283f9268affa1b82e4e90fe727bd8a771b5044) - 2026-12-29
[hyperledger/besu](https://github.com/hyperledger/besu)
* [Issue] [Slow block import: StackedUpdater.commit with nested self-DELEGATECALL storage writes](https://github.com/besu-eth/besu/issues/11627) - 2026-10-16

[erigontech/rpc-tests](https://github.com/erigontech/rpc-tests)
* [Review] [Review on: integration: remove obsolete gasBailOut placeholders from trace requests](https://github.com/erigontech/rpc-tests/pull/664#pullrequestreview-5943099670) - 2026-11-17

[ethereum/c-kzg-4844](https://github.com/ethereum/c-kzg-4844)
* [Issue] [Link the Linux C# and Java bindings libraries with -Bsymbolic](https://github.com/ethereum/c-kzg-4844/issues/686) - 2026-11-23

[ethereum/execution-apis](https://github.com/ethereum/execution-apis)
* [Issue] [Bogota: `newPayloadV6` should fail for a known payload with a different inclusion list](https://github.com/ethereum/execution-apis/issues/1027) - 2026-11-23
* [Issue] [Bogota: lifetime and idempotence of `inclusionListSatisfied`](https://github.com/ethereum/execution-apis/issues/1025) - 2026-11-23
## Q3 2026


[ethereum/evmone](https://github.com/ethereum/evmone)
* [Pull Request] [Extract shared frame-exit result construction](https://github.com/ipsilon/evmone/pull/1578) - 2026-07-01
* [Commit] [Extract shared frame-exit result construction (#1578)](https://github.com/ipsilon/evmone/commit/e64f626493bfe262a12ffcf2388add16d05d1376) - 2026-07-01

* [Pull Request] [ci: Upgrade execution-specs to tests@v20.0.0](https://github.com/ipsilon/evmone/pull/1579) - 2026-07-03
* [Pull Request] [test: Name the shared RLP framing constants](https://github.com/ipsilon/evmone/pull/1580) - 2026-07-06
* [Review] [Review on: test: Name the shared RLP framing constants](https://github.com/ipsilon/evmone/pull/1580#pullrequestreview-4636365040) - 2026-07-06
* [Pull Request] [Add transaction decoding to the state library](https://github.com/ipsilon/evmone/pull/1581) - 2026-07-07
* [Review] [Review on: Add transaction decoding to the state library](https://github.com/ipsilon/evmone/pull/1581#pullrequestreview-4644123232) - 2026-07-07
* [Commit] [test: Name the shared RLP framing constants (#1580)](https://github.com/ipsilon/evmone/commit/61bfbfffc7078b6f786e2c0bc833374255eaef1f) - 2026-07-07
* [Pull Request] [evmc: Add get_nonce() to the host interface](https://github.com/ipsilon/evmone/pull/1588) - 2026-07-08
* [Pull Request] [evmc: Remove the Constantinople revision](https://github.com/ipsilon/evmone/pull/1587) - 2026-07-08
* [Pull Request] [Identify EVM revisions by name rather than by number](https://github.com/ipsilon/evmone/pull/1586) - 2026-07-08
* [Review] [Review on: Identify EVM revisions by name rather than by number](https://github.com/ipsilon/evmone/pull/1586#pullrequestreview-4654375559) - 2026-07-08
* [Commit] [evmc: Remove the Constantinople revision (#1587)](https://github.com/ipsilon/evmone/commit/33cf47ca5093e7c6b57ac24708e6e65c3aaf5c96) - 2026-07-08
* [Commit] [Identify EVM revisions by name rather than by number (#1586)](https://github.com/ipsilon/evmone/commit/40a25b171a0ae7bcebc8ebc1d364427379156983) - 2026-07-08
* [Pull Request] [state: Simplify `compute_create_address()`](https://github.com/ipsilon/evmone/pull/1590) - 2026-07-13
* [Review] [Review on: state: Avoid redundant lookups and allocations](https://github.com/ipsilon/evmone/pull/1584#pullrequestreview-4685698515) - 2026-07-13
* [Review] [Review on: state: Don't journal warm storage accesses](https://github.com/ipsilon/evmone/pull/1585#pullrequestreview-4685654552) - 2026-07-13
* [Pull Request] [Compute the create address in the VM](https://github.com/ipsilon/evmone/pull/1589) - 2026-07-13
* [Review] [Review on: state: Cache repeated and negative account lookups](https://github.com/ipsilon/evmone/pull/1583#pullrequestreview-4683771258) - 2026-07-13
* [Review] [Review on: precompiles: Handle allocation failure in call_precompile](https://github.com/ipsilon/evmone/pull/1582#pullrequestreview-4683755570) - 2026-07-13
* [Commit] [state: Simplify `compute_create_address()` (#1590)](https://github.com/ipsilon/evmone/commit/2af500ba76b1fb7c8c938bce9f5542cd0a6c68b7) - 2026-07-13
* [Commit] [evmc: Add get_nonce() to the host interface (#1588)](https://github.com/ipsilon/evmone/commit/2b439da622eccbcdb890ee1dffc30f2b7b3c26cb) - 2026-07-13
* [Pull Request] [state: Store storage-slot pointers in journal instead of keys](https://github.com/ipsilon/evmone/pull/1594) - 2026-07-14
* [Pull Request] [evmc: Remove the capabilities feature](https://github.com/ipsilon/evmone/pull/1593) - 2026-07-14
* [Pull Request] [Move MAX_NONCE constant to constants.hpp](https://github.com/ipsilon/evmone/pull/1592) - 2026-07-14
* [Pull Request] [Move the create address computation to lib/evmone](https://github.com/ipsilon/evmone/pull/1591) - 2026-07-14
* [Commit] [evmc: Remove the capabilities feature (#1593)](https://github.com/ipsilon/evmone/commit/f5e91c8e3806522d508da8be3147c6f5dc6ec3f8) - 2026-07-14
* [Commit] [Compute the create address in the VM (#1589)](https://github.com/ipsilon/evmone/commit/3c4d6cbdc7e43222f891a0f689ba60d51fcc48e2) - 2026-07-14
* [Commit] [Move MAX_NONCE constant to constants.hpp (#1592)](https://github.com/ipsilon/evmone/commit/056dc2aae333a1541641b2de189970114720a44b) - 2026-07-14
* [Commit] [Move the create address computation to lib/evmone (#1591)](https://github.com/ipsilon/evmone/commit/b176de07a5cfa80e370b9741b8d908ea0afa5342) - 2026-07-14
* [Pull Request] [test: Avoid redundant post-state hash in blockchaintest](https://github.com/ipsilon/evmone/pull/1595) - 2026-07-15
* [Commit] [test: Avoid redundant post-state hash in blockchaintest (#1595)](https://github.com/ipsilon/evmone/commit/02c2caefa3490593d768874d16b3f0f9e62f2fc5) - 2026-07-15
* [Commit] [state: Store storage-slot pointers in journal instead of keys (#1594)](https://github.com/ipsilon/evmone/commit/a64950d45730377f96cfb3488390b21541862877) - 2026-07-15
* [Pull Request] [state: Replace create-revert erase with a nonexistent flag](https://github.com/ipsilon/evmone/pull/1600) - 2026-07-16
* [Pull Request] [state,test: Pass bytes_view by value](https://github.com/ipsilon/evmone/pull/1599) - 2026-07-16
* [Pull Request] [state: Merge account-flag journal entries into one](https://github.com/ipsilon/evmone/pull/1598) - 2026-07-16
* [Pull Request] [state: Reorder Account fields to shrink it and group flags](https://github.com/ipsilon/evmone/pull/1597) - 2026-07-16
* [Pull Request] [evmc: Change evmc_access_status underlying type to bool](https://github.com/ipsilon/evmone/pull/1596) - 2026-07-16
* [Commit] [state,test: Pass bytes_view by value (#1599)](https://github.com/ipsilon/evmone/commit/42e3ba3384a96fd7e3cfb10744ca1c177da7cbe1) - 2026-07-16
* [Commit] [state: Merge account-flag journal entries into one (#1598)](https://github.com/ipsilon/evmone/commit/9b6525e0fc9c16755a7dcc629ac6c59141644c9d) - 2026-07-16
* [Commit] [state: Reorder Account fields to shrink it and group flags (#1597)](https://github.com/ipsilon/evmone/commit/c8c4b233f1604bc18d11f9f50f0177b028272553) - 2026-07-16
* [Commit] [evmc: Change evmc_access_status underlying type to bool (#1596)](https://github.com/ipsilon/evmone/commit/9b44db7e8665fb9ef46c27063334545aa6c4499e) - 2026-07-16
* [Pull Request] [state: Lookup the sender once in execute_message](https://github.com/ipsilon/evmone/pull/1603) - 2026-07-17
* [Pull Request] [state: Limit the 0x03 touch-quirk lookup to [Spurious Dragon, Paris)](https://github.com/ipsilon/evmone/pull/1602) - 2026-07-17
* [Review] [Review on: state: Limit the 0x03 touch-quirk lookup to [Spurious Dragon, Paris)](https://github.com/ipsilon/evmone/pull/1602#pullrequestreview-4724950532) - 2026-07-17
* [Pull Request] [state: Reserve StateDiff::modified_accounts](https://github.com/ipsilon/evmone/pull/1601) - 2026-07-17
* [Commit] [state: Lookup the sender once in execute_message (#1603)](https://github.com/ipsilon/evmone/commit/786c96f1c9dfde702e303260a504af93916d9574) - 2026-07-17
* [Commit] [state: Limit the 0x03 touch-quirk lookup to [Spurious Dragon, Paris) (#1602)](https://github.com/ipsilon/evmone/commit/1805d60e1ad554c9a1ab30afed0270f109e57823) - 2026-07-17
* [Commit] [state: Reserve StateDiff::modified_accounts (#1601)](https://github.com/ipsilon/evmone/commit/053dc9cc3bca202cf6bad0407de7a8c48e3eda64) - 2026-07-17
* [Pull Request] [state: Build the EIP-7702 delegation designation in a stack buffer](https://github.com/ipsilon/evmone/pull/1605) - 2026-07-20
* [Pull Request] [state: Don't create state entries for precompiles in access_account](https://github.com/ipsilon/evmone/pull/1606) - 2026-07-20
* [Pull Request] [test: Regression-test storage isolation on create-over-existing revert](https://github.com/ipsilon/evmone/pull/1604) - 2026-07-20
* [Commit] [state: Build the EIP-7702 delegation designation in a stack buffer (#1605)](https://github.com/ipsilon/evmone/commit/846cabff0b044239008600470eb4f0928dcdd83d) - 2026-07-20
* [Commit] [test: Regression-test storage isolation on create-over-existing revert (#1604)](https://github.com/ipsilon/evmone/commit/db60e70f0c6e999255fbcc41a35919c1299a69fa) - 2026-07-20
* [Pull Request] [state: Dedup the recipient lookup in execute_message](https://github.com/ipsilon/evmone/pull/1607) - 2026-07-21
* [Commit] [state: Dedup the recipient lookup in execute_message (#1607)](https://github.com/ipsilon/evmone/commit/9ac302389e74dfd2b7a5458ffdfce0ca9b42df63) - 2026-07-21
* [Pull Request] [state: Split journal_create's `existed` bool into two named functions](https://github.com/ipsilon/evmone/pull/1609) - 2026-07-22
* [Commit] [state: Replace create-revert erase with a nonexistent flag (#1600)](https://github.com/ipsilon/evmone/commit/edb3c02062b8caee27adc515d8702e823bd84952) - 2026-07-22
* [Commit] [state: Split journal_create's `existed` bool into two named functions (#1609)](https://github.com/ipsilon/evmone/commit/889245387588d90fc205995c4f51ccd4ca61691a) - 2026-07-22
* [Pull Request] [state: Validate transaction chain id against the chain](https://github.com/ipsilon/evmone/pull/1610) - 2026-07-23
* [Commit] [state: Don't create state entries for precompiles in access_account (#1606)](https://github.com/ipsilon/evmone/commit/26ddc83f6d3231d07050e37794a435eff4d0a859) - 2026-07-23
* [Commit] [state: Validate transaction chain id against the chain (#1610)](https://github.com/ipsilon/evmone/commit/83d2c6fc91721904418045a79debb3b7a1e3e16c) - 2026-07-24
* [Review] [Review on: Add transaction and RLP decoding to the state library](https://github.com/ipsilon/evmone/pull/1581#pullrequestreview-4782427144) - 2026-07-26
* [Pull Request] [state: Recover the EIP-7702 authorization authority from the signature](https://github.com/ipsilon/evmone/pull/1611) - 2026-07-26
* [Review] [Review on: state: Recover the EIP-7702 authorization authority from the signature](https://github.com/ipsilon/evmone/pull/1611#pullrequestreview-4782058295) - 2026-07-26
* [Pull Request] [state: Move Authorization into its own header](https://github.com/ipsilon/evmone/pull/1613) - 2026-07-26
* [Pull Request] [crypto: Add non-malleable secp256k1 ecrecover mode](https://github.com/ipsilon/evmone/pull/1612) - 2026-07-26
* [Review] [Review on: crypto: Add non-malleable secp256k1 ecrecover mode](https://github.com/ipsilon/evmone/pull/1612#pullrequestreview-4781711773) - 2026-07-26
* [Commit] [Add transaction and RLP decoding to the state library (#1581)](https://github.com/ipsilon/evmone/commit/7686df8de1218e8dc8486e5d560d133cf5ada7c6) - 2026-07-26
* [Commit] [state: Recover the EIP-7702 authorization authority from the signature (#1611)](https://github.com/ipsilon/evmone/commit/0b7069a1e7daa108a29f64fd70e945e85a0d6572) - 2026-07-26
* [Commit] [state: Move Authorization into its own header (#1613)](https://github.com/ipsilon/evmone/commit/3368397289c610efa9aee22aae1e4a903438a23e) - 2026-07-26
* [Commit] [crypto: Add non-malleable secp256k1 ecrecover mode (#1612)](https://github.com/ipsilon/evmone/commit/bcefc4fa3ba14ac0a63c8f586f7871c07fd6996f) - 2026-07-26
* [Pull Request] [state: Recover sender address from transaction signature](https://github.com/ipsilon/evmone/pull/1615) - 2026-07-27
* [Pull Request] [test: Check the transaction codec against every fixture encoding](https://github.com/ipsilon/evmone/pull/1617) - 2026-07-27
* [Pull Request] [state: Recognize chain-id protected legacy transaction](https://github.com/ipsilon/evmone/pull/1616) - 2026-07-27
* [Review] [Review on: state: Recognize chain-id protected legacy transaction](https://github.com/ipsilon/evmone/pull/1616#pullrequestreview-4786019917) - 2026-07-27
* [Pull Request] [test: Take the state test transaction from its encoding](https://github.com/ipsilon/evmone/pull/1614) - 2026-07-27
* [Commit] [test: Check the transaction codec against every fixture encoding (#1617)](https://github.com/ipsilon/evmone/commit/d8508b9fa9cb7face54e2af24063d95a020879f4) - 2026-07-27
* [Commit] [state: Recognize chain-id protected legacy transaction (#1616)](https://github.com/ipsilon/evmone/commit/aa825630b9c46e9f17a8aaa7bba430c361922cdd) - 2026-07-27
* [Commit] [test: Take the state test transaction from its encoding (#1614)](https://github.com/ipsilon/evmone/commit/fd14fd81bde7b78c43b69f6908f338424f713c6a) - 2026-07-27
* [Pull Request] [Build the precompiles with -O1 in Debug configurations](https://github.com/ipsilon/evmone/pull/1619) - 2026-08-07
* [Pull Request] [keccak: Absorb the final partial word without a byte copy](https://github.com/ipsilon/evmone/pull/1620) - 2026-08-08
* [Commit] [Build the cryptography code with -O1 in Debug configurations (#1619)](https://github.com/ipsilon/evmone/commit/8cc8e36269635a3da53864dad2701e96b52944df) - 2026-08-08
* [Pull Request] [test: Check why a blockchain test block was rejected](https://github.com/ipsilon/evmone/pull/1623) - 2026-08-09
* [Pull Request] [test: Check why a state test transaction was rejected](https://github.com/ipsilon/evmone/pull/1621) - 2026-08-09
* [Pull Request] [test: Unify the JSON loaders' optional-key helper](https://github.com/ipsilon/evmone/pull/1622) - 2026-08-09
* [Review] [Review on: test: Unify the JSON loaders' optional-key helper](https://github.com/ipsilon/evmone/pull/1622#pullrequestreview-4892714200) - 2026-08-09
* [Review] [Review on: crypto: Use fixed-window exponentiation in modexp](https://github.com/ipsilon/evmone/pull/1618#pullrequestreview-4891990587) - 2026-08-09
* [Review] [Review on: ci: Upgrade execution-specs to tests@v20.0.1](https://github.com/ipsilon/evmone/pull/1579#pullrequestreview-4891455524) - 2026-08-09
* [Review] [Review on: state: Recover sender address from transaction signature](https://github.com/ipsilon/evmone/pull/1615#pullrequestreview-4891356859) - 2026-08-09
* [Commit] [test: Unify the JSON loaders' optional-key helper (#1622)](https://github.com/ipsilon/evmone/commit/327d1a11dbf78141848f057c176e398d890f839a) - 2026-08-09
* [Commit] [ci: Upgrade execution-specs to tests@v20.0.1 (#1579)](https://github.com/ipsilon/evmone/commit/a417e492d3ad49f37f82c05e036b90da86e12bd9) - 2026-08-09
* [Commit] [state: Recover sender address from transaction signature (#1615)](https://github.com/ipsilon/evmone/commit/2a8217a4155e260498ed31a83bbc7382d491a0c1) - 2026-08-09
* [Commit] [keccak: Rework absorption of the final input bytes (#1620)](https://github.com/ipsilon/evmone/commit/426c4da42916b4027d1f73fd4d9fe09f13892c38) - 2026-08-09
* [Pull Request] [crypto: Multiply Fq2 with the Karatsuba method](https://github.com/ipsilon/evmone/pull/1644) - 2026-08-10
* [Pull Request] [crypto: Tidy up small things in the bn254 precompiles](https://github.com/ipsilon/evmone/pull/1643) - 2026-08-10
* [Pull Request] [crypto: Declare the pairing arithmetic noexcept](https://github.com/ipsilon/evmone/pull/1642) - 2026-08-10
* [Pull Request] [crypto: Share the Fq12 accumulator across pairing pairs](https://github.com/ipsilon/evmone/pull/1638) - 2026-08-10
* [Pull Request] [crypto: Share the seed addchain between the point and Fq12 powers](https://github.com/ipsilon/evmone/pull/1640) - 2026-08-10
* [Pull Request] [crypto: Fold the pairing line coefficients into one function](https://github.com/ipsilon/evmone/pull/1639) - 2026-08-10
* [Pull Request] [crypto: Express the G2 check's Frobenius powers directly](https://github.com/ipsilon/evmone/pull/1637) - 2026-08-10
* [Pull Request] [crypto: Move the twisted curve's b coefficient onto E2](https://github.com/ipsilon/evmone/pull/1641) - 2026-08-10
* [Pull Request] [crypto: Reuse V in the G2 point addition](https://github.com/ipsilon/evmone/pull/1636) - 2026-08-10
* [Pull Request] [crypto: Use the generic ecc::dbl for G2 point doubling](https://github.com/ipsilon/evmone/pull/1635) - 2026-08-10
* [Pull Request] [test: Recover the blockchain test transaction senders](https://github.com/ipsilon/evmone/pull/1634) - 2026-08-10
* [Review] [Review on: test: Recover the blockchain test transaction senders](https://github.com/ipsilon/evmone/pull/1634#pullrequestreview-4900131553) - 2026-08-10
* [Pull Request] [crypto: Drop unused ecc declarations](https://github.com/ipsilon/evmone/pull/1633) - 2026-08-10
* [Pull Request] [crypto: Use a sliding window in modexp](https://github.com/ipsilon/evmone/pull/1631) - 2026-08-10
* [Review] [Review on: crypto: Use a sliding window in modexp](https://github.com/ipsilon/evmone/pull/1631#pullrequestreview-4896525865) - 2026-08-10
* [Pull Request] [test: Skip block reason checks for an unrecovered sender](https://github.com/ipsilon/evmone/pull/1632) - 2026-08-10
* [Review] [Review on: test: Skip block reason checks for an unrecovered sender](https://github.com/ipsilon/evmone/pull/1632#pullrequestreview-4899675866) - 2026-08-10
* [Review] [Review on: test: Check why a blockchain test block was rejected](https://github.com/ipsilon/evmone/pull/1623#pullrequestreview-4898715728) - 2026-08-10
* [Review] [Review on: test: Check why a state test transaction was rejected](https://github.com/ipsilon/evmone/pull/1621#pullrequestreview-4897322619) - 2026-08-10
* [Pull Request] [test: Pin storage-only account and create-rollback slot warmth](https://github.com/ipsilon/evmone/pull/1630) - 2026-08-10
* [Pull Request] [test: Drop the duplicate transaction nonce load](https://github.com/ipsilon/evmone/pull/1629) - 2026-08-10
* [Pull Request] [Name the CALL stipend constant](https://github.com/ipsilon/evmone/pull/1628) - 2026-08-10
* [Pull Request] [test: Validate the block header's slot number presence (EIP-7843)](https://github.com/ipsilon/evmone/pull/1626) - 2026-08-10
* [Review] [Review on: test: Validate the block header's slot number presence (EIP-7843)](https://github.com/ipsilon/evmone/pull/1626#pullrequestreview-4894874361) - 2026-08-10
* [Pull Request] [crypto: Drop modexp comments that restate the code](https://github.com/ipsilon/evmone/pull/1627) - 2026-08-10
* [Review] [Review on: crypto: Use fixed-window exponentiation in modexp](https://github.com/ipsilon/evmone/pull/1618#pullrequestreview-4894380524) - 2026-08-10
* [Pull Request] [test: Use EEST error names](https://github.com/ipsilon/evmone/pull/1624) - 2026-08-10
* [Review] [Review on: test: Use EEST error names](https://github.com/ipsilon/evmone/pull/1624#pullrequestreview-4894284172) - 2026-08-10
* [Commit] [Implement EIP-7954: "Increase Maximum Contract Size" (#1575)](https://github.com/ipsilon/evmone/commit/d321ee4507a0a3a80587b3fc12ad9be857cdfd70) - 2026-08-10
* [Commit] [crypto: Multiply Fq2 with the Karatsuba method (#1644)](https://github.com/ipsilon/evmone/commit/d3c2a75e20ad12516624ebbeda2ee8a8f99c47cf) - 2026-08-10
* [Commit] [crypto: Tidy up small things in the bn254 precompiles (#1643)](https://github.com/ipsilon/evmone/commit/3050adf4728656e33988f79625dc148173fa4784) - 2026-08-10
* [Commit] [crypto: Declare the pairing arithmetic noexcept (#1642)](https://github.com/ipsilon/evmone/commit/7693eeef95c41098ed4745465ea47712d49611d1) - 2026-08-10
* [Commit] [crypto: Move the twisted curve's b coefficient onto E2 (#1641)](https://github.com/ipsilon/evmone/commit/519a1f47090774e3e30c67585a5a985af60e483f) - 2026-08-10
* [Commit] [crypto: Reuse V in the G2 point addition (#1636)](https://github.com/ipsilon/evmone/commit/155eb66243bd12e050b11eaf7074bce8a699353a) - 2026-08-10
* [Commit] [crypto: Use the generic ecc::dbl for G2 point doubling (#1635)](https://github.com/ipsilon/evmone/commit/98881638fe09238896bf06eb0fb66fbec7dc6967) - 2026-08-10
* [Commit] [crypto: Drop unused ecc declarations (#1633)](https://github.com/ipsilon/evmone/commit/ce6ef36fbf2cc6e10818575b7a2943557a52ad14) - 2026-08-10
* [Commit] [crypto: Use a sliding window in modexp (#1631)](https://github.com/ipsilon/evmone/commit/45ef6c6bb765140b407c4879295003beb6222685) - 2026-08-10
* [Commit] [test: Skip block reason checks for an unrecovered sender (#1632)](https://github.com/ipsilon/evmone/commit/56808b677017e6629e6cf4be5e25829acb5e4d3a) - 2026-08-10
* [Commit] [test: Check why a blockchain test block was rejected (#1623)](https://github.com/ipsilon/evmone/commit/22c6d373df15302fae24f55da4273911b1493f58) - 2026-08-10
* [Commit] [test: Check why a state test transaction was rejected (#1621)](https://github.com/ipsilon/evmone/commit/8ec683f4e5ab9a32a6a662e66429e65d3f3801fc) - 2026-08-10
* [Commit] [test: Pin storage-only account and create-rollback slot warmth (#1630)](https://github.com/ipsilon/evmone/commit/049d111fa7cf93f66fbd7e15de370053f598501f) - 2026-08-10
* [Commit] [test: Drop the duplicate transaction nonce load (#1629)](https://github.com/ipsilon/evmone/commit/4a7d209a2229a2dfa81d3f0cc71833eb28e700d4) - 2026-08-10
* [Commit] [Name the CALL stipend constant (#1628)](https://github.com/ipsilon/evmone/commit/70a4dad01e8ee35ea1c23bc620b5256817993405) - 2026-08-10
* [Commit] [test: Validate the block header's slot number presence (EIP-7843) (#1626)](https://github.com/ipsilon/evmone/commit/6e6f56d03747574b2256b50863355dc406d09c90) - 2026-08-10
* [Commit] [test: Use EEST error names (#1624)](https://github.com/ipsilon/evmone/commit/e73628d90140f210ba330f2367b2cadc0549ec78) - 2026-08-10
* [Pull Request] [crypto: Spell out the BN254 ate loop schedule digits](https://github.com/ipsilon/evmone/pull/1646) - 2026-08-11
* [Pull Request] [changelog: List changes for the 0.23.0 release](https://github.com/ipsilon/evmone/pull/1645) - 2026-08-11
* [Review] [Review on: changelog: List changes for the 0.23.0 release](https://github.com/ipsilon/evmone/pull/1645#pullrequestreview-4904627207) - 2026-08-11
* [Commit] [crypto: Spell out the BN254 ate loop schedule digits (#1646)](https://github.com/ipsilon/evmone/commit/fead50de3241bb739b3d9f6d38bbc92d7e041cee) - 2026-08-11
* [Commit] [evmone 0.23.0](https://github.com/ipsilon/evmone/commit/2184b24461ae20398520f0bc5023cb7dcc0e003c) - 2026-08-11
* [Commit] [changelog: List changes for the 0.23.0 release (#1645)](https://github.com/ipsilon/evmone/commit/e3bbf27ed26b6b07bc3277cb172c939278ef96da) - 2026-08-11
* [Commit] [Implement EIP-7954: "Increase Maximum Contract Size" (#1575)](https://github.com/ipsilon/evmone/commit/87a0d056e3c76ea92ffcc41fd918d8ff4e2146f6) - 2026-08-11
* [Pull Request] [crypto: Pseudo-Mersenne field multiplication for secp256k1](https://github.com/ipsilon/evmone/pull/1649) - 2026-08-12
* [Pull Request] [build: Upgrade blst to v0.3.17](https://github.com/ipsilon/evmone/pull/1651) - 2026-08-12
* [Pull Request] [build: Upgrade libsecp256k1 to v0.8.0](https://github.com/ipsilon/evmone/pull/1650) - 2026-08-12
* [Pull Request] [crypto: Specialize the Fq2 multiplication by ksi](https://github.com/ipsilon/evmone/pull/1648) - 2026-08-12
* [Pull Request] [state: Extract the block body's transaction slices](https://github.com/ipsilon/evmone/pull/1647) - 2026-08-12
* [Commit] [build: Upgrade blst to v0.3.17 (#1651)](https://github.com/ipsilon/evmone/commit/ebc25efd1ffcb8f161d1ad08e31ee1b345a40052) - 2026-08-12
* [Commit] [build: Upgrade libsecp256k1 to v0.8.0 (#1650)](https://github.com/ipsilon/evmone/commit/fe9342766cc0c408d0c75027ad1737a0c1651638) - 2026-08-12
* [Commit] [crypto: Express the G2 check's Frobenius powers directly (#1637)](https://github.com/ipsilon/evmone/commit/67422656b03e50248b854a3e92e436c3f2af01fd) - 2026-08-12
* [Commit] [crypto: Share Fq12 squaring across pairs in BN254 Miller loop (#1544)](https://github.com/ipsilon/evmone/commit/6e4fc94d89ce74e05609c9cd36661b95f2426aa9) - 2026-08-12
* [Pull Request] [test: Use the range-based loop in all benchmarks](https://github.com/ipsilon/evmone/pull/1655) - 2026-08-13
* [Pull Request] [crypto: Keep the trimmed exponent bytes in a span](https://github.com/ipsilon/evmone/pull/1654) - 2026-08-13
* [Pull Request] [crypto: Move evmmax into evmone::crypto](https://github.com/ipsilon/evmone/pull/1652) - 2026-08-13
* [Commit] [crypto: Keep the trimmed exponent bytes in a span (#1654)](https://github.com/ipsilon/evmone/commit/25551f0dd4e7bd6ddd90c96a337a4b55bb3c18ad) - 2026-08-13
* [Commit] [crypto: Move evmmax into evmone::crypto (#1652)](https://github.com/ipsilon/evmone/commit/2e86dd080b1bf667605613bcaf83b1fdc7d0024c) - 2026-08-13
* [Pull Request] [build: Fetch google/benchmark instead of using Hunter](https://github.com/ipsilon/evmone/pull/1661) - 2026-08-14
* [Pull Request] [crypto: Extract the representation-independent modular operations](https://github.com/ipsilon/evmone/pull/1659) - 2026-08-14
* [Pull Request] [build: Require CMake 3.25](https://github.com/ipsilon/evmone/pull/1660) - 2026-08-14
* [Review] [Review on: ci: Add CodSpeed continuous benchmarking](https://github.com/ipsilon/evmone/pull/1653#pullrequestreview-4940005403) - 2026-08-14
* [Pull Request] [crypto: Rename modinv to modinv_pow2](https://github.com/ipsilon/evmone/pull/1657) - 2026-08-14
* [Pull Request] [test: Register the precompile benchmarks uniformly](https://github.com/ipsilon/evmone/pull/1658) - 2026-08-14
* [Pull Request] [build: Upgrade googletest to v1.18.0](https://github.com/ipsilon/evmone/pull/1656) - 2026-08-14
* [Commit] [build: Require CMake 3.25 (#1660)](https://github.com/ipsilon/evmone/commit/bda7c31ca078feb1dc051a04a6a3c108d285bccb) - 2026-08-14
* [Commit] [crypto: Rename modinv to modinv_pow2 (#1657)](https://github.com/ipsilon/evmone/commit/44f18f824692a872e5a40f8ffd05310511f2b523) - 2026-08-14
* [Commit] [test: Register the precompile benchmarks uniformly (#1658)](https://github.com/ipsilon/evmone/commit/fce32b25229562a8e9b598672ae78ad039fca603) - 2026-08-14
* [Commit] [build: Upgrade googletest to v1.18.0 (#1656)](https://github.com/ipsilon/evmone/commit/81270e0e29fd181e0e74351ce78b67c714690aaa) - 2026-08-14
* [Review] [Review on: ci: Add CodSpeed continuous benchmarking](https://github.com/ipsilon/evmone/pull/1653#pullrequestreview-4943904290) - 2026-08-15
* [Commit] [build: Fetch google/benchmark instead of using Hunter (#1661)](https://github.com/ipsilon/evmone/commit/d304ed6c33ae7ca25c284c4140dd83c9b7d121e4) - 2026-08-15
* [Pull Request] [crypto: Reduce the exponent for the power-of-two modulus part](https://github.com/ipsilon/evmone/pull/1662) - 2026-08-16
* [Pull Request] [test: Fix the modarith benchmarks measuring dead code](https://github.com/ipsilon/evmone/pull/1663) - 2026-08-17
* [Commit] [crypto: Extract the representation-independent modular operations (#1659)](https://github.com/ipsilon/evmone/commit/325eb1fe1b1a1f48c99fd76ccc03f1c7f56fdb7c) - 2026-08-17
* [Pull Request] [crypto: Drop the runtime-modulus Montgomery arithmetic](https://github.com/ipsilon/evmone/pull/1664) - 2026-08-19
* [Issue] [modexp optimizations](https://github.com/ipsilon/evmone/issues/1665) - 2026-08-19
* [Commit] [test: Fix the modarith benchmarks measuring dead code (#1663)](https://github.com/ipsilon/evmone/commit/9344010dbd711b3af8a1253f4faf01b8b3beaadd) - 2026-08-19
* [Pull Request] [Mark the instruction error paths unlikely](https://github.com/ipsilon/evmone/pull/1670) - 2026-08-20
* [Pull Request] [Use gas_left uniformly in halting instruction results](https://github.com/ipsilon/evmone/pull/1669) - 2026-08-20
* [Pull Request] [Charge the state-independent CALL costs before accessing state](https://github.com/ipsilon/evmone/pull/1668) - 2026-08-20
* [Pull Request] [t8n: Emit the real receipt status, root and logs](https://github.com/ipsilon/evmone/pull/1667) - 2026-08-20
* [Pull Request] [crypto: Rename ModArith to MontgomeryArith](https://github.com/ipsilon/evmone/pull/1666) - 2026-08-20
* [Commit] [t8n: Emit the real receipt status, root and logs (#1667)](https://github.com/ipsilon/evmone/commit/46ffdcef43a4289be83b6acb056c2d9d297f64fe) - 2026-08-20
* [Commit] [Use gas_left uniformly in halting instruction results (#1669)](https://github.com/ipsilon/evmone/commit/afe75b50bfa95275a0cfe36b426d61895195dcdc) - 2026-08-21
* [Review] [Review on: Charge the state-independent CALL costs first](https://github.com/ipsilon/evmone/pull/1668#pullrequestreview-5000751971) - 2026-08-22
* [Issue] [Modular arithmetic: compile-time modulus and per-modulus strategy selection](https://github.com/ipsilon/evmone/issues/1671) - 2026-08-22
* [Commit] [Charge the state-independent CALL costs first (#1668)](https://github.com/ipsilon/evmone/commit/c8d67056420fb61ac89b811afae845f4ed79e2d5) - 2026-08-22
* [Pull Request] [Implement EIP-8037: "State Creation Gas Cost Increase"](https://github.com/ipsilon/evmone/pull/1672) - 2026-08-23
* [Pull Request] [test: Replace gtest assertions in the fixture runners](https://github.com/ipsilon/evmone/pull/1673) - 2026-08-23
* [Issue] [Try fancy compiler flags](https://github.com/ipsilon/evmone/issues/1674) - 2026-08-24
* [Pull Request] [test: Move hex0x() to utils.hpp](https://github.com/ipsilon/evmone/pull/1675) - 2026-08-25
* [Commit] [test: Move hex0x() to utils.hpp (#1675)](https://github.com/ipsilon/evmone/commit/203d093791faaf7a0cc5770acdb15af22bf2f695) - 2026-08-25
* [Pull Request] [test: Move the fixture runners into evmone::testutils](https://github.com/ipsilon/evmone/pull/1676) - 2026-08-26
* [Pull Request] [ci: Cache clang-tidy results with ctcache](https://github.com/ipsilon/evmone/pull/1677) - 2026-08-26
* [Pull Request] [test: Cover the fixture runners' failure paths](https://github.com/ipsilon/evmone/pull/1678) - 2026-08-26
* [Commit] [ci: Cache clang-tidy results with ctcache (#1677)](https://github.com/ipsilon/evmone/commit/6c20562b85688617e011f41a93d4b2c82882de02) - 2026-08-26
* [Commit] [test: Replace gtest assertions in the fixture runners (#1673)](https://github.com/ipsilon/evmone/commit/471b3e7d566ac04667c1a85e2e20d77236e1254c) - 2026-08-26
* [Pull Request] [test: Collect the test files in one place](https://github.com/ipsilon/evmone/pull/1680) - 2026-08-28
* [Pull Request] [ci: Build without testing in the min-compiler jobs](https://github.com/ipsilon/evmone/pull/1679) - 2026-08-28
* [Commit] [ci: Build without testing in the min-compiler jobs (#1679)](https://github.com/ipsilon/evmone/commit/aa9ca5122a58ca520721872a035775595da3aec2) - 2026-08-28
* [Commit] [test: Move the fixture runners into evmone::testutils (#1676)](https://github.com/ipsilon/evmone/commit/37d490bfaa23408f8a2f7b3fb609c48bd9b87a6a) - 2026-08-28
* [Pull Request] [test: Add --ignore and --collect-only and use them in CI](https://github.com/ipsilon/evmone/pull/1683) - 2026-08-29
* [Review] [Review on: test: Add --ignore and --collect-only and use them in CI](https://github.com/ipsilon/evmone/pull/1683#pullrequestreview-5058825970) - 2026-08-29
* [Pull Request] [ci: Upgrade execution-specs tests](https://github.com/ipsilon/evmone/pull/1682) - 2026-08-29
* [Pull Request] [test: Give BlockHeader's scalars default initializers](https://github.com/ipsilon/evmone/pull/1681) - 2026-08-29
* [Commit] [test: Add --ignore and --collect-only and use them in CI (#1683)](https://github.com/ipsilon/evmone/commit/01d0e0f1e87145081bdc103b75d6d1eb440d6fb5) - 2026-08-29
* [Commit] [ci: Upgrade execution-specs tests (#1682)](https://github.com/ipsilon/evmone/commit/14ed4adacb6bc43b32ff4a0f3a99e2bf545403ef) - 2026-08-29
* [Commit] [test: Collect the test files in one place (#1680)](https://github.com/ipsilon/evmone/commit/2efd762975c29f665397a7de2121c7f314bd2fb7) - 2026-08-29
* [Commit] [test: Give BlockHeader's scalars default initializers (#1681)](https://github.com/ipsilon/evmone/commit/009d9504c270dc6b51c1c8dee813b01da245c757) - 2026-08-29
* [Pull Request] [test: Replace gtest with a test driver in the test tools](https://github.com/ipsilon/evmone/pull/1684) - 2026-08-30
* [Commit] [test: Replace gtest with a test driver in the test tools (#1684)](https://github.com/ipsilon/evmone/commit/ab7e49b8211e7f0a35a1502ac82de3f5d732de7a) - 2026-08-30
* [Pull Request] [test: Add the evmone test command](https://github.com/ipsilon/evmone/pull/1685) - 2026-08-31
* [Pull Request] [ci: Add a native riscv64 build on GitHub Actions](https://github.com/ipsilon/evmone/pull/1689) - 2026-08-31
* [Pull Request] [test: Cover what a fixture file's broken cases do to it](https://github.com/ipsilon/evmone/pull/1688) - 2026-08-31
* [Pull Request] [test: Fail a test run which verified nothing](https://github.com/ipsilon/evmone/pull/1687) - 2026-08-31
* [Pull Request] [test: Build one fixture test from its JSON value](https://github.com/ipsilon/evmone/pull/1686) - 2026-08-31
* [Commit] [test: Cover what a fixture file's broken cases do to it (#1688)](https://github.com/ipsilon/evmone/commit/001414dc59c2fcee1f327481d5589f1244b607de) - 2026-08-31
* [Commit] [test: Fail a test run which verified nothing (#1687)](https://github.com/ipsilon/evmone/commit/6a177635fb0b4210eacda649f3003df99ae4e7c4) - 2026-08-31
* [Commit] [test: Build one fixture test from its JSON value (#1686)](https://github.com/ipsilon/evmone/commit/88fbf4488163e467e8a7e31464fbbf59b93b0d32) - 2026-08-31
* [Pull Request] [tooling: Run one command per invocation](https://github.com/ipsilon/evmone/pull/1691) - 2026-09-01
* [Pull Request] [test: Run one blockchain test at a time](https://github.com/ipsilon/evmone/pull/1690) - 2026-09-01
* [Commit] [tooling: Run one command per invocation (#1691)](https://github.com/ipsilon/evmone/commit/c2447d078e3acd6e4a59e8ee09b9d3dcf684919b) - 2026-09-01
* [Commit] [test: Run one blockchain test at a time (#1690)](https://github.com/ipsilon/evmone/commit/c79507667690f391fd6ee42af62dd674b46adfb3) - 2026-09-01
* [Pull Request] [evm: Improve readability of SELFDESTRUCT refund](https://github.com/ipsilon/evmone/pull/1694) - 2026-09-02
* [Pull Request] [test: Count outcomes from the notes](https://github.com/ipsilon/evmone/pull/1693) - 2026-09-02
* [Pull Request] [test: Rename test_files to test_collector](https://github.com/ipsilon/evmone/pull/1692) - 2026-09-02
* [Commit] [evm: Improve readability of SELFDESTRUCT refund (#1694)](https://github.com/ipsilon/evmone/commit/af66b3d0c283d5b76fa93f6eef868c5dcd00615e) - 2026-09-02
* [Commit] [test: Count outcomes from the notes (#1693)](https://github.com/ipsilon/evmone/commit/a203f55f606cc1e8a4d715099432de4f311f952b) - 2026-09-02
* [Commit] [test: Rename test_files to test_collector (#1692)](https://github.com/ipsilon/evmone/commit/28f3aaf3e9e7d860064cbdcfda9a355e59e8b94e) - 2026-09-02
* [Pull Request] [test: Group the integration tests by the command they run](https://github.com/ipsilon/evmone/pull/1695) - 2026-09-03
* [Pull Request] [test: Make a fixture file the only kind of test](https://github.com/ipsilon/evmone/pull/1699) - 2026-09-04
* [Pull Request] [test: Report a file's fixtures one result each](https://github.com/ipsilon/evmone/pull/1700) - 2026-09-04
* [Pull Request] [t8n: Report the block gas used that apply_block computes](https://github.com/ipsilon/evmone/pull/1698) - 2026-09-04
* [Review] [Review on: test: Group the integration tests by the command they run](https://github.com/ipsilon/evmone/pull/1695#pullrequestreview-5112286642) - 2026-09-04
* [Pull Request] [ci: Ask CodSpeed for allocation measurements too](https://github.com/ipsilon/evmone/pull/1697) - 2026-09-04
* [Pull Request] [Convert keccak.c to C++](https://github.com/ipsilon/evmone/pull/1696) - 2026-09-04
* [Commit] [t8n: Report the block gas used that apply_block computes (#1698)](https://github.com/ipsilon/evmone/commit/13ec12d93c4be244f70bcd751b24bb7409a1b64d) - 2026-09-04
* [Commit] [test: Group the integration tests by the command they run (#1695)](https://github.com/ipsilon/evmone/commit/25e59e2104c61cfa640ecee37671d5f6a4d928d2) - 2026-09-04
* [Review] [Review on: test: Make a fixture file the only kind of test](https://github.com/ipsilon/evmone/pull/1699#pullrequestreview-5120384257) - 2026-09-05
* [Review] [Review on: test: Add the evmone test command](https://github.com/ipsilon/evmone/pull/1685#pullrequestreview-5132098592) - 2026-09-07
* [Pull Request] [test: Collect test files as plain paths](https://github.com/ipsilon/evmone/pull/1701) - 2026-09-07
* [Review] [Review on: test: Collect test files as plain paths](https://github.com/ipsilon/evmone/pull/1701#pullrequestreview-5130917775) - 2026-09-07
* [Issue] [evmone test: count -k deselected fixtures separately from skipped](https://github.com/ipsilon/evmone/issues/1703) - 2026-09-07
* [Issue] [evmone test: add a --verbose flag to name each fixture as it runs](https://github.com/ipsilon/evmone/issues/1702) - 2026-09-07
* [Commit] [test: Make a fixture file the only kind of test (#1699)](https://github.com/ipsilon/evmone/commit/20c5b225e45f28560a2f8bab6d7e2e14b82a0086) - 2026-09-07
* [Commit] [test: Collect test files as plain paths (#1701)](https://github.com/ipsilon/evmone/commit/ab3d68edd375cef04609f69dea90d3f71c3bf187) - 2026-09-07
* [Commit] [test: Add the evmone test command (#1685)](https://github.com/ipsilon/evmone/commit/f52b1c1222da9ccc362960beb146f5ed0d757973) - 2026-09-08
* [Pull Request] [test: Register EEST fixtures as ctest tests per directory](https://github.com/ipsilon/evmone/pull/1705) - 2026-09-11
* [Pull Request] [evm: Don't check call depth limit in Osaka](https://github.com/ipsilon/evmone/pull/1704) - 2026-09-11
* [Commit] [evm: Don't check call depth limit in Osaka (#1704)](https://github.com/ipsilon/evmone/commit/42a296cd78438dc4dae54e2b73a8a0f5f4b12bb6) - 2026-09-11
* [Commit] [crypto: Reduce the exponent for the power-of-two modulus part (#1662)](https://github.com/ipsilon/evmone/commit/bf8303f66cb1f87d502aa2f497e0e92d39f8ad00) - 2026-09-11
* [Pull Request] [crypto: Assert the Montgomery multiplication invariants](https://github.com/ipsilon/evmone/pull/1707) - 2026-09-13
* [Pull Request] [state: Replace State::find() with the nonexistent account flag](https://github.com/ipsilon/evmone/pull/1712) - 2026-09-14
* [Pull Request] [t8n: Recover transaction senders from their signatures](https://github.com/ipsilon/evmone/pull/1711) - 2026-09-14
* [Pull Request] [state: Restore account nonexistence when a cold access is reverted](https://github.com/ipsilon/evmone/pull/1709) - 2026-09-14
* [Pull Request] [crypto: Fold the Montgomery carries into a single addition](https://github.com/ipsilon/evmone/pull/1708) - 2026-09-14
* [Commit] [crypto: Fold the Montgomery carries into a single addition (#1708)](https://github.com/ipsilon/evmone/commit/f40021b483ae88f1094241c483c7ee2701988b5c) - 2026-09-14
* [Commit] [crypto: Assert the Montgomery multiplication invariants (#1707)](https://github.com/ipsilon/evmone/commit/f3523c200a8dc1c8c1666937f3b5d866f2f8905f) - 2026-09-14
* [Pull Request] [test: Move the state diff revert test to state_transition](https://github.com/ipsilon/evmone/pull/1717) - 2026-09-15
* [Issue] [state: build_diff() reports deletions for accounts that never existed](https://github.com/ipsilon/evmone/issues/1718) - 2026-09-15
* [Commit] [test: Move the state diff revert test to state_transition (#1717)](https://github.com/ipsilon/evmone/commit/e0ba5d04e09a96a23092d96111b4209c42fd87ab) - 2026-09-15
* [Commit] [state: Restore account nonexistence when a cold access is reverted (#1709)](https://github.com/ipsilon/evmone/commit/8350f81bfda0472b23da91ffad474f20fb07f0c3) - 2026-09-15
* [Pull Request] [evm: Improve style of TransactionReceipt{} construction](https://github.com/ipsilon/evmone/pull/1721) - 2026-09-16
* [Pull Request] [precompiles: Improve style of Result{} construction](https://github.com/ipsilon/evmone/pull/1720) - 2026-09-16
* [Issue] [Compute gas with uint32](https://github.com/ipsilon/evmone/issues/1719) - 2026-09-16
* [Commit] [evm: Improve style of TransactionReceipt{} construction (#1721)](https://github.com/ipsilon/evmone/commit/ee0bf39479025e923e67737d04aaef7e235f4413) - 2026-09-16
* [Commit] [precompiles: Improve style of Result{} construction (#1720)](https://github.com/ipsilon/evmone/commit/5ca6ee4fe16bb299c4ed3e42ad0b051aa981bef2) - 2026-09-16
* [Review] [Review on: test: Add dumping post state for state test running.](https://github.com/ipsilon/evmone/pull/1722#pullrequestreview-5247272807) - 2026-09-18
* [Review] [Review on: test: Report log hash in state test run](https://github.com/ipsilon/evmone/pull/1723#pullrequestreview-5247379198) - 2026-09-18
* [Pull Request] [state: Return block gas used directly](https://github.com/ipsilon/evmone/pull/1725) - 2026-09-18
* [Commit] [state: Return block gas used directly (#1725)](https://github.com/ipsilon/evmone/commit/981aae7a8be95750390c24c586a461f7d329ea96) - 2026-09-19
* [Pull Request] [test: Report the state test summary to a given stream](https://github.com/ipsilon/evmone/pull/1729) - 2026-09-21
* [Pull Request] [Benchmark the execution spec tests on CodSpeed](https://github.com/ipsilon/evmone/pull/1730) - 2026-09-21
* [Commit] [Implement EIP-8037: "State Creation Gas Cost Increase" (#1672)](https://github.com/ipsilon/evmone/commit/e2290c6b72c991ff5636e87c11bc5d81efbce267) - 2026-09-21
* [Commit] [test: Report the state test summary to a given stream (#1729)](https://github.com/ipsilon/evmone/commit/2839b5a5361a8f3c073d96b9c56e937d36ede3eb) - 2026-09-21
* [Pull Request] [Implement EIP-2780: "Resource-based intrinsic transaction gas"](https://github.com/ipsilon/evmone/pull/1733) - 2026-09-22
* [Pull Request] [Implement EIP-8038: "State-access gas cost update"](https://github.com/ipsilon/evmone/pull/1731) - 2026-09-22
* [Review] [Review on: Implement EIP-8038: "State-access gas cost update"](https://github.com/ipsilon/evmone/pull/1731#pullrequestreview-5278882791) - 2026-09-22
* [Pull Request] [evm: Refactor the state-access cost constants](https://github.com/ipsilon/evmone/pull/1732) - 2026-09-22
* [Commit] [Implement EIP-8038: "State-access gas cost update" (#1731)](https://github.com/ipsilon/evmone/commit/6d6b91222ed7a7a667957bc23c9df3c36ef87d12) - 2026-09-22
* [Commit] [evm: Refactor the state-access cost constants (#1732)](https://github.com/ipsilon/evmone/commit/4029845327a39f0e6d110120f20c5636b503dbb4) - 2026-09-22
* [Pull Request] [state: Process the top-level message in a dedicated function](https://github.com/ipsilon/evmone/pull/1736) - 2026-09-23
* [Pull Request] [changelog: List changes for the 0.24.0 release](https://github.com/ipsilon/evmone/pull/1735) - 2026-09-23
* [Review] [Review on: tools: Add option to dump state-diff in state tests](https://github.com/ipsilon/evmone/pull/1722#pullrequestreview-5290149823) - 2026-09-23
* [Pull Request] [ci: Upgrade execution-specs tests](https://github.com/ipsilon/evmone/pull/1734) - 2026-09-23
* [Commit] [evmone 0.24.0](https://github.com/ipsilon/evmone/commit/2a4decd05b7e088b2da0e1f1924f8968e14e3586) - 2026-09-23
* [Commit] [changelog: List changes for the 0.24.0 release (#1735)](https://github.com/ipsilon/evmone/commit/101a15769d5ed69c5a0b2285cb6b297288b326b8) - 2026-09-23
* [Commit] [ci: Upgrade execution-specs tests (#1734)](https://github.com/ipsilon/evmone/commit/c60dd551be2a25bb1262b13e0e9a62049a611981) - 2026-09-23
* [Pull Request] [AGENTS: Keep only the evmone-specific guidance](https://github.com/ipsilon/evmone/pull/1737) - 2026-09-24
* [Commit] [state: Process the top-level message in a dedicated function (#1736)](https://github.com/ipsilon/evmone/commit/d9e925a192ddcf5354cbb35d577d10775c1d86e3) - 2026-09-24
* [Commit] [ci: Benchmark the execution spec tests on CodSpeed (#1730)](https://github.com/ipsilon/evmone/commit/1671d6d86d5e870ae7a4f86e0df47a91b70f226a) - 2026-09-24
* [Commit] [AGENTS: Keep only the evmone-specific guidance (#1737)](https://github.com/ipsilon/evmone/commit/6cb06807b09c6250a8de86f7af7a8685399b1f14) - 2026-09-24
* [Pull Request] [test: Express the capped refund expectations as fractions of the gas](https://github.com/ipsilon/evmone/pull/1742) - 2026-09-27
* [Pull Request] [state: Charge the recipient creation before resolving the delegation](https://github.com/ipsilon/evmone/pull/1740) - 2026-09-27
* [Pull Request] [state: Pass the transaction to process_authorization_list()](https://github.com/ipsilon/evmone/pull/1741) - 2026-09-27
* [Pull Request] [ci: Benchmark the walltime on CodSpeed](https://github.com/ipsilon/evmone/pull/1743) - 2026-09-28
* [Commit] [state: Pass the transaction to process_authorization_list() (#1741)](https://github.com/ipsilon/evmone/commit/6aebdeb5ff449bad7c4aab0ca235fc116ccbe06e) - 2026-09-28
* [Commit] [state: Charge the recipient creation before resolving the delegation (#1740)](https://github.com/ipsilon/evmone/commit/875ac7fffe3428d3d35825da053be2eabc33b3b0) - 2026-09-28
* [Commit] [test: Express the capped refund expectations as fractions of the gas (#1742)](https://github.com/ipsilon/evmone/commit/9921e040141f01443bd57aa077fbc0805442977b) - 2026-09-28
[ethereum/execution-specs](https://github.com/ethereum/execution-specs)
* [Review] [Review on: feat(tests): EIP-8037 SELFDESTRUCT new-account state gas spill and refill](https://github.com/ethereum/execution-specs/pull/3069#pullrequestreview-4610030364) - 2026-07-01
* [Pull Request] [feat(tests): EIP-8037 reject tx exceeding remaining block state gas](https://github.com/ethereum/execution-specs/pull/3081) - 2026-07-01
* [Pull Request] [feat(tests): EIP-8037 calldata floor binds with an over-cap reservoir](https://github.com/ethereum/execution-specs/pull/3080) - 2026-07-01
* [Pull Request] [feat(tests): extend block-gas inclusion boundary test to Osaka](https://github.com/ethereum/execution-specs/pull/3076) - 2026-07-01
* [Review] [Review on: feat(clients): migrate evmone t8n to the `evmone t8n` subcommand](https://github.com/ethereum/execution-specs/pull/3063#pullrequestreview-4608387815) - 2026-07-01
* [Commit] [feat(tests): EIP-8037 CALL new-account state gas exact-fit boundary (#3067)](https://github.com/ethereum/execution-specs/commit/a3659742a5d774791b117cc359daea1e76f314de) - 2026-07-01
* [Commit] [feat(tests): EIP-8037 base fee follows the bottleneck gas dimension (#3039)](https://github.com/ethereum/execution-specs/commit/7c634a428c65c7081c0008b54d55dded971e5055) - 2026-07-01
* [Commit] [feat(tests): EIP-8037 SELFDESTRUCT new-account state gas spill and refill (#3069)](https://github.com/ethereum/execution-specs/commit/af05361ff79f00ec341c375f61b3ccdd6019b4d5) - 2026-07-01
* [Commit] [refactor(spec-specs): derive EIP-8037 state gas used from reservoir/spill (#3027)](https://github.com/ethereum/execution-specs/commit/9920b6e67cb0a26305b2c6a9578aabe0b74399cd) - 2026-07-01
* [Commit] [feat(tests): extend block-gas inclusion boundary test to Osaka (#3076)](https://github.com/ethereum/execution-specs/commit/6b35e9095eab919aa40ecdff6260f0313a627aee) - 2026-07-01
* [Pull Request] [feat(tests): EIP-8246 selfdestruct_no_burn suite coverage gaps](https://github.com/ethereum/execution-specs/pull/3084) - 2026-07-02
* [Review] [Review on: feat(tests): EIP-8246 selfdestruct_no_burn suite coverage gaps](https://github.com/ethereum/execution-specs/pull/3084#pullrequestreview-4619256878) - 2026-07-02
* [Pull Request] [feat(tests): EIP-8037 auth refund funds state gas only, not regular](https://github.com/ethereum/execution-specs/pull/3083) - 2026-07-02
* [Pull Request] [feat(tests): EIP-7928 records an absent system contract in the BAL](https://github.com/ethereum/execution-specs/pull/3087) - 2026-07-02
* [Pull Request] [feat(tests): access-list slot warmth survives a failed CREATE2](https://github.com/ethereum/execution-specs/pull/3086) - 2026-07-02
* [Commit] [feat(tests): EIP-8037 auth refund funds state gas only, not regular (#3083)](https://github.com/ethereum/execution-specs/commit/c074f38fa5a2dcc1d7e079c28a08b2eeaac11447) - 2026-07-02
* [Commit] [feat(tests): EIP-7928 records an absent system contract in the BAL (#3087)](https://github.com/ethereum/execution-specs/commit/abcc82a47fd99c7a53ffd71898f3d5df33b3ea40) - 2026-07-02
* [Commit] [feat(tests): access-list slot warmth survives a failed CREATE2 (#3086)](https://github.com/ethereum/execution-specs/commit/ebbe644a538bb3a4fa23432b690151e00b1c2449) - 2026-07-02
* [Commit] [feat(tests): EIP-8037 calldata floor binds with an over-cap reservoir (#3080)](https://github.com/ethereum/execution-specs/commit/64ed6762332162bbedb66657cab156cfa2b22c3d) - 2026-07-02
* [Commit] [feat(tests): EIP-8037 reject tx exceeding remaining block state gas (#3081)](https://github.com/ethereum/execution-specs/commit/b2f7bd94c4caed46dfb4661dca4b3491430e05dd) - 2026-07-02
* [Commit] [feat(tests): EIP-8037 SSTORE-set state charge exact-fit spill boundary (#3072)](https://github.com/ethereum/execution-specs/commit/fdc800afd7a2c02fd78816ba70a7b22c6545f04a) - 2026-07-02
* [Commit] [feat(tests): EIP-8037 CREATE-onto-alive refunds NEW_ACCOUNT to gas_left (#3073)](https://github.com/ethereum/execution-specs/commit/3b3840adfb3658aa24e6cee9f2ccba6edbae5ad5) - 2026-07-02
* [Commit] [feat(tests): EIP-8037 spilled NEW_ACCOUNT gas consumed on caller halt (#3061)](https://github.com/ethereum/execution-specs/commit/9c938836b9e50aba1ea920c978d49d0b188d6273) - 2026-07-02
* [Commit] [chore(test-client-clis): migrate evmone t8n to the `evmone t8n` subcommand (#3063)](https://github.com/ethereum/execution-specs/commit/b6956dbe42a64d143569d5e9b20a0e7f7b9d0ac9) - 2026-07-02

* [Pull Request] [fix(testing): clear watch screen via Console, not deprecated os.system](https://github.com/ethereum/execution-specs/pull/3102) - 2026-07-03
* [Pull Request] [docs(spec-specs): fix stale Amsterdam fork docstring and comments](https://github.com/ethereum/execution-specs/pull/3097) - 2026-07-03
* [Pull Request] [refactor(spec-specs): credit CREATE refund before child incorporation](https://github.com/ethereum/execution-specs/pull/3099) - 2026-07-03
* [Commit] [fix(testing): clear watch screen via Console, not deprecated os.system (#3102)](https://github.com/ethereum/execution-specs/commit/f188d01b1c5f78fc8b3ff84a3b4e80d626034242) - 2026-07-03
* [Commit] [docs(spec-specs): fix stale Amsterdam fork docstring and comments (#3097)](https://github.com/ethereum/execution-specs/commit/3da5390f9f1d330acbd845025a89564e455ba743) - 2026-07-03
* [Commit] [feat(tests): EIP-8246 creation-tx initcode selfdestruct coverage (#3084)](https://github.com/ethereum/execution-specs/commit/7603ff69a8dca74dfbbcdd7c90c63f023d4e8f77) - 2026-07-03
* [Pull Request] [feat(tests): add type-0 transaction RLP validity tests](https://github.com/ethereum/execution-specs/pull/3156) - 2026-07-13
* [Pull Request] [feat(tests): restore sstore_combinations as a hand-written test](https://github.com/ethereum/execution-specs/pull/3154) - 2026-07-13
* [Pull Request] [feat(tests): add dynamic-destination JUMP/JUMPI invalid-target tests](https://github.com/ethereum/execution-specs/pull/3153) - 2026-07-13
* [Pull Request] [feat(tests): add CREATE refund-vs-child-spill routing test](https://github.com/ethereum/execution-specs/pull/3163) - 2026-07-14
* [Commit] [feat(tests): restore sstore_combinations as a hand-written test (#3154)](https://github.com/ethereum/execution-specs/commit/f34ff59046e7c31ffbd2dd18124554c71fe28e41) - 2026-07-14
* [Commit] [feat(tests): add CREATE refund-vs-child-spill routing test (#3163)](https://github.com/ethereum/execution-specs/commit/86a66991ca525238d97d4448d70d75c56a622c02) - 2026-07-14
* [Pull Request] [feat(tests): add EIP-2681 nonce-reaching-max tests](https://github.com/ethereum/execution-specs/pull/3226) - 2026-07-23
* [Commit] [feat(tests): add EIP-2681 nonce-reaching-max regression tests (#3226)](https://github.com/ethereum/execution-specs/commit/04e7b0daf64c5490cf0c4a7c132d2ac0c4f5419a) - 2026-07-24
* [Pull Request] [feat(tests): add ef_prefix deposit-halt mode to EIP-8037 state-gas test](https://github.com/ethereum/execution-specs/pull/3233) - 2026-07-25
* [Pull Request] [feat(tests): cover ModExp gas before EIP-2565](https://github.com/ethereum/execution-specs/pull/3237) - 2026-07-26
* [Commit] [feat(tests): add ef_prefix deposit-halt mode to EIP-8037 state-gas test (#3233)](https://github.com/ethereum/execution-specs/commit/7c4177ace2fcabd6aaa86be043cbc813065c4bb7) - 2026-07-27
* [Commit] [feat(tests): add dynamic-destination JUMP/JUMPI invalid-target tests (#3153)](https://github.com/ethereum/execution-specs/commit/ad970077a4d866b1d15cd171fa708de49760a4f6) - 2026-07-30
* [Pull Request] [feat(tests): EIP-7928 - union reverted storage reads across transactions](https://github.com/ethereum/execution-specs/pull/3399) - 2026-08-19
* [Commit] [feat(tests): EIP-7928 - union reverted storage reads across transactions (#3399)](https://github.com/ethereum/execution-specs/commit/3d473e865a6ff78321e8b7b015b0e9a4bb8da892) - 2026-08-20
* [Pull Request] [feat(tests): EIP-7702 - keep authority storage when clearing a delegation](https://github.com/ethereum/execution-specs/pull/3421) - 2026-08-22
* [Pull Request] [feat(tests): EIP-7702 - precompile calls from a delegated frame](https://github.com/ethereum/execution-specs/pull/3420) - 2026-08-22
* [Pull Request] [feat(tests): EIP-8037 - consume spilled state gas along a halt chain](https://github.com/ethereum/execution-specs/pull/3423) - 2026-08-24
* [Commit] [feat(tests): EIP-7702 - precompile calls from a delegated frame (#3420)](https://github.com/ethereum/execution-specs/commit/df93c004ab19c3f04350c5b29dc29df15cf5f26e) - 2026-08-24
* [Commit] [feat(tests): EIP-7702 - keep authority storage when clearing a delegation (#3421)](https://github.com/ethereum/execution-specs/commit/7ae05827b0fc919377e90a5a1a98b99db9d0bef5) - 2026-08-24
* [Pull Request] [feat(test-benchmark): strengthen and consolidate TSTORE benchmark](https://github.com/ethereum/execution-specs/pull/3441) - 2026-08-25
* [Pull Request] [refactor(test-benchmark): tidy SSTORE storage benchmark](https://github.com/ethereum/execution-specs/pull/3442) - 2026-08-25
* [Commit] [refactor(test-benchmark): tidy SSTORE storage benchmark (#3442)](https://github.com/ethereum/execution-specs/commit/20f7f6271a720091e5fea0a82e7bc802866ae36a) - 2026-08-26
* [Commit] [feat(tests): EIP-8037 - consume spilled state gas along a halt chain (#3423)](https://github.com/ethereum/execution-specs/commit/6711bfd3f661a54eda1bde89757228f986b828cc) - 2026-08-26
* [Pull Request] [feat(tests): ECRECOVER - cover R == -G with u1 < u2 and u1 == u2](https://github.com/ethereum/execution-specs/pull/3459) - 2026-08-27
* [Pull Request] [feat(tests): EIP-7928 - storage reads of a recreated destroyed account](https://github.com/ethereum/execution-specs/pull/3475) - 2026-08-31
* [Commit] [feat(tests): EIP-7928 - storage reads of a recreated destroyed account (#3475)](https://github.com/ethereum/execution-specs/commit/c7691a64b4ebdde033f1e27fe2932e71f6a22eb2) - 2026-08-31
* [Commit] [test(tests): ECRECOVER - cover R == -G with u1 < u2 and u1 == u2 (#3459)](https://github.com/ethereum/execution-specs/commit/aee3eb2b02e49adf3c52b77c415907006e3d8a34) - 2026-08-31
* [Commit] [feat(tests): add type-0 transaction RLP validity tests (#3156)](https://github.com/ethereum/execution-specs/commit/2909015e4275d047cebfc119653c0e123c8689cd) - 2026-09-01
* [Pull Request] [feat(tests): sweep the refund merge over every call and create opcode](https://github.com/ethereum/execution-specs/pull/3506) - 2026-09-02
* [Pull Request] [feat(tests): cover a cross-frame state gas refund with a funded reservoir](https://github.com/ethereum/execution-specs/pull/3498) - 2026-09-02
* [Pull Request] [feat(tests): cover a cross-frame state gas refund after a delegation spill](https://github.com/ethereum/execution-specs/pull/3499) - 2026-09-02
* [Commit] [feat(tests): sweep the refund merge over every call and create opcode (#3506)](https://github.com/ethereum/execution-specs/commit/ad1952495186496c24721f4da2a265b1cd9ccb1c) - 2026-09-02
* [Commit] [feat(tests): cover a cross-frame state gas refund with a funded reservoir (#3498)](https://github.com/ethereum/execution-specs/commit/8faf36a445d46a8f40ab1f4d274edcbe5a75ba17) - 2026-09-02
* [Commit] [feat(tests): cover a cross-frame state gas refund after a delegation spill (#3499)](https://github.com/ethereum/execution-specs/commit/814b31327b2f1f139fe5ffd7fd1c2e91e8f9e7e4) - 2026-09-02
* [Pull Request] [refactor(tests): separate the gas window and receipt tests](https://github.com/ethereum/execution-specs/pull/3512) - 2026-09-03
* [Commit] [refactor(tests): separate the gas window and receipt tests (#3512)](https://github.com/ethereum/execution-specs/commit/b462ba26e94f743511ec749754352d374838769b) - 2026-09-03
* [Pull Request] [fix(tests): EIP-8037 - drop double-counted hash gas in code deposit guard](https://github.com/ethereum/execution-specs/pull/3554) - 2026-09-09
* [Pull Request] [feat(tests): EIP-8037 - code deposit regular gas with a covering reservoir](https://github.com/ethereum/execution-specs/pull/3553) - 2026-09-09
* [Pull Request] [refactor(tests): fold the simple ported ECRECOVER cases into test_precompiles](https://github.com/ethereum/execution-specs/pull/3574) - 2026-09-11
* [Pull Request] [feat(tests): in-range signature that recovers no public key](https://github.com/ethereum/execution-specs/pull/3573) - 2026-09-11
* [Commit] [feat(tests): EIP-8037 - code deposit regular gas with a covering reservoir (#3553)](https://github.com/ethereum/execution-specs/commit/0f282c517f47a4ee55d8654de233b93bbb508ce7) - 2026-09-14
* [Commit] [fix(tests): EIP-8037 - drop double-counted hash gas in code deposit guard (#3554)](https://github.com/ethereum/execution-specs/commit/7281bf17dd1efb9a41b3f9f49e11eb23a8188b0e) - 2026-09-14
* [Commit] [feat(tests): in-range signature that recovers no public key (#3573)](https://github.com/ethereum/execution-specs/commit/e35787f5c67dd55c3a6874755b4b6a54bd6f255f) - 2026-09-14
* [Commit] [refactor(tests): fold the simple ported ECRECOVER cases into test_precompiles (#3574)](https://github.com/ethereum/execution-specs/commit/21a0b37088131836c9060197d046792d35d95c79) - 2026-09-14
* [Pull Request] [feat(tests): fold the ECRECOVER v and curve-order cases into test_precompiles](https://github.com/ethereum/execution-specs/pull/3589) - 2026-09-15
* [Pull Request] [feat(tests): port the repeated ECRECOVER call fillers](https://github.com/ethereum/execution-specs/pull/3590) - 2026-09-15
* [Commit] [feat(tests): fold the ECRECOVER v and curve-order cases into test_precompiles (#3589)](https://github.com/ethereum/execution-specs/commit/f7847b76bac6113cce6a94e8d62c734609b7ec32) - 2026-09-15
* [Commit] [feat(test-benchmark): strengthen and consolidate TSTORE benchmark (#3441)](https://github.com/ethereum/execution-specs/commit/71a7b18466a3293e32ab04e6fce074ad8986da74) - 2026-09-18
* [Pull Request] [feat(test-benchmark): pre-fund CREATE targets and add randomized jumpdest analysis](https://github.com/ethereum/execution-specs/pull/3631) - 2026-09-22
* [Commit] [feat(tests): port the repeated ECRECOVER call fillers (#3590)](https://github.com/ethereum/execution-specs/commit/24124a6e41519cd1acef6fbf276a093631b1c53f) - 2026-09-22
* [Pull Request] [feat(test-benchmark): add TSTORE key-distribution benchmark](https://github.com/ethereum/execution-specs/pull/3637) - 2026-09-23
* [Commit] [feat(test-benchmark): add TSTORE key-distribution benchmark (#3637)](https://github.com/ethereum/execution-specs/commit/f1d9a04433e800857007f01130bac779d61e3414) - 2026-09-25
* [Commit] [feat(test-benchmark): pre-fund CREATE targets and add randomized jumpdest analysis (#3631)](https://github.com/ethereum/execution-specs/commit/f541fc1f76e8109ba419da243da9a8abdecb099b) - 2026-09-25
* [Pull Request] [feat(test-benchmark): add gas-mutated point-evaluation benchmark](https://github.com/ethereum/execution-specs/pull/3660) - 2026-09-27
* [Commit] [feat(test-benchmark): add gas-mutated point-evaluation benchmark (#3660)](https://github.com/ethereum/execution-specs/commit/86f1982e5e273e03f9f1c60b588e3b57d6df18e5) - 2026-09-28
* [Pull Request] [feat(tests): cover EIP-2780 preparation halt after repeated and self-sponsored authorizations](https://github.com/ethereum/execution-specs/pull/3671) - 2026-09-29
* [Pull Request] [feat(tests): cover EIP-8037 partial-reservoir new-account charge and precompile OOG after spill](https://github.com/ethereum/execution-specs/pull/3673) - 2026-09-29
* [Commit] [feat(tests): cover EIP-2780 preparation halt after repeated and self-sponsored authorizations (#3671)](https://github.com/ethereum/execution-specs/commit/56dbe51551158dcf41ba819392e6d575cfb6f011) - 2026-09-29
* [Commit] [feat(tests): cover EIP-8037 partial-reservoir new-account charge and precompile OOG after spill (#3673)](https://github.com/ethereum/execution-specs/commit/949856f3c29014beff31c34500c08da725e9cf6a) - 2026-09-30
[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Update EIP-8037: charge account creation conditionally at access](https://github.com/ethereum/EIPs/pull/11858) - 2026-07-03
* [Commit] [Update EIP-8037: charge account creation conditionally at access](https://github.com/ethereum/EIPs/commit/a4801f3bb1d1380ecc7db5f988b222684ae098eb) - 2026-07-07

* [Pull Request] [Update EIP-8037: decouple SYSTEM_MAX_SSTORES_PER_CALL from request bounds](https://github.com/ethereum/EIPs/pull/12238) - 2026-08-24
* [Pull Request] [Update EIP-8246: give a concrete example of L2 burn usage](https://github.com/ethereum/EIPs/pull/12237) - 2026-08-24
* [Pull Request] [Update EIP-8246: note the CREATE2 redeploy of a funded remnant](https://github.com/ethereum/EIPs/pull/12234) - 2026-08-24
* [Commit] [Update EIP-8037: decouple SYSTEM_MAX_SSTORES_PER_CALL from request bounds](https://github.com/ethereum/EIPs/commit/187336f46c2b54ae295ced6e8cffd48bf5989ba6) - 2026-08-25
* [Pull Request] [Update EIP-8037: restore a frame's state-gas on rollback](https://github.com/ethereum/EIPs/pull/12256) - 2026-08-28
* [Pull Request] [Update EIP-8037: refill state-gas for a SELFDESTRUCTed account](https://github.com/ethereum/EIPs/pull/12249) - 2026-08-27
* [Pull Request] [Update EIP-8037: return state-gas to gas_left when a child merges](https://github.com/ethereum/EIPs/pull/12265) - 2026-08-29
* [Review] [Review on: Update EIP-8037: note that gas_left can increase within a frame](https://github.com/ethereum/EIPs/pull/12285#pullrequestreview-5089137234) - 2026-09-02
* [Pull Request] [Update EIP-8037: correct the general state-gas charge timing](https://github.com/ethereum/EIPs/pull/12284) - 2026-09-02
* [Pull Request] [Update EIP-8037: remove the duplicated calldata floor note](https://github.com/ethereum/EIPs/pull/12283) - 2026-09-02
* [Pull Request] [Update EIP-8037: remove unused evm_execution_gas_used counter](https://github.com/ethereum/EIPs/pull/12282) - 2026-09-02
* [Pull Request] [Update EIP-8246: Move to Last Call](https://github.com/ethereum/EIPs/pull/12297) - 2026-09-04
* [Commit] [Update EIP-8246: give a concrete example of L2 burn usage](https://github.com/ethereum/EIPs/commit/9207c6011f526bd40abd79649484a1a342585bd4) - 2026-09-04
* [Commit] [Update EIP-8246: note the CREATE2 redeploy of a funded remnant](https://github.com/ethereum/EIPs/commit/9388239ee5205f341d948a73bf8eb109f761b167) - 2026-09-04
* [Commit] [Update EIP-8037: remove unused evm_execution_gas_used counter](https://github.com/ethereum/EIPs/commit/052029f3625328d6f51dec8e62a7090201e66f17) - 2026-09-04
* [Commit] [Update EIP-8037: return state-gas to gas_left when a child merges](https://github.com/ethereum/EIPs/commit/3ff5cff17a11ab31273ee14ebea0df8bbc4f4aef) - 2026-09-04
* [Commit] [Update EIP-8037: correct the general state-gas charge timing](https://github.com/ethereum/EIPs/commit/c406bdb2ffbf2fbf9d85698e97b3b2e8b6e79112) - 2026-09-04
* [Commit] [Update EIP-8037: remove the duplicated calldata floor note](https://github.com/ethereum/EIPs/commit/58596a9911b945fc855caa80a904c5b3f4c4f254) - 2026-09-04
* [Commit] [Update EIP-8037: restore a frame's state-gas on rollback](https://github.com/ethereum/EIPs/commit/65d177d431638639d35897d6e869301a5ea8a02c) - 2026-09-04
* [Pull Request] [Update EIP-8037: keep pre-execution state-gas out of the frame rollback](https://github.com/ethereum/EIPs/pull/12303) - 2026-09-07
* [Pull Request] [Update EIP-8037: cap the transaction gas limit at 2^32-1](https://github.com/ethereum/EIPs/pull/12311) - 2026-09-10
* [Commit] [Update EIP-8037: cap the transaction gas limit at 2^32-1](https://github.com/ethereum/EIPs/commit/d7087803ca236498c73f64665df0ddac7d621950) - 2026-09-14
* [Commit] [Update EIP-8037: keep pre-execution state-gas out of the frame rollback](https://github.com/ethereum/EIPs/commit/9dcd72754f3fe4b48a4dbeffee669dc4c60f7ec5) - 2026-09-14
* [Commit] [Update EIP-8246: Move to Last Call](https://github.com/ethereum/EIPs/commit/2db02af3e4e8c3553b6419a0b6159fcef599ce48) - 2026-09-15
* [Pull Request] [Update EIP-8037: add Gary Rong as co-author](https://github.com/ethereum/EIPs/pull/12402) - 2026-09-30
* [Pull Request] [Update EIP-8037: add Spencer Taylor-Brown as co-author](https://github.com/ethereum/EIPs/pull/12401) - 2026-09-30
* [Pull Request] [Update EIP-8037: add Paweł Bylica as co-author](https://github.com/ethereum/EIPs/pull/12400) - 2026-09-30
* [Commit] [Update EIP-8037: add Paweł Bylica as co-author](https://github.com/ethereum/EIPs/commit/94796f65120a8a17d3488ba948eed522912bef99) - 2026-09-30
[erigontech/erigon](https://github.com/erigontech/erigon)
* [Review] [Review on: types: reject legacy transactions in typed envelopes](https://github.com/erigontech/erigon/pull/22522#pullrequestreview-4717730901) - 2026-07-16
* [Pull Request] [types: reject empty-string element in RLP transaction-list decode](https://github.com/erigontech/erigon/pull/22514) - 2026-07-16
* [Commit] [types: reject empty-string element in RLP transaction-list decode (#22514)](https://github.com/erigontech/erigon/commit/cc8fe456daef63f3938dcb0c51dbf323d620c2a2) - 2026-07-16
* [Pull Request] [execution/types: reject truncated typed transactions in block-body decoding](https://github.com/erigontech/erigon/pull/23000) - 2026-08-04
* [Commit] [execution/types: reject truncated typed transactions in block-body decoding (#23000)](https://github.com/erigontech/erigon/commit/2c50255829a8af4207c80abe09ce6d2375c3c2f6) - 2026-08-05
* [Issue] [EIP-7928: different block_access_list_hash than other clients, valid block rejected](https://github.com/erigontech/erigon/issues/23407) - 2026-08-19

* [Issue] [EIP-7928: BAL omits a touched RIPEMD-160 (0x03), valid block rejected](https://github.com/erigontech/erigon/issues/23670) - 2026-08-29
* [Pull Request] [execution/vm: return state-gas to gas_left when a child merges](https://github.com/erigontech/erigon/pull/23718) - 2026-09-01
* [Review] [Review on: execution/vm: evmone_precompiles v0.23.0](https://github.com/erigontech/erigon/pull/23231#pullrequestreview-5090811790) - 2026-09-02
* [Review] [Review on: execution/vm: return state-gas to gas_left when a child merges](https://github.com/erigontech/erigon/pull/23718#pullrequestreview-5111455686) - 2026-09-04
* [Review] [Review on: ci: update eest devnet fixtures to v8.1.4](https://github.com/erigontech/erigon/pull/23796#pullrequestreview-5112344637) - 2026-09-04
* [Commit] [execution/vm: return state-gas to gas_left when a child merges (#23718)](https://github.com/erigontech/erigon/commit/ecb849c4415f51505148fc901cbff7b447edb03e) - 2026-09-04
* [Pull Request] [build: give C++ deps the same cgo flags as C](https://github.com/erigontech/erigon/pull/23874) - 2026-09-08
* [Pull Request] [build: compile the cgo deps with clang-22](https://github.com/erigontech/erigon/pull/23893) - 2026-09-09
* [Review] [Review on: build, ci: require x86-64-v2 on amd64, drop the v1 release artifact](https://github.com/erigontech/erigon/pull/23877#pullrequestreview-5151117149) - 2026-09-09
* [Pull Request] [execution/vm: JUMPDEST analysis bitmap marks jump destinations](https://github.com/erigontech/erigon/pull/24363) - 2026-09-28
* [Review] [Review on: execution/vm: JUMPDEST analysis bitmap marks jump destinations](https://github.com/erigontech/erigon/pull/24363#pullrequestreview-5337274069) - 2026-09-28
* [Pull Request] [execution/vm: SSE4 JUMPDEST analysis](https://github.com/erigontech/erigon/pull/24364) - 2026-09-28
* [Pull Request] [execution/vm: NEON JUMPDEST analysis](https://github.com/erigontech/erigon/pull/24438) - 2026-09-30
* [Pull Request] [execution/state: keep code hash in sync with code read from version map](https://github.com/erigontech/erigon/pull/24432) - 2026-09-30
* [Pull Request] [execution/state: remove unused commited flag from code reads](https://github.com/erigontech/erigon/pull/24431) - 2026-09-30
* [Pull Request] [execution/state: refreshCode returns accounts.Code](https://github.com/erigontech/erigon/pull/24430) - 2026-09-30
* [Pull Request] [execution/state, execution/vm: read callee code and code hash together](https://github.com/erigontech/erigon/pull/24429) - 2026-09-30
* [Pull Request] [execution: remove unused TraceJumpDest config](https://github.com/erigontech/erigon/pull/24424) - 2026-09-30
* [Commit] [execution: remove unused TraceJumpDest config (#24424)](https://github.com/erigontech/erigon/commit/eba0974977bb956f2530bceb905b1673107dcd32) - 2026-09-30
[ethereum/go-ethereum](https://github.com/ethereum/go-ethereum)
* [Issue] [tests: validateHeader compares baseFeePerGas with reflect.DeepEqual, so a zero base fee always fails](https://github.com/ethereum/go-ethereum/issues/35555) - 2026-08-19

* [Issue] [core: BlockChain.Stop does not wait for the block prefetcher, which refills the reset pathdb clean caches (leak)](https://github.com/ethereum/go-ethereum/issues/35817) - 2026-09-28
[hyperledger/besu](https://github.com/hyperledger/besu)
* [Issue] [Amsterdam: failing value-bearing CALLCODE to a precompile is charged no gas](https://github.com/besu-eth/besu/issues/11124) - 2026-08-22

* [Issue] [An invalid transaction signature can be reported as an internal error](https://github.com/besu-eth/besu/issues/11278) - 2026-09-11
[NethermindEth/nethermind](https://github.com/NethermindEth/nethermind)
* [Issue] [Amsterdam: spilled EIP-8037 state gas is credited back to the parent reservoir on halt](https://github.com/NethermindEth/nethermind/issues/12964) - 2026-08-23

* [Issue] [NativeAOT: ConfigProvider fails, TypeDiscovery calls Assembly.GetReferencedAssemblies](https://github.com/NethermindEth/nethermind/issues/13992) - 2026-09-28
* [Issue] [NativeAOT: CollectionExtensions.NoResizeClear/NoLockClear throw (reflection on ConcurrentDictionary internals)](https://github.com/NethermindEth/nethermind/issues/13991) - 2026-09-28
[erigontech/rpc-tests](https://github.com/erigontech/rpc-tests)
* [Review] [Review on: eth_simulateV1: update test_28 to remove EIP-7610 check ](https://github.com/erigontech/rpc-tests/pull/594#pullrequestreview-5091016403) - 2026-09-02
* [Review] [Review on: eth_simulateV1: update test_28 to remove EIP-7610 check ](https://github.com/erigontech/rpc-tests/pull/594#pullrequestreview-5099586793) - 2026-09-03

[paradigmxyz/reth](https://github.com/paradigmxyz/reth)
* [Issue] [engine_newPayload returns internal error (-32603) for an in-range but unrecoverable transaction signature](https://github.com/paradigmxyz/reth/issues/27241) - 2026-09-15
## Q2 2026


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Review] [Review on: execution/vm: optimize KZG point evaluation precompile (~24% faster)](https://github.com/erigontech/erigon/pull/20273#pullrequestreview-4045503641) - 2026-04-01

* [Pull Request] [execution/state: drop ethconfig.Sync dependency from StateV3](https://github.com/erigontech/erigon/pull/20425) - 2026-04-08
* [Review] [Review on: execution/state: drop ethconfig.Sync dependency from StateV3](https://github.com/erigontech/erigon/pull/20425#pullrequestreview-4079999505) - 2026-04-09
* [Pull Request] [[throwaway] Instrument EVM to log SELFDESTRUCT burn events](https://github.com/erigontech/erigon/pull/20828) - 2026-04-26
* [Commit] [execution/state: drop ethconfig.Sync dependency from StateV3 (#20425)](https://github.com/erigontech/erigon/commit/b74a57a7c873ad3c5669a12c1d3fb413a849cc66) - 2026-05-13
[ethereum/evmone](https://github.com/ethereum/evmone)
* [Pull Request] [crypto: Use local accumulator t[] in mul_amm_256 to avoid aliasing](https://github.com/ipsilon/evmone/pull/1477) - 2026-04-02
* [Issue] [Check clang's wrap behavior types](https://github.com/ipsilon/evmone/issues/1476) - 2026-04-02
* [Issue] [Enable SHA-256 ARM NEON acceleration on aarch64 Linux](https://github.com/ipsilon/evmone/issues/1478) - 2026-04-04
* [Pull Request] [crypto: Hardening asserts, noexcept fixes, and safety checks](https://github.com/ipsilon/evmone/pull/1491) - 2026-04-06
* [Pull Request] [crypto: Restrict conjugate() to degree-2 extension fields](https://github.com/ipsilon/evmone/pull/1485) - 2026-04-06
* [Pull Request] [crypto: Document preconditions and edge cases in ECC/pairing code](https://github.com/ipsilon/evmone/pull/1481) - 2026-04-06
* [Pull Request] [crypto: Make FROBENIUS_COEFFS const](https://github.com/ipsilon/evmone/pull/1479) - 2026-04-06
* [Issue] [statetest: BLOCKHASH range check breaks when currentNumber > 2^63-1](https://github.com/ipsilon/evmone/issues/1493) - 2026-04-06
* [Issue] [t8n: currentDifficulty diverges for currentTimestamp > 2^63-1](https://github.com/ipsilon/evmone/issues/1492) - 2026-04-06
* [Issue] [statetest: transaction.secretKey is ignored unless sender is provided](https://github.com/ipsilon/evmone/issues/1490) - 2026-04-06
* [Issue] [statetest: tx chainId parsed as uint8 (rejects chainId > 255)](https://github.com/ipsilon/evmone/issues/1489) - 2026-04-06
* [Issue] [t8n: typed tx JSON with yParity (no v) is rejected](https://github.com/ipsilon/evmone/issues/1488) - 2026-04-06
* [Issue] [t8n: legacy tx with v>255 (high chainId) is rejected by JSON parser](https://github.com/ipsilon/evmone/issues/1487) - 2026-04-06
* [Issue] [t8n: CHAINID opcode ignores --state.chainid (hardcoded to 1)](https://github.com/ipsilon/evmone/issues/1486) - 2026-04-06
* [Issue] [t8n: currentGasLimit >= 2^63 wraps signed and rejects valid txs](https://github.com/ipsilon/evmone/issues/1484) - 2026-04-06
* [Issue] [t8n: forged authorizationList signer is trusted over EIP-7702 signature recovery](https://github.com/ipsilon/evmone/issues/1483) - 2026-04-06
* [Issue] [t8n: sender/signature mismatch is accepted (JSON sender trusted over v/r/s)](https://github.com/ipsilon/evmone/issues/1482) - 2026-04-06
* [Issue] [test/state: blob fee affordability overflow can accept invalid blob tx (diverges from geth)](https://github.com/ipsilon/evmone/issues/1480) - 2026-04-06
* [Commit] [crypto: Hardening asserts, noexcept fixes, and safety checks (#1491)](https://github.com/ipsilon/evmone/commit/6a65cfff8d61ddcf7cddc4218c153cf7a85781e8) - 2026-04-06
* [Commit] [crypto: Document preconditions and edge cases in ECC/pairing code (#1481)](https://github.com/ipsilon/evmone/commit/2381428d39eb4a4e07ba2cb2d2728b2ee2c88e6a) - 2026-04-06
* [Commit] [crypto: Make FROBENIUS_COEFFS const (#1479)](https://github.com/ipsilon/evmone/commit/cf5bd56eda5400c8d0a9ad387f736d25e57d775f) - 2026-04-06
* [Pull Request] [Merge EVMC git submodule into evmone project](https://github.com/ipsilon/evmone/pull/1499) - 2026-04-07
* [Pull Request] [build: Add explicit CLI11 dependency](https://github.com/ipsilon/evmone/pull/1500) - 2026-04-07
* [Pull Request] [test: Don't test evmone with evmc-vmtester](https://github.com/ipsilon/evmone/pull/1498) - 2026-04-07
* [Pull Request] [docs,build: Remove outdated mention of evm-test](https://github.com/ipsilon/evmone/pull/1497) - 2026-04-07
* [Issue] [Prague/Osaka set-code tx can skip top-level execution when sender nonce reaches 2^64-1 pre-execution](https://github.com/ipsilon/evmone/issues/1496) - 2026-04-07
* [Issue] [Top-level tx at nonce 2^64-2 is skipped as light failure (EIP-2681 mismatch)](https://github.com/ipsilon/evmone/issues/1495) - 2026-04-07
* [Issue] [Core EIP-7702 delegation parser accepts non-23-byte designators](https://github.com/ipsilon/evmone/issues/1494) - 2026-04-07
* [Commit] [build: Add explicit CLI11 dependency (#1500)](https://github.com/ipsilon/evmone/commit/6efe93e7d68bff3d7bc8a47a32cdd671c1d3931a) - 2026-04-07
* [Commit] [test: Don't test evmone with evmc-vmtester (#1498)](https://github.com/ipsilon/evmone/commit/75f02d1ae229840daec83300470d66f45854cde2) - 2026-04-07
* [Commit] [docs,build: Remove outdated mention of evm-test (#1497)](https://github.com/ipsilon/evmone/commit/88c0be3e8eb14120e457b3702bb48b30f3dd98a9) - 2026-04-07
* [Commit] [evmone 0.20.0](https://github.com/ipsilon/evmone/commit/b95db0d09f9f46b6f471147612178787d4245219) - 2026-04-07

* [Pull Request] [evmc: Remove redundant build configuration](https://github.com/ipsilon/evmone/pull/1505) - 2026-04-09
* [Pull Request] [evmc: Remove loader library and old evmc tool](https://github.com/ipsilon/evmone/pull/1504) - 2026-04-09
* [Pull Request] [tools: Remove external EVMC support in evmone-bench](https://github.com/ipsilon/evmone/pull/1503) - 2026-04-09
* [Pull Request] [tools: Add evmone CLI tool](https://github.com/ipsilon/evmone/pull/1502) - 2026-04-09
* [Pull Request] [build: Bump minimum CMake version to 3.22](https://github.com/ipsilon/evmone/pull/1501) - 2026-04-09
* [Commit] [evmone 0.21.0](https://github.com/ipsilon/evmone/commit/35b7e1eecd25ec9564f7c010d9ed97062b020fe8) - 2026-04-09
* [Commit] [evmc: Remove redundant build configuration (#1505)](https://github.com/ipsilon/evmone/commit/2db5be359c9143f8e188c37509ff76c0a44a8aa2) - 2026-04-09
* [Commit] [evmc: Remove loader library and old evmc tool (#1504)](https://github.com/ipsilon/evmone/commit/89d31004e308d340f89d75857030eec8530f42e8) - 2026-04-09
* [Commit] [tools: Remove external EVMC support in evmone-bench (#1503)](https://github.com/ipsilon/evmone/commit/d6f25392d2c932c305421de1b6a43e30eedba562) - 2026-04-09
* [Commit] [tools: Add evmone CLI tool (#1502)](https://github.com/ipsilon/evmone/commit/3dd21f12bea608944a335f469f61ca4abd2740d8) - 2026-04-09
* [Commit] [build: Bump minimum CMake version to 3.22 (#1501)](https://github.com/ipsilon/evmone/commit/b838d88f648d763c98cac4e8156c9c932aa19503) - 2026-04-09
* [Pull Request] [Add Amsterdam EVM revision](https://github.com/ipsilon/evmone/pull/1508) - 2026-04-10
* [Pull Request] [ci: Run EEST "develop"](https://github.com/ipsilon/evmone/pull/1507) - 2026-04-10
* [Pull Request] [test: Add push1_stack_overflow test](https://github.com/ipsilon/evmone/pull/1506) - 2026-04-10
* [Commit] [Add Amsterdam EVM revision (#1508)](https://github.com/ipsilon/evmone/commit/8de65287f28522d0cbe8f08a2e864fe2f2910f0f) - 2026-04-10
* [Commit] [ci: Run EEST "develop" (#1507)](https://github.com/ipsilon/evmone/commit/f8ca753d44c2879a42fc28a81a1ca3a7183dd767) - 2026-04-10
* [Commit] [test: Add push1_stack_overflow test (#1506)](https://github.com/ipsilon/evmone/commit/c8c8be2da1c93b23ea6b5bd93168fec280623093) - 2026-04-10
* [Pull Request] [Extract SWAP instruction helper](https://github.com/ipsilon/evmone/pull/1509) - 2026-04-13
* [Commit] [Extract SWAP instruction helper (#1509)](https://github.com/ipsilon/evmone/commit/6385815dfa2aff7bceb91982594edfaa031e04cf) - 2026-04-13
* [Review] [Review on: Implement DUPN/SWAPN/EXCHANGE (EIP-8024)](https://github.com/ipsilon/evmone/pull/1429#pullrequestreview-4105967629) - 2026-04-14
* [Commit] [crypto: Restrict conjugate() to degree-2 extension fields (#1485)](https://github.com/ipsilon/evmone/commit/06adc7532c794af22df86f0d2db9a823ff7f8a2e) - 2026-04-14
* [Pull Request] [Add missing inline keyword to always_inline functions](https://github.com/ipsilon/evmone/pull/1510) - 2026-04-15
* [Commit] [Add missing inline keyword to always_inline functions (#1510)](https://github.com/ipsilon/evmone/commit/b487188ceba0f29d1cd2c6cefc4fbb6e3e63607b) - 2026-04-15
* [Pull Request] [ci: Don't run legacy state tests](https://github.com/ipsilon/evmone/pull/1512) - 2026-04-24
* [Pull Request] [ci: set LLVM_PROFILE_FILE per run in ethereum-tests job](https://github.com/ipsilon/evmone/pull/1513) - 2026-04-24
* [Commit] [ci: Don't run legacy state tests (#1512)](https://github.com/ipsilon/evmone/commit/ff942e2a385232a2b2813b73e488fe63f8490ec5) - 2026-04-24
* [Commit] [ci: set LLVM_PROFILE_FILE per run in ethereum-tests job (#1513)](https://github.com/ipsilon/evmone/commit/14fbedcfa2c3b9faa4020738d6c637cf62cadd9d) - 2026-04-24
* [Pull Request] [CodeAnalysis: merge raw_code/executable_code into code()](https://github.com/ipsilon/evmone/pull/1516) - 2026-04-28
* [Pull Request] [evmc: Drop EOFCREATE (EOF leftover)](https://github.com/ipsilon/evmone/pull/1515) - 2026-04-28
* [Pull Request] [evmc: Drop tx initcodes (TXCREATE leftover)](https://github.com/ipsilon/evmone/pull/1514) - 2026-04-28
* [Commit] [evmc: Drop EOFCREATE (EOF leftover) (#1515)](https://github.com/ipsilon/evmone/commit/3d0336c20ad14cde62ff4d51f2726e7982e39f8c) - 2026-04-28
* [Commit] [evmc: Drop tx initcodes (TXCREATE leftover) (#1514)](https://github.com/ipsilon/evmone/commit/d3771ce767c2ccbf5332ec658c04d8407c029987) - 2026-04-28
* [Pull Request] [Implement EIP-7843: SLOTNUM opcode](https://github.com/ipsilon/evmone/pull/1517) - 2026-04-29
* [Pull Request] [ci: Run clang-format check on evmc/](https://github.com/ipsilon/evmone/pull/1518) - 2026-04-29
* [Commit] [ci: Run clang-format check on evmc/ (#1518)](https://github.com/ipsilon/evmone/commit/c5e083697c3f3b4bf09fd35169b377a3b0f074bc) - 2026-04-29
* [Commit] [CodeAnalysis: merge raw_code/executable_code into code() (#1516)](https://github.com/ipsilon/evmone/commit/eb47152b96b4c30e9427ab991792c5a8ca284869) - 2026-04-29
* [Pull Request] [Implement EIP-7976: Increase Calldata Floor Cost](https://github.com/ipsilon/evmone/pull/1519) - 2026-04-30
* [Pull Request] [test: Add blob params for Amsterdam](https://github.com/ipsilon/evmone/pull/1520) - 2026-04-30
* [Commit] [test: Add blob params for Amsterdam (#1520)](https://github.com/ipsilon/evmone/commit/f89fd7cb29819614b3b3b24fb0eaac51170c0200) - 2026-04-30
* [Commit] [Implement EIP-7843: SLOTNUM opcode (#1517)](https://github.com/ipsilon/evmone/commit/e8c4459b30be81f2cd1542151bc6d9e8c7a8a170) - 2026-04-30
* [Commit] [Implement EIP-7976: Increase Calldata Floor Cost (#1519)](https://github.com/ipsilon/evmone/commit/3d1606447cc35ea584a2b7d7a907f2205394b292) - 2026-05-01
* [Pull Request] [Implement EIP-7981: Increase Access List Cost](https://github.com/ipsilon/evmone/pull/1524) - 2026-05-05
* [Pull Request] [state: Refactor tx intrinsic gas cost computation](https://github.com/ipsilon/evmone/pull/1523) - 2026-05-05
* [Pull Request] [build: Upgrade google/benchmark to v1.9.5](https://github.com/ipsilon/evmone/pull/1522) - 2026-05-05
* [Pull Request] [build,ci: Enable _LIBCPP_REMOVE_TRANSITIVE_INCLUDES for libc++](https://github.com/ipsilon/evmone/pull/1521) - 2026-05-05
* [Commit] [Implement EIP-7981: Increase Access List Cost (#1524)](https://github.com/ipsilon/evmone/commit/e5607d709279d0d9f0e30877a9c218f83ddc78c6) - 2026-05-05
* [Commit] [state: Refactor tx intrinsic gas cost computation (#1523)](https://github.com/ipsilon/evmone/commit/3f4bcaeaf144c59fe93de8f1b21dff7368cafa0c) - 2026-05-05
* [Commit] [build: Upgrade google/benchmark to v1.9.5 (#1522)](https://github.com/ipsilon/evmone/commit/e927aac1d2274af8e9ddce695768b5d5b163b574) - 2026-05-05
* [Commit] [build,ci: Enable _LIBCPP_REMOVE_TRANSITIVE_INCLUDES for libc++ (#1521)](https://github.com/ipsilon/evmone/commit/6f2e4fc14e5ef08613dd8b1f113a9588cd4948d1) - 2026-05-05
* [Pull Request] [Implement EIP-7778: Block Gas Accounting without Refunds](https://github.com/ipsilon/evmone/pull/1526) - 2026-05-06
* [Pull Request] [build: Add PCH for evmone-unittests](https://github.com/ipsilon/evmone/pull/1525) - 2026-05-06
* [Commit] [build: Add PCH for evmone-unittests (#1525)](https://github.com/ipsilon/evmone/commit/a8fc92cdb432e32ad571655b09f8968f31d82daa) - 2026-05-06
* [Commit] [Implement EIP-7778: Block Gas Accounting without Refunds (#1526)](https://github.com/ipsilon/evmone/commit/aee9aeddebfda727b7ad8950ee013f16fa040d16) - 2026-05-07
* [Pull Request] [ci: Tune sanitizers](https://github.com/ipsilon/evmone/pull/1528) - 2026-05-15
* [Pull Request] [test: Refactor create-tx with EOF validation test](https://github.com/ipsilon/evmone/pull/1527) - 2026-05-15
* [Commit] [ci: Tune sanitizers (#1528)](https://github.com/ipsilon/evmone/commit/74614947a5798ee5465eed7f1e944fe1d4c0ea36) - 2026-05-15
* [Commit] [test: Refactor create-tx with EOF validation test (#1527)](https://github.com/ipsilon/evmone/commit/f5932808d0cfc797dfd6c107abffd0748fea8339) - 2026-05-15
* [Pull Request] [evmc: Drop evmc_result optional storage](https://github.com/ipsilon/evmone/pull/1529) - 2026-05-18
* [Commit] [evmc: Drop evmc_result optional storage (#1529)](https://github.com/ipsilon/evmone/commit/677a179b9f59afd64f745b8aa4236b073e66c361) - 2026-05-18
* [Pull Request] [tools: Replace evmc::tooling with evmone::test::run](https://github.com/ipsilon/evmone/pull/1531) - 2026-05-19
* [Pull Request] [test/blockchaintest: Assert lastblockhash matches canonical chain tip](https://github.com/ipsilon/evmone/pull/1530) - 2026-05-19
* [Commit] [test/blockchaintest: Assert lastblockhash matches canonical chain tip (#1530)](https://github.com/ipsilon/evmone/commit/6eb041925a5cfb7af0b82e3e41b0bb08698dbc0d) - 2026-05-19
* [Pull Request] [test/utils: Extract evmone::tooling::t8n() from evmone-t8n main](https://github.com/ipsilon/evmone/pull/1535) - 2026-05-20
* [Pull Request] [precompiles: Upgrade blst to v0.3.16](https://github.com/ipsilon/evmone/pull/1534) - 2026-05-20
* [Pull Request] [test/utils: Rename evmone::test::run to evmone::tooling::run](https://github.com/ipsilon/evmone/pull/1533) - 2026-05-20
* [Pull Request] [build: Move evmone::testutils under EVMONE_TOOLS](https://github.com/ipsilon/evmone/pull/1532) - 2026-05-20
* [Commit] [test/utils: Rename evmone::test::run to evmone::tooling::run (#1533)](https://github.com/ipsilon/evmone/commit/91011146fe3947521b800757585c8b6e75be818e) - 2026-05-20
* [Commit] [tools: Replace evmc::tooling with evmone::test::run (#1531)](https://github.com/ipsilon/evmone/commit/c270a813cd3c7ac0427d2ffb57332de902c54e34) - 2026-05-20
* [Commit] [build: Move evmone::testutils under EVMONE_TOOLS (#1532)](https://github.com/ipsilon/evmone/commit/371f91dfb3032aa76d1460ec0e18ffc256a6bbfc) - 2026-05-20
* [Commit] [test/utils: Extract evmone::tooling::t8n() from evmone-t8n main (#1535)](https://github.com/ipsilon/evmone/commit/34b34123b4a268fe12b6a9900f365f7ffb7244d0) - 2026-05-21
* [Commit] [precompiles: Upgrade blst to v0.3.16 (#1534)](https://github.com/ipsilon/evmone/commit/159bfc93da4ea7ecc978063126c3aea9e8e15581) - 2026-05-21
* [Pull Request] [precompiles: Add Fq2 sqr() and use it in BN254 pairing helpers](https://github.com/ipsilon/evmone/pull/1539) - 2026-05-22
* [Pull Request] [crypto: Refactor pairing Fp coefficients unpacking](https://github.com/ipsilon/evmone/pull/1538) - 2026-05-22
* [Pull Request] [precompiles: Precompute Miller loop lines for KZG trusted setup point](https://github.com/ipsilon/evmone/pull/1537) - 2026-05-22
* [Pull Request] [precompiles: Optimize KZG point evaluation via joint G1 MSM](https://github.com/ipsilon/evmone/pull/1536) - 2026-05-22
* [Commit] [crypto: Refactor pairing Fp coefficients unpacking (#1538)](https://github.com/ipsilon/evmone/commit/f2407aa84fe76598b5509c7e4b565ff01b4614db) - 2026-05-22
* [Commit] [precompiles: Optimize KZG point evaluation via joint G1 MSM (#1536)](https://github.com/ipsilon/evmone/commit/42c4a453a7073d80f63d46ad7d39fbb20a2ff343) - 2026-05-22
* [Pull Request] [crypto: Trivial reuse of computed values in pairing helpers](https://github.com/ipsilon/evmone/pull/1542) - 2026-05-25
* [Pull Request] [precompiles: Optimize line evaluation in BN254 pairings](https://github.com/ipsilon/evmone/pull/1541) - 2026-05-25
* [Pull Request] [build: Fix missing intx::intx dependencies](https://github.com/ipsilon/evmone/pull/1540) - 2026-05-25
* [Commit] [precompiles: Add Fq2 sqr() and use it in BN254 pairing helpers (#1539)](https://github.com/ipsilon/evmone/commit/61163aa0aa22ecfdd93f77156e3643a26a7e503f) - 2026-05-25
* [Commit] [precompiles: Precompute Miller loop lines for KZG trusted setup point (#1537)](https://github.com/ipsilon/evmone/commit/6539fcf7d87b69005b8ea88247a15353d934eaab) - 2026-05-25
* [Commit] [build: Fix missing intx::intx dependencies (#1540)](https://github.com/ipsilon/evmone/commit/49f7e654d2890375997eaad632c4e80f3e6d09aa) - 2026-05-25
* [Pull Request] [crypto: Fix incorrect docstrings in BN254 and KZG pairing helpers](https://github.com/ipsilon/evmone/pull/1548) - 2026-05-26
* [Pull Request] [crypto: Migrate ExtPoint to AffinePoint<E2> ](https://github.com/ipsilon/evmone/pull/1547) - 2026-05-26
* [Pull Request] [crypto: Migrate BN254 pairing internals to AffinePoint<Curve>](https://github.com/ipsilon/evmone/pull/1546) - 2026-05-26
* [Pull Request] [crypto: Replace JacPoint with ProjPoint](https://github.com/ipsilon/evmone/pull/1545) - 2026-05-26
* [Pull Request] [crypto: Share Fq12 squaring across pairs in BN254 Miller loop](https://github.com/ipsilon/evmone/pull/1544) - 2026-05-26
* [Pull Request] [crypto: BN254 pairing line eval following Beuchat 2010 literally](https://github.com/ipsilon/evmone/pull/1543) - 2026-05-26
* [Commit] [crypto: Migrate BN254 pairing internals to AffinePoint<Curve> (#1546)](https://github.com/ipsilon/evmone/commit/47e5f9d2f27132fdc0ca742f43570873c5eb2ba3) - 2026-05-26
* [Commit] [crypto: Replace JacPoint with ProjPoint (#1545)](https://github.com/ipsilon/evmone/commit/c32634157872a4c1fc581e4a795270211af2ac98) - 2026-05-26
* [Commit] [crypto: Optimize line evaluation in BN254 pairings (#1541)](https://github.com/ipsilon/evmone/commit/1dc88fce6b7a21b1b696dd26a922c6fe06fd8c0b) - 2026-05-26
* [Commit] [crypto: Trivial reuse of computed values in pairing helpers (#1542)](https://github.com/ipsilon/evmone/commit/8a68f96a203192fc24e08333b449884775e91306) - 2026-05-26
* [Pull Request] [tools: Fold evmone-t8n into the evmone CLI as a subcommand](https://github.com/ipsilon/evmone/pull/1551) - 2026-05-27
* [Review] [Review on: tools: Fold evmone-t8n into the evmone CLI as a subcommand](https://github.com/ipsilon/evmone/pull/1551#pullrequestreview-4374192810) - 2026-05-27
* [Pull Request] [test: Add recent Mainnet ecpairing samples to bench](https://github.com/ipsilon/evmone/pull/1550) - 2026-05-27
* [Pull Request] [crypto: Precompute Miller-loop lines for G2 generator in KZG verify](https://github.com/ipsilon/evmone/pull/1549) - 2026-05-27
* [Commit] [test: Add recent Mainnet ecpairing samples to bench (#1550)](https://github.com/ipsilon/evmone/commit/55a3ec880cae6880ee04f17f65794075cea1afb3) - 2026-05-27
* [Commit] [crypto: Precompute Miller-loop lines for G2 generator in KZG verify (#1549)](https://github.com/ipsilon/evmone/commit/4f68675f165d7b663895fa81092a63c6d5c817ba) - 2026-05-27
* [Commit] [crypto: Fix incorrect docstrings in BN254 and KZG pairing helpers (#1548)](https://github.com/ipsilon/evmone/commit/ba23ad128ede9b1d05180d0abdfcb8b2552cc3d2) - 2026-05-27
* [Pull Request] [tracing: Keep copy of output path in InstructionCounter](https://github.com/ipsilon/evmone/pull/1554) - 2026-05-28
* [Pull Request] [tooling: Restore vm param in t8n()](https://github.com/ipsilon/evmone/pull/1553) - 2026-05-28
* [Pull Request] [state: Check deploy prefix 0xEF before gas cost](https://github.com/ipsilon/evmone/pull/1552) - 2026-05-28
* [Commit] [tracing: Keep copy of output path in InstructionCounter (#1554)](https://github.com/ipsilon/evmone/commit/5d3c673b4c8b4f5a7469dc46f7ed5ced53d7e257) - 2026-05-28
* [Commit] [tooling: Restore vm param in t8n() (#1553)](https://github.com/ipsilon/evmone/commit/dae13b2e14ee31ae4aad937c79721f6bcf3d8ff7) - 2026-05-28
* [Commit] [state: Check deploy prefix 0xEF before gas cost (#1552)](https://github.com/ipsilon/evmone/commit/bbfadd3a49e2e8583809ff96f6f0aafc99ca46fe) - 2026-05-28
* [Pull Request] [test: Match blockchain test exceptions](https://github.com/ipsilon/evmone/pull/1556) - 2026-05-29
* [Review] [Review on: test: Match blockchain test exceptions](https://github.com/ipsilon/evmone/pull/1556#pullrequestreview-4389585421) - 2026-05-29
* [Pull Request] [test: Set blob gas budget from the protocol max](https://github.com/ipsilon/evmone/pull/1555) - 2026-05-29
* [Issue] [Match transaction exception reasons in state and blockchain tests](https://github.com/ipsilon/evmone/issues/1557) - 2026-05-29
* [Commit] [test: Match blockchain test exceptions (#1556)](https://github.com/ipsilon/evmone/commit/b76a4f86b7d94c633b8909a03873eea360ca429a) - 2026-05-29
* [Commit] [test: Set blob gas budget from the protocol max (#1555)](https://github.com/ipsilon/evmone/commit/1c0a9b967f875699634d71bf93d17b03366c03eb) - 2026-05-29
* [Commit] [tools: Fold evmone-t8n into the evmone CLI as a subcommand (#1551)](https://github.com/ipsilon/evmone/commit/0cd0decc31d4c85173f67121bb2e7313ad2d0cd3) - 2026-05-29
* [Pull Request] [test: Match block requests and transaction exceptions in blockchaintest](https://github.com/ipsilon/evmone/pull/1560) - 2026-06-01
* [Pull Request] [test: Fix block_reward type to optional<uint64_t>](https://github.com/ipsilon/evmone/pull/1559) - 2026-06-01
* [Pull Request] [test: Extract shared apply_block from blockchaintest and t8n ](https://github.com/ipsilon/evmone/pull/1558) - 2026-06-01
* [Commit] [test: Fix block_reward type to optional<uint64_t> (#1559)](https://github.com/ipsilon/evmone/commit/bf6200b5eacec8679be5bf74776ad36dd148a05f) - 2026-06-01
* [Commit] [test: Extract shared apply_block from blockchaintest and t8n  (#1558)](https://github.com/ipsilon/evmone/commit/e9155acc0afa440782b7b586e6e15205fcc46642) - 2026-06-02
* [Commit] [test: Match block requests and transaction exceptions in blockchaintest (#1560)](https://github.com/ipsilon/evmone/commit/5ec9c6f9239d5ac383c2d4e10f60a8812a73e443) - 2026-06-02
* [Pull Request] [test/bench: Avoid -Winvalid-constexpr on gcc-16 in bench helpers](https://github.com/ipsilon/evmone/pull/1563) - 2026-06-03
* [Pull Request] [test: Support matching multiple tx-level exception names in blockchaintest](https://github.com/ipsilon/evmone/pull/1561) - 2026-06-03
* [Pull Request] [ci: Upgrade macOS executors](https://github.com/ipsilon/evmone/pull/1562) - 2026-06-03
* [Commit] [test/bench: Avoid -Winvalid-constexpr on gcc-16 in bench helpers (#1563)](https://github.com/ipsilon/evmone/commit/ff843899979d306aabd8ba2b918bd2745f60fc74) - 2026-06-03
* [Commit] [crypto: Use local accumulator t[] in mul_amm_256 to avoid aliasing (#1477)](https://github.com/ipsilon/evmone/commit/d1254cdeeb7cd80672f03f4030e0cfd8e1c787ef) - 2026-06-03
* [Commit] [test: Support matching multiple tx-level exception names in blockchaintest (#1561)](https://github.com/ipsilon/evmone/commit/537a945cf93c7166be2fdf4e01b9bbc2d34be50e) - 2026-06-03
* [Commit] [ci: Upgrade macOS executors (#1562)](https://github.com/ipsilon/evmone/commit/756333b027a3d8ad4ef5a13d1fe640fe66cd9a02) - 2026-06-03
* [Review] [Review on: crypto: Migrate ExtPoint to AffinePoint<E2> ](https://github.com/ipsilon/evmone/pull/1547#pullrequestreview-4475699900) - 2026-06-11
* [Pull Request] [crypto: Use hex literals in bn254 FROBENIUS_COEFFS and make it constexpr](https://github.com/ipsilon/evmone/pull/1565) - 2026-06-11
* [Pull Request] [ci: Upgrade codecov orb to 6.0.0](https://github.com/ipsilon/evmone/pull/1566) - 2026-06-11
* [Pull Request] [Wrap gas counter (gas_left) in a strong Gas type](https://github.com/ipsilon/evmone/pull/1564) - 2026-06-11
* [Commit] [crypto: Use hex literals in bn254 FROBENIUS_COEFFS and make it constexpr (#1565)](https://github.com/ipsilon/evmone/commit/e5820b661d37bc200e6995191d0cff5efd0ad89f) - 2026-06-11
* [Commit] [ci: Upgrade codecov orb to 6.0.0 (#1566)](https://github.com/ipsilon/evmone/commit/ef5008e1d069775b4c1d3b7980205b55c5114a63) - 2026-06-11
* [Pull Request] [evmc: Bump ABI version to 13](https://github.com/ipsilon/evmone/pull/1567) - 2026-06-12
* [Commit] [crypto: Migrate ExtPoint to AffinePoint<E2>  (#1547)](https://github.com/ipsilon/evmone/commit/3fb894294ba51d28209fb37c80757a0714f1ba8a) - 2026-06-12
* [Pull Request] [changelog: List changes for 0.22 release](https://github.com/ipsilon/evmone/pull/1568) - 2026-06-13
* [Commit] [evmone 0.22.0](https://github.com/ipsilon/evmone/commit/1ea75472f771999a9430d35f382ca0117b495e41) - 2026-06-13
* [Commit] [changelog: List changes for 0.22 release (#1568)](https://github.com/ipsilon/evmone/commit/816e25d4e8299f1d0129fdd8f54bf990d6e6bc28) - 2026-06-13
* [Commit] [evmc: Bump ABI version to 13 (#1567)](https://github.com/ipsilon/evmone/commit/8b09e509e074122e20923c90474ba78b021fd341) - 2026-06-13
* [Pull Request] [test: Load transaction signature v as uint64](https://github.com/ipsilon/evmone/pull/1571) - 2026-06-17
* [Review] [Review on: test: Load transaction signature v as uint64](https://github.com/ipsilon/evmone/pull/1571#pullrequestreview-4515798021) - 2026-06-17
* [Pull Request] [test: Load transaction chainId as uint64](https://github.com/ipsilon/evmone/pull/1570) - 2026-06-17
* [Commit] [test: Load transaction signature v as uint64 (#1571)](https://github.com/ipsilon/evmone/commit/3616ba6bf1f9194bf7e333f00afb8d06993240c1) - 2026-06-17
* [Commit] [test: Load transaction chainId as uint64 (#1570)](https://github.com/ipsilon/evmone/commit/f200c0d3dd7d14d53e19d7c5f1125689a55f5109) - 2026-06-17
* [Pull Request] [Implement EIP-8246: "Remove SELFDESTRUCT Burn"](https://github.com/ipsilon/evmone/pull/1572) - 2026-06-25
* [Commit] [Implement EIP-8246: "Remove SELFDESTRUCT Burn" (#1572)](https://github.com/ipsilon/evmone/commit/1164d386eec2562db1938ac57392922b752e1c90) - 2026-06-26
* [Pull Request] [ci: Switch the EEST devnet fixtures to glamsterdam-devnet](https://github.com/ipsilon/evmone/pull/1577) - 2026-06-29
* [Pull Request] [test: Change spelling to "TangerineWhistle" and "SpuriousDragon"](https://github.com/ipsilon/evmone/pull/1576) - 2026-06-29
* [Pull Request] [Implement EIP-7954: "Increase Maximum Contract Size"](https://github.com/ipsilon/evmone/pull/1575) - 2026-06-29
* [Pull Request] [Implement EIP-7708: "ETH transfers emit a log"](https://github.com/ipsilon/evmone/pull/1573) - 2026-06-29
* [Pull Request] [test: Add a logs expectation to the state_transition fixture](https://github.com/ipsilon/evmone/pull/1574) - 2026-06-29
* [Review] [Review on: test: Add a logs expectation to the state_transition fixture](https://github.com/ipsilon/evmone/pull/1574#pullrequestreview-4590784218) - 2026-06-29
* [Commit] [ci: Switch the EEST devnet fixtures to glamsterdam-devnet (#1577)](https://github.com/ipsilon/evmone/commit/c1a0c7c091fe6d73fb4bd4fc751c06854bcc62c3) - 2026-06-29
* [Commit] [test: Change spelling to "TangerineWhistle" and "SpuriousDragon" (#1576)](https://github.com/ipsilon/evmone/commit/465655141094e9a5f4f9d87dfd952a71f40aca19) - 2026-06-29
* [Commit] [Implement EIP-7708: "ETH transfers emit a log" (#1573)](https://github.com/ipsilon/evmone/commit/a2a993cf9e4409bcf19dfed4fc1ce909496c4162) - 2026-06-29
* [Commit] [test: Add a logs expectation to the state_transition fixture (#1574)](https://github.com/ipsilon/evmone/commit/968698f1a394626dab58f3c64b0e5574da79fb7a) - 2026-06-29
[ethereum/execution-specs](https://github.com/ethereum/execution-specs)
* [Commit] [feat(tests): add state restoration tests for reverted sub-calls (#2494)](https://github.com/ethereum/execution-specs/commit/a35219260251ff44776fa8e41f256dfb970faa5a) - 2026-04-08
* [Issue] [test_bal_create_and_oog: oog_before_target_access sub-cases test EIP-8037 gas accounting, not BAL](https://github.com/ethereum/execution-specs/issues/2649) - 2026-04-10

* [Issue] [EIP-7708: Missing negative test for CALL with value to coinbase](https://github.com/ethereum/execution-specs/issues/2692) - 2026-04-16
* [Issue] [EIP-7708: Missing test for multi-account finalization burn log ordering](https://github.com/ethereum/execution-specs/issues/2691) - 2026-04-16
* [Review] [Review on: feat(tests): EIP-7708 - finalization burn log ordering + coinbase fee no-log](https://github.com/ethereum/execution-specs/pull/2717#pullrequestreview-4138524657) - 2026-04-20
* [Issue] [EIP-8037: spec ambiguity on when state_gas_used is committed within a single opcode](https://github.com/ethereum/execution-specs/issues/2748) - 2026-04-23
* [Issue] [EIP-8037: missing CREATE state-charge commits then immediate regular OOG test](https://github.com/ethereum/execution-specs/issues/2747) - 2026-04-23
* [Pull Request] [feat(tests): port stPreCompiledContracts/modexp 128-byte carry cases](https://github.com/ethereum/execution-specs/pull/2753) - 2026-04-24
* [Commit] [feat(tests): port stPreCompiledContracts/modexp 128-byte carry cases (#2753)](https://github.com/ethereum/execution-specs/commit/93984e2567a7d69cff4fff6927643e86072d8a0a) - 2026-04-27
* [Issue] [EIP-7981: missing test for tx.gas_limit between intrinsic and calldata floor](https://github.com/ethereum/execution-specs/issues/2800) - 2026-05-04
* [Pull Request] [fix(tests): drop gas_price from EIP-7702 txs in BAL 7702 tests](https://github.com/ethereum/execution-specs/pull/2862) - 2026-05-15
* [Commit] [fix(tests): drop gas_price from EIP-7702 txs in BAL 7702 tests (#2862)](https://github.com/ethereum/execution-specs/commit/ff1434585dea218730761908ed34731194dd507d) - 2026-05-15
* [Issue] [Clarify spec: a precompile account with 7702 delegation](https://github.com/ethereum/execution-specs/issues/2866) - 2026-05-17
* [Pull Request] [feat(tests): EIP-8037 isolate intrinsic-regular > cap with floor < cap](https://github.com/ethereum/execution-specs/pull/2870) - 2026-05-18
* [Pull Request] [feat(tests): EIP-7778 multi-tx mixed gas regimes block accounting](https://github.com/ethereum/execution-specs/pull/2871) - 2026-05-18
* [Pull Request] [feat(tests): EIP-7981 zero-byte calldata floor cost rejection](https://github.com/ethereum/execution-specs/pull/2869) - 2026-05-18
* [Pull Request] [feat(tests): EIP-8037 reject tx when gas_limit covers regular but not state intrinsic](https://github.com/ethereum/execution-specs/pull/2876) - 2026-05-19
* [Pull Request] [feat(tests): EIP-7981 reject in access-list-byte floor gap with exact balance](https://github.com/ethereum/execution-specs/pull/2880) - 2026-05-19
* [Pull Request] [feat(tests): EIP-7976 reject in gap with exact balance](https://github.com/ethereum/execution-specs/pull/2878) - 2026-05-19
* [Pull Request] [feat(tests): EIP-8037 CREATE-tx collision refunds state-gas reservoir](https://github.com/ethereum/execution-specs/pull/2875) - 2026-05-19
* [Review] [Review on: feat(tests): EIP-7778 multi-tx mixed gas regimes block accounting](https://github.com/ethereum/execution-specs/pull/2871#pullrequestreview-4316726733) - 2026-05-19
* [Commit] [feat(tests): EIP-7778 multi-tx mixed gas regimes block accounting (#2871)](https://github.com/ethereum/execution-specs/commit/31d7e698973703d4863ed0a4b099c4484d47594e) - 2026-05-19
* [Commit] [feat(tests): EIP-7976 reject exact-balance tx in Prague/Amsterdam floor gap (#2878)](https://github.com/ethereum/execution-specs/commit/c3a7b6b6cf5d806bdb20da8a3464d824bdefb81a) - 2026-05-20
* [Commit] [feat(tests): EIP-7981 reject in access-list-byte floor gap with exact-balance sender (#2880)](https://github.com/ethereum/execution-specs/commit/bbacd741a9d893585d974a0b4eaee6abc31189cf) - 2026-05-20
* [Pull Request] [fix(spec-specs, tests): EIP-8037 strict block-gas inclusion rule](https://github.com/ethereum/execution-specs/pull/2892) - 2026-05-21
* [Pull Request] [feat(tests): EIP-8037 reject when calldata_floor > TX_MAX_GAS_LIMIT](https://github.com/ethereum/execution-specs/pull/2898) - 2026-05-22
* [Pull Request] [refactor(tests): inline ids and descriptions in point evaluation params](https://github.com/ethereum/execution-specs/pull/2907) - 2026-05-25
* [Pull Request] [feat(tests): EIP-4844 point evaluation -G1 and G1 doubling vectors](https://github.com/ethereum/execution-specs/pull/2927) - 2026-05-27
* [Commit] [refactor(tests): inline ids and descriptions in point evaluation params (#2907)](https://github.com/ethereum/execution-specs/commit/1787c74d209ec798fef2a044ae08ff3b3f00e006) - 2026-05-27
* [Commit] [feat(tests): EIP-4844 point evaluation -G1 and G1 doubling vectors (#2927)](https://github.com/ethereum/execution-specs/commit/4441398db2ef50cebf7fa8af59bbf98c28291114) - 2026-05-28
* [Pull Request] [feat(tests): add EIP-8024 gas boundary and SWAPN invalid-immediate tests](https://github.com/ethereum/execution-specs/pull/2942) - 2026-05-29
* [Commit] [feat(tests): add EIP-8024 gas boundary and SWAPN invalid-immediate tests (#2942)](https://github.com/ethereum/execution-specs/commit/d7def91be93d7ca5df7954fa3241bd8940e5f784) - 2026-06-01
* [Pull Request] [fix(tests): accept tx-level exception for over-budget block (EIP-7778)](https://github.com/ethereum/execution-specs/pull/2949) - 2026-06-02
* [Commit] [fix(tests): accept tx- or block-level exception for over-budget block (EIP-7778) (#2949)](https://github.com/ethereum/execution-specs/commit/7771d278b7aa754e9a26368554cd01ebc479d6c8) - 2026-06-03
* [Issue] [EIP-8037: `test_code_deposit_halt_discards_initcode_state_gas` missing `ef_prefix` (EIP-3541) deposit-failure mode](https://github.com/ethereum/execution-specs/issues/2963) - 2026-06-08
* [Commit] [feat(tests): EIP-8037 reject tx when gas_limit covers regular but not state intrinsic (#2876)](https://github.com/ethereum/execution-specs/commit/4d47a44c5e171044395db459380f462cfe9ddb0c) - 2026-06-10
* [Commit] [feat(tests): EIP-8037 CREATE-tx collision refunds state-gas reservoir (#2875)](https://github.com/ethereum/execution-specs/commit/8ccd21f10f4fcdbee4eb6d68c818480ce7692c08) - 2026-06-10
* [Commit] [bug(spec-specs, tests): EIP-8037 strict block-gas inclusion rule (#2892)](https://github.com/ethereum/execution-specs/commit/90e74f1cbf166d050bdf1d2043beb18acfd05820) - 2026-06-16
* [Pull Request] [refactor(spec-specs): derive EIP-8037 state gas used from reservoir/spill](https://github.com/ethereum/execution-specs/pull/3027) - 2026-06-19
* [Review] [Review on: refactor(spec-specs): derive EIP-8037 state gas used from reservoir/spill](https://github.com/ethereum/execution-specs/pull/3027#pullrequestreview-4533729465) - 2026-06-19
* [Pull Request] [feat(tests): EIP-8037 code-deposit state gas exact-fit boundary](https://github.com/ethereum/execution-specs/pull/3031) - 2026-06-21
* [Pull Request] [feat(tests): EIP-8037 base fee follows the bottleneck gas dimension](https://github.com/ethereum/execution-specs/pull/3039) - 2026-06-23
* [Commit] [feat(tests): EIP-8037 code-deposit state gas exact-fit boundary (#3031)](https://github.com/ethereum/execution-specs/commit/b14bc8160da274f9949cc81101c9248084024d4c) - 2026-06-23
* [Pull Request] [feat(tests): EIP-2780 warm/cold-aware top-frame delegation](https://github.com/ethereum/execution-specs/pull/3045) - 2026-06-24
* [Pull Request] [feat(tests): EIP-8037 spilled NEW_ACCOUNT gas consumed on caller halt](https://github.com/ethereum/execution-specs/pull/3061) - 2026-06-29
* [Pull Request] [feat(tests): EIP-8037 CREATE-onto-alive refunds NEW_ACCOUNT to gas_left](https://github.com/ethereum/execution-specs/pull/3073) - 2026-06-30
* [Pull Request] [feat(tests): EIP-8037 SSTORE-set state charge exact-fit spill boundary](https://github.com/ethereum/execution-specs/pull/3072) - 2026-06-30
* [Pull Request] [feat(tests): EIP-8037 SELFDESTRUCT new-account state gas spill and refill](https://github.com/ethereum/execution-specs/pull/3069) - 2026-06-30
* [Pull Request] [feat(tests): EIP-8037 CALL new-account state gas exact-fit boundary](https://github.com/ethereum/execution-specs/pull/3067) - 2026-06-30
* [Pull Request] [feat(clients): migrate evmone t8n to the `evmone t8n` subcommand](https://github.com/ethereum/execution-specs/pull/3063) - 2026-06-30
[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Update EIP-7708: Clarify burn log emission for non-zero balances](https://github.com/ethereum/EIPs/pull/11527) - 2026-04-15
* [Commit] [Update EIP-7708: Clarify burn log emission for non-zero balances](https://github.com/ethereum/EIPs/commit/dca0b20ee11516155d0e94756507e85106eb31ff) - 2026-04-15

* [Pull Request] [Add EIP: Remove SELFDESTRUCT Burn](https://github.com/ethereum/EIPs/pull/11590) - 2026-05-01
* [Review] [Review on: Add EIP-8246: Remove SELFDESTRUCT Burn](https://github.com/ethereum/EIPs/pull/11590#pullrequestreview-4219228373) - 2026-05-04
* [Pull Request] [Update EIP-7981: Simplify spec](https://github.com/ethereum/EIPs/pull/11600) - 2026-05-04
* [Review] [Review on: Update EIP-7981: Simplify spec](https://github.com/ethereum/EIPs/pull/11600#pullrequestreview-4226327986) - 2026-05-05
* [Commit] [Update EIP-7981: Simplify spec](https://github.com/ethereum/EIPs/commit/71d3353c3f6776485539fe2ec526b7cc80780bfc) - 2026-05-05
* [Commit] [Add EIP-8246: Remove SELFDESTRUCT Burn (#11590)](https://github.com/ethereum/EIPs/commit/630c3420dacd31a90ce702b76092f4c9f085d4d4) - 2026-05-06
* [Review] [Review on: Update EIP-7981: Update reference implementation](https://github.com/ethereum/EIPs/pull/11614#pullrequestreview-4242752105) - 2026-05-07
* [Pull Request] [Update EIP-8246: small spec style changes](https://github.com/ethereum/EIPs/pull/11632) - 2026-05-08
* [Pull Request] [Update EIP-8246: Add Test Cases](https://github.com/ethereum/EIPs/pull/11631) - 2026-05-08
* [Pull Request] [Update EIP-8246: Fix typos and grammar](https://github.com/ethereum/EIPs/pull/11630) - 2026-05-08
* [Pull Request] [Update EIP-8246: Move to Review](https://github.com/ethereum/EIPs/pull/11626) - 2026-05-08
* [Pull Request] [Update EIP-7773: CFI EIP-8246 for Glamsterdam](https://github.com/ethereum/EIPs/pull/11625) - 2026-05-08
* [Commit] [Update EIP-8246: small spec style changes](https://github.com/ethereum/EIPs/commit/3b30ff829e5e698f1c6f69427111d194b80af38d) - 2026-05-08
* [Commit] [Update EIP-8246: Fix typos and grammar](https://github.com/ethereum/EIPs/commit/4e303336fc9970887aea31579f9e804f4a186030) - 2026-05-08
* [Commit] [Update EIP-7773: CFI EIP-8246 for Glamsterdam](https://github.com/ethereum/EIPs/commit/e88ce5971abb73ba526a6e3653313a82ca3f2ebe) - 2026-05-10
* [Commit] [Update EIP-8246: Add Test Cases](https://github.com/ethereum/EIPs/commit/60a241e35e88a147fb08db96a786275b384fbe6a) - 2026-05-14
* [Commit] [Update EIP-8246: Move to Review](https://github.com/ethereum/EIPs/commit/45b443dc26ffae9437f8e396e677b4242e067613) - 2026-05-21
* [Pull Request] [Update EIP-2780: require EIP-7523 instead of EIP-161](https://github.com/ethereum/EIPs/pull/11828) - 2026-06-24
* [Commit] [Update EIP-2780: require EIP-7523 instead of EIP-161](https://github.com/ethereum/EIPs/commit/0c8a9ade8934364448850bb1ff02851f85bc5efa) - 2026-06-25
[protocolguild/documentation](https://github.com/protocolguild/documentation)
* [Review] [Review on: Add Willian Mitsuda from Erigon](https://github.com/protocolguild/documentation/pull/495#pullrequestreview-4138243461) - 2026-04-20

[ethereum/execution-spec-tests](https://github.com/ethereum/execution-spec-tests)
* [Issue] [EIP-8037: missing CREATE state-charge commits then immediate regular OOG test](https://github.com/ethereum/execution-spec-tests/issues/2321) - 2026-04-23
* [Issue] [test_point_evaluation_precompile: add `external_vectors` entry where `proof = -G1_generator`](https://github.com/ethereum/execution-spec-tests/issues/2322) - 2026-05-21
## Q1 2026


[ethereum/execution-specs](https://github.com/ethereum/execution-specs)
* [Issue] [legacytests contain invalid pre Spurious Dragon state tests](https://github.com/ethereum/execution-specs/issues/1967) - 2026-01-05

* [Pull Request] [feat(tests): port EXTCODEHASH dynamicAccountOverwriteEmpty](https://github.com/ethereum/execution-specs/pull/2032) - 2026-01-17
* [Issue] [Add tests for "reverted touch of empty account"](https://github.com/ethereum/execution-specs/issues/2174) - 2026-02-09
* [Issue] [Zero test for Tangerine Whistle / Spurious Dragon / Constantinople](https://github.com/ethereum/execution-specs/issues/2173) - 2026-02-09
* [Issue] [Missing test case for EIP-7702](https://github.com/ethereum/execution-specs/issues/2177) - 2026-02-10
* [Pull Request] [chore(tests): remove ported static eip-1153 transient storage tests](https://github.com/ethereum/execution-specs/pull/2385) - 2026-03-02
* [Issue] [codecov: use separate flags for main/internal/static tests](https://github.com/ethereum/execution-specs/issues/2382) - 2026-03-02
* [Pull Request] [feat(tests): add ecrecover tests for combined invalid r and s values](https://github.com/ethereum/execution-specs/pull/2440) - 2026-03-06
* [Pull Request] [feat(tests): port codeCopyZero and delete stExtCodeHash static tests](https://github.com/ethereum/execution-specs/pull/2465) - 2026-03-10
* [Pull Request] [refactor(testing): rename empty_account() to nonexistent_account()](https://github.com/ethereum/execution-specs/pull/2462) - 2026-03-10
* [Pull Request] [chore(tests): delete already-ported extCodeHash static file](https://github.com/ethereum/execution-specs/pull/2463) - 2026-03-10
* [Pull Request] [feat(tests): port EXTCODEHASH subcall CREATE2 OOG test](https://github.com/ethereum/execution-specs/pull/2458) - 2026-03-10
* [Commit] [feat(tests): port codeCopyZero and delete stExtCodeHash static tests (#2465)](https://github.com/ethereum/execution-specs/commit/6df036c96221184e277a9818fb43639d40e9036b) - 2026-03-10
* [Commit] [refactor(testing): rename empty_account() to nonexistent_account() (#2462)](https://github.com/ethereum/execution-specs/commit/46aa9345424a15c932612f43b91ae906523767b0) - 2026-03-10
* [Commit] [chore(tests): delete already-ported extCodeHash static file (#2463)](https://github.com/ethereum/execution-specs/commit/525810670fd06f1ff228f8514e41a76c340def78) - 2026-03-10
* [Commit] [feat(tests): port EXTCODEHASH subcall CREATE2 OOG test (#2458)](https://github.com/ethereum/execution-specs/commit/ae78d8ab2332c4a0c7acc166850ab013b511f8bd) - 2026-03-10
* [Pull Request] [feat(tests): add state restoration tests for reverted sub-calls](https://github.com/ethereum/execution-specs/pull/2494) - 2026-03-12
* [Pull Request] [feat(tests): port MCOPY_memory_hashFiller repeated copy test](https://github.com/ethereum/execution-specs/pull/2490) - 2026-03-12
* [Pull Request] [feat(tests): port stSLoadTest static test and delete original](https://github.com/ethereum/execution-specs/pull/2489) - 2026-03-12
* [Pull Request] [feat(tests): port stZeroKnowledge ECADD static tests](https://github.com/ethereum/execution-specs/pull/2477) - 2026-03-12
* [Commit] [feat(tests): port MCOPY_memory_hashFiller repeated copy test (#2490)](https://github.com/ethereum/execution-specs/commit/26c9d414b4198fa4d5d9a504917cb01df8570e9c) - 2026-03-12
* [Commit] [feat(tests): port stSLoadTest static test and delete original (#2489)](https://github.com/ethereum/execution-specs/commit/cbcf700b7ab16d0a5e1a73d32935609675cc9495) - 2026-03-12
* [Commit] [feat(tests): port stZeroKnowledge ECADD static tests (#2477)](https://github.com/ethereum/execution-specs/commit/348a42393dda6ed761739f2f11803ecbfad7bb3c) - 2026-03-12
[ethereum/evmone](https://github.com/ethereum/evmone)
* [Pull Request] [ci: Upgrade riscv toolchain and harden curl downloads](https://github.com/ipsilon/evmone/pull/1418) - 2026-01-06
* [Pull Request] [test: Add modexp test vectors for even modulus and edge cases](https://github.com/ipsilon/evmone/pull/1421) - 2026-01-15
* [Pull Request] []() - 2026-01-22
* [Pull Request] [crypto: Handle modexp with exponent of 1 separately](https://github.com/ipsilon/evmone/pull/1424) - 2026-01-26
* [Pull Request] [crypto: Use Almost Montgomery Multiplication in modexp](https://github.com/ipsilon/evmone/pull/1427) - 2026-01-27
* [Pull Request] [tidy: Make bool → int conversion explicit](https://github.com/ipsilon/evmone/pull/1431) - 2026-01-30
* [Pull Request] [test: Extend modexp benchmarks](https://github.com/ipsilon/evmone/pull/1433) - 2026-02-02
* [Pull Request] [crypto: Extract `addmul()` helper in modexp](https://github.com/ipsilon/evmone/pull/1436) - 2026-02-03
* [Pull Request] [Fix missing #include <evmc/evmc.hpp>](https://github.com/ipsilon/evmone/pull/1437) - 2026-02-04
* [Pull Request] [ci: Upgrade compilers and build images](https://github.com/ipsilon/evmone/pull/1441) - 2026-02-05
* [Pull Request] [crypto: Rewrite modexp_even to use variadic-length numbers](https://github.com/ipsilon/evmone/pull/1443) - 2026-02-06
* [Pull Request] []() - 2026-02-07
* [Pull Request] [test: Add modexp test cases for modulus 0–1](https://github.com/ipsilon/evmone/pull/1445) - 2026-02-09
* [Pull Request] [Fix missing EIP-7702 y_parity validation](https://github.com/ipsilon/evmone/pull/1450) - 2026-02-10
* [Pull Request] [crypto: Update modexp to use variadic-length numbers (except odd)](https://github.com/ipsilon/evmone/pull/1452) - 2026-02-12
* [Pull Request] [precompiles: Remove modexp stubs, use local impl for all inputs](https://github.com/ipsilon/evmone/pull/1453) - 2026-02-13
* [Pull Request] [precompiles: Add option to use libsecp256k1](https://github.com/ipsilon/evmone/pull/1454) - 2026-02-14
* [Pull Request] []() - 2026-02-16
* [Pull Request] [precompiles: Remove optional "silkpre" backend](https://github.com/ipsilon/evmone/pull/1456) - 2026-02-17
* [Pull Request] [crypto: Compute modexp base_mont using var-length division](https://github.com/ipsilon/evmone/pull/1457) - 2026-02-18
* [Pull Request] [precompiles: Tests for huge inputs to expmod](https://github.com/ipsilon/evmone/pull/1459) - 2026-02-24
* [Pull Request] [crypto: Refactor modexp/mul_amm to use std::span params](https://github.com/ipsilon/evmone/pull/1460) - 2026-02-25
* [Pull Request] [crypto: Use dynamic spans in modexp_odd and mul_amm](https://github.com/ipsilon/evmone/pull/1462) - 2026-03-03
* [Pull Request] [changelog: List changes for 0.19 release](https://github.com/ipsilon/evmone/pull/1463) - 2026-03-04
* [Pull Request] [crypto: Use exact size for x1 in modexp_even CRT](https://github.com/ipsilon/evmone/pull/1465) - 2026-03-09

* [Pull Request] [crypto: Unify modexp into single CRT-based flow](https://github.com/ipsilon/evmone/pull/1466) - 2026-03-16
* [Commit] [crypto: Unify modexp into single CRT-based flow (#1466)](https://github.com/ipsilon/evmone/commit/f8c8d919965adefa6bb8e2cacc91114992d078b4) - 2026-03-17
* [Pull Request] [crypto: Unify memory allocation for modexp execution](https://github.com/ipsilon/evmone/pull/1467) - 2026-03-18
* [Pull Request] [test: Simplify and parametrize by implementation modexp tests](https://github.com/ipsilon/evmone/pull/1468) - 2026-03-18
* [Commit] [crypto: Unify memory allocation for modexp execution (#1467)](https://github.com/ipsilon/evmone/commit/e404a1c046eccc262e098e6b9e66fbbe4ba2ba7b) - 2026-03-18
* [Commit] [test: Simplify and parametrize by implementation modexp tests (#1468)](https://github.com/ipsilon/evmone/commit/b9f9f514e319442058b8ebc6daa5804e5c88fe88) - 2026-03-18
* [Pull Request] [crypto: Simplify modinv_pow2 Newton-Raphson iteration](https://github.com/ipsilon/evmone/pull/1470) - 2026-03-19
* [Pull Request] [crypto: Optimize scratch space in modexp_odd](https://github.com/ipsilon/evmone/pull/1469) - 2026-03-19
* [Commit] [crypto: Simplify modinv_pow2 Newton-Raphson iteration (#1470)](https://github.com/ipsilon/evmone/commit/634cd068033c2d43f3c6db7abe7cc8557d43ec7f) - 2026-03-19
* [Commit] [crypto: Optimize scratch space in modexp_odd (#1469)](https://github.com/ipsilon/evmone/commit/33a61b7059399410c42d3167528b4cd2ea6bd559) - 2026-03-19
* [Pull Request] [crypto: Refactor mul_amm to separate output from inputs](https://github.com/ipsilon/evmone/pull/1471) - 2026-03-25
* [Commit] [crypto: Refactor mul_amm to separate output from inputs (#1471)](https://github.com/ipsilon/evmone/commit/fceb38716c6e49b72ddee1564c08da028af3f3a3) - 2026-03-25
* [Pull Request] [crypto: Specialize mul_amm for 256-bit modulus](https://github.com/ipsilon/evmone/pull/1473) - 2026-03-26
* [Pull Request] [crypto: Optimize first iteration of multi-word multiplications](https://github.com/ipsilon/evmone/pull/1472) - 2026-03-26
* [Commit] [crypto: Optimize first iteration of multi-word multiplications (#1472)](https://github.com/ipsilon/evmone/commit/f0b2cc00781d7c4a9479f3094e11e473dc948bcc) - 2026-03-26
* [Commit] [crypto: Specialize mul_amm for 256-bit modulus (#1473)](https://github.com/ipsilon/evmone/commit/072e9cf35befbfae23adb6599e78823f74e69a75) - 2026-03-27
* [Pull Request] [build: Add option to force assertions](https://github.com/ipsilon/evmone/pull/1474) - 2026-03-31
* [Pull Request] [crypto: Use actual mod_size instead of declared byte-padded size](https://github.com/ipsilon/evmone/pull/1475) - 2026-03-31
* [Commit] [build: Add option to force assertions (#1474)](https://github.com/ipsilon/evmone/commit/27a16a19fb59e1301052515db43f40df49d1ab93) - 2026-03-31
* [Commit] [crypto: Use actual mod_size instead of declared byte-padded size (#1475)](https://github.com/ipsilon/evmone/commit/fabed9099c3a11c49ab9a4a6eac056d3c7b4b11e) - 2026-03-31
[ethereum/execution-apis](https://github.com/ethereum/execution-apis)
* [Review] [Review on: Standardize opcode tracer behavior for debug_traceBlockByNumber and debug_traceTransaction](https://github.com/ethereum/execution-apis/pull/762#pullrequestreview-3936881731) - 2026-03-12

[paradigmxyz/reth](https://github.com/paradigmxyz/reth)
* [Issue] [debug_executionWitness: missing address preimages in keys for accounts present in state trie](https://github.com/paradigmxyz/reth/issues/23051) - 2026-03-16

[erigontech/erigon](https://github.com/erigontech/erigon)
* [Review] [Review on: deps: gnark-crypto v0.20.0 -> v0.20.1](https://github.com/erigontech/erigon/pull/19953#pullrequestreview-3959832212) - 2026-03-17
## Q4 2025


[ethereum/evmone](https://github.com/ethereum/evmone)
* [Commit] [crypto: Fix handling of the input point-at-infinity in secp256r1 (#1328)](https://github.com/ipsilon/evmone/commit/d561fcb35ced9e60bdc0aa60e2edc7ac8c537a4c) - 2025-10-01
* [Commit] [crypto: Fix handling of the input point-at-infinity in secp256r1](https://github.com/ipsilon/evmone/commit/25898a412f5c4ac43d9a01be17cede68dfad5c8c) - 2025-10-01

* [Pull Request] [crypto: Optimize bit test of scalar in ECC multiplication](https://github.com/ipsilon/evmone/pull/1336) - 2025-10-13
* [Pull Request] [test: Disallow empty storage values in MTP hash](https://github.com/ipsilon/evmone/pull/1366) - 2025-11-07
* [Pull Request] [test: Add even modexp unit tests with long trailing zeros](https://github.com/ipsilon/evmone/pull/1368) - 2025-11-12
* [Pull Request] [crypto: Detect EC point doubling more efficiently](https://github.com/ipsilon/evmone/pull/1392) - 2025-12-02
* [Pull Request] [test: In state test do block post-processing only for valid transaction](https://github.com/ipsilon/evmone/pull/1395) - 2025-12-08
* [Pull Request] [tests: Update modexp benchmarks to Osaka gas prices](https://github.com/ipsilon/evmone/pull/1410) - 2025-12-21
[ethereum/execution-spec-tests](https://github.com/ethereum/execution-spec-tests)
* [Pull Request] [feat(tests): add test for modexp with 2**32 exp len](https://github.com/ethereum/execution-spec-tests/pull/2254) - 2025-10-02

[ethereum/execution-specs](https://github.com/ethereum/execution-specs)
* [Issue] [`Storage.KeyValueMismatch` is broken](https://github.com/ethereum/execution-specs/issues/1483) - 2025-10-09
* [Issue] [Port evmone test cases](https://github.com/ethereum/execution-specs/issues/1470) - 2025-10-09
* [Issue] [Analysis of Osaka test coverage based on evmone implementation](https://github.com/ethereum/execution-specs/issues/1614) - 2025-10-16
* [Pull Request] [feat(tests): add new critical test cases for BN254 input validation](https://github.com/ethereum/execution-specs/pull/1948) - 2025-12-23
* [Pull Request] []() - 2025-12-25
## Q3 2025


[erigontech/erigon](https://github.com/erigontech/erigon)
* [Commit] [evm: use evmone for ModExp](https://github.com/erigontech/erigon/commit/d217157958af3a95d405576d539bb327360422b2) - 2025-07-14
* [Commit] [Revert "evm: use evmone for ModExp"](https://github.com/erigontech/erigon/commit/7ab8d58b2b7cb5060e8f6144e6ded9af89cd40fb) - 2025-07-16

* [Commit] [upgrade evmone_precompiles for better modexp performance](https://github.com/erigontech/erigon/commit/e8944928048a0ec9ecd62d75d926cf0c10783728) - 2025-07-25
* [Commit] [use uint256](https://github.com/erigontech/erigon/commit/d38c53bef011c14b1c00ba7df0c87dad8b7c9f34) - 2025-08-15
* [Commit] [dir improvements: move `kv` from `erigon-lib` to `db` (#16585)](https://github.com/erigontech/erigon/commit/d7512a00ac596edb4e5da57a1ff8daa3dbf75f79) - 2025-08-15
* [Commit] [core/vm: add one more modexp benchmark (#16950)](https://github.com/erigontech/erigon/commit/b24c80641f67adb9cf781e1071eb9685df0959b8) - 2025-09-02
[ethereum/evmone](https://github.com/ethereum/evmone)
* [Commit] [ci: Speed up the clang-tidy build (#1272)](https://github.com/ipsilon/evmone/commit/b5f77d6f6e4fae55ae9a027c4bc3d203766d1ec3) - 2025-07-21
* [Pull Request] [ci: Speed up the clang-tidy build](https://github.com/ipsilon/evmone/pull/1272) - 2025-07-21
* [Commit] [ci: Switch code coverage to clang/LLVM](https://github.com/ipsilon/evmone/commit/f4872859c5edbdcbb3046d3e119106f86f25d476) - 2025-07-21
* [Commit] [cmake: Fixup LLVM_PROFILE_FILE for integration tests (#1270)](https://github.com/ipsilon/evmone/commit/eae6d958cd477a70dc3a5f31cc940aa6f2aee0ca) - 2025-07-21
* [Pull Request] [ci: Use Ninja CMake generator](https://github.com/ipsilon/evmone/pull/1271) - 2025-07-21
* [Pull Request] [cmake: Upgrade nlohmann_json to v3.12.0](https://github.com/ipsilon/evmone/pull/1278) - 2025-07-22
* [Commit] [cmake: Upgrade CLI11 to v2.5.0 (#1277)](https://github.com/ipsilon/evmone/commit/abb817ff0f8b480c34bd9b3027d5ac09f710ff21) - 2025-07-22
* [Pull Request] [cmake: Upgrade CLI11 to v2.5.0](https://github.com/ipsilon/evmone/pull/1277) - 2025-07-22
* [Pull Request] [ci: Upgrade Xcode to 16.0 (min) and 16.4](https://github.com/ipsilon/evmone/pull/1276) - 2025-07-22
* [Commit] [Implement CLZ instruction (EIP-7939) for Osaka (#1264)](https://github.com/ipsilon/evmone/commit/c3cee78f0730beebd014f4317bec9786e4146fd6) - 2025-07-22
* [Commit] [ci: Enable Ninja CMake generator in many jobs (#1275)](https://github.com/ipsilon/evmone/commit/5aabcf0bf6851de7046cacc24871dc955b8175ff) - 2025-07-22
* [Pull Request] [ci: Enable Ninja CMake generator in many jobs](https://github.com/ipsilon/evmone/pull/1275) - 2025-07-22

* [Pull Request] [Introduce BlobSchedule (EIP-7840)](https://github.com/ipsilon/evmone/pull/1284) - 2025-07-24
* [Commit] [Expose GAS_PER_BLOB constant (#1282)](https://github.com/ipsilon/evmone/commit/92d791f3469abfaca237d69b5b380ecffa4e6a77) - 2025-07-24
* [Commit] [Expose GAS_PER_BLOB constant](https://github.com/ipsilon/evmone/commit/41b615ebc412224763eb7bfbb4fc4b5a7c0ac548) - 2025-07-24
* [Issue] [Introduce "blob schedule" (EIP-7840)](https://github.com/ipsilon/evmone/issues/1283) - 2025-07-24
* [Pull Request] [Expose GAS_PER_BLOB constant](https://github.com/ipsilon/evmone/pull/1282) - 2025-07-24
* [Pull Request] [Mofidy blob base fee calculation for Osaka (EIP-7918)](https://github.com/ipsilon/evmone/pull/1281) - 2025-07-24
* [Commit] [ci: Configure codecov components (#1280)](https://github.com/ipsilon/evmone/commit/64feb7df00c38d23c9532d8f07ed37442c7f72f8) - 2025-07-24
* [Commit] [ci: Configure codecov components](https://github.com/ipsilon/evmone/commit/e34d9ec84e8d9a32962324be31462c0a3e02757e) - 2025-07-24
* [Commit] [ci: Configure codecov components](https://github.com/ipsilon/evmone/commit/762902186e24603c70d05692c3c673e3bc0f37ae) - 2025-07-24
* [Commit] [precompiles: Provide and benchmark GMP-only modexp](https://github.com/ipsilon/evmone/commit/99a4ddf1f37312c6a09d1e68322c01d5620cc52f) - 2025-07-30
* [Pull Request] [Provide and benchmark GMP-only modexp](https://github.com/ipsilon/evmone/pull/1290) - 2025-07-30
* [Commit] [Provide and benchmark GMP-only modexp (#1290)](https://github.com/ipsilon/evmone/commit/2cbfad3d5eda9bd920f1174088fe48d41f9edcd7) - 2025-07-31
* [Pull Request] [modexp: Skip the leading zeros in the exponent](https://github.com/ipsilon/evmone/pull/1292) - 2025-08-13
* [Commit] [MTP: Extension node is a lie! (#703)](https://github.com/ipsilon/evmone/commit/ce78921dee51e7e07cc850ca7b2016f0ef176ee9) - 2025-08-13
* [Commit] [ci: Downgrade the clang-tidy job runner (#1291)](https://github.com/ipsilon/evmone/commit/6b942153596b87d4b650237b5c8c97cf71d80927) - 2025-08-13
* [Pull Request] [ci: Downgrade the clang-tidy job runner](https://github.com/ipsilon/evmone/pull/1291) - 2025-08-13
* [Commit] [mpt: Remove explicit extended node kind](https://github.com/ipsilon/evmone/commit/20cfd4272a624fe036f664507098f9cd5a028120) - 2025-08-13
* [Commit] [ci: Upgrade EEST EOF tests to v1.0.8 (#974)](https://github.com/ipsilon/evmone/commit/85ded6123fec27f8d79df5913ce75ccf06f63b32) - 2025-08-13
* [Commit] [Fix modexp exponent EIP-7823 limit check (#1294)](https://github.com/ipsilon/evmone/commit/cd9b1a29ea5fc7250ce7325f0dbb0117d920da0d) - 2025-08-15
* [Commit] [Fix modexp exponent EIP-7823 limit check](https://github.com/ipsilon/evmone/commit/eff73d70f205c9cb9776d69d716abef855d2d4c8) - 2025-08-15
* [Pull Request] [Fix modexp exponent EIP-7823 limit check](https://github.com/ipsilon/evmone/pull/1294) - 2025-08-15
* [Pull Request] [crypto: Upgrade ProjPoint to use FieldElement](https://github.com/ipsilon/evmone/pull/1302) - 2025-08-26
* [Commit] [crypto: Remove special case checks from point multiplication (#1301)](https://github.com/ipsilon/evmone/commit/63db606bbef2fdf793f9fec55e45dd21c6cc06fa) - 2025-08-26
* [Pull Request] [crypto: Remove special case checks from point multiplication](https://github.com/ipsilon/evmone/pull/1301) - 2025-08-26
* [Commit] [crypto: Improve bn254 point "on curve" check (#1300)](https://github.com/ipsilon/evmone/commit/f6612f00225a8e453716a910aee54fa7da8c80f2) - 2025-08-26
* [Pull Request] [crypto: Improve bn254 point "on curve" check](https://github.com/ipsilon/evmone/pull/1300) - 2025-08-26
* [Commit] [crypto: Remove some unneeded code in ProjPoint (#1299)](https://github.com/ipsilon/evmone/commit/bdcd6f7cc0a22bfd45b4729a6d1f5dcaf8877e63) - 2025-08-26
* [Pull Request] [crypto: Remove some unneeded code in ProjPoint](https://github.com/ipsilon/evmone/pull/1299) - 2025-08-26
* [Commit] [crypto: Avoid to/from Montgomery conversion of y in secp256k1 (#1303)](https://github.com/ipsilon/evmone/commit/6debfd4d015560526edff0840b50692c91932d79) - 2025-08-27
* [Pull Request] [crypto: Avoid to/from Montgomery conversion of y in secp256k1](https://github.com/ipsilon/evmone/pull/1303) - 2025-08-27
* [Commit] [crypto: Upgrade ProjPoint to use FieldElement (#1302)](https://github.com/ipsilon/evmone/commit/401ce72e7f86e3e7ac5c0a568fe58082123ad6f6) - 2025-08-27
* [Commit] [Refactor precompiles traits and lookups (#1308)](https://github.com/ipsilon/evmone/commit/3400f4240be08a86b81842fe332f43881e33b073) - 2025-09-10
* [Commit] [Refactor precompiles traits and lookups](https://github.com/ipsilon/evmone/commit/f9e71ea743900a38631492c0ab227d6d46ae5260) - 2025-09-10
* [Pull Request] [Refactor precompiles traits and lookups](https://github.com/ipsilon/evmone/pull/1308) - 2025-09-10
* [Commit] [ci: Switch CircleCI to self-hosted runners (#1315)](https://github.com/ipsilon/evmone/commit/3dd53501c309a8631558222ad39fadd8da985910) - 2025-09-19
* [Pull Request] [ci: Switch CircleCI to self-hosted runners](https://github.com/ipsilon/evmone/pull/1315) - 2025-09-19
* [Commit] [ci: Switch CircleCI to self-hosted runners](https://github.com/ipsilon/evmone/commit/62760b7bca18d2202eac3ebea7e59187d105b481) - 2025-09-19
* [Commit] [ci: Switch CircleCI to self-hosted runners](https://github.com/ipsilon/evmone/commit/bc70a6e44ac8a46f9ac1e0bd3978b9e5d9bf238a) - 2025-09-19
* [Commit] [ci: Switch CircleCI to self-hosted runners](https://github.com/ipsilon/evmone/commit/88f55c4019ff8e090b07476f11b101570f5467d8) - 2025-09-19
* [Commit] [crypto: Fix compiler warnings in SHA256 x86-sha (#1316)](https://github.com/ipsilon/evmone/commit/3dfc16abb8704c2523f6a945e26119384b62351b) - 2025-09-21
* [Pull Request] [crypto: Fix compiler warnings in SHA256 x86-sha](https://github.com/ipsilon/evmone/pull/1316) - 2025-09-21
* [Commit] [ci: Adjust coverage report for EEST tests](https://github.com/ipsilon/evmone/commit/9ccb7d1651f43d037d69d946253319284f0e2355) - 2025-09-22
* [Pull Request] [ci: Adjust coverage report for EEST tests](https://github.com/ipsilon/evmone/pull/1318) - 2025-09-22
* [Commit] [build,ci: Enable MC/DC coverage (#1317)](https://github.com/ipsilon/evmone/commit/6d8beb928f0775611058c9a25baf5101d7ff5fbe) - 2025-09-22
* [Pull Request] [build,ci: Enable MC/DC coverage](https://github.com/ipsilon/evmone/pull/1317) - 2025-09-22
* [Commit] [tests: Fix blockchaintest EIP-7918 (#1322)](https://github.com/ipsilon/evmone/commit/700d55cfefcb816a797a5a855494d1a5717c1f16) - 2025-09-24
* [Commit] [crypto: Add ECC doubling formula for a curve with A -3](https://github.com/ipsilon/evmone/commit/cdd29850419feb130089545b71f2f9b9d471b715) - 2025-09-26
* [Commit] [crypto: Implement secp256r1/P256 signature verification](https://github.com/ipsilon/evmone/commit/e32d447312bcf8d0dff76db2410a6b3483fb4a28) - 2025-09-26
* [Commit] [Add CHANGELOG for release 0.16.0 (#1323)](https://github.com/ipsilon/evmone/commit/ae39f742ac17a920ac1e23bb42324aeb08c9afd8) - 2025-09-26
* [Commit] [ci: Adjust coverage report for EEST tests (#1318)](https://github.com/ipsilon/evmone/commit/6586b457aa1b1a278dbac355f0c3c0177172c64f) - 2025-09-26
* [Commit] [tests: Fix blockchaintest EIP-7918 (#1322)](https://github.com/ipsilon/evmone/commit/700d55cfefcb816a797a5a855494d1a5717c1f16) - 2025-09-26
* [Commit] [ci: Fix release deploy job (#1324)](https://github.com/ipsilon/evmone/commit/45074897fc79f290b4afaf6df0e0e40cd7494cb5) - 2025-09-26
* [Commit] [find p256 high x1](https://github.com/ipsilon/evmone/commit/ee28c67ee774554422c49feb2a21bb1003888696) - 2025-09-28
* [Commit] [tests: Add unit tests infra for secp256r1 (#1326)](https://github.com/ipsilon/evmone/commit/5142d8d50607552ed86722fb135c4726a97e74ef) - 2025-09-29
* [Pull Request] [crypto: Fix handling of the input point-at-infinity in secp256r1](https://github.com/ipsilon/evmone/pull/1328) - 2025-09-29
* [Commit] [ci: Upgrade EEST to v5.2.0](https://github.com/ipsilon/evmone/commit/efbc0c2f7f3c7bcddd8bb8faf3aa4525a8533f2d) - 2025-09-29
* [Commit] [tests: Add unit tests infra for secp256r1](https://github.com/ipsilon/evmone/commit/f561daa56e25eba6db7124965e00e4aea2903bdd) - 2025-09-29
* [Pull Request] [ci: Upgrade EEST to v5.2.0](https://github.com/ipsilon/evmone/pull/1327) - 2025-09-29
* [Pull Request] [tests: Add unit tests infra for secp256r1](https://github.com/ipsilon/evmone/pull/1326) - 2025-09-29
[ethereum/execution-spec-tests](https://github.com/ethereum/execution-spec-tests)
* [Pull Request] [feat(tests): remove Blake2b max rounds static test](https://github.com/ethereum/execution-spec-tests/pull/1941) - 2025-07-23

* [Pull Request] [feat(tests): add more EIP-7823 modexp limit tests](https://github.com/ethereum/execution-spec-tests/pull/2042) - 2025-08-15
* [Issue] [Port evmone test cases](https://github.com/ethereum/execution-spec-tests/issues/2129) - 2025-09-11
* [Pull Request] [feat(tests): add correct P256 precompile tests for invalid point](https://github.com/ethereum/execution-spec-tests/pull/2179) - 2025-09-19
* [Pull Request] [feat(tests): add test cases for P256 input s special values](https://github.com/ethereum/execution-spec-tests/pull/2215) - 2025-09-28
* [Issue] [Analysis of Osaka test coverage based on evmone implementation](https://github.com/ethereum/execution-spec-tests/issues/2224) - 2025-09-29
* [Pull Request] [feat(tests): add test case for P256 where `Q.x` is zero](https://github.com/ethereum/execution-spec-tests/pull/2221) - 2025-09-29
* [Pull Request] [feat(tests): add test case for point doubling in P256](https://github.com/ethereum/execution-spec-tests/pull/2218) - 2025-09-29
* [Pull Request] [feat(tests): add test case with invalid P256 with x1 above N](https://github.com/ethereum/execution-spec-tests/pull/2217) - 2025-09-29
* [Pull Request] [feat(tests): add test cases for P256 with zero h, r, s](https://github.com/ethereum/execution-spec-tests/pull/2216) - 2025-09-29
* [Pull Request] [feat(tests): add more tests for P256 where R is at infinity](https://github.com/ethereum/execution-spec-tests/pull/2238) - 2025-09-30
* [Pull Request] [feat(tests): add tests for P256 with x,y out of range](https://github.com/ethereum/execution-spec-tests/pull/2237) - 2025-09-30
* [Pull Request] [feat(tests): add test case for P256 with Q at infinity](https://github.com/ethereum/execution-spec-tests/pull/2235) - 2025-09-30
[protocolguild/documentation](https://github.com/protocolguild/documentation)
* [Pull Request] [Move Paweł Bylica to Erigon](https://github.com/protocolguild/documentation/pull/389) - 2025-07-27
## Q2 2025

[ethereum/execution-spec-tests](https://github.com/ethereum/execution-spec-tests)
* [Pull Request] [fix(tests): Prevent EOF max stack height above number of inputs](https://github.com/ethereum/execution-spec-tests/pull/1380) - 2025-04-02

* [Commit] [new(tests): EOF validation RETF stack overflow (#1341)](https://github.com/ethereum/execution-spec-tests/commit/2b6358432dd5728916ae8ee0ee6d2ca25bf76e47) - 2025-04-04
* [Commit] [new(tests): EOF validation JUMPF stack overflow (#1397)](https://github.com/ethereum/execution-spec-tests/commit/2a747431fb91c0be2ed959faad9c84ec9b8a3607) - 2025-04-07
* [Commit] [fix(tests): de-duplicate EOF stack underflow tests (#1392)](https://github.com/ethereum/execution-spec-tests/commit/fe6abd9a22209b775094f66507faf20c3a3af9c2) - 2025-04-07
* [Commit] [fix(tests): Prevent EOF max stack height above number of inputs (#1380)](https://github.com/ethereum/execution-spec-tests/commit/d3dfac564e003139dc523f0af7b903209289fb87) - 2025-04-07
* [Issue] [mkdocs don't accept `Generator` with single argument](https://github.com/ethereum/execution-spec-tests/issues/1402) - 2025-04-07
* [Commit] [fix(tests): assign ids to parametrized EOF code sections (#1427)](https://github.com/ethereum/execution-spec-tests/commit/a7a4e951a92ceb9047fafd55d7cd395a36335dcc) - 2025-04-10
* [Pull Request] [new(tests): add EOF execution at maximum stack height](https://github.com/ethereum/execution-spec-tests/pull/1443) - 2025-04-11
* [Commit] [new(tests): EOF validation non constant stack (#1417)](https://github.com/ethereum/execution-spec-tests/commit/e2809d95baed7631f6769d24442f672bf9a76ae5) - 2025-04-11
* [Commit] [fix(tests): EOF - Change container section size to 4 bytes (#1403)](https://github.com/ethereum/execution-spec-tests/commit/5d50fc2e2eeb9e2b4ae5b5d4993bb35fc4e0cab0) - 2025-04-11
* [Pull Request] [feat(fw): add max_stack_increase to EOF Section.Code](https://github.com/ethereum/execution-spec-tests/pull/1446) - 2025-04-14
* [Commit] [feat(fw,tests): change EOF to max_stack_increase (#1393)](https://github.com/ethereum/execution-spec-tests/commit/a1c4eeff347a64ad6c5aedd51314d4ffc067346b) - 2025-04-14
* [Commit] [refactor(tests): change RJUMP validation tests to max_stack_increase (#1448)](https://github.com/ethereum/execution-spec-tests/commit/6a9a515796133808719c90722c294b56c3aebd64) - 2025-04-15
* [Commit] [new(tests): add EOF execution at maximum stack height (#1443)](https://github.com/ethereum/execution-spec-tests/commit/8195dfe89ea4d15ab81fdfa135d7e76ab08e8e7a) - 2025-04-16
* [Pull Request] [refactor(tests): update JUMPF EOF tests to max_stack_increase](https://github.com/ethereum/execution-spec-tests/pull/1458) - 2025-04-16
* [Pull Request] [new(tests): add benchmarks with mass binop opcodes](https://github.com/ethereum/execution-spec-tests/pull/1591) - 2025-05-13
* [Commit] [feat(tests): add benchmarks with mass unop opcodes (#1620)](https://github.com/ethereum/execution-spec-tests/commit/ee857dbe443510ffb819eb1a80312f508fd57edd) - 2025-05-19
* [Pull Request] [feat(tests): add benchmarks with mass shift opcodes](https://github.com/ethereum/execution-spec-tests/pull/1625) - 2025-05-19
* [Pull Request] [feat(tests): add benchmarks with mass unop opcodes](https://github.com/ethereum/execution-spec-tests/pull/1620) - 2025-05-19
* [Commit] [feat(tests): add benchmarks with mass shift opcodes (#1625)](https://github.com/ethereum/execution-spec-tests/commit/b0c9ced18547e6250ab844ee1953b438137af119) - 2025-05-20
* [Pull Request] [feat(tests): add benchmark for the worst initcode jumpdest analysis](https://github.com/ethereum/execution-spec-tests/pull/1646) - 2025-05-23
* [Pull Request] [refactor(tests/zkevm): downgrade to state tests](https://github.com/ethereum/execution-spec-tests/pull/1660) - 2025-05-27
* [Pull Request] [feat(tests/zkevm): add worst-case benchmarks for `ADDMOD` and `MULMOD`](https://github.com/ethereum/execution-spec-tests/pull/1659) - 2025-05-27
* [Pull Request] [feat(tests): add more worst-case modexp benchmarks](https://github.com/ethereum/execution-spec-tests/pull/1701) - 2025-06-02
* [Commit] [feat(tests/zkevm): add two more benchmarks for DIV and SDIV (#1708)](https://github.com/ethereum/execution-spec-tests/commit/351c4a1fd10a4b241e4ea1c7301d91783ebc4553) - 2025-06-03
* [Commit] [feat(tests/zkevm): add worst-case benchmarks for `ADDMOD` and `MULMOD` (#1659)](https://github.com/ethereum/execution-spec-tests/commit/72df3f5bc2b35e94f8e23b1293a3fb01b7cfabe4) - 2025-06-03
* [Pull Request] [feat(tests): add two more benchmarks for DIV and SDIV](https://github.com/ethereum/execution-spec-tests/pull/1708) - 2025-06-03
[ethereum/eips](https://github.com/ethereum/eips)
* [Pull Request] [Update EIP-5450,EIP-4750: Change to max_stack_increase](https://github.com/ethereum/EIPs/pull/9600) - 2025-04-04
* [Pull Request] [Update EIP-5450: Expand on block ordering](https://github.com/ethereum/EIPs/pull/9599) - 2025-04-04
* [Pull Request] [Update EIP-5450: Metion SPIR-V, fix typos.](https://github.com/ethereum/EIPs/pull/9598) - 2025-04-04
* [Pull Request] [Update EIP-7883: Assume minimal base/mod length of 32](https://github.com/ethereum/EIPs/pull/9855) - 2025-06-03