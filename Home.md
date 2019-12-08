# Getting Started with _mkidcalculator_
Welcome to the _mkidcalculator_ wiki! In this wiki you will find documentation, code snippets, and tutorials to get you started working with the module. Only the basic uses of this module are covered here. Anything not seen in this wiki should be treated as experimental, and the uninformed user should consult the code directly to determine how it works. Detailed information about each function can be found in the Python doc strings.

This code is primarily intended to help organize MKID data. To understand how the code works, you must first understand how that organization is achieved. Once it's organized it becomes more natural to manipulate it in well defined ways.

There are five different abstract data types used in this code which are all related to each other.

![IO layout](https://github.com/zobristnicholas/mkidcalculator/blob/master/docs/io.png)

- The [**Sweep**](https://github.com/zobristnicholas/mkidcalculator/wiki/Sweep-Class) class holds and manipulates data from many resonators, each with their own [**Resonator**](https://github.com/zobristnicholas/mkidcalculator/wiki/Resonator-Class) class. 
- Each resonator can have many [**Loop**](https://github.com/zobristnicholas/mkidcalculator/wiki/Loop-Class) classes which represent IQ loops at different powers, temperatures, and field values. 
- A given loop may also have multiple [**Noise**](https://github.com/zobristnicholas/mkidcalculator/wiki/Noise-Class) or [**Pulse**](https://github.com/zobristnicholas/mkidcalculator/wiki/Pulse-Class) classes which represent noise or pulse data taken at different frequencies on that loop.