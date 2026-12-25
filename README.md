# Rayls Enygma: two-bank tests and a 10-bank demo

Evidence for my article on how two banks can settle tokenized assets on-chain without revealing their balances to each other.

## 1. Two-bank payments, December 24, 2026

I ran a local Private Network with two banks and an auditor (Rayls CLI v2.1.0). I minted 1,000 test tokens (TB2) to Bank A, sent 300 to Bank B, then 50 back. Final balances: A 750, B 250.

- A to B: `0xb469c00d4436488efdf8c1d7e9a3ad24a585813a69d879e0cdea7e9f784b2f45`
- B to A: `0x0c27064a6732778ccbf7ddf2e2c62ffe70d2ab10cd238a677494439aef12e829`

![Two-bank payment result](4-two-bank-result.png)

With only two banks, B can calculate A's balance: 1,000 - 300 + 50 = 750. This relies on mints being visible to members, as Rayls docs describe. I did not read the mint from Bank B's side.

## 2. Two-bank delivery-versus-payment, December 24, 2026

Bank A bought a test NFT from Bank B for 100 TB2. After both withdrawals, A had 650 TB2 and the NFT, and B had 350 TB2.

- A's deposit: `0x6cf631bab41b551837d2e410ea5d410260148e87a61f232c702c694768af4fff`
- B's withdrawal: `0x36d02da97c89e26eb026c0527b8edea79942b5c998495f1ffdcafcf53fee58c6`

![DvP result](5-dvp-result.png)

## 3. 10-bank Institutional Payments demo, September 2026

The screenshots are cropped from my screen recording. Bank 1 paid Bank 2 250,000 (payment #10, block 11, reference STL-95ZMG).

Viewing as Bank 3, its own balance shows as 3,900,000. The other balances visible here are confidential.

![Bank 3 view](1-bank3-view.png)

The payment has six slots: Banks 1, 2, 3, 4, 7 and 10. Only Bank 2 was paid.

![Six slots](2-six-slots.png)

After the key was disclosed to the regulator, the payment decrypts to a 250,000 interbank settlement with Bank 2.

![Disclosure](3-disclosure.png)

## Limits

- The two-bank tests ran on a local network with test assets. The transaction hashes are from that local network, so they can't be looked up on a public explorer.
- I tested a successful DvP trade only, not what happens if one side fails.
- The 10-bank demo was a payment demo, not DvP.
- The demo shares the key for one payment. Rayls docs describe the network operator's access as network-wide.

## Rayls docs

- [Private DvP with Enygma](https://docs.rayls.com/docs/enygma-private-dvp)
- [Who sees what](https://docs.rayls.com/docs/enygma-privacy-and-auditing)
