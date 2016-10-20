# SMac Documentation

## Purpose and Intent
The SMac library intends to provide an abstraction layer atop the CC13xx series RF transceiver, built within the TI-RTOS ecosystem and built atop the RF_* driver that ships with TI-RTOS for CC13xx.

SMac is best described as a Data Link layer in the OSI model, providing the concept of contiguous communications links between wireless nodes who may talk back and forth.  Multiple protocols are supported using a 16-bit protocol identifier, and frames may not exceed 240 bytes total.

Multiple frames intended for the same destination address are coalesced as best as possible during transmissions.  Submitting frames for transmit is a different operation from initiating actual transmission; this supports the frame coalescing logic described previously.

The SMac driver task will inform client tasks of the transmission status of each frame using a signal semaphore that may be optionally provided by the client task during its request.  This supports the multitasking nature of the SMac driver.

Received packets may be assigned callback functions based upon the 16-bit program identifier for each frame, but a "catch-all" callback may be registered as well.  Processing received packets only occurs within the context of callback functions executed from within the SMac main driver's RTOS task context.

The 16-bit program identifier can support the concept of running diverse network topologies atop the same RF link.  The SMac driver offers Carrier Sense-before-Transmit (CSMA/CA) logic along with RTOS queue, semaphore, callback facilities to simplify the development of complex network stacks.

SMac is intended to be imported within a Code Composer Studio or similar project, and it depends on TI's SmartRF Studio for the "smartrf_settings.c" and "smartrf_settings.h" - thus detailed RF settings must be configured using SmartRF Studio and imported into the project first.  While the SMac driver does support modifying RF center frequency and transmit power, Frequency Hopping Spread Spectrum (FHSS) is not automatically supported.  A cleverly written client task may implement a form of FHSS by periodically changing the center frequency but it must also deal with fallout from potential dropped transmissions.  Direct Sequence Spread Spectrum (DSSS) is supported with any SmartRF Studio configuration that uses it (e.g. Long Range Mode, aka LRM, which typically runs at very low bitrates; I have tested a "wideband LRM" high speed DSSS mode before which worked fine too; this wideband LRM is not publically available via SmartRF studio and was shared with me by a TI employee in private).

## Protocol frame synopsis
![SMac Packet Format](http://spirilis.net/junk/cc1310/smac_pktfmt_diagram.png)

### Initialization functions
