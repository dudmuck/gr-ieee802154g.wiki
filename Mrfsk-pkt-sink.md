The MR-FSK packet decoder block doesn't have any parameters because all options are obtained from the SFD (start of frame) received and information in PHR (PHY header).

Packets are printed on `stdout` from `python/mrfsk_pkt_sink.py`

Packet decoding (ie MAC layer) could be done in C++ framer sink, or from python.