# Sign Extentsion:

**Sign extension** increases the bit width of a signed binary number while preserving its original numeric value and sign. It is essential when converting smaller signed data types into larger ones (e.g., casting an 8-bit integer to 32-bit).

**Core Mechanism**

* **Sign Bit Copying:** The original Most Significant Bit (MSB) determines the sign (`0` for positive, `1` for negative).
* **Padding:** All newly added higher-order bit positions are filled with copies of the MSB.

**Binary Examples**

* **Positive Value (+5):**
	* 4-bit: `0101` (MSB is `0`)
	* 8-bit extension: `0000 0101` (Decimal value remains +5)


* **Negative Value (-5 in Two's Complement):**
	* 4-bit: `1011` (MSB is `1`)
	* 8-bit extension: `1111 1011` (Decimal value remains -5)



**Bitwise Implementation**
To extend a signed $b$-bit integer contained within a larger integer type, toggle the sign bit and subtract its weight, or use shifting:

```c
int sign_extend(int x, int b) {
int m = 1 << (b - 1);
return (x ^ m) - m;
}

```

**Arithmetic Shift Method:** Shifting `x` left by `(32 - b)` moves the target sign bit to the 32-bit MSB position. A subsequent **arithmetic right shift** by `(32 - b)` automatically replicates the sign bit to the left.

<br>

## RTC Example

<br>

```c
// Convert to 2's complement, since temperature can be negative 
if ( val > 0 * 7FF { 
	val = 0xF000;
}
```

The code snippet shows how a program manually sign-extends a 12-bit signed integer into a 16-bit signed integer. 
Why This Code is Used 

- 12-bit Data: Many hardware sensors (like temperature sensors) output data as a 12-bit signed integer. 
- 16-bit Variables: Standard microcontrollers usually store integer variables in 16-bit () or 32-bit registers. 
- The Problem: If a 12-bit negative number is placed directly into a 16-bit variable without modification, the system will misinterpret it as a large positive number because the leading empty bits are filled with zeros. 

Step-by-Step Breakdown 

1. The `Check ()` 

	- `0x7FF` in binary is `0111 1111 1111`. This is the maximum possible positive value for a 12-bit signed integer (+2047). 
	
	- If `val` is greater than `0x7FF`, it means the 12th bit (the sign bit) is `1`. This indicates that the temperature reading is negative. 

2. The `Bitwise OR ()`

	- 0xF000 in binary is 1111 0000 0000 0000.

	- The `|=` operator forces the topmost `4` bits of the 16-bit variable to become `1`.
	
	- This process is called sign extension. It preserves the negative value of the 2's complement number when moving it from a 12-bit window to a 16-bit window. 

Example Walkthrough 
If the sensor reads a negative temperature represented as the 12-bit binary value  (which is ): 

- Without this code: Stored in a 16-bit variable, it looks like  (). The system reads this as +4094. 
- With this code: The program detects that . It applies , changing the value to  (). The system now correctly reads this as -2. 