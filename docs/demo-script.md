# Demo Script

Two walkthroughs for the collector → recycler handover loop. Start the backend, mobile
app, and recycler console first (see the [README](../README.md#quick-start)).

## Fast path — existing collector

1. Mobile → log in with `+919876543210` → Home.
2. Collect → take a photo → set material to **Copper**, weight to **35 kg**.
3. Check best price → four live offers appear.
4. Choose an offer → a lot is created on the backend.
5. Open Handover → the PIN loads from the server.
6. Recycler web console → enter the Lot ID and PIN → verify.
7. Enter the delivered weight → confirm → UTR and EPR certificate are shown.
8. Mobile → lot status flips to `PAID`.
9. Home stats refresh with the new earnings.

## New collector path — signup + simulated KYC

1. Mobile → choose a language → enter a new phone number → OTP is `1234`.
2. Enter a name → account is created with KYC `PENDING`.
3. The app routes automatically to the KYC screen.
4. Enter Aadhaar last 4 digits → PAN → bank account last 4 digits → Verify.
5. KYC flips to `VERIFIED` → the collector lands on Home.

Payments, OTP delivery, and identity checks are simulated and labelled as such in
[status.md](status.md). Do not use real credentials or payment details in a demo.
