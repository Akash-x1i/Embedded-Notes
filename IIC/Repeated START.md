# Repeated Start
A **repeated START** is when the master issues a new START condition on the I2C bus *without* first issuing a STOP condition. It lets the master switch direction (write → read) or talk to a different device, all within what is electrically one continuous transaction — without ever releasing the bus.

## Why it matters

Normally a transaction looks like:
```
START ... STOP
```
Once you send STOP, the bus goes idle, and *any* master (in a multi-master system) is free to grab it next.

A repeated start looks like:
```
START ... [no STOP] ... START ... STOP
```
The bus is never released between the two STARTs. This guarantees **atomicity** — nothing else can interject between "set the register pointer" and "read from it."

## Why this matters for reading a register

Recall the read sequence:
```
START → ADDR+W → REG → REPEATED START → ADDR+R → DATA → STOP
```

If you used a STOP instead of a repeated START between the write and the read:
```
START → ADDR+W → REG → STOP → START → ADDR+R → DATA → STOP
```
...the bus becomes idle after the first STOP. In a multi-master system, another master could sneak in during that idle window and access the same slave — for example, writing to a *different* register, which would move the slave's internal pointer. Then when your read finally happens, you'd read the wrong register.

The repeated START prevents that race condition: from START to STOP, the whole "point to register, then read from it" operation is a single, uninterruptible transaction.

## On the wire, mechanically

Electrically, a START condition is: SDA goes low while SCL is high. A repeated START is exactly the same signal — SDA transitions low while SCL is high — just issued again without SCL/SDA ever going through the STOP sequence (SDA going high while SCL is high) in between. Slaves can't actually tell the difference between a "START" and a "repeated START" — to the slave it's just another START condition indicating a new transaction phase is starting, but on the *same continuous bus session*.

## Practical note

Most microcontroller I2C peripherals (STM32, ESP32, AVR TWI, etc.) handle this automatically when you use their combined read functions (e.g., `HAL_I2C_Mem_Read`, `i2c_smbus_read_byte_data`) — you don't have to manually manage the START/STOP timing yourself in most cases, the driver does it for you as long as you use the "write register then read" style API rather than manually calling separate write and read transactions with STOPs in between.

## See also
- [START Conditon](START%20Conditon.md) — the electrical signature that defines a START
- [WRITE Sequence](WRITE%20Sequence.md) — example read-register transaction that uses a repeated START
- [WRITE before READ](WRITE%20before%20READ.md) — why the register-address write is required before a read

## External resources
- [Supplementary notes (Claude)](https://claude.ai/share/0da3bfb8-2852-40ed-ac1c-7ac5305a93d4) — external explainer related to I2C start/repeated-start and read/write patterns