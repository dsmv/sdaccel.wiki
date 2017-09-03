# Note_07 - Compare two dsa packages

SDAccel 2017.1 has two package for ADM-PCIe-KU3:

* xilinx:adm-pcie-ku3:2ddr:3.3
* xilinx:adm-pcie-ku3:2ddr-xpr:4.0

Main difference is **xpr**. Two DDR controllers are fixed in the version 3.3 and no fixed in the version 4.0;

I tried to make check_transfer project for both packages.

# xilinx:adm-pcie-ku3:2ddr:3.3

<code>
    ................................................................................................................

    Finished 1st of 5 tasks (FPGA synthesis). Elapsed time: 00h 28m 53s.

    Finished 2nd of 5 tasks (FPGA logic optimization). Elapsed time: 00h 02m 38s.

    Finished 3rd of 5 tasks (FPGA logic placement). Elapsed time: 00h 14m 35s.

    Finished 4th of 5 tasks (FPGA routing). Elapsed time: 00h 10m 49s.

    Finished 5th of 5 tasks (FPGA bitstream generation). Elapsed time: 00h 10m 25s.

    Build Finished (took 1h:11m:50s.543ms)

</code>

# xilinx:adm-pcie-ku3:2ddr-xpr:4.0

<code>
    .................................................................................................................

    Finished 1st of 5 tasks (FPGA synthesis). Elapsed time: 00h 35m 40s.

    Finished 2nd of 5 tasks (FPGA logic optimization). Elapsed time: 00h 08m 31s.
    
    Finished 3rd of 5 tasks (FPGA logic placement). Elapsed time: 00h 17m 05s.

    Finished 4th of 5 tasks (FPGA routing). Elapsed time: 00h 15m 36s.

    Finished 5th of 5 tasks (FPGA bitstream generation). Elapsed time: 00h 12m 13s.

    Build Finished (took 1h:32m:41s.24ms)

</code> 

Version 3.3 may by used for reduce time for project translation.

Version 4.0 may be used for more complex projects.

Nimbix cloud use version 4.0;
