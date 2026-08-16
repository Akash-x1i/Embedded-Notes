# why is it necessory to write before reading a register in iic?

In I2C, a single transaction only carries a **device address** — there's no separate field in the protocol for "which register." The device address just tells the bus "hey, slave device 0x50, listen up." It says nothing about which internal register you want.

So how does the slave know which register to send back when you read? Almost all I2C slave devices (EEPROMs, sensors, etc.) solve this with an internal **address pointer register**. Here's the flow:

1. **Write phase**: You send the device address + a byte (or two) that is the register address you want. The slave device doesn't treat this as "data to store" — it interprets it as "set my internal pointer to this register."
2. **Read phase** (often via a repeated START, no STOP in between): You send the device address again with the read bit set. The slave now returns whatever is sitting at the register the pointer currently points to.

If you skip the write step and just issue a read, the device has no idea which register you want — it will just return data from wherever its internal pointer *currently* happens to be (leftover from the last operation, or a default/auto-incremented location). You might get garbage, or the wrong register's value, or in some devices, undefined behavior.

**Why is I2C designed this way instead of baking register addressing into the protocol?**
- I2C is meant to be a generic, minimal-overhead bus — device address + read/write bit is all the electrical protocol guarantees.
- What happens with the data bytes after the address is entirely up to the slave device's internal logic (this is a convention followed by most register-based I2C peripherals, not a hardware requirement of I2C itself).
- This is why some devices (like real-time clocks or sensors) also auto-increment the internal pointer after each byte, letting you do burst reads across consecutive registers without re-writing the address each time.

So the "write-then-read" pattern isn't really an I2C protocol rule — it's a widely adopted device-side convention for pointing the slave at the right internal register before pulling data out.

## See also
- [WRITE Sequence](WRITE%20Sequence.md) — concrete transaction structure for reading a register
- [Repeated START](Repeated%20START.md) — keeps the bus owned between write and read phases
- [START Condition](START%20Condition.md) — the electrical event that begins a transaction

## External resources
- [Supplementary notes (Claude)](https://claude.ai/share/0da3bfb8-2852-40ed-ac1c-7ac5305a93d4) — external explainer related to I2C start/repeated-start and read/write patterns