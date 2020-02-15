*todo*
...

## Passing unit tests
Once a processor model has been implemented, it is expected to pass all of the accompanying unit tests bundled with Ripes. To add a processor model to the unit test suite, navigate to **Insert link to tst_riscv.cpp on master** and add a unit test entry for the new processor, ie. `void testRVSingleCycle() { runTests<RVSS>(); }`. Using the `ProcessorHandler`, the test suite will compile and execute a number of ISA tests on the specified processor.  
**_Note_**: Passing all unit tests is not a requirement for processor models which require software scheduled code (ie. models without forwarding etc..).