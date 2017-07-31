## Overview
This is a simple multi-core embedded processor. It contains 16 independent RISC cores, each with 512 words of local memory.  Cores can also access a 1024 word shared memory segment on a round-robin basis. 

Each core has 8 general purpose registers, each which contains a 16 bit integer value.  There are also 4 condition code flags (zero, negative, carry, and overflow). These are set by arithmetic operations and control conditional branches. 

The processor does not have interlocks, so some read-after-write dependencies must be handled in software: 
* The processor has two "branch delay slots," which is a fancy way of saying it executes the next two instructions after a branch. NOPs can be inserted to avoid side effects, or the code can be structured to take advantage of this. 
* Loads have 2 cycles of latency, but the processor does not stall these automatically. Accessing a load destination register within two instructions will not return the correct value.

Each core has a four stage pipeline:
* **Instruction fetch** Issues the address of the next instruction to local memory. Local memory is dual ported, and the instruction fetch stage has its own read port.  Local memory has one cycle of latency, so the instruction is available in the next stage.
* **Instruction decode** Issues register addresses to the register file and decodes the immediate operand.  The register file has one cycle of latency, so the values are available in the next stage.
* **Execute** Bypasses register results from later stages of pipeline. Detects branches. Performs arithmetic. Issues read/write requests to data memory (which can either be local or shared memory).  Reads from memory have one cycle of latency and are available in the next stage.
* **Writeback** Selects between arithmetic or memory result, depending on instruction type. Signals writeback to register file.

There is a global stall signal which disables clocks to the flops between each stage when asserted.  The pipeline asserts the stall signal when it is attempting to access to shared memory (read or write) and the shared_ready signal is not asserted.

## Instruction Formats

<table>
 <tr><td><td>15<td>14<td>13<td>12<td>11<td>10<td>9<td>8<td>7<td>6<td>5<td>4<td>3<td>2<td>1<td>0
 <tr><td>Arithmetic<td>0<td>0<td>0<td colspan=4><center>operation</center><td colspan=3><center>opb</center><td colspan=3><center>opa</center><td colspan=3><center>dest</center>
 <tr><td>Load<td>0<td>0<td>1<td colspan=7><center>offset</center><td colspan=3><center>ptr</center><td colspan=3><center>dest</center>
 <tr><td>Store<td>0<td>1<td>0<td colspan=4><center>offset h</center><td colspan=3><center>src</center><td colspan=3><center>ptr</center><td colspan=3><center>offset l</center>
 <tr><td>Addi<td>0<td>1<td>1<td colspan=7><center>immediate</center><td colspan=3><center>opa</center><td colspan=3><center>dest</center>
 <tr><td>Lui<td>1<td>0<td>0<td colspan=10><center>immediate</center><td colspan=3><center>dest</center>
 <tr><td>Conditional branch<td>1<td>0<td>1<td colspan=4><center>cond</center><td colspan=10><center>offset</center>
 <tr><td>Unconditional branch<td>1<td>1<td>0<td><center>link</center><td colspan=12><center>offset</center>
 <tr><td>Jump to reg<td>1<td>1<td>1<td>link<td colspan=3><center><i>unused</i></center><td colspan=3><center>target</center><td colspan=6><i><center>unused</center></i>
</table>

## Instructions

<table>
 <tr><th>Name<th>Params<th>Instruction Format<th>Flags Affected<th>operation/cond/<th>Description
 <tr><td>and<td>dest, opa, opb<td>Arithmetic<td>NZ<td>0<td>Bitwise logical and
 <tr><td>or<td>dest, opa, opb<td>Arithmetic<td>NZ<td>1<td>Bitwise logical or
 <tr><td>shl<td>dest, opa<td>Arithmetic<td>CNZ<td>2<td>Logical shift left one position
 <tr><td>shr<td>dest, opa<td>Arithmetic<td>CNZ<td>3<td>Logical shift right one position
 <tr><td>add<td>dest, opa, opb<td>Arithmetic<td>CNZO<td>4<td>Add without carry
 <tr><td>sub<td>dest, opa, opb<td>Arithmetic<td>CNZO<td>5<td>Subtract without carry
 <tr><td>xor<td>dest, opa, opb<td>Arithmetic<td>NZ<td>6<td>Bitwise logical exclusive or
 <tr><td>not<td>dest, opa<td>Arithmetic<td>NZ<td>7<td>Bitwise logical not
 <tr><td>rol<td>dest, opa<td>Arithmetic<td>NZ<td>10<td>Rotate left (carry bit loaded into LSB)
 <tr><td>ror<td>dest, opa<td>Arithmetic<td>NZ<td>11<td>Rotate right (carry bit loaded into MSB)
 <tr><td>adc<td>dest, opa, opb<td>Arithmetic<td>CNZO<td>12<td>Add with carry in
 <tr><td>sbc<td>dest, opa, opb<td>Arithmetic<td>CNZO<td>13<td>Subtract with carry[borrow] in
 <tr><td>load<td>dest, [offset](ptr)<td>Load<td><td><td>Load word
 <tr><td>store<td>src, [offset](ptr)<td>Store<td><td><td>Store word
 <tr><td>addi<td>dest, opa, immediate<td>Addi<td>NZ<sup>1</sup><td><td>Add signed immediate value -31 to 31
 <tr><td>lui<td>dest, immediate<td>Lui<td><td><td>Load upper immediate. Value is loaded into top 10 bits of dest.  Low 6 bits are cleared.
 <tr><td>jump<td>label<td>Unconditional branch<td><td>link=0<td>Jump to label
 <tr><td>call<td>label<td>Unconditional branch<td><td>link=1<td>Call to label (return address saved in r7)
 <tr><td>jumpr<td>reg<td>Jump to reg<td><td>link=0<td>Jump to address in register
 <tr><td>callr<td>reg<td>Jump to reg<td><td>link=1<td>Call to address in register (return address saved in r7)
 <tr><td>bcc<td>label<td>Cond branch<td><td>6<td>Branch if carry flag clear
 <tr><td>bcs<td>label<td>Cond branch<td><td>2<td>Branch if carry flag set
 <tr><td>bzc<td>label<td>Cond branch<td><td>4<td>Branch if zero flag clear
 <tr><td>bzs<td>label<td>Cond branch<td><td>0<td>Branch if zero flag set
 <tr><td>bnc<td>label<td>Cond branch<td><td>5<td>Branch if negative flag clear
 <tr><td>bns<td>label<td>Cond branch<td><td>1<td>Branch if negative flag set
 <tr><td>boc<td>label<td>Cond branch<td><td>7<td>Branch if overflow flag clear
 <tr><td>bos<td>label<td>Cond branch<td><td>3<td>Branch if overflow flag set
</table>

1. This instruction should also update C and O flags, but that currently is not hooked up.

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
+------------------+  FC00
| Device Registers |
+------------------+  FFFF
</pre>

The processor uses a Harvard architecture, with separate buses for instructions and data. The address spaces are mostly the same, except the instruction bus cannot access global memory or device registers.

When the cores come out of reset, each one starts executing code at address 0 in their local address space.  A small ROM bootloader at that location copies the main program from global memory into local memory and then executes it. This is necessary since the cores cannot execute directly from global memory.

## Hardware Mutexes

Hardware mutexes are located at addresses 0xfffd and 0xfffe. Writing a one to a hardware mutex location attempts to acquire it and writing a zero releases it if it is held by the owning core.  A core may read the location to determine if it has acquired the mutex: it returns one if so, zero if not. For example:

```asm
            ldi r0, -2        # semaphore address (0xfffd)
            ldi r1, 1         # Value to store
spinlock:   store r1, (r0)    # Try to acquire semaphore
            load r3, (r0)     # Did we get it?
            nop               # Delay to wait for load result
            nop
            and r3, r3, r3    # Set condition code based on value
            bzs spinlock      # If the result was zero (no success), busy wait
```
