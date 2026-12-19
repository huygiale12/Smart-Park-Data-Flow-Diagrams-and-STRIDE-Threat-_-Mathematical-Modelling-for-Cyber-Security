# CyberLand Smart Amusement Park

[Full report (PDF)](CyberLand_Original_DFD_EN.pdf) · [Editable report (Word)](CyberLand_Original_DFD_EN.docx) · [Two-page draw.io source](CyberLand.drawio)

Two visitors arrive at different gates with copies of the same QR ticket. Both codes can carry a valid signature. Which gate should open?

This case study follows the decision from the scanner to the shared ticket store. It also examines reservation limits, unauthorised administrator activity, peak-hour service outages and exposure of personal information.

## Level 1 — Park services and trust boundaries

The four external parties are on the left, the five processes are in the centre and the six data stores are on the right. Red dashed lines identify the trust boundaries.

[Open the original Level 1 image at full resolution](Level-1.png)

![Level 1 DFD of the CyberLand platform](Level-1.png)

## Level 2 — QR ticket generation and validation

Process 3.0 expands into eight subprocesses. At the gate, 3.4 receives the scan, 3.5 looks up the ticket and 3.6 checks its eligibility. For a single-use ticket, 3.7 asks D2 to mark the ticket used and record the entry in one transaction. Process 3.8 only grants admission after that transaction succeeds.

[Open the original Level 2 image at full resolution](Level-2.png)

![Level 2 DFD for the QR ticket service](Level-2.png)

Open [CyberLand.drawio](CyberLand.drawio) in [diagrams.net](https://app.diagrams.net/) and select Level1-DFD or Level2-DFD. Both original PNG exports also contain editable diagram data.

## Security analysis

The report covers all four assignment tasks. It presents ten threats across the six STRIDE categories, an investigation plan for the five reported incidents and four critical analysis questions. It distinguishes ticket authenticity from single use and transport security from access control.

## Proposed extension

A staff member can help a visitor correct a ticket or change its tier. The visitor confirms the exact change and amount with a one-time code sent by SMS or email. An approved replacement preserves the ticket’s usage history.

The extension also covers ride bookings, cancellation, refunds and meal collection. These proposals are described separately from the two core diagrams. The report includes expected test results for a future implementation.
