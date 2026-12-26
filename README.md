![Two banks settling a trade while their balances stay in closed vaults](cover.png)

# How can two banks settle tokenized assets on-chain without revealing their balances to each other? I tested it on Rayls Enygma

*I wrote this for The Rail, the Rayls community program.*

Two banks can use a ledger that shares data only with the parties involved, such as Canton, or hidden amounts with zero-knowledge proofs, such as Rayls Enygma. In my local test, Rayls delivery-versus-payment settled between two banks. With two members, one bank's balance could be calculated, so I recommend at least four participants.

## Canton, Prividium and Rayls Enygma compared

**Canton** only shows each party what it needs. Each party receives the portion of a transaction it has to verify.

**ZKsync Prividium** is a permissioned private chain. Data is stored off-chain, proofs go to Ethereum and access is controlled by role.

**Rayls Enygma Sovereign** gives each bank its own chain, connected through a shared Private Network Hub. Transfers are shielded from the public, not from the auditor. Rayls also has Enygma Public, which is a testnet pilot and a separate product.

As of December 2026:

| Option | How data is kept private | Can the operator read it? | Source |
|---|---|---|---|
| Canton | Each party gets only its portion | Synchronizer operators cannot read transaction data | [Canton](https://docs.canton.network/overview/learn/privacy-model) |
| ZKsync Prividium | Data stored off-chain, role-based access | Yes, chain operators keep full RPC and explorer access | [ZKsync](https://docs.zksync.io/zk-stack/prividium/overview) |
| Rayls Enygma Sovereign | Encrypted amounts and zero-knowledge proofs | Yes, it reads every transfer but cannot spend | [Rayls](https://docs.rayls.com/docs/enygma-privacy-and-auditing) |

## How settlement works on Rayls

Each bank deposits its asset, both confirm the same swap, and each withdraws what it bought. Rayls docs say both legs settle or neither does. Enygma amounts stay hidden, while NFT deposits, withdrawals and swap events are visible ([Private DvP](https://docs.rayls.com/docs/enygma-private-dvp)).

## Who can see what

As of December 2026, this is what Rayls docs describe ([Who sees what](https://docs.rayls.com/docs/enygma-privacy-and-auditing)).

| Party | Can see | Cannot see |
|---|---|---|
| Hub validators and network members | Which participants (up to six) were in a transaction, the token and time, and each mint or burn with its amount | Transfer amounts, balances, who received value |
| Network operator | Sender, receiver and amount of every transfer | Spend keys; activity that stays on a bank's own chain |

The operator's audit access covers the whole network, with no keys limited to one account or time window. So banks need to agree who the operator is.

Members are not shown balances, but in a two-bank network one can be worked out from payments and mints, as shown below.

## I tested settlement with two banks

On December 24, 2026 I ran a local Private Network with two banks and an auditor (Rayls CLI v2.1.0). Bank B created a test NFT, standing in for a tokenized asset, and Bank A bought it for 100 test tokens.

| Result | Bank A | Bank B |
|---|---|---|
| Tokens before | 750 | 250 |
| Tokens after | 650 | 350 |
| Test NFT after | Holds it | Does not hold it |

- A's 100-token deposit: `0x6cf631bab41b551837d2e410ea5d410260148e87a61f232c702c694768af4fff`
- B's 100-token withdrawal: `0x36d02da97c89e26eb026c0527b8edea79942b5c998495f1ffdcafcf53fee58c6`

These hashes are from my local network, so they can't be looked up on a public explorer. I tested a successful trade only, not what happens if one side fails.

![5-dvp-result](5-dvp-result.png)

*Both withdrawals completed. Bank A holds the NFT and 650 tokens; Bank B holds 350.*

## What the other bank can work out

Before the swap, I minted 1,000 tokens to Bank A, sent 300 to Bank B and received 50 back.

| What Bank B knows | Amount |
|---|---|
| Mint to Bank A (visible to members, per Rayls docs) | 1,000 |
| A pays B | -300 |
| B pays A | +50 |
| A buys the NFT from B | -100 |
| A's balance, as calculated | 650 |

Bank A's actual balance was 650.

![4-two-bank-result](4-two-bank-result.png)

*The payments before the swap: 1,000 minted to A, 300 sent to B, 50 sent back. Balances then: A 750, B 250.*

This works because Bank B is the other party to every payment. It assumes no third bank uses the token and nothing unsold sits in the DvP vault. I did not read the mint from Bank B's side. This limit comes from the very small network. The encryption still holds. Rayls docs advise at least four participants if members shouldn't learn each other's activity.

## What a larger network looks like

In September 2026 I ran Rayls' 10-bank Institutional Payments demo. Bank 1 paid Bank 2 250,000 (payment #10, block 11).

![1-bank3-view](1-bank3-view.png)

*Viewing as Bank 3: its own balance shows as 3,900,000, and the other balances visible here are confidential.*

![2-six-slots](2-six-slots.png)

*The payment has six slots, although only Bank 2 was paid.*

![3-disclosure](3-disclosure.png)

*After the key was disclosed to the regulator, the payment decrypts to 250,000 to Bank 2.*

The demo shares the key for one payment, while Rayls docs describe the operator's access as network-wide.

All transaction hashes and test notes are in [EVIDENCE.md](EVIDENCE.md).

## Sources

- [Rayls: Private DvP with Enygma](https://docs.rayls.com/docs/enygma-private-dvp), updated Nov 25, 2026
- [Rayls: Who sees what](https://docs.rayls.com/docs/enygma-privacy-and-auditing), updated Nov 25, 2026
- [Canton: Privacy model](https://docs.canton.network/overview/learn/privacy-model), checked December 2026
- [ZKsync: Prividium overview](https://docs.zksync.io/zk-stack/prividium/overview), checked December 2026
- [ZKsync: Prividium architecture](https://docs.zksync.io/zk-stack/prividium/architecture), checked December 2026
