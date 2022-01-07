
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

## (Experimental) Verilator Processor Models in Ripes

By using VSRTL to describe our processor models, we get added benefit of a visualization. However, VSRTL is not a fully-fledged HDL and users may find it difficult to express some constucts in it. Furthermore, our models may lack critical behaviours which are inherent to _real_ processor models.

An alternative is to use Verilator-generated models as a backend for Ripes. Through [Verilator](https://www.veripool.org/verilator/), we may take an existing verilog design and compile it into a C++ program. Assuming adequate signals are exposed by the processor, the processor model should be able to be integrated into the Ripes environment.

The benefits are clear - by inserting a processor model into the Ripes environment, a designer can use:
- the assembler, instruction visualizer, cache simulation capabilities of Ripes with their own model, while developing it
- ... Or execute a C program directly on your core!
- If tracing is enabled for the verilated model, this is also a very simple way to generate VCD files for further inspection/debugging

Preliminary work has been done to integrate the [PicoRV32](https://github.com/cliffordwolf/picorv32) core into Ripes. The work is available on [this](https://github.com/mortbopet/Ripes/tree/picorv32/src/processors/PicoRV32) branch. While a simple core, it demonstrates the process of using a Verilator-generated processor model in Ripes. Hopefully, this work can be a foundation/guide to include more complex multi-stage processors.

The following steps were taken to integrate the model into Ripes. This has **only** been tested on Linux (Ubunbtu 20.04).

- First, make sure that you have Verilator installed.
- The environment variable `VERILATOR_ROOT` must be set to base directory of verilator ([see this](https://veripool.org/guide/latest/install.html#installation)).
- The CMake variable `RIPES_BUILD_VERILATOR_PROCESSORS` must be set to enable the Verilated processor models.
- This information is used in the [top-level CMakeList.txt file to grab the Verilator CMake libraries](https://github.com/mortbopet/Ripes/blob/picorv32/CMakeLists.txt#L67)
- [In the given branch, the PicoRV32 project is added as a Git submodule](https://github.com/mortbopet/Ripes/tree/picorv32/src/processors/PicoRV32)
- In the processors subdirectory, the PicoRV32 model is enabled through CMake [here](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/CMakeLists.txt#L62). 
  - first we add the top-level file of PicoRV32 https://github.com/mortbopet/Ripes/blob/c8361a9e2bf56ff4591787b2b9393aaf5d99de90/src/processors/CMakeLists.txt#L64. There is only a single file here, but it should be possible to add multiple files here, if required.
  - Next, we parameterize the PicoRV32 core. These parameters refer to the top-level generics defined in the verilog file: https://github.com/mortbopet/Ripes/blob/c8361a9e2bf56ff4591787b2b9393aaf5d99de90/src/processors/CMakeLists.txt#L67-L72
  - Finally, we call [`create_verilator_processor`](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/CMakeLists.txt#L28). This macro creates a new library for the Verilator processor and adds it to the build. All non-verilog files are expected to be placed within a subdirectory named equally to the processor model. https://github.com/mortbopet/Ripes/blob/c8361a9e2bf56ff4591787b2b9393aaf5d99de90/src/processors/CMakeLists.txt#L74-L80
- Next, we need to wrap the Verilator-generated files into a [`RipesProcessor`](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/interface/ripesprocessor.h) This is an interface which defines various hooks for the Ripes environment to interact with the processor model. Please read the documentation in `RipesProcessor` if in doubt about what each function does.
- In [`ripes_picorv32.h`](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.h) we define a translation between the states of the Verilog model and the corresponding state names (https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.h#L17-L32). These names will be used in the program viewer when stepping through the program. The states and state names themselves have been generated through inspection of the PicoRV32 source files.
- In [`ripes_picorv32.cpp`](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.cpp) we define the actual interaction with the Verilated model. 
  - First, [we include the verilated model](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.cpp#L4). This header will be placed in the output build directory when CMake is run.
  - Next, [we define what happens when the processor is clocked](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.cpp#L20).
    - [We first handle any memory accesses](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.cpp#L90). Here, we inspect the top-level signals of the processor and use these to read/write from the simulator memory.
    - [Next, we clock the processor flipping the `clk` wire and evaluating the circuit after doing so.](https://github.com/mortbopet/Ripes/blob/c8361a9e2bf56ff4591787b2b9393aaf5d99de90/src/processors/PicoRV32/ripes_picorv32.cpp#L26-L29)
    - [Next, we handle any PCPI accesses, such as ECALL instructions](https://github.com/mortbopet/Ripes/blob/c8361a9e2bf56ff4591787b2b9393aaf5d99de90/src/processors/PicoRV32/ripes_picorv32.cpp#L30-L39). The `m_doPCPI` variable is used to synchronize with respect to how the PicoRV32 processor expects the external environment to statefully handle PCPI requests. [`traphandler`](https://github.com/mortbopet/Ripes/blob/picorv32/src/processors/PicoRV32/ripes_picorv32.cpp#L37) is called, which will transfer control to the Ripes environment. Ripes will then expect the various `a0-a7` registers to determine the `ecall` that is being executed.
  - The [rest of the functions in the file](https://github.com/mortbopet/Ripes/blob/c8361a9e2bf56ff4591787b2b9393aaf5d99de90/src/processors/PicoRV32/ripes_picorv32.cpp#L118-L148) considers themselves with extracting signals/registers within the design to fulfil the `RipesProcessor` interface.
- [the processor is added to the processor registry](https://github.com/mortbopet/Ripes/blob/picorv32/src/processorregistry.cpp#L113) so we can instantiate it from within the GUI.
- [The processor is added to the cosimulation tests](https://github.com/mortbopet/Ripes/blob/picorv32/test/tst_cosimulate.cpp#L85). This is a good indicator that everything is working successfully, since we're executing large C programs through there.

**Limits:**
- I found that Verilator does not want to verilate a component in a `.v` file which does not look like a top-level component. Due to this, i had to make my own fork of the PicoRV32 repo and move unwanted top files from `picorv32.v` (see https://github.com/mortbopet/picorv32/commit/a102d011e16c19dfd34a8b640e6d30c80cf4d7d1)
- Ecall/Ebreak handling in PicoRV32 didn't play well initially with how we wanted to handle these wrt. interacting with Ripes. A fix was to parameterize as follows (https://github.com/mortbopet/picorv32/commit/338b33a8e12ac516e6b59296b336b5c5830fa569)
