E-Commerce Order & Supply Chain Routing Engine (Digital Logic Circuit)

A real-time digital logic circuit designed and simulated in Logic.ly that models an automated E-Commerce Anti-Fraud, Order Validation, Dynamic OTP Authentication, and Supply Chain Routing Engine.

Built as a hardware-level representation of e-commerce business logic, the circuit combines combinational logic (XNOR comparators, XOR conflict detectors, priority encoders) with sequential logic (SR Flip-Flop memory, 2-bit D Flip-Flop OTP counter, and 3-bit D Flip-Flop shift register) and real-time 4-bit digital displays.

System Architecture

Security and Dynamic SMS OTP Verification

  VIP Fast-Track (VIP): Certified VIP clients bypass standard verification checks.

  2-Bit Rotating SMS OTP (new sms code): A 2-bit counter built from two D Flip-Flops that changes the valid PIN (00, 01, 10, 11) every time the user presses the button.

  PIN Comparator (PIN 1, PIN 2): Non-VIP users must match the active 2-bit SMS code, verified bit-by-bit using XNOR gates.

  Bot Detection (Bot): Blocks automated or malicious traffic unless overridden by VIP status.

Stateful Security Lockdown (SR Flip-Flop and Clock)

  When an unauthorized bot attack occurs (Bot active and not VIP), an SR Flip-Flop locks the system (System locked due to bot attack), stopping all order completions even after the bot is turned off.

  The system stays locked until the administrator presses the reset button.

Payment Exclusivity Check (Pay)

  Uses an XOR gate between Card and Cash to make sure the customer chooses only one payment method (not both at the same time and not neither).

Cost-Based Supply Chain Priority Encoder (Warehouse and Routing)

  Checks inventory availability across Main Stock, Partner warehouse, or VIP On-Demand Production.

  Automatically routes approved orders to the lowest-cost source: Main Stock first, then Partner, and finally Producer (only for VIP).

Low Stock Warning Monitor (3-Bit Shift Register)

  Uses three D Flip-Flops in a row to count consecutive valid orders fulfilled by the Partner while Main Stock is empty.

  On the 3rd consecutive order (using the confirm order button), the Low stock warning light turns ON.

  Automatic Reset: As soon as Main Stock is turned back ON, all three flip-flops reset to zero automatically and the warning light turns OFF.


Real-Time Displays (4-Bit Digits)

Order Phase (Top Display)
1 - Order Completed and Approved
2 - Out of Stock (No product available now)
3 - Late Delivery (Approved via VIP production)
0 - Halted due to Security or Payment issue

Product Phase (Bottom Display)
1 - Fulfilled from Main Stock
2 - Fulfilled from Partner Stock
4 - Routed to Producer (VIP exclusive)
8 - Order Denied

Simulation Scenarios

1.Standard Order from Main Stock (Code 1)
Valid dynamic OTP entered, card payment selected, and stock available at Main Stock.

2.Standard Order from Partner Warehouse (Code 2)
Valid dynamic OTP entered, card payment selected, and stock available at the Partner warehouse while Main Stock is empty.

3.VIP Fast-Track and On-Demand Production (Code 4 and 3)
VIP client bypasses OTP verification with empty warehouses, routing directly to the producer (4) with late delivery status (3).

4.Bot Attack and System Lockdown (Code 8)
Unauthorized bot activity triggers the alarm and locks the SR Flip-Flop, denying the order (8).

5.Low Stock Warning
Completing 3 consecutive valid orders from the Partner while Main Stock is empty turns on the Low stock warning light. Turning Main Stock back on resets it.

How to Run

Open the eshop_circuit.logicly file in Logic.ly.

On first startup, press the Reset OTP button once (and toggle Main Stock if needed) to initialize the D Flip-Flops before testing.

Tools Used
Logic.ly - Digital Logic Gate Simulator
