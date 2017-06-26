- Fix comparison mechanism for descriptive filenames

    - Currently uses a very inefficient search mechanism that grows like `n<sup>2</sup>`. This was done to save time in initial coding and since folders are currently capped at 255 items, it doesn't present much of an issue. It will if this parameter is changed, and should be fixed anyway. Better methods should be able to grow like `log n`.

- Allow for either more events per folder or have converter create more subfolders

- Make user interface more user-friendly

- Change NeoPixel display to use multiple strands in parallel for faster refresh rate

- Add a best fit line for events that have one

- Make code more modular using structs, etc.

- Finish adding ability to add files over serial connection

- Add ability to display events using data directly over serial connection

- Try to make custom NeoPixel library (can drastically speed up display rate)
    
    - I had issues using the amount assembler code needed on the Due, but AVR chips may be better.
    
    - Zero bit is the only timing that matters.

- Complete voxel display converter

- Port to IceCube SVN

- Try to speed up touch event handling and have the code check for touch events more often (speeding up NeoPixel display will help with this also)
