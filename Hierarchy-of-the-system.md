Unlike other firing systems (eg Cobra) ; this one has three different entities instead of two on the network.


The firing system is composed of three different entities : 
   * A **transmitter** connected to any PC
   * One or more **receivers** that are disposed far away, connected to the transmitter
   * One or more **firing modules** that are near (+-50m) and connected to one receiver

***

## Short description

   * The transmitter

It's connected to the PC and transmit data to the receiver(s) ; it's using 433MHz long-range radio modems that are able to transmit and receive data up to 2km. The transmitter has the address _0_ on the network.

   * The receiver

It's connected to the transmitter and to the firing module. It uses two different frequencies, 433MHz and 2.4GHz for the firing modules. It relays long-range data to short/middle-range data. The address of the receiver can be changed by a dip-switch on it.

   * The firing module

It's connected to the receiver on a 2.4GHz network. It's network id (to which receiver it communicates with) is selected via a dip-switch, it's address in the network of the receiver is selected by another dip-switch. The firing module has a RTC module in it which gives it the actual time.

***

## What libraries are used in what ?

### Firing Module

_Note: software has been restructured in module-parent-class branch_

Main library is FiringModule.h that implements
   * Radio.h -> library used to communicate with NRF24L01
   * Show.h -> library used to set, save and fire shows
   * Cues.h -> library used by Show.h and Tester.h to manage Cue timing
   * Tester.h -> handles single or multiple cue testing
   * Message.h -> protocol used for 2.4GHz
   * Errorcodes.h -> reference for error codes

_You can find further details by building the docs_

_More to come here, it's just a draft_
