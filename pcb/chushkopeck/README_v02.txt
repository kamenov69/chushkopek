Hamamatsu shield -- correction v0.2

The previous v0.1 document contained symbol blocks and network labels only. It was not a readable connected circuit schematic.

v0.2 provides an EDITABLE KiCad schematic for the FOUR ADS1115 input channels and TLV431 common clamp, with actual visible wire segments, 8.2k input series resistors, 100n input filters, configurable DNP divider and pullup resistors, and clamp diodes.

IMPORTANT: This is a PARTIAL engineering draft, not a verified design. The clamp voltages and diode types must be checked, and the connection to the ADC may affect other channels during overload. TLV431 feedback and startup require review. The full +/-12V converter circuits and Uno/Nucleo headers are NOT in v0.2 yet. Do NOT fabricate from the current files.

Some distant connections use KiCad net labels; this is standard schematic practice. Connections within each input channel are drawn as wires.
