# Welcome to the DPD wiki!
# Update in progress
# Overview

This DPD solution is built using the Intel Arria 10 SoC FPGA. The adaptation is performed using the ARM processor sub system and the Forward Path Polynomial filter is implemented using DSP Builder. The PA is modelled using a Memory Polynomial.

## Architecture

![Architecture](https://github.com/OpenSourceRemoteRadio/DPD/blob/master/doc/images/dpd_architecture.jpg)

* The output from PA is down converted by dpd_nco module and fed into dpd_xcorr block.
* dpd_xcorr block correlates the PA output with the DPD output from the forward path.
* The correlation output vector is fed into the DPD adaptation algorithm (running on the ARM) which computes corrected forward path coefficient set to be loaded into the Pre Distorter.

## Forward Path Memory Polynomial Filter Model

In RF applications, power amplifiers introduce nonlinearity to the signal which is being processed by them. For standards like OFDM , signals have very high Peak to Average Power Ratio(PAPR). Signals with high PAPR are particularly sensitive to any nonlinearity. Spectral re-growth and in-band distortion are examples for the degradation introduced by nonlinear PA. 
Two solutions which can be adapted in order to avoid such issues are

* Operate PA in the linear region.
* Allow the PA to operate in its nonlinear region and use techniques for linearization of PA.

However, for high PAPR signals, operating PA in linear region results in very low efficiency. Hence using techniques for linearization of PA is a highly efficient practice. Digital pre-distortion is one of the most cost effective linearization technique.

The functionality of Digital Pre-Distorter is to pre-distort the signal. Pre-distorted signal is fed to the real-time nonlinear PA, so that the nonlinearity introduced by the PA is cancelled out and a linear output is generated. Even though PA is considered a memory-less nonlinear device, for wide-band or high power (such as base station) applications, PAs exhibit memory effects. Hence memory polynomial model for DPD is considered as an efficient way of implementation.

![DPD FW Path](https://github.com/OpenSourceRemoteRadio/DPD/blob/master/doc/images/dpd_fw_path_architecture.jpg)

•	The DSP Builder implementation of a DPD is basically a FIR structure, where each tap represents a memory term in the DPD model.
* Each tap consists of a complex multiplier that multiplies the transmit data with the coefficients.
* A single Look up Table (LUT) associated to each memory term stores the coefficients.
* The address generator block(CORDIC) calculates the input data magnitude and uses it as an index value to map and access the LUT elements, which are indexed according to the dynamic range of the input.

## Adaptation

The aim is to determine the coefficients to be updated in the Forward Path Polynomial filter. Adaptation is performed on the ARM processor. the adaptation algorithm is sub divided into five functions as follows. init_dpd_adaptation Initializes memory for the DPD computation and returns the handle for all global buffers.

* CovarMatrix : This function computes the polynomial power used for the G matrix formation
* MM1_Gt_x_G : Computes the G’xG matix
* MM2_Gt_x_CTx : Computes the G’xCTx matrix
* MI_inv : Compute the inverse of the complex square matrix G’xG
* MI_x_MM2 : C = inv(G’xG) x (G’xCTx)

## Data Structure and Computation flow.

The image below highlights the key data structures in the adaptation and the flow of data across different computations. 

![Data Structure](https://github.com/OpenSourceRemoteRadio/DPD/blob/master/doc/images/dpd_data_structure.jpg)

The table below describes the variables used in the adaptation algorithm.

![Variables](https://github.com/OpenSourceRemoteRadio/DPD/blob/master/doc/images/dpd_algorithm_variables.jpg)

## Tools and Tool versions used in developing this design

* Quartus, 16.1.0 build 196
* DSP Builder, 16.1.0
* Eclipse for DS-5, 5.23.0 Build 5230020
* Matlab, R2016a

## Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10, 10AS066N2F40I1SGES is


| Resource Elements | dpd_pa | dpd_xcorr | dpd_fw_path_model |
| --------------------- | --------------------- | --------------------- |
| ALMs | 1010 | 1667 | 1541 |
| DSP blocks |18 | 32 | 17 |
| Block memory bits | 0 | 12800 | 131072 | 
| M20K blocks | 0  |
| Block memory bits | 0 | 2 | 8 |

## System Integration

A basic example for the system integration for DPD forward and reverse path model is described below for reference. 
 
![System Integration](https://github.com/OpenSourceRemoteRadio/DPD/blob/master/doc/images/dpd_system_integration.jpg)

The adaptation in the observation path can be performed in ARM and FPGA. The Observation path includes,

* Capture buffers for capturing DPD Output and the Observation ADC output.
* Correlation of CTx and Cobs buffers (both should be synchronized).
* Coefficients computation
* Capture verification

To compute DPD coefficients, PA input (DPD output) and PA output (Obs ADC output) are captured in the capture buffers. Correlation is done on the two input data to identify the lag between these signals. DPD adaptation algorithm in ARM calculates the coefficients corresponding to the captured PA output. Newly calculated coefficient set is loaded to the DPD forward path model to linearize the PA.
