## Overview
This processor is designed for small size, high clock speed, and simplicity.  There are 8 general purpose registers, each of which can contain a 16 bit value.  There are also 4 condition code flags (zero, negative, carry, and overflow), which are set by arithmetic operations and can be used for conditional branches. 

The pipeline does perform bypassing of intermediate arithmetic results, but it does not have any form of interlocking. As such, it has two "branch delay slots," which is a fancy way of saying it will execute the next two instructions after a branch because the instructions are already in the pipeline. NOPs can be inserted to avoid side effects, or the code can be structured to take advantage of this. Likewise, loads have 2 cycles of latency.  If you attempt to access a load destination register within two instructions, it will not contain the correct value.

## Instruction Formats

<table>
 <tr><td><td>15<td>14<td>13<td>12<td>11<td>10<td>9<td>8<td>7<td>6<td>5<td>4<td>3<td>2<td>1<td>0
 <tr><td>Arithmetic<td>0<td>0<td>0<td colspan=4>operation<td colspan=3>opb<td colspan=3>opa<td colspan=3>dest
 <tr><td>Load<td>0<td>0<td>1<td colspan=7>offset<td colspan=3>ptr<td colspan=3>dest
 <tr><td>Store<td>0<td>1<td>0<td colspan=4>offset h<td colspan=3>src<td colspan=3>ptr<td colspan=3>offset l
 <tr><td>Addi<td>0<td>1<td>1<td colspan=7>immediate<td colspan=3>opa<td colspan=3>dest
 <tr><td>Lui<td>1<td>0<td>0<td colspan=10>immediate<td colspan=3>dest
 <tr><td>Conditional branch<td>1<td>0<td>1<td colspan=4>cond<td colspan=10>offset
 <tr><td>Unconditional branch<td>1<td>1<td>0<td>link<td colspan=12>offset
 <tr><td>Jump to reg<td>1<td>1<td>1<td>link<td colspan=3>unused<td colspan=3>target<td colspan=6>unused
</table>

## Instructions

<table>
 <tr><th>Name<th>Params<th>Instruction Format<th>Flags Affected<th>operation/cond/<th>Description
 <tr><td>and<td>dest, srca, srcb<td>Arithmetic<td>NZ<td>0<td>Bitwise logical and
 <tr><td>or<td>dest, srca, srcb<td>Arithmetic<td>NZ<td>1<td>Bitwise logical or
 <tr><td>shl<td>dest, srca<td>Arithmetic<td>CNZ<td>2<td>Logical shift left one position
 <tr><td>shr<td>dest, srca<td>Arithmetic<td>CNZ<td>3<td>Logical shift right one position
 <tr><td>add<td>dest, srca, srcb<td>Arithmetic<td>CNZO<td>4<td>Add without carry
 <tr><td>sub<td>dest, srca, srcb<td>Arithmetic<td>CNZO<td>5<td>Subtract without carry
 <tr><td>xor<td>dest, srca, srcb<td>Arithmetic<td>NZ<td>6<td>Bitwise logical exclusive or
 <tr><td>not<td>dest, srca<td>Arithmetic<td>NZ<td>7<td>Bitwise logical not
 <tr><td>adc<td>dest, srca, srcb<td>Arithmetic<td>CNZO<td>8<td>Add with carry in
 <tr><td>sbc<td>dest, srca, srcb<td>Arithmetic<td>CNZO<td>9<td>Subtract with carry[borrow] in
 <tr><td>rol<td>dest, srca<td>Arithmetic<td>NZ<td>10<td>Rotate left (carry bit loaded into LSB)
 <tr><td>ror<td>dest, srca<td>Arithmetic<td>NZ<td>11<td>Rotate right (carry bit loaded into MSB)
 <tr><td>load<td>dest, [offset](ptr)<td>Load<td><td><td>Load word
 <tr><td>store<td>src, [offset](ptr)<td>Store<td><td><td>Store word
 <tr><td>addi<td>dest, srca, immediate<td>Addi<td>CZNO<sup>1</sup><td><td>Add signed immediate value -31 to 31
 <tr><td>lui<td>dest, immediate<td>Lui<td><td><td>Load upper immediate. Value is loaded into top 10 bits of dest.  Low 6 bits are cleared.
 <tr><td>jump<td>label<td>Unconditional branch<td><td>link=0<td>Jump to label
 <tr><td>call<td>label<td>Unconditional branch<td><td>link=1<td>Call to label (return address saved in r7)
 <tr><td>jumpr<td>reg<td>Jump to reg<td><td>link=0<td>Jump to address in register
 <tr><td>callr<td>reg<td>Jump to reg<td><td>link=1<td>Call to address in register (return address saved in r7)
 <tr><td>bcc<td>label<td>Conditional branch<td><td>6<td>Branch if carry flag clear
 <tr><td>bcs<td>label<td>Conditional branch<td><td>2<td>Branch if carry flag set
 <tr><td>bzc<td>label<td>Conditional branch<td><td>4<td>Branch if zero flag clear
 <tr><td>bzs<td>label<td>Conditional branch<td><td>0<td>Branch if zero flag set
 <tr><td>bnc<td>label<td>Conditional branch<td><td>5<td>Branch if negative flag clear
 <tr><td>bns<td>label<td>Conditional branch<td><td>1<td>Branch if negative flag set
 <tr><td>boc<td>label<td>Conditional branch<td><td>7<td>Branch if overflow flag clear
 <tr><td>bos<td>label<td>Conditional branch<td><td>3<td>Branch if overflow flag set
</table>

1. Note that C and O bits are currently not implemented.  I guess that's technically a bug.

## Pseudo Ops
<table>
 <tr><td>ldi<td>immediate<td>Load 16-bit immediate into register (creates LDI/ADDI pair)
 <tr><td>nop<td><td>No-operation (and r0, r0, r0)
 <tr><td>lea<td>label<td>Load effective address of label into register
</table>

## Memory map

<pre>
+------------------+  0000
|     Boot ROM     |
+------------------+  0010
|  Local memory    |
+------------------+  4000
|  Global memory   |
+------------------+  (global memory size)
|                  |
/                  /
|                  |
+------------------+  FC00
| Device Registers |
+------------------+  FFFF
</pre>

Note that Internally, the processor is a harvard architecture. Instructions and data are fetched on independent busses.  For the most part, however, the address spaces access the same memory.  One exception is that the instruction bus cannot access global memory or device registers.

When each core comes out of reset, it begins executing code at address 0 in its local address space.  A small chunk of ROM at that location contains copies the program from global memory into local memory at address 16, then branches to it.

(Currently, the ROM is emulated using $readmemh into each local memory)

## Hardware Mutexes

Writing a one to a hardware mutex location will attempt to acquire it and writing a zero will release it if it is held by the owning core.  A core may read the location to determine if it has acquired the mutex: it will return one if so, zero if not.