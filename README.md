# Sharp_ce140f_emul
A hardware module emulating the Sharp CE-140F disk drive, using an SD-Card and an STM32 Nucleo microcontroller

At the time (I'm talking about mid '80s early '90s), what I thought my Sharp-PC was missing the most was a convenient way to store and load programs. Entering a BASIC listing by hand has always been one of the most frustrating tasks, in the early days of home computing. Magnetic cassettes using a standard record player used to be the most common (and affordable!) storage medium, back then. Indeed, today a software-emulated cassette interface has been developed too - [PocketTools](http://pocket.free.fr/html/soft/pocket-tools_e.html), but using disks is something definitely different!

The Sharp CE-140F Disk Driver was a rare and expensive extension for the Sharp Pocket PCs, compatible with several models:

PC-1280, PC-1280(Jap), PC-1285, PC-1403, PC-1403H, PC-1425, PC-1425(Jap), PC-1460, PC-1460(Jap), PC-1470U, PC-1475, PC-1475(Jap), EL-5500III, PC-E500, PC-E500(Jap), PC-E500S, PC-E550, PC-E650, PC-U6000. As well as the PC-1360, PC-1360K, PC-1365 and PC-1365K after 1986 (see also: [pocket.free.fr](http://pocket.free.fr/html/sharp/ce-140f_e.html?fbclid=IwAR3U31Bk95W-eKc_V7EStOoxpfgk6qsZ3UOhHXM6cb7czv4wsmH_SPU4H-8)).

The interface presented here is an emulated hardware alternative to the real CE-140F, to get a fully functional disk file management on Sharp PCs, using an SD-card as a storage medium, so that one can manage files from a Sharp PC using a modern PC.

## The PCB board

After optimizing the project with this early prototype, based upon a Nucleo L053R8 controller board (that was one I had at hand, at the time):

<img src="https://user-images.githubusercontent.com/659557/180180992-6d9be30f-607c-4927-bcbf-eb3c7a3ea95e.jpg" width=100% height=100%>

an Indiegogo campaign ([Sharp_ce140f_emul on Indiegogo](https://www.indiegogo.com/projects/sharp-ce-140f-disk-drive-emulator/x/32084495#/)) has succesfully crowd-funded the manufacturing of the PCB board version. This PCB holds the Nucleo (here a more powerful L432KC), the SD card, and the interface circuitry:

![20230307_111529](https://user-images.githubusercontent.com/659557/232753380-9727eaa1-7254-4868-8ac6-99e3e37953b8.jpg)

Here's a demonstration video, using the LOAD and SAVE commands for example, performed with the PCB version of the emulator:
 
[LOAD or SAVE demo](https://www.youtube.com/watch?v=3_DliJE_47g&t=2s)

The complete KiCAD project is public ([KiCad v1 project](https://github.com/ffxx68/Sharp_ce140f_emul/tree/main/KiCad_v1)), while at the following link there's the PCB manufacturer's project, ready for production, in case you wish to order some directly:

[Sharp_ce140f_emul by AISLER](https://aisler.net/p/DIQRWUOC)
[Sharp_ce140f_emul by PCBWay](https://www.pcbway.com/project/shareproject/Sharp_CE_140F_Emulator_0e4ce820.html)

## Hardware interface

Interface schematics (find the complete KiCad project in the repo):

![image](https://user-images.githubusercontent.com/659557/213223743-f2838cbe-25bf-4762-9deb-3f7cca15b276.png)

Since the Sharp PC uses a CMOS 5v logic, while the Nucleo board is a 3.3v device, some level-shifting is required in between the two. Nucleo inputs are is 5v-tolerant, so the board inputs could easily accept the Sharp outputs without the need any converter, but the board 3.3v output isn't enough to drive the 5v input on the Sharp. The level converter I choose is one of this type: https://www.sparkfun.com/products/12009 (actually, one of its many clones).

Actually, if I had an Arduino ONE at hand when I first started developing this project, being a 5v board, the voltage level conversion wouldn't have been an issue at all. Migrating to Arduino involves a major reworking of the interface software, now, so it is left to any good-willing developer... 

Finding how to interface the Sharp with the Nucleo has been an interesting journey for me, anyway. I initially struggled a lot, before I got the Nucleo board properly receive the Device Code from the PC, which is the very first step of the communication handshake. At first, using the level converter on each data line and sharing the Nucleo pins for both input and output, the board always received a 0xFF, instead of the exepcted 0x41 (which is, an hardcoded "awake" value issued by the Sharp-PC to the CE140-F). After a number of trials and errors, I found out that the converter kept a constant high value on the Nucleo inputs, regardless of the Sharp setting a low. That was because of the normally high impedance of Sharp-PC outputs, I think.

Whatever, I decided to use different pins of the Nucleo board for the return lines (Nucleo-to-Sharp), removing the level converters for the opposite direction (Sharp-to-Nucleo). See schematics. I also soft-configured Nucleo internal pull-down on each input line (45K resistor, as per datasheet) and added a 10K in series, as in the schematics above, to achieve the 5-to-3.3v divide. Output and input stages are time-separated in the communication protocol, so during output, input pins on Nucleo are set to a PullNone (i.e. high impedance) mode. After these changes, I finally reached a stage where the 0x41 device code, as well as the follow-up command sequence, was correctly received by the board and was ready to be processed in software. That became mainly a software issue then, to understand how to decode and send data back. In this respect, I must mention the excellent job the author of the [Pockemul](https://pockemul.com/) all-software emulator, who first reverse-engineered the communication protocol, starting from a real CE140-F device, an who was so kind to share with me the result of his investigations.

About power, the Sharp and the Nucleo do not share the 5v power line, just gnd. This is to prevent the relatively low capacity internal coin cells to be drained by the Nucleo board. At present, the board is powered through its USB plug. I plan (in very long tem), to make the board battery powered, maybe rechargeable.

**Important Note** - With the Nucleo L432KC, by default the PA_5 (A4) and PA_6 (A5) pins can only be used as Input floating (ADC function). SB16 and SB18 solder bridges (0-ohm resistors, actually) must be removed, in order to use these pins as Digital output and have access to other functions (DigitalOut, SPI, PWM, etc...). Refer to the Nucleo user manual, for more details.

## Alternative hardware designs

An important issue has arised, while testing the finished board on different Sharp PC models (which I didn't hit, while using it on my own PC), having to do with the level converter used in my design. The description and a complete story of its analysis can be found at: [Issue #4](https://github.com/ffxx68/Sharp_ce140f_emul/issues/4).

A relatively easy [workaround](https://github.com/ffxx68/Sharp_ce140f_emul/issues/4#issuecomment-1560580153) was later found, using stronger Pull-up resistors, which seems to fix the problem in most of cases. Still, someone has designed and built alternative version of the board. Like, for example the one suggested by Yuuichi Akagawa:

[YuuichiAkagawa's board](https://github.com/ffxx68/Sharp_ce140f_emul/issues/4#issuecomment-1596058545)

![image](https://github.com/ffxx68/Sharp_ce140f_emul/assets/659557/dce6d306-3472-459d-8ccb-559d5e070487)

Here, he used integrated level converters (SN74LV1T34), in place of the discrete mosfet-based original solution.

Yet an alternative design was also proposed by Pokoyama Danna:

[Pokoyama Danna's board](https://github.com/ffxx68/Sharp_ce140f_emul/tree/main/Board_v1.5_PoyokomaDanna) (e-mail: [PoyokomaDanna](ac_sent@yahoo.co.jp))

![image](https://github.com/ffxx68/Sharp_ce140f_emul/assets/659557/f0aaea48-6eab-4ee4-bb78-c86369f2b7e5)

where a programmable device (Renesas SLG46826) was used instead. 

Yet, another interesting interface is that by Wayne Venables [Sharp Manager](https://github.com/codaris/SharpManager), where not only the CE-140F, 
but also the CE-126P cassette and printer interface is emulated, on Arduino plus a Windows counterpart program.

## Emulator software description

The commands implemented are those from the [CE140F Operation Manual](CE140F_OPERATION_MANUAL_EN_DE_FR-compressed.pdf),

| Command                                | Description                                                                                  |
|----------------------------------------|----------------------------------------------------------------------------------------------|
| `SAVE`                                 | ✅ Save a BASIC program in tokenized, binary format                                           |
| `SAVE ,A`                              | ✅ Save a BASIC program in plain ASCII format                                                 |
| `LOAD`                                 | ✅ Load a BASIC program to PC memory                                                          |
| `SAVE M`                               | ✅ Save a memory block to a file (Sharp undocumented; see also [mem_dump_files.md])                                                             |
| `LOAD M`                               | ✅ Load a memory block from a file (Sharp undocumented; see also [mem_dump_files.md])                                                          |
| `FILES`                                | ✅ List files, including wildcards (e.g. `FILES"X:C*.BAS"`), and navigation using ↑ ↓ SHIFT+↓ |
| `KILL`                                 | ✅ Delete a file                                                                              |
| `OPEN` / `CLOSE` / `PRINT#` / `INPUT#` | ✅ BASIC statements to handle data files                                                      |
| `DSKF`                                 | ✅ `DSKF 1` returns free Mbytes; `DSKF 2` returns a test dummy value of 65535                 |
| `CHAIN` / `MERGE`                      | ✅ Load and execute a program, with / without deleting the program in PC memory               |
| `EOF`                                  | ✅ BASIC statement to check for end-of-file                                                   |
| `NAME`                                 | ✅ Rename a file                                                                              |
| `SET`                                  | ✅ Set a password to a file                                                                   |
| `COPY`                                 | ✅ Copy a file to a different name (drive letters X:, Y: ignored)                             |
| `LFILES`                               | ✅ List files and attributes to serial printer                                                |
| `LOC` / `LOF`                          | ✅ BASIC statements to get the current position and length of a file                          |
| `INIT`                                 | ❌ Intentionally not implemented (disk formatting)                                            |

The emulator tries to reply as closely as possible (given the knowledge we have at present of the protocol) to the commands issues by the Sharp-PC, 
like an actual CE-140F would. Unfortunately, the official [CE-140F Service Manual](CE140F_Service_manual.pdf) doesn't go beyond the low-level hardware description, 
so some commands may still show some unexpected behaviour. 
Several tests, by different users too, have validated the most common use cases, though.

With respect to the communication protocol, I've tried to summarize here what we know so far:

[Protocol](https://github.com/ffxx68/Sharp_ce140f_emul/blob/main/protocol.md)

## Software installation

Pre-built binaries can be found in

[Releases](https://github.com/ffxx68/Sharp_ce140f_emul/releases)

at various stages in the software evolution, with version numbering suggesting the more recent one.

To install a binary, download the .bin file on your PC and drag the file to the device shown as a virtual disk drive, when plugged in to a PC USB port.
This applies to Windows OS. 

Under Linux, the ST-Link mounts the board as a USB mass storage, e.g. `/Volumes/NODE_L432KC`, `/Volumes/NOD_L432KC`, `/Volumes/NUCLEO*`.

## Software build

The [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) framework 
can be used to build and flash the code found in the `main` branch here, using the included IDE tools. 

Alternatively, a `[Makefile](Makefile)` is provided too, to build and flash from a command line, 
assuming `make` and the Arm GNU Toolchain are available (`arm-none-eabi`, included with the STM32CubeIDE installation).

*NOTE* - The original version of the project (now found in the `legacyMbed` branch) was developed using the Keil Studio Cloud online tools,
which has now reached its [end of life, since July 2026](https://forums.mbed.com/t/important-update-on-mbed-end-of-life/23644).

## Further Evolutions

As noted, version v1 of the board needs to be powered through the board USB plug. 
Making the emulator entirely portable, battery powered, is the most sensible next step that gets to my mind. 
To this aim, I have started a second revision of the board design, aimed mainly at:

- USB-rechargable battery power
- an enclosure-ready PCB form factor
- fixing Issue#4 (see above)

A DRAFT version of this v2 PCB is here: 

https://github.com/ffxx68/Sharp_ce140f_emul/tree/main/KiCad_v2

but it's very far from the making, yet. The `pcb_v2` branch aligns the firmware
and CubeMX pinout with the remapped U1-to-U2 channels: U1 A1-A8 map to U2
PA3, PA5, PB7, PB6, PB5, PA10, PA9, and PA8, respectively.

## Acknowledgements
Many have contributed to make this project what it is.
Among them:

- [Pockemul](https://pockemul.com/) emulator's author, who first reverse engineered the CE-140F protocol
- [Walter](http://www.cavefischer.at/spc/index.htm), who helped me on the hardware interface front
- [POCKET GAMES](https://github.com/phoen1s/SHARP_G-850V_PC-E650/tree/main/DRIVER%20CE-104F%20), 
for the tremendous work he's done to complete the command set, fixing bugs and optimizing the driver overall
- The contributors to the PCB crowdfunding campaign, on Indiegogo.
- The entire community of Sharp-PC enthusiasts.

Thank you all.
