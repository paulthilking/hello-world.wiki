The CS-1 verification plan includes the following testbenches. This spec outlines the structure, stimulus, and checking for each testbench. Each bench will have a corresponding coverage plan to specified all the detailed cases to be coverage by that bench.

* ## **Tile Testbench**

     This testbench contains the tile rtl block. It will be used to test the fabric and the ce. The stimulus will be random constrained wavelets, and ce code that models random activations.

* ## **CE Testbench**

     This testbench only contains the CE. The purpose of this testbench is to stress the CE pipeline corner cases, and to verif all of the instructions specified in the ISA.

* ## **FP Testbench(es)**

     One or more testbenches to test the floating point units in isolation. See the [second page](https://github.com/paulthilking/hello-world/wiki/A-second-page)

Notes:
* Somewhere document our plans for a register description language.
* Running “real” stimulus from the sw model in the Tile Testbench.
* Stuff like file based stimulus vs sequences

[Block Diagram](https://github.com/paulthilking/hello-world/blob/master/draw_io.xml)
