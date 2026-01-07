An IMP will send some statistics data to host 005 every 10 seconds.  There are two types: snapshot and cumulative.  The code to send the messages are under SNAP and SEST, respectively.  They are only sent if SNON and SON are non-zero, respectively.

SNAP sends a type code 5, a local time, and then "COUNTL" (20) items which are queue lengths.  Finally, for each of the 64 IMPs, the "route use table" and "route send table".  Total 150 words.

SEST sends a type code 2, a network-wide time, and then "NST" (237 decimal) items from the area starting with STTB.  Total 239 words.

Another type of message is the trouble report.  TRBL sends type code 301 (octal).  The rest is similar to https://walden-family.com/impcode/bbn-tir-90-ncc-software.pdf#page=25, which is a newer version with type code 304.

Finally, there's the throughput message.  It is also sent from TRBL, with type code 302.  Again the NCC software document has a newer version 305.