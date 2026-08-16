# WRITE Sequence

## The transaction structure

To read register `REG` from a slave at address `ADDR`:

```
START → ADDR+W → ACK → REG → ACK → REPEATED START → ADDR+R → ACK → DATA → NACK → STOP
```

Step by step:

1. **START** condition
2. Send **device address** with the R/W bit = 0 (write)
3. Slave **ACKs**
4. Send the **register address** byte (this sets the slave's internal pointer)
5. Slave **ACKs**
6. Send a **REPEATED START** (not a STOP — this keeps the bus "owned" by the master so another device can't jump in between the write and read)
7. Send the **device address** again, this time with R/W bit = 1 (read)
8. Slave ACKs
9. Slave sends the **data byte(s)**, master ACKs each byte it wants to keep reading, and NACKs the last byte to tell the slave to stop
10. **STOP** condition

Some devices tolerate a plain STOP + new START instead of a repeated START, but repeated START is the safer/standard way, since it prevents another master (in multi-master setups) from interrupting the pointer-set operation.

## Example: bit-banged / generic pseudocode

```c
uint8_t i2c_read_register(uint8_t dev_addr, uint8_t reg_addr) {
    uint8_t data;

    i2c_start();
    i2c_write_byte((dev_addr << 1) | 0);   // address + write bit
    i2c_write_byte(reg_addr);              // point to register
    i2c_start();                           // repeated start
    i2c_write_byte((dev_addr << 1) | 1);   // address + read bit
    data = i2c_read_byte(NACK);            // read one byte, then NACK
    i2c_stop();

    return data;
}
```

## Example: STM32 HAL

```c
uint8_t reg = 0x0F;      // register you want to read
uint8_t data;

HAL_I2C_Master_Transmit(&hi2c1, dev_addr << 1, &reg, 1, HAL_MAX_DELAY);
HAL_I2C_Master_Receive(&hi2c1, (dev_addr << 1) | 1, &data, 1, HAL_MAX_DELAY);
```

(HAL handles the repeated START internally between these two calls if you use them back-to-back like this — though for guaranteed repeated-start behavior across all HAL versions, `HAL_I2C_Mem_Read()` is the cleaner/purpose-built function:)

```c
HAL_I2C_Mem_Read(&hi2c1, dev_addr << 1, reg_addr, I2C_MEMADD_SIZE_8BIT,
                  &data, 1, HAL_MAX_DELAY);
```

This does the write-register-address-then-read in one call, handling the repeated START for you.

## Example: Linux (using smbus/i2c-tools style)

```c
i2c_smbus_write_byte(fd, reg_addr);      // set pointer
data = i2c_smbus_read_byte(fd);          // read from that pointer
```

or more commonly, the combined version:

```c
data = i2c_smbus_read_byte_data(fd, reg_addr);
```

which does the write+repeated-start+read internally.

**One thing to watch:** some devices use **16-bit register addresses** (common in larger EEPROMs, some sensors) — in that case you send two bytes for the register address instead of one, MSB first typically. Always check the datasheet for the exact addressing width and byte order.

## See also
- [Repeated START](Repeated%20START.md) — why the repeated START is used between write and read
- [WRITE before READ](WRITE%20before%20READ.md) — conceptual explanation of the write-then-read pattern
- [START Conditon](START%20Conditon.md) — details of the START electrical signature

## External resources
- [Supplementary notes (Claude)](https://claude.ai/share/0da3bfb8-2852-40ed-ac1c-7ac5305a93d4) — external explainer related to I2C start/repeated-start and read/write patterns