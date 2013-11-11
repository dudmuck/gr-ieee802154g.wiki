For gnuradio-companion, in [examples](https://github.com/dudmuck/gr-ieee802154g/tree/master/examples) subdirectory.
### local_loopback:
This can be ran without any hardware, you only need your computer.
You can experience zero packet errors with the transmitter directly connected to demodulator, or add one of the channel models to find out what effect the impairments have on packet errors.
### mrfsk_TX:
[[tx.png]]

Acts as a signal/packet generator for testing other receivers. Frequency offset is shown using multiplier block driven by signal source. Some SDR hardware might show slight interfering signal when operated near the center frequency, due to zero-IF architecture of hardware.   This small interference has not had any effect on packet error rate. 
### mrfsk_rx:
[[rx.png]]

Acts as a signal/packet analyzer for testing other transmitters.  GRC file includes two GUI scope sinks, one at sample rate for viewing the signal directly, and the other operating at bit rate to observe correct operation of preamble detector.
***
in all examples the complex-to-mag block acts as an AM detector, providing a trigger for GUI scope sinks at begin or end of packet.