# Note_06 - check_read_input and check_cnt_m2a - Emulation-HW

Report (https://github.com/dsmv/sdaccel/issues/3) shows that very small burst for reading memory.

Revision: https://github.com/dsmv/sdaccel/tree/7f28f6a8aa04f0c07bcb8481109e68b80410e569

Result of Hardware Simulations:

## check_read_input read data from global memory - begin
![read_input_1](https://github.com/dsmv/sdaccel/blob/7f28f6a8aa04f0c07bcb8481109e68b80410e569/docs/check_transfer/screenshots/Screenshot%20from%202017-09-02%20read_input_1.png)

Notes:

*   There is a big delay from starting read of memory to starting write to FIFO. Delay is 512 ns.
*  ARLEN = 0x0F - burst is 16 word of 512 bit. Size of data block is 1024 bytes.

## check_read_input read data from global memory - continue
![read_input_2](https://github.com/dsmv/sdaccel/blob/7f28f6a8aa04f0c07bcb8481109e68b80410e569/docs/check_transfer/screenshots/Screenshot%20from%202017-09-02%20read_input_2.png)

Notes:

* There is a pause between data blocks

## check_cnt_m2 read data from FIFO
![check_cnt](https://github.com/dsmv/sdaccel/blob/7f28f6a8aa04f0c07bcb8481109e68b80410e569/docs/check_transfer/screenshots/Screenshot%20from%202017-09-02%20check_cnt_m2a.png)

Notes

* check_cnt_m2 can calculates data without pauses
* Pauses are started after 844 ns and  are dependencies from velocity of read from memory

Device ADM-PCIe_KU3 has two banks of DDR3-1600 memory. Internal bus has with of 512 bits and frequency of 200 MHz. OCL regions has frequency of 250 MHz. Interval between blocks is 80 ns, it is 20 cycles on 250 MHz or 16 cycles on 200 MHz. It is means that velocity of data read  has maximum value

