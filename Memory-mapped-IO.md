# Memory-mapped I/O devices
As of version 2.2, Ripes includes various memory-mapped I/O devices. Through these, it is possible to quickly realize a small embedded system. The following page gives an overview of the usage of peripherals, as well as how to create your own.

![](https://github.com/mortbopet/Ripes/blob/master/resources/images/iotab.png)

## Usage
Navigating to the I/O tab, the set of available devices are available at **(1)**. Double-clicking any of these will create the device.  
When a device is created, it is automatically assigned a place in the memory map of the system, and from this, available to be read or written from the processor.

All devices are shown in the **(2)** area. Every device may be _popped-out_ of being fixed to this area, if the button **(3)** is clicked. This allows for navigating to other tabs of the program, if it is needed to view a peripheral and i.e., the executing program, at the same time.

On the right-hand side, an overview of the inner details of each device is shown **(4)**. Some devices may have configuration parameters, such as the number of switches in the *switches* device, or the dimensions of an *LED matrix*. **(5)** shows the register map of the device. Here, each entry lists the registers' address (relative to the base offset of the device), whether the register is read or write only, as well as the bit-width of the register. **(6)** shows the symbols exported by the selected device. At minimum, this contains the base address and size (in bytes) of the peripheral, in the memory map.

The collection of all definitions exported by the currently instantiated devices is shown in **(7)**. These definitions are available for reference in assembly or C-language programs.

To use access the peripherals:
* **In assembly:** the definitions can be used anywhere where an immediate value is provided.
* **In C**: `#include "ripes_system.h"` in the program, and reference the names like any other `#define` 

### Simulation speed
When accessing devices, we often want to be able to execute the program as fast as possible, to make device access as interactive as possible.  
It is therefore recommended to switch to i.e., the single-cycle processor, as well as to reduce the `Max. cache plot cycles` setting, to reduce the overhead from other parts of the simulator.

## Example


For an assembly example, please reference `File->Load Example...->Assembly->leds.s` built-in example.

## Adding new peripherals

If you create your own peripheral, do not hesitate to submit a pull request to have it included in the next release of Ripes!