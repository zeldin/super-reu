super-reu quirk compatibility
=============================

The MOS 8726 REC has a few quirks which super-reu tries to offer a better
alternative to.  However, the option of emulating the quirks of 8726 is
available through Verilog parameters.

Shadow registers
----------------

The 8726 REC implements the AUTOLOAD function by keeping two sets of
the registers C64 Base Address (16 bits), Expansion RAM address (16 bits),
Expansion RAM bank (3 bits), and Transfer length (16 bits); one current
set and one shadow set.  Writing to `$DF02`-`$DF08` updates both the current
and shadow set, while reading `$DF02`-`$DF08` yields the values from the
current set.  Transfers use and update the current set.  If AUTOLOAD is
set, the contents of the shadow set is copied to the current set when
the transfer ends.

The following is the actual quirk: When writing a byte to a 16-bit
register, the 8726 REC first updates the corresponding byte in the
shadow register, and then copies the entire 16 bits from the shadow
register to the current register.  This means that the value read (and
used by transfers) from the byte that was _not_ written seemingly
changes on its own.

super-reu instead does the opposite: First the 16 bits of the current
register are copied to the shadow register, and then the byte written
is replaced in both current and shadow.  This makes the byte not written
keep its current value.  Also, the Expansion RAM address and Expansion
RAM bank are treated as a single shadow register; modifying the Expansion
RAM bank will set the shadow Expansion RAM address to the current value.

To get the 8726 REC shadow register behaviour, set the Verilog parameter
`QUIRK_SHADOW_REGS` to 1.

EoB flag in verify mode
-----------------------

The 8726 REC sets the End of Block flag during a verify transfer if
the blocks compare equal, or if the first differing byte is either
the last or next-to-last byte, but _not_ if both the last and
next-to-last bytes differ.

super-reu adopts a more sane logic of setting EoB if the blocks
compare equal or the first differing byte is the last byte, i.e.
whenever there is nothing left of the block to compare.

To get the 8726 REC EoB flag behaviour, set the Verilog parameter
`QUIRK_VERIFY_EOB` to 1.

Interrupt enable
----------------

In the 8726 REC, disabling the Interrupt enable bit makes the
Interrupt pending status always read as 0.

In super-reu, Interrupt pending is controlled only by the EoB and
Verify error masks.  Interrupt enable instead controls whether
a pending interrupt will assert IRQ or not.  This behaviour matches
that of $D01A/$D019, and allows for a polling interrupt handling
flow.  The behaviour of the IRQ line itself is identical to that in
8726 REC.

To get the 8726 REC behaviour of reading the Interrupt pending bit
while Interrupt enable is 0, set the Verilog parameter `QUIRK_IRQ_ENABLE`
to 1.
