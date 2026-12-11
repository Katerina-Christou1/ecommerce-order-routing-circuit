E-Commerce Order & Supply Chain Routing Engine (Digital Logic Circuit)

A real-time digital logic circuit designed and simulated in Logic.ly that models an automated E-Commerce Anti-Fraud, Order Validation, and Supply Chain Routing Engine.
Built as a hardware-level representation of FinTech and e-commerce business logic, the circuit combines combinational logic (XNOR comparators, XOR conflict detectors, priority encoders) with sequential logic (clocked SR Flip-Flop memory) and real-time 7-segment/4-bit hexadecimal telemetry.

System Architecture

The circuit processes 8 binary inputs across four core subsystems:

1. Security & Hardware PIN Verification (Security)

• VIP Fast-Track (C): Certified VIP clients bypass standard verification checks.
• 2-Bit Hardware PIN Comparator (Pin1, Pin2): Non-VIP users must enter a secret 2-digit security PIN (10), verified bit-by-bit against server constants (High/Low Constant) using XNOR gates.
• Bot Detection (B): Blocks automated/malicious traffic unless overridden by VIP status.

2. Stateful Security Lockdown (SR Flip-Flop + Clock)

• When an unauthorized bot attack occurs (B · C'), a clocked SR Flip-Flop latches into a locked state (System locked due to bot attack), freezing all order completions (secured F) even after the threat disconnects.
• The system remains locked until manually cleared via the reset button (Push Button).

3. Payment Exclusivity Check (Pay)

• Uses an XOR gate between Card (P) and Cash on Delivery (D) to enforce mutually exclusive payment selection and prevent conflicting checkout states.

4. Cost-Based Supply Chain Priority Encoder (Warehouse & Routing)

• Evaluates inventory availability across the Main Stock (S), Partner Warehouse (W), or VIP On-Demand Production (C).
• An integrated Priority Encoder automatically routes approved orders to the lowest-cost fulfillment source (Main Stock \(\rightarrow \) Partner \(\rightarrow \) Producer).

Real-Time Telemetry (4-Bit Digits)


Display	Code	Meaning
Order Phase (Top Display)
	1	Order Completed & Approved
	2	Out of Stock (No product available now)
	3	Late Delivery (Approved via VIP production)
	0	Halted due to Security / Payment issue
Product Phase (Bottom Display)
	1	Fulfilled from Main Stock
	2	Fulfilled from Partner Stock
	4	Routed to Producer (VIP exclusive)
	8	Order Denied


Simulation Scenarios


1. Standard Order Fulfilled via Partner Warehouse

Valid PIN (10), card payment selected, and stock available at partner warehouse (W = 1).

2. Bot Attack & Stateful System Lockdown

Unauthorized bot activity (B = 1, VIP = 0) triggers the alarm and latches the SR Flip-Flop, denying the order (8).

3. VIP Fast-Track & On-Demand Production

VIP client (C = 1) bypasses PIN verification with empty warehouses (S = 0, W = 0), routing directly to the producer (4) with late delivery status (3).

4. Payment Method Conflict

Selecting both Card (P = 1) and Cash (D = 1) simultaneously is caught by the XOR gate, denying the transaction (8).

Tools Used

• Logic.ly — Digital Logic Gate Simulator
