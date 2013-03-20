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

Operation field
<table>
 <tr><td>and<td>0000<td>Bitwise logical and
 <tr><td>or<td>0001<td>Bitwise logical or
 <tr><td>shl<td>0010<td>Shift left one place
 <tr><td>shr<td>0011<td>Shift right once place
 <tr><td>add<td>0100<td>Add 
 <tr><td>sub<td>0101<td>Subtract
 <tr><td>xor<td>0110<td>Bitwise exclusive or
 <tr><td>not<td>0111<td>Logical negate
 <tr><td>rol<td>1010<td>Rotate left
 <tr><td>ror<td>1011<td>Rotate right
 <tr><td>adc<td>1100<td>Add with carry in
 <tr><td>sbc<td>1101<td>Subtract with borrow
</table>

Condition Flags
<table>
 <tr><td>zero<td>00
 <tr><td>negative<td>01
 <tr><td>carry<td>10
 <tr><td>overflow<td>11
</table>

## Overview

* There are 8 general purpose registers.
* Call instructions will save the return address in r7
* There are two branch delay slots (I think).  The next two instructions after a branch will execute. Fill will NOPs if that is undesired.
* Loads have two cycles of latency.  The result will not be available until that number of instructions later.  Use NOPs or unrelated instructions to avoid a RAW hazard.

## Memory map

<pre>
+------------------+
|  Local memory    |
+------------------+
|  Shared memory   |
+------------------+
|                  |
/                  /
|                  |
+------------------+
| Device Registers |
+------------------+
</pre>