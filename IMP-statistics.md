An IMP will send some statistics data to host 005 every 10 seconds.  There are two types: snapshot and cumulative.  The code to send the messages are under SNAP and SEST, respectively.

SNAP sends a type code 5, a local time, and then "COUNTL" (20) items which are queue lengths.  Finally, for each of the 64 IMPs, the "route use table" and "route send table".  Total 150 words.

SEST sends a type code 2, a network-wide time, and then "NST" (237 decimal) items from the area starting with STTB.  Total 239 words.