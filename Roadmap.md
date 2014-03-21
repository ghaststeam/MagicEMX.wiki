While I've been very busy (family, problems, stress, etc.) and having trouble coding nearly anything, I've been struggling to finish the decryption service (for problems in the firmware and games) but still trying. I decided to create a roadmap to outline some short term goals for PS4EMX, and they are as follows: 

- Implement memory and memory map and assign random HLE'd address spaces above "extended memory area" for the emulation of 7870 and other hardware devices.

- Enable the MediaCon's boot sequence from flashed BIOS segments. More here: http://www.psdevwiki.com/ps4/Bootprocess

- Modify existing Boch's emulator code to create a sort of "semi-virtual machine", extended for 8-cores.

- Implement an on-the-fly OpenCL shader parser that can translate shader code to native OpenGL routines, and implement stream processing.




