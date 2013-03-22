## Overview
This processor is designed for small size, high clock speed, and simplicity.  There are 8 general purpose registers, each of which can contain a 16 bit value.  There are also 4 condition code flags (zero, negative, carry, and overflow), which are set by arithmetic operations and can be used for conditional branches. 

The pipeline does perform bypassing of intermediate arithmetic results, but it does not have any form of interlocking. As such, it has two "branch delay slots," which is a fancy way of saying it will execute the next two instructions after a branch because the instructions are already in the pipeline. NOPs can be inserted to avoid side effects, or the code can be structured to take advantage of this. Likewise, loads have 2 cycles of latency.  If you attempt to access a load destination register within two instructions, it will not contain the correct value.

## Instruction Formats

<table>
 <tr><td><td>15<td>14<td>13<td>12<td>11<td>10<td>9<td>8<td>7<td>6<td>5<td>4<td>3<td>2<td>1<td>0
 <tr><td>arithmetic<td>0<td>0<td>0<td colspan=4>operation<td colspan=3>opb<td colspan=3>opa<td colspan=3>dest
 <tr><td>load<td>0<td>0<td>1<td colspan=7>offset<td colspan=3>ptr<td colspan=3>dest
 <tr><td>store<td>0<td>1<td>0<td colspan=4>offset h<td colspan=3>src<td colspan=3>ptr<td colspan=3>offset l
 <tr><td>addi<td>0<td>1<td>1<td colspan=7>immediate<td colspan=3>opa<td colspan=3>dest
 <tr><td>lui<td>1<td>0<td>0<td colspan=10>immediate<td colspan=3>dest
 <tr><td>cond branch<td>1<td>0<td>1<td>inv<td colspan=3>cond<td colspan=10>offset
 <tr><td>uncond branch<td>1<td>1<td>0<td>link<td colspan=12>offset
 <tr><td>jump to reg<td>1<td>1<td>1<td>link<td colspan=3>unused<td colspan=3>target<td colspan=6>unused
</table>

## Instruction Types
### Arithmetic 
These operations generally take two register inputs and a destination register.  They will in most cases set the condition code flags as the result of the operation.  For example:

    add r1, r2, r3

Arithmetic Operation field
<table>
 <tr><td>Mnemonic<td>Code<td>Description<td>Flags Affected
 <tr><td>and<td>0000<td>Bitwise logical and<td>ZN
 <tr><td>or<td>0001<td>Bitwise logical or<td>ZN
 <tr><td>shl<td>0010<td>Shift left one place. Zero will be loaded into low bit.<td>ZNC
 <tr><td>shr<td>0011<td>Shift right once place. Zero will be loaded into high bit.<td>ZNC
 <tr><td>add<td>0100<td>Add<td>ZNCO
 <tr><td>sub<td>0101<td>Subtract<td>ZNCO
 <tr><td>xor<td>0110<td>Bitwise exclusive or<td>ZN
 <tr><td>not<td>0111<td>Logical negate<td>ZN
 <tr><td>rol<td>1010<td>Rotate left. Carry flag will be loaded into low bit.<td>ZNC
 <tr><td>ror<td>1011<td>Rotate right.  Carry flag will be loaded into high bit.<td>ZNC
 <tr><td>adc<td>1100<td>Add with carry in<td>ZNC
 <tr><td>sbc<td>1101<td>Subtract with borrow(carry flag)<td>ZNC
</table>

### Load
load a 16 bit value from a memory location, with optional offset

<pre>
load r1, (r2)
load r3, 12(r4)
</pre>

### Store
Similar to load, except write back to memory

### Addi
Add a 6 bit signed immediate value to a register.  This can be used to fill in the low bits after a LUI instruction or for simple pointer/loop variable increment/decrement.

### LUI
Load upper immediate.  The 10 bits in this instruction are transferred to the upper bits of the destination register and the low 6 bits are set to 0s.

### Conditional branch
Branch conditionally to PC+signed offset encoded in instruction. If the flag indicated by the condition field is set, branch.  The 'inv' field will branch if the flag is clear.
Condition Flags
<table>
 <tr><td>zero<td>00<td>bzc/bzs
 <tr><td>negative<td>01<td>bnc/bns
 <tr><td>carry<td>10<td>bcc/bcs
 <tr><td>overflow<td>11<td>boc/bos
</table>

Example:
<pre>
loop:  addi r1, r1, -1
       bzc loop
</pre>

### Unconditional branch
Branch unconditionally to PC+signed offset encoded in instruction.  If the link bit is set, the return value will be saved in r7.  Otherwise, it will not be set.

Example:
<pre>
  jump restart
  call doit
</pre>

### Jump to register
Same as unconditional branch, except use value inside register as destination instead of offset.

<pre>
   jump r7
</pre>

### Pseudo-ops

ldi is a pseudo operation to load a 16 bit value into a register.  The assembler will convert it into a LUI/ADDI combination.

## Memory map

<pre>
+------------------+  0000
|  Local memory    |
+------------------+  0x4000
|  Global memory   |
+------------------+  (global memory size)
|                  |
/                  /
|                  |
+------------------+  FC00
| Device Registers |
+------------------+  FFFF
</pre>

## Hardware Mutexes

Writing a one to a hardware mutex location will attempt to acquire it and writing a zero will release it if it is held by the owning core.  A core may read the location to determine if it has acquired the mutex: it will return one if so, zero if not.