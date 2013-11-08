# IEEE 802.15.4g MR-FSK for GNU-RADIO

Allows you to use GNU-RADIO to transmit and receive 802.15.4g MR-[FSK](http://en.wikipedia.org/wiki/Gaussian_frequency-shift_keying) packets.

Primary purpose is for pretest of PHY conformance or PHY interoperability, or packet error diagnostics, experimentation.  
***
These modules are used in [GNU Radio Companion](http://gnuradio.org/redmine/projects/gnuradio/wiki/GNURadioCompanion).
See some [example](https://github.com/dudmuck/gr-ieee802154g/tree/master/examples) GRC files.
## Included Modules:
### [[MR-FSK source]]
generates packets
### [PA Ramp](wiki/PARAMP)
enables transmitter during packet
### [2-(G)FSK preamble detector](wiki/Preamble-detector)
required for demodulation of FSK packets
### [MR-FSK packet sink](wiki/mrfsk_pkt_sink)
decode packets, show output on `stdout`
***
## Bit rates:
bit rate is locked to sample rate and samples_per_symbol, see [table](wiki/bitrates)
***
## Available Hardware:
See [here](http://www.taylorkillian.com/2013/08/sdr-showdown-hackrf-vs-bladerf-vs-usrp.html) for a comparison of choices.

Also for hobby use [RTL-SDR](http://sdr.osmocom.org/trac/wiki/rtl-sdr), receive only.
***
[[cc1200_50kbps.png|frame|alt=reception of CC1200]]
