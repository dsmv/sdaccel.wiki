#  SDAccel Examples
Welcome to the repository which dedicated OpenCL programs for devices on Xilinx FPGA.

## Software
* SDAccel - for create and debug OpenCL kernel and create simple console applications
* Qt - for create more complex host applications

## Hardware
* ADM-PCIe-KU3 (Kintex Ultrascale KU060) https://www.alpha-data.com/dcp/products.php?product=adm-pcie-ku3

## Nimbix
This examples are testing on Nimbix Cloud:  https://www.nimbix.net/xilinx

## Notes
Development notes are available here: [[Development Notes]]

# Projects

## Check Transfer
Program for check data transfer between host and Xilinx OpenCL device.
* Doxygen documentation: https://dsmv.github.io/sdaccel/check_transfer/index.html
* Project page: https://github.com/dsmv/sdaccel/projects/1
* Wiki: [[Check Transfer]]

## FP23FFTK_RTL
OpenCL kernels for Floating point Forward/Inverse Fast Fourier Transform (FFT). 

Kernels use project FP23FFTK from Alexander Kapitanov: [https://github.com/capitanov/fp23fftk](https://github.com/capitanov/fp23fftk)

There are two modifications:
* Software - base on C++ code, work in Emulation-CPU mode.
* Hardware - base on VHDL code, work in Emulation-HW mode and System mode.

Resource:
* Project page: https://github.com/dsmv/sdaccel/projects/2
* Wiki: [[FP23FFTK_RTL]]


