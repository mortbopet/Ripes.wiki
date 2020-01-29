# Ripes Release Notes

## Ripes v2.0

Release note:

- [Multiple processor Models](#Multiple-Processor-Models)
- [Reversible circuits](#Reversible-Circuits)
- [Labeled circuit signals](#Labeled-Circuit-Signals)
- [ELF support](#ELF-support)
- [UI/Usage Changes](#UI/Usage-Changes)

### Multiple Processor Models
   - Single cycle, 5 stage wo/, 5 stage w/.
### Reversible Circuits
useful for investigating specific pipeline situations and how they were set up

### Labeled Circuit Signals

### ELF support
For a guide on how to build executable files compatible with Ripes, see (ref).

### Intractable processor view
- Clicking a port of a component will highlight the wire connected to the given port. This is especially helpful when trying to get an overview of some of the more complex circuit layouts.
- If a different arrangement of the components is desired, the view may be unlocked (right click outside the processor model). Then, components may be moved and wires may be modified.

### UI/Usage Changes
changes:
- ecall code now in register `a7`, compatible with linux ABI as well as other popular educational simulators.

dev stuff:

### For Developers
- VSRTL based

## Ripes v1.0