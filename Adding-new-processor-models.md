
## Adding a new Processor model

### 1. Write your model

### 2. Create a layout

### 3. ...

### 4. Verify
see *Debugging & Testing* below


## Debugging & Testing
Once a processor model has been implemented, it is expected to pass all of the accompanying unit tests bundled with Ripes.
To add a processor model, add an entry similar to i.e. `ProcessorID::RV5S` in the following files:
- [tst_riscv.cpp](https://github.com/mortbopet/Ripes/blob/master/test/tst_riscv.cpp#L67)
- [tst_cosimulate.cpp](https://github.com/mortbopet/Ripes/blob/master/test/tst_cosimulate.cpp#L79)

When verifying your design, it is strongly recommended to do this in conjunction with `tst_cosimulate.cpp`. When doing cosimulation, we run a test program on the single-cycle model, it being a reference model, and generate a trace of all of the register changes that occured during its execution of the test program. Then the test model is executed, wherein we compare the register changes to the reference change. If a divergence occurs, this indicates an error in the test model (due to the fact that the architectural state, as visible to software, must be equivalent between the two). In this, an indication of the program counter of each processor model, # of cycles as well as register differences, is indicated. Based on this info, one may run Ripes, navigate to the place in the program where the discrepancy occurred, and inspect the datapath to identify the error.

**_Note_**: Passing all unit tests is not a requirement for processor models which require software scheduled code (ie. models without forwarding etc..).

