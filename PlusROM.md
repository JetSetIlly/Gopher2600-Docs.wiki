The Atari2600 [PlusCart+](http://pluscart.firmaplus.de/pico/) is a third-party
peripheral that gives the Atari2600 internet connectivity. Game ROMs with PlusCart+ functionality are called `PlusROM`.  

Gopher2600 will automatically determine when a PlusROM is loaded.

![plusrom cartridges ask for a username](https://github.com/JetSetIlly/Gopher2600-Docs/blob/master/wiki_screenshots/plusrom_first_installation.png)

The very first time you load a PlusROM cartridge you will be asked for a
username. This username along with the automatically generated ID, will be used
to identify you on the PlusROM server (different ROMs can have different
servers.)

PlusROM can be [[rewound|Rewinding]] but cannot be rewound
backwards past a network event _boundary_. This to prevent the re-transmission of
already sent network data.

