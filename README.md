# Rayls Enygma Institutional Payments demo: what I saw

Evidence for my article on how two banks can settle tokenized assets on-chain without revealing their balances to each other.

I ran the 10-bank version of the Institutional Payments demo in September 2026. The screenshots are cropped from my screen recording of that run.

## The payment

Bank 1 paid Bank 2 250,000 (payment #10, block 11, reference STL-95ZMG).

## 1. What another bank sees

Viewing as Bank 3, its own balance shows as 3,900,000. The other balances visible here are confidential.

![Bank 3 view](1-bank3-view.png)

## 2. Six slots, one bank paid

The payment has six slots: Banks 1, 2, 3, 4, 7 and 10. Only Bank 2 was paid.

![Six slots](2-six-slots.png)

## 3. Disclosure to the regulator

After the key was disclosed to the regulator, the payment decrypts to a 250,000 interbank settlement with Bank 2.

![Disclosure](3-disclosure.png)

## Limits

- This was a payment demo, not delivery-versus-payment.
- It was a 10-bank demo, so it says nothing about a two-bank network.
- The demo shares the key for one payment. Rayls docs describe the network operator's access as network-wide.

## Rayls docs

- [Private DvP with Enygma](https://docs.rayls.com/docs/enygma-private-dvp)
- [Who sees what](https://docs.rayls.com/docs/enygma-privacy-and-auditing)
