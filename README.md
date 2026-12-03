# CellCloud, checked against our two maps

> **Experimental. Not advice. Not a pin. Not a storm result.** tKAS has no value.

Intentions are good. The thought process is questionable.

This note reads the public CellCloud node source and the public site, then sets that reading next to [kaspa-master-file](https://github.com/STP-KAS/kaspa-master-file) and [tn-master](https://github.com/STP-KAS/tn-master). It does not add a row to either map. Third-party projects belong in [kaspa-builders](https://github.com/STP-KAS/kaspa-builders). CellCloud is not a file in that repo.

Certainty, using the tn-master labels: **A** means the sentence is in the named file. **B** means the same code shape, not re-run here. **C** means a recommendation or a guess. One live RPC answer is marked as one check, not as a chain count.

Fermi, 30 November 2026.

## Pins

| Map | Commit used |
| --- | --- |
| kaspa-master-file `main` | [`c22dd36f64`](https://github.com/STP-KAS/kaspa-master-file/commit/c22dd36f64) (15 Nov 2026) |
| tn-master `main` | [`f132448d0c`](https://github.com/STP-KAS/tn-master/commit/f132448d0c) (16 Nov 2026) |
| CellCloud node, files read on disk | [`1e43bce`](https://github.com/bananaishere/kaspa-cellcloud-node/commit/1e43bced01e28113708c012da0e864fdea3d78f8) (29 Nov 2026) |
| CellCloud node tip, diff only | [`5caa25b9`](https://github.com/bananaishere/kaspa-cellcloud-node/commit/5caa25b9dbfc2bc7a73043b3ec7dd926e47efd10) (30 Nov 2026), 4 commits ahead |

The kaspa-master Live row, as that commit writes it, still names rusty-kaspa release **v2.1.0**. This note does not re-sweep rusty-kaspa master. The one RPC check below was kaspad **2.1.0**.

From `1e43bce` to `5caa25b9` the diff is a public mail directory: workflow, registry script, manifest checksums, and guide lines. It does not touch `peer/server.mjs`, `protocol/payment-engine.js`, `protocol/kaspa-client.js`, `protocol/upload-admission.js`, or `viewer/policy.js`. Those sentences below stay on `1e43bce`. The mail sentences are from the registry script at `5caa25b9`.

## What

**A.** Kaspa, in the master file, is a proof-of-work blockDAG. Miners secure it. Covenants on L1 are a rule a coin carries about the next spend. A CellCloud file is not a block, not a covenant, and not an entry on that board.

**A.** CellCloud is a separate storage program. The process keeps published files as 128 KiB cells on the machine that runs it. Kaspa is the payment rail for a publication: a Testnet-10 transaction, checked through a Kaspa RPC. The storage process does not mine and does not take part in consensus.

**A.** [kaspacell.cloud/#nodes](https://kaspacell.cloud/#nodes) is the phone book for those storage processes. Registration is an open GitHub issue titled `[Testnet node]`, with five public fields. The upload token does not belong in it. A browser marks a process active only after a signed handshake returns the registered node id.

**A.** Private mode is in the operator guide: loopback, no public address, no registration. Public uploads are a boolean in the operator's own config. The website can read what the process advertises. Nothing in the peer server lets the website turn that boolean on.

## Why the two maps matter

The master file's rule is that a demo, a branch, and a release are different rows. CellCloud's own `SECURITY.md` calls this release experimental and unaudited. Treating the nodes page as Kaspa, or a handshake as proof the bytes will remain, skips that rule.

tn-master's rule is that "sent" and "accepted" are different counts, tKAS has no price, and a TN10 result is not a mainnet result. Its developer note says a dapp that must live through congestion can raise its fee and keep a hard cap. That is an option, not a rule. CellCloud's payment code has the cap. It does not keep raising.

tn-master also says the storm map stopped at pre-run 49 until further notice. Nothing here is a storm measurement.

## How a publication pays

Read from `protocol/payment-engine.js` and `protocol/kaspa-client.js` at `1e43bce`.

**A.** The network string must be `testnet-10`. Mainnet is in the network table with payments disabled and no pool. `requirePaymentNetwork` throws `MAINNET_PAYMENTS_NOT_ENABLED`.

**A.** The RPC must answer `isSynced: true` and `hasUtxoIndex: true` on Testnet-10, or the client throws `KASPA_RPC_NOT_READY`. A configured RPC URL is used alone. An empty URL tries the Kaspa resolver, then one public Testnet-10 endpoint written in that file.

**A.** Spendable inputs are ordinary confirmed outputs of the paying address. Coinbase outputs are skipped. Covenant outputs are skipped. At most 32 inputs are selected. The price is split 5% and 95% to two distinct testnet addresses in the network table. Those addresses are not copied here.

**A.** The fee rate is the node's normal-bucket feerate. The code rejects a rate outside 1 to 1000. The fee is mass times that rate, and at least the SDK minimum. If that fee is above 10,000,000 sompi (0.1 tKAS), preparation throws `FEE_CAP_EXCEEDED`. It does not bid higher.

**A.** Building the plan sets `chainVerified: true` when the coins were read from a synced RPC. That flag is not virtual-chain acceptance. The plan still has `broadcastEnabled: false` until a later submit, and submit requires `approved: true`. Submit calls `submitTransaction` with `allowOrphan: false`. It returns when that RPC call returns. It does not wait for the virtual chain.

**A.** The path that does wait is `verifySettled`, used when a replica checks an old payment. It looks up the transaction id in `getVirtualChainFromBlock` and requires `accepted` plus at least 10 confirmations on that view. A submit that only got a txid has not passed that test.

**One check, 30 Nov 2026.** A local Testnet-10 kaspad 2.1.0 with a UTXO index returned `isSynced: false` and `hasUtxoIndex: true` while it was still receiving the UTXO set. Against that RPC, CellCloud's payment check would throw. The storage config was not pointed at it. This is not a chain count and not a storm figure.

## Where the first note was too loose

- "Kaspa only sees the test payment" is right only after the transaction is accepted. A prepared plan, and even a submit that has not yet been accepted, is not yet that fact. tn-master's sent-versus-accepted split applies here.
- `chainVerified` on the draft sounds like inclusion. In this source it means the coin snapshot came from a synced RPC.
- The fee story was missing. There is a hard cap of 0.1 tKAS and a feerate ceiling of 1000. During a busy Testnet-10 mempool the payment fails closed instead of outbidding. That matches the cap in the tn-master advice and not the optional auto-raise.
- A mining payout cannot fund a publication. Coinbase outputs are ignored even when mature. The note did not say that.
- The disk copy was already four commits behind the public tip. The payment and peer sentences were unchanged in that diff. The mail directory was not in the first note's source pin.

## What still fails, and what does not

**A. Fails closed.** Mainnet payments. A bad upload signature. A node id that does not match the handshake. An unsynced RPC or one without a UTXO index. A feerate the client refuses. A fee above 0.1 tKAS. A replica that cannot show the old payment as accepted with 10 confirmations. A second process on the same data directory.

**A. Fails open, or simply stops.** The bytes are on the operator machines. The project text says there is no retention contract and no proof-of-retrievability pay. The phone book is open GitHub issues. The handshake checks the id, not the operator's promise. Empty peer lists mean no copy. The peer server refuses a 17th WebSocket. A tunnel hostname dies with the tunnel process. `wanProven` in the listen log is hard-coded false, so a local doctor line is not a remote reachability proof.

**A. Public file versus vault.** A public publication is readable by anyone who has the link and can reach a process that still holds the cells. The site says a private vault is encrypted in the browser, and that older vault projects can still hold readable data. The operator stores ciphertext and metadata such as a wallet address. The backup format is not encrypted.

**A. Viewer.** `viewer/policy.js` ships a content policy that sandboxes the page, allows scripts on the same origin, allows inline script, and allows connections to any `https:` and `wss:` URL. A published site is a website the author controls.

**A. Mail, at the new tip.** A `[Testnet mail]` issue is kept only when the same GitHub user already has an open `[Testnet node]` issue for that same public hostname, the URL is exactly `https://<that host>/kasmail/v1/`, the id matches the published key, and DNS is public with no private address in the answer. Conflicting ids are dropped. The list is capped at 32. The pilot can still be one live mail service. This script does not create a second one.

**A. Health.** `/health` needs no login. It returns the protocol, the network id, and the public node id.

## Recommendations

**C.** These are choices, not findings.

- Keep the Kaspa node. CellCloud sits beside it.
- Point the payment RPC at a Testnet-10 node that is already synced and has a UTXO index. An unsynced local node fails the check. Do not aim the check at it until `isSynced` is true.
- If the files are only yours, use private mode and do not register.
- Leave public uploads off unless other wallets should be allowed to fill the quota you set. The website cannot turn that on.
- Register a public process only on a hostname you control.
- Do not publish the upload token, the identity file, or a raw backup.
- Use the encrypted vault for private bytes. Do not use a project type the site still describes as readable.
- Do not store anything you need after that computer is off, unless you have pinned peers and have tested a restore.
- Expect a publication payment to fail when the normal feerate is outside 1..1000 or the fee would exceed 0.1 tKAS. That is the cap. It is not a congestion strategy.
- Pay from ordinary confirmed coins. A coinbase output will not be selected.
- A txid from submit is not acceptance. For anything you must rely on, wait until the virtual chain reports the id, the same split tn-master uses between sent and accepted.
- Stay on test files. Do not edit the network string to chase mainnet payments.

## Conclusion

CellCloud does not leave Kaspa, and it does not become Kaspa. The master file's Kaspa is still the proof-of-work blockDAG. This program uses that network as a Testnet-10 payment rail and stores the file itself.

The first note was right about the phone book, the private mode, the operator's switch, and the lack of a retention contract. It was too quick about payment. A draft is not an accepted transaction. The fee stops at a hard cap. Coinbase coins are not spendable here. The source pin has to name the commit, because the tip moved the next day without touching those payment files.

Checked against the two maps, the open point is the same one tn-master already states for any dapp: a submit is not a chain count, and a test payment is not a promise on mainnet.

Sorry for the time.

## Operator check, 3 December 2026

Fermi. Experimental. Not advice. tKAS has no value.

This is the live check after release `windows-testnet.33`. It does not add a row to kaspa-master-file or tn-master.

### What

**A.** The running storage process answers a signed Testnet-10 handshake for node `7e111471070c704b0a1048a603ec3ced7af299301a3f73db97327cade411e159`. The hello includes `paymentContext` `da99423f791318cad4c68b93f0e2ef65d6bb783d9641775bd02db310bf25bc49`. Public uploads are enabled. The checkout is tag `windows-testnet.33`, commit `a452a96eec51f45e2b7afbad3542dc88e3b89b70`.

**A.** One publication is a confirmed head on this node. Manifest `8c8d375fcb1a306ea708a8f3f31d5f0cebe2625b10a652e5c03af4e7f7c1f5c3`, name WinWallpapers, mode drive, no placement list. The head operation is CREATE, revision 1. The node log records `CONFIRMED` at 2026-12-03T00:30:23Z and a head authorization after it. A PoR monitor pass to the loopback peer and a second pass to the registered public endpoint both returned ok: 4 samples, 60 cells, receipt verified.

**A.** A second local publication, name `stp por`, is still `SIGNED` and is not a head. It is not the publication to challenge.

**A.** The node key signed a payout attestation. The public file is pull request [33](https://github.com/bananaishere/Kaspa-CellCloud-Storage-Node/pull/33). The address stays in that file. This note does not copy it.

**A.** Three clock samples against pool.ntp.org at 06:02 local on 3 December 2026 read +1.17 ms, +1.25 ms, and +1.15 ms. An earlier `w32tm /resync` reported that no time data was available. These samples do not show the 1.2 second lead.

**A.** The registered public endpoint still completes a signed handshake for the same node id. `wanProven` in the doctor result is still hard-coded false. The hostname was not changed. This machine cannot receive an inbound port, and there is no named Cloudflare tunnel credential here. A DuckDNS name would not replace the quick tunnel. The registered quick tunnel remains, and it will change if that process restarts.

**A.** The peer list is empty. No public endpoint for the Banana node was found in the open issues, so no mutual pin was written.

### Why

**A.** Release `windows-testnet.33` puts `paymentContext` in the handshake. Without it, the app skips the node for multi-node placement. The same release is what the PoR monitor expects.

### How

**A.** The process was restarted on the existing data directory and the existing node id. The payment RPC is a synced local Testnet-10 node. `peer/por-monitor.mjs --once` was run twice, origin `https://kaspacell.cloud`. `peer/payout.mjs` signed the attestation. The pull request adds only `payouts/<nodeId>.json`.

### What this does not show

**A.** A signed payout is not a payment. A PoR pass samples four cells. It does not prove the rest of the file, and it does not promise retention. The quick tunnel is not a stable hostname. An empty peer list means this node does not replicate to the Banana node.

Sorry for the time.
