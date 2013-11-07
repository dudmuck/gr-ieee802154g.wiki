[[mrfsk_source.png]]

This block generates packed bytes conforming to IEEE-802.15.4g MR-FSK, intended to drive a digital modulator block.

Output bit rate is defined as: `bitrate = sample_rate / samples_per_symbol`
***
### Num_iterations:
Count of packets to send
### Preamble_size:
Length of preamble in octets
### Fec_en:
Specifies if packet is uncoded or NRNSC encoded.  Encoding applies to PHR+PSDU, a SFD=0x6f4e. Uncoded SFD=0x90fd.
### Dw:
Specifies if PN9 data whitening is applied to PSDU  (PSDU is all that is after PHR)
### Crc16:
Selects CRC32 or CRC16 calculation applied to end of PSDU (MFR).
### Payload_type:
Some PHY tests require different types of payload.
### Psdu_len:
Size of payload.  Maximum is 2047 octets.
### Delay_bytes:
This is inter-packet delay, the time between packets.  Care must be taken not to overwhelm the receiving side with packets too fast.