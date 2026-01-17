Random Unstructured To-Do List.

Many of these are long term, vague ideas.

- [x] Test "long distance" IMP modem lines.
      Oscar had IMPs talk first on two separate computers on the same wifi network, and then through a VPN WebSocket thing.  They both worked, though the latter was slow.
- [x] Assemble IMP software version 3050 from 1973.
      The Perl assembler works fine.  Just ensure the line endings are LF, not CRLF.
- [ ] Assemble IMP software version 3147 from 1974.
- [ ] OCR, assemble, make emulator for IMP software from 1982.
- [x] Try the IMP software without the "modem five" patch.  Result: works fine, at least as long as there are less than five modems.
- [x] Fix bug in H316 emulator with regards to IMP host port 3, maybe also 4.
- [x] Build MIT-DMS, AI, ML with correct host numbers.  (Use historical CONFIG as is?)
      Also with correct TELNET banners.
      See https://github.com/PDP-10/its/issues/1323
- [ ] Implement the Dynamic Modeling FI hardware.  Optional, but "nice"; maybe allow building original DM config.
- [x] Allow outside IMPs to connect to the network.
- [x] Figure out how to make ITS reconnect/reset the IMP interface.
      Done from LOCK by typing NET.
- [ ] Figure out how to make ITS _really_ reset the IMP interface.
- [ ] Why is the ITS starting point time sensitive?
- [ ] Datacomputer emulator for making MIT-DMS SURVEY work.
- [ ] Reduce IMP processor load.
- [x] WAITS stop-gap: dial into ~~terminal lines~~ console via ncpd.
- [ ] Continue working on WAITS networking.
- [x] Decode data sent by IMPs to NCC (host 5).
- [ ] Try to get BBN-A and B online, i.e KA10 TENEX.  https://github.com/larsbrinkhoff/bbn-tenex
- [ ] Try to get TOPS-20AN online.
- [ ] Try to get SUMEX-AIM online, i.e. KI10 TENEX.
- [ ] Continue working on Network Unix.  A start was made here: https://github.com/NCommander/network-unix-v6
- [ ] Try to get ELF online.
- [ ] Poke the Multics people.
- [ ] Make a TIP emulator as per http://www.bitsavers.org/pdf/bbn/tip/ADA014398_Users_Guide_to_the_Terminal_IMP_Aug75.pdf
- [ ] Add more things to the 2026 scenarios.