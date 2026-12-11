an02022 change log
==================

1.2.0
-----

  * FIXED:     Described the reference clock and corrected the diagram (#9, #10)
  * FIXED:     Corrected the Secondary PLL enable polarity (#13, #14)
  * FIXED:     The hex values to set the Secondary PLL
  * FIXED:     XN oscillator frequency set to 24 MHz to match XK-EVK-XU316 (#21)
  * FIXED:     Secondary PLL examples now use VCO frequencies within the
    specified range (#19)
  * FIXED:     Removed the lower-jitter example that did not produce 24.576 MHz
    (#25)
  * FIXED:     Aligned the 12 MHz oscillator example's PLL settings with a 500
    MHz output (#27)
  * FIXED:     Corrected the application clock divider to divide by four (#28)
  * FIXED:     Corrected the heading of the 250 MHz tile clock example (#29)
  * FIXED:     Cleared the full feedback field in the system PLL bypass example,
    stopped forcing JTAG boot, and masked saved control bits (#20, #22)
  * FIXED:     Encoded fractional PLL divider counts as count minus one (#24)
  * CHANGED:   Clarified the clock divider prerequisites and explained that the
    example snippets are intended to run independently (#23, #26)
  * FIXED:     Corrected the REFDIV reset value and boot reference clocks (#32)

1.1.0
-----

  * ADDED:     Clarification of Secondary PLL differences
  * ADDED:     Missing constraints regarding PLL configuration
  * ADDED:     Clarification on F, R, OD values vs register values
  * ADDED:     Further emphasis on valid range for on F, R, OD values
  * ADDED:     Section with guidance on keeping PLL output jitter low
  * CHANGED:   Various minor documentation improvements
  * FIXED:     PLL adaption period corrected from 50 to 500 input clocks
  * FIXED:     Updated diagram in Fig 1 to represent a valid configuration

1.0.0
-----

  * Initial public release

