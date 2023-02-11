## Preparing ARM Enabled Projects for the Gopher2600 Debugger

In order to debug ARM enabled Atari 2600 ROMs most effectively, the ARM code must be compiled with DWARF debugging enabled.

This page explains the how to prepare your project for effective debugging. It is assumed that you have a project that produces a working ROM file already. It also assumes that you are using the GCC compiler. Other compilers should work so long as they produce standard DWARF data (version 2 or version 4).

#### ELF Projects

ELF projects have the most straightforward structure of all ARM enabled Atari 2600 ROMs. As such, they are the easiest to prepare for the debugger.

For example, to build a project, `mygame`, the following command line will suffice:

`arm-none-eabi-gcc -r -mlong-calls -fno-exceptions -march=armv7-m *.c -omygame.bin -O2 -Wall -g3 -gdwarf -gstrict-dwarf`

The key arguments on this command line are `-g3 -gdwarf -gstrict-dwarf` and so whatever other arguments your project requires, these three should always be present.

The binary that has been created by the compiler can be loaded directly into Gopher2600 either to play or to debug. The same binary can will also run on a PlusCart or UnoCart, but for distribution purposes you should strip the debugging data.

`arm-none-eabi-strip mygame.bin -d -R.comment -R.ARM-attributes`

#### CDFJ Projects (including CDF and CDFJ+)

Preparation of CDFJ projects requires an additional step, but the principles are the same as for ELF ROMs. The key arguments that you must give to your compiler are the same as for ELF projects: 

`-g3 -gdwarf -gstrict-dwarf`

For example, using Spiceware's "Collect3" project as a reference the, "C Compiler flags" section of the `Makefile` should be changed to:

	OPTIMIZATION = -Os 
	CFLAGS = -mcpu=arm7tdmi -march=armv4t -mthumb # -mthumb-interwork
	CFLAGS += -g3 -gdwarf -gstrict-dwarf
	CFLAGS += -Wall -ffunction-sections # -save-temps #-mlong-calls 
	CFLAGS += $(OPTIMIZATION) $(INCLUDES)
	CFLAGS += -Wl,--build-id=none
	
(The only change here is the addition of the third line)

In the case of the "Collect3" project, this change causes the _intermediate_ ELF file to be built with debugging symbols. This ELF file is already built by the example project and is already stripped before embedding in the Atari 2600 ROM file.

#### DPC+ Projects

DPC+ projects are very similar to CDFJ projects. Again, the key arguments required by the compiler are:

`-g3 -gdwarf -gstrict-dwarf`

Using Spiceware's "Collect2" project as a reference, the "C Compiler flags" section of the `Makefile` should be changed to:

	OPTIMIZATION = -Os 
	CFLAGS = -mcpu=arm7tdmi -march=armv4t -mthumb # -mthumb-interwork
	CFLAGS += -g3 -gdwarf -gstrict-dwarf
	CFLAGS += -Wall -ffunction-sections -save-temps -g -Wa,-a,-ad,-alhms=$(<:%.c=$(BIN)/%.lst) # -mlong-calls -save-temps 
	CFLAGS += $(OPTIMIZATION) $(INCLUDES)
	
As in the case of CDFJ project, the _intermediate_ ELF file is produced with debugging symbols and is stripped before embedding in the Atari 2600 ROM file

#### ACE Projects

ACE projects are very specialised projects and to a certain extent have been superseded by the more flexible ELF project type. None-the-less, ACE projects can also be built and debugged with DWARF data using the same principles as the project types described above. That is, invoke the C compiler with the `-g3 -gdwarf -gstrict-dwarf` arguments.

#### Loading into Gopher2600

Once your project has been prepared for the production of DWARF debugging data, the Atari 2600 ROM file can be loaded into Gopher2600 as normal. 

In the case of ELF _projects_, so long as you have not stripped the binary, the debugging data will be automatically loaded.

In the case of CDFJ and DPC+ projects, the debugging data is held in the intermediary ELF file. If your project is structured like Spiceware's example "Collect" projects, then Gopher2600 will find this ELF file and load the debugging data automatically 

In fact, Gopher2600 will look in a few places for the debugging data, so you project doesn't have to be structured exactly like the "Collect" projects.

* The intermediary ELF file must be named either:
	* `armcode.elf`
	* `custom2.elf`
	* `main.elf`
* The file must be located either:
	* In the same directory as the ROM file
	* Or in a sub-directory named:
		* `main`
		* `main/bin` (or `main\bin` for Windows users)
		* `custom/bin` (`custom\bin` for Windows users)
		* `arm`
	
In exceptional cases, you can specify the ELF file on the command line with the `-elf` argument.

`gopher2600 debug -elf myCDFJproject.elf myCDFJfinalgame.bin`

#### A Note About Paths

DWARF data does not embed the source code of your project in either the final or intermediary ELF file. It does however contain the _location_ information (or _path_ information) for the source code.

This means that if you move a project's location, either to another place on your computer or if you download an example project, it should be completely recompiled in order for the debugging data to be as fresh as possible.
