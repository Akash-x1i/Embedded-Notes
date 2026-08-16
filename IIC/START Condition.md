# Start Conditon
When a **START condition** is issued, a specific sequence of electrical and logical events happens on the bus. Let's break it down layer by layer.

## 1. Electrical event

I2C has two lines: **SDA** (data) and **SCL** (clock), both pulled high via pull-up resistors when idle.

- Normally, SDA is only allowed to change while SCL is **low** (data is considered stable/valid while SCL is high).
- A START condition is the *exception* to this rule: the master pulls **SDA low while SCL is still high**.

```
SCL: ‾‾‾‾‾‾‾‾\_____
SDA: ‾‾‾\___________
         ↑
     START condition
   (SDA falls while SCL is high)
```

This specific pattern — SDA transitioning high-to-low while SCL is high — is what every device on the bus is watching for. It's unambiguous because during normal data transfer, SDA never changes while SCL is high.

## 2. What every device on the bus does

The instant a device detects this transition:

- **All idle slave devices "wake up"** and start listening. Every device on the bus now expects the next 8 bits to be an address.
- The bus is now marked **busy** — any other potential master must back off and wait (this matters in multi-master systems).
- The master takes control of SCL going forward, generating the clock pulses for the transaction.

## 3. What follows immediately after

Right after START, the master clocks out:

1. **7 (or 10) bits of slave address**
2. **1 R/W bit** (0 = write, 1 = read)
3. Then it releases SDA and clocks one more pulse — the **ACK/NACK bit** — during which the *addressed* slave (and only that one) pulls SDA low to acknowledge "yes, that's me, I'm here."

If no device acknowledges, the master knows nothing responded (wrong address, device not present/powered, etc.).

## 4. Why this design works well

- Because START is a deliberately "illegal" pattern in the middle of normal data (SDA changing while SCL is high), it can never be confused with actual data bits — this is what lets receivers reliably distinguish "here comes a new transaction" from "here comes another data bit."
- It's also why the bus can support **multi-master arbitration** — devices sense the START and know to treat what follows as an address phase, and if two masters START at nearly the same time, they arbitrate bit-by-bit during the address phase (the one driving a "1" when another drives a "0" loses and backs off).

## Quick summary of the whole cascade

```
Master pulls SDA low while SCL high  →  START condition generated
        ↓
All slaves detect it, begin listening for address
        ↓
Master clocks out 7-bit address + R/W bit
        ↓
Addressed slave pulls SDA low on 9th clock → ACK
        ↓
Data phase begins (read or write)
```

So START isn't just "the beginning of a transaction" abstractly — it's a specific, deliberately-invalid electrical signature that every device on the bus is hardware-wired to detect, which is what synchronizes everyone into "a new transaction is beginning" mode.

## See also
- [Repeated START](Repeated%20START.md) — why and how repeated STARTs keep transactions atomic
- [WRITE before READ](WRITE%20before%20READ.md) — why you usually write a register address before reading
- [WRITE Sequence](WRITE%20Sequence.md) — full read-register transaction sequence

## External resources
- [Supplementary notes (Claude)](https://claude.ai/share/0da3bfb8-2852-40ed-ac1c-7ac5305a93d4) — external explainer related to I2C start/repeated-start and read/write patterns