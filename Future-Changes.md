- Fix comparison mechanism for descriptive filenames

    - Currently uses a very inefficient search mechanism that grows like *n<sup>2</sup>*. This was done to save time in initial coding and since folders are currently capped at 255 items, it doesn't present much of an issue. It will if this parameter is changed, and should be fixed anyway. Better methods should be able to grow like *log n*.

- Allow for either more events per folder or have converter create more subfolders

    - Having folders capped at 255 items creates some probably unnecessary limits on how events can converted. Increasing this cap would involve storing 2 strings per increment in memory. Depending on what chip is being used, this could be a problem. A better way to fix this may be to change the python converter to create subfolders that split the `.i3` or `.p` files into chunks of 255. Adding this functionality would also involve updating the Arduino code to handle the change.

- Make user interface more user-friendly

    - The current user interface on the touchscreen uses very basic rectangles. The layout is also probably not the most efficient. Improving the design of the buttons and text placement are the first thing to fix. Beyond that, many hours of user testing will drastically improve the usability of the display by untrained users.

- Change NeoPixel display to use multiple strands in parallel for faster refresh rate

    - Currently the refresh rate is about 170ms per time bin. This is the biggest limitation of the display right now. This may be improved by splitting the NeoPixels into separate strands, but may still be limited by the microcontroller if it can only run one thread at a time. Teensys have the ability to to multi-thread, so they may be worth using instead. The Due was originally chosen for the amount of pins and memory it has available. This must be taken into account when choosing a replacement.

- Add a best fit line for events that have one

    - Find a good way to display a best fit line like the realtime display.

- Make code more modular using structs, etc.

    - Currently the Arduino code is built specifically for the Due and is all contained in one file. There is some room to reorganize the code to make it easier to work with using header files, structs, and other features of the C language.

- Finish adding ability to add files over serial connection

    - In order to not have to keep removing and replacing the SD card when adding new files, we set up separate `.ino` and `.py` files for sending data over the serial connection on the Due. We began to add this functionality to the primary `.ino` file, but have not set up the user interface to utilize it and have not tested adding a serial connection after the initial `setup()` method. This would be a nice, but unnecessary addition.

- Add ability to display events using data directly over serial connection

    - This would allow the display to be used as a 3D realtime display if connected to a computer with a script built for that. This would also open the system for more complex functionality.

- Try to make custom NeoPixel library (can drastically speed up display rate)
    
    - I had issues using the amount assembler code needed on the Due, but AVR chips may be better.
    
    - Zero bit is the only timing that matters.

- Complete voxel display converter

    - We began work on a script that could take in a 3D animation and map it to the display. This is far from complete and currently totally unnecessary, but would be a fun addition to the system.

- Port to IceCube SVN

    - We started this proect on GitHub because it was easier at the time, but this project should be moved to the IceCube SVN to be more easily accessed by the collaboration.

- Try to speed up touch event handling and have the code check for touch events more often (speeding up NeoPixel display will help with this also)

    - Because the NeoPixels take so long to update and the Due only has a single thread to work with, touch events don't register all the time. To get around this, we have the system set up so that the user can hold a button and the touch events will work well, but this is not intuitive and must be explained to new users. Making the touch events interrupts may be helpful, but will most likely have undesired side effects on the NeoPixel display.
