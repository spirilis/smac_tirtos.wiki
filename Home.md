# SMac Documentation

## Purpose and Intent
The SMac library intends to provide an abstraction layer atop the CC13xx series RF transceiver, built within the TI-RTOS ecosystem and built atop the RF_* driver that ships with TI-RTOS for CC13xx.

SMac is best described as a Data Link layer in the OSI model, providing the concept of contiguous communications links between wireless nodes who may talk back and forth.  Multiple protocols are supported using a 16-bit protocol identifier, and packets may not exceed 240 bytes total including header overhead.

Multiple frames intended for the same destination address are coalesced as best as possible during transmissions.  Submitting frames for transmit is a different operation from initiating actual transmission; this supports the frame coalescing logic described previously.

The SMac driver task will inform client tasks of the transmission status of each frame using a signal semaphore that may be optionally provided by the client task during its request.  This supports the multitasking nature of the SMac driver.

Received packets may trigger registered callback functions based upon the 16-bit program identifier for each frame, but a "catch-all" callback may be registered as well.  Processing received packets only occurs within the context of callback functions executed from within the SMac main driver's RTOS task context.

The 16-bit program identifier can support the concept of running diverse network topologies atop the same RF link.  The SMac driver offers Carrier Sense-before-Transmit (CSMA/CA) logic along with RTOS queue, semaphore, callback facilities to simplify the development of complex network stacks.

Automatic acknowledgement of received packets is not natively supported by SMac; however the RX-after-TX feature supports client applications which would like to implement such a feature.

SMac is intended to be imported within a Code Composer Studio project (or alternate IDE of choice), and it depends on TI's SmartRF Studio for the "smartrf_settings.c" and "smartrf_settings.h" - thus detailed RF settings must be configured using SmartRF Studio and imported into the project first.  This makes SMac agnostic to various RF options available through SmartRF studio (alternate syncword, speed, encoding, whitening, etc.)  While the SMac driver does support modifying RF center frequency and transmit power, Frequency Hopping Spread Spectrum (FHSS) is not automatically supported.  A cleverly written client task may implement a form of FHSS by periodically changing the center frequency (which is currently expensive as it requires closing the driver & re-opening it) but it must also deal with fallout from potential dropped transmissions.  Direct Sequence Spread Spectrum (DSSS) is supported with any SmartRF Studio configuration that uses it (e.g. Long Range Mode, aka LRM, which typically runs at very low bitrates; I have tested a "wideband LRM" high speed DSSS mode before which worked fine too; this wideband LRM is not publically available via SmartRF studio and was shared with me by a TI employee in private).  This is not too surprising as DSSS is handled internally by the RF engine's DSP, and the radio looks like a normal link to the SMac driver.

## Protocol frame synopsis
![SMac Packet Format](http://spirilis.net/junk/cc1310/smac_pktfmt_diagram2.png)

Addressing in SMac is 32-bits; since the CC13xx chips include a ROM-burned IEEE 802.15.4-compatible 64-bit address, the lower 32-bits of this IEEE address is used as the source address for all outbound traffic.  This ensures a unique address for every CC13xx chip encountered.  The RX engine supports receiving packets destined for the unit's native address (lower 32-bits of the IEEE), and additionally 1 alternate address is supported (e.g. for base stations or active/passive failover nodes).

32-bit addresses and 16-bit program IDs are encoded in Little-Endian format.  As the RF engine's address match feature is used, this puts the most variable (least significant) bits at the head of the packet, improving the probability of Address Match rejecting packets not destined to us (and minimizing the main CPU's utilization from undesired execution of SMac's internal RF RX callback function).

### Initialization functions
* `SMac_init()` - Run this within main() or at the very beginning of your main RTOS task, it initializes multiple data structures.

* `Bool SMac_open(UInt32, Int8)` - Initialize the driver and start the SMac main driver RTOS task.  Arg#1 (UInt32) is the RF center frequency, Arg#2 (Int8) is the TX power; supported values include -10, 0 thru 10, 12, 14; please note 14 is only supported when "**CCFG_FORCE_VDDR_HH=1**" is #define'd as a global symbol in the project, and 12 is only supported when "**CCFG_FORCE_VDDR_HH=0**" is defined.
SMac_open will return false if the SMac driver RTOS task does not respond after 2 seconds.

* `SMac_close()` - Stop the SMac RTOS main driver task, shut down the RF driver.  Returns false if the SMac driver RTOS task does not terminate after 2 seconds.

* `Task_Mode SMac_runState()` - Returns the TI-RTOS Task_Mode of the SMac main driver RTOS task.

* `Bool SMac_registerRx(UInt16, SMac_RxCallback)` - Register a callback function (Arg#2) to fire from the RTOS driver main task whenever a frame bearing the specified 16-bit program ID (Arg#1) is received.  Bool return value indicates whether registration was successful (usually false only if the driver has run out of available callback slots).  Only one callback may be registered for a particular program ID, so this function might replace a previous callback entry if a previous registration was performed with this same program ID.
> typedef void(*SMac_RxCallback)(UInt32 srcAddr, UInt16 programID, UInt8 payloadLen, Void *payload);  // Packet callback function type

Note: The payload is not automatically assumed to bear a null termination character ('\0') after its buffer.  The callback is expected to honor the "payloadLen" variable when accessing the payload contents.

* `Bool SMac_deregisterRx(UInt16)` - Deregister any callbacks registered to the specified program ID.  Returns true if one was found, false if not.

* `Bool SMac_registerAllRx(SMac_RxCallback)` - Register the "catch-all" callback function.  See SMac_registerRx() above for details on the function prototype for SMac_RxCallback.

* `Bool SMac_deregisterAllRx()` - Deregister the "catch-all" callback function.

### Radio configuration functions
* `UInt32 SMac_getIeeeAddress()` - Obtains the lower 32-bits of the chip's IEEE 802.15.4 address.  This is always used as our Source address for outgoing frames and we always listen on this address when RX mode is active.

* `SMac_setAdditionalRxAddress(UInt32)` - Configure our "alternate" RX address.  Base stations will use this.  Setting this to 0 disables it (so we only listen on the IEEE address).

* `UInt32 SMac_getAdditionalRxAddress()` - If we have a secondary RX address set, return it, else return 0 if we don't have one set.

### Radio operation functions
* `Bool SMac_enableRx(UInt32)` - Activate RX mode, optionally running for only Arg#1 milliseconds; if Arg#1 is 0, RX runs indefinitely.  The RF engine supports timed commands and so the optional timeout is handled natively by the RF engine's Cortex-M0 coprocessor.  Returns false if the SMac driver task is holding the RX parameter structure hostage for 50 milliseconds (possible sign of a driver crash).

* `Bool SMac_disableRx()` - Cancel any currently running RX commands.  This turns off the radio's frequency synthesizer and reduces power consumption.  Returns false if RX parameter structure semaphore pends for 50ms.

* `Bool SMac_setRxAfterTx(UInt32)` - Configure the driver to enable RX mode after TX for up to Arg#1 milliseconds.  This feature is disabled if Arg#1 is 0.  Returns false if RX parameter structure semaphore pends for 50ms.

* `Bool SMac_isRxOverflow()` - Check a semaphore which indicates whether the RX buffers have overflowed since the last time this was called.  This does not block.

* `UInt SMac_getRxQueueFree()` - Check how many RX queue slots are left at the moment.  For debugging.  This does not block.

* `SMac_requestTx()` - Request the driver main task transmit & flush out any pending TX data.  After all TX data has been flushed, if SMac_setRxAfterTx has previously configured a non-0 value, the transceiver enters RX mode for a short time.

* `Bool SMac_submitTx(Semaphore_Handle, UInt32, UInt16, UInt8, Void *)` - One of the most important functions; Arg#1 can be NULL but if not, it's expected to be a handle to a Semaphore which is posted once this frame has been transmitted.
Arg#2 is the destination 32-bit address.  Arg#3 is the program ID for this frame, Arg#4 is the payload length, and Arg#5 is a pointer to the payload.
This function will return false if there are no available TX Queue slots (typically means SMac_requestTx() needs to be run) or if one of the parameters is invalid.  This does not block.

Note: SMac_submitTx may be run inside an RX callback function.  If there are no available TX Queue slots, it will return false right away.

* `Bool SMac_pendTxQueue(UInt32)` - Pause a task until either Arg#1 milliseconds have passed (returns false), or the driver's TX Queue becomes empty (returns true).

## Missing features
* No provision for showing how many TX queue slots are left
* No way of determining whether a transfer failed due to CSMA/CA timeout
* Invalid RX frames are silently discarded, no available counters for client tasks to view
* No way to change frequency or TX power "on the fly" without closing down & re-initializing the whole SMac subsystem
