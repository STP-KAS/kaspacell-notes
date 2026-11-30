# CellCloud, in plain words

Intentions are good. The thought process is questionable.

Experimental. Not advice. Not an audit. Testnet-10 only. tKAS has no value.

This is a reading of the public site, the public node source at v0.2.0-testnet.5, and one live check of a Testnet-10 kaspad. The site and the source can move.

Fermi, 30 November 2026.

## What it is

CellCloud is storage software. The author named the storage process a node. That name is the whole of the mix-up.

A Kaspa Testnet-10 node stays a Kaspa node. It syncs the test chain, talks to other Kaspa peers, and can check a payment. CellCloud does not take that job. It does not mine, it does not vote in consensus, and it does not put the files inside Kaspa blocks.

CellCloud stores the files itself, as 128 KiB cells, on the computers of people who choose to run it. Kaspa is used to pay for a publication and to prove that the payment happened. The payment is a Testnet-10 transaction. The file bytes stay on the storage process.

The page [kaspacell.cloud/#nodes](https://kaspacell.cloud/#nodes) is the phone book for those storage processes. It is not the Kaspa peer list.

## What the conversation was about

One side heard "node" and heard "this replaces Kaspa." The other side was describing a file store that can sit next to a Kaspa node and ask that Kaspa node whether a test payment is real.

Both of these are true at the same time:

- The Kaspa node keeps doing its Kaspa job.
- The storage process is a different program. It does not join Kaspa consensus. It uses Kaspa for the payments.

Private is a real choice. A private storage process listens on the same computer, is not registered, and is not given a public address. Community storage is the other choice: several operators run their own processes, and a reader can use one that is still online. That is many operators, not one company server. The list that tells browsers where those operators are is a set of open GitHub issues. The list is central. The disks are not.

"Public uploads" is a switch on the operator's own config file. The website can see whether the process advertises that switch. The website cannot flip it. Registration publishes the address and the public node id so a browser can find the process and check the id. It does not hand the website a login to the computer, the router, or the disk.

A public publication can be read by anyone who has the link and can reach a process that still holds the cells. A private vault is encrypted in the browser before it is uploaded. The storage process holds the encrypted bytes and some metadata, such as a wallet address. Holding those bytes does not give the operator the key. The site's own note says older vault projects can still contain readable data.

## What the nodes page does

1. The operator runs the storage process and, for a public process, puts a hostname they control in front of it with TLS.
2. The operator submits five public fields: version, `testnet-10`, a display name, the `wss://` address, and the public node id. The form opens a GitHub issue titled `[Testnet node] <name>`. No wallet is required. The upload token does not belong in the issue.
3. Browsers read the open issues about every two minutes. While the app is open they recheck the processes about every 30 seconds.
4. A process is marked active only after a signed handshake returns the same node id. A local doctor pass does not prove that. In this source the doctor flag `wanProven` is hard-coded false.
5. "Active" and "accepts deploys" are different lights. Deploys stay off until the operator turns public uploads on, and a payment check still has to pass.

Replication is a third switch. Each operator lists the other operators they are willing to copy. Being in the phone book does not add those peers.

## What was checked

CellCloud accepts a payment check only when the Kaspa RPC is Testnet-10, `isSynced` is true, and `hasUtxoIndex` is true. Otherwise it stops with `KASPA_RPC_NOT_READY`.

On 30 November 2026 a local Testnet-10 kaspad 2.1.0, started with a UTXO index, answered the same check with `isSynced: false` and `hasUtxoIndex: true`. It was still receiving the UTXO set. CellCloud would refuse a publication payment against that RPC. The storage config was left unchanged, so it was not pointed at an unsynced node.

If the storage config leaves the RPC blank, this source asks the Kaspa resolver and then a public Testnet-10 endpoint written in the source. A set RPC is used alone. Mainnet is in the network table with payments disabled and no pool. The code throws `MAINNET_PAYMENTS_NOT_ENABLED`.

## Where it actually fails

- The bytes live on operator machines. There is no retention contract, no proof-of-retrievability reward, and a test payment does not by itself pay the operator. When the last process that holds the cells is off, the link stops working. Parity helps only while enough cells are still reachable.
- The phone book is an open issue list. The handshake checks the node id. It does not check that the display name is honest, or that the operator will keep the file.
- One storage process accepts 16 browser sockets, then refuses the next one. One process owns the data folder. A second process on the same folder is refused.
- A temporary tunnel hostname can pass a handshake and disappear when that tunnel process exits. The guide asks for a hostname the operator controls.
- Public uploads let a wallet that signs a short challenge store files up to the operator's quota. The limits sit inside that one process.
- The operator token and the data-folder backup are the sensitive parts. The backup format is not encrypted. It holds the identity, the grants, and the receipts.
- A published site is a website. It is opened on its own viewer origin. In this source the viewer still allows inline script and connections to any `https:` or `wss:` address.
- `/health` needs no login. It returns the protocol, the network, and the public node id. That id is already the value in the registration.

`SECURITY.md` in the node repo says the same thing in shorter form: experimental, no independent production audit, Testnet-10, non-essential files.

## Recommendations

- Keep the Kaspa node. Use CellCloud beside it, not instead of it.
- Point the storage process at a Testnet-10 RPC that is already synced and has a UTXO index. An unsynced node fails the payment check. Do not aim the check at it until `isSynced` is true.
- If the files are only yours, run the private mode: loopback, public uploads off, no registration, no public address.
- If you do not want other people writing to your disk, leave public uploads off. The website cannot turn them on. Turn them on only with a quota you can afford to fill.
- Register a public process only behind a hostname you control. Do not register a tunnel address that dies with the tunnel.
- Do not publish the upload token, the identity file, or a raw backup.
- A public link is public. For private bytes, use the encrypted vault, and do not use an older project type that stores readable data.
- Do not put anything there that you still need after that computer is off. Nothing in this release copies it for you unless you pin peers yourself.
- Keep it on test files. Mainnet payments are blocked in this release. Do not try to enable them by editing the network string.

## Conclusion

CellCloud does not leave Kaspa, and it does not extend Kaspa consensus. Kaspa still handles the test payment. A different program handles the file. The nodes page is how browsers find those storage processes and check their public id.

The private mode is the answer to "why not just use a private node." The public mode is optional extra disk, offered by whoever turns it on. The weak part is not that the files skip the Kaspa chain. The weak part is that the file then depends on those operators staying online, and that a public file is readable by anyone who has the link.

Sorry for the time.
