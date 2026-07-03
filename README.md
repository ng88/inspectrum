# inspectrum
inspectrum is a tool for analysing captured signals, primarily from software-defined radio receivers.

This repository is a fork that adds several features to the original inspectrum tool.

![inspectrum screenshot](/screenshot.gif)

## Features
 * Large (100GB+) file support
 * Spectrogram with zoom/pan
 * Plots of amplitude, frequency, phase and IQ samples
 * Cursors for measuring period, symbol rate and extracting symbols
 * Export of selected time period, filtered samples and demodulated data

## Additional fork features
 * SigMF annotationS edition support 
 * Optional center frequency support, showing absolute frequencies in the spectrogram
 * Computations on selected samples:
   * Symbol rate
   * Center frequency
   * Power/RMS
   * Autocorrelation period
   * Occupied bandwidth
   * Modulation classification (OOK/ASK, BPSK/QPSK/8PSK, 2FSK/4FSK/GMSK, OFDM)
 * Automatic burst detection with a click-to-jump burst list
 * Export of plot images (PNG)

## Install
### Linux Packages
Compiled packages for Debian 12/13, Ubuntu 22.04/24.04/26.04 LTS,
Linux Mint 22.x, and Fedora 43/44 are provided in the release.
It can be installed by running:

    sudo apt-get install ./inspectrum_1.0.0-1+trixie1_amd64.deb

or:

    sudo dnf install ./inspectrum-1.0.0-1.fc44.x86_64.rpm


For other platforms or distributions, build from source (see below).

## Run

    inspectrum [filename]

## Input
inspectrum supports the following file types:
 * `*.sigmf-meta, *.sigmf-data` - SigMF recordings
 * `*.cf32`, `*.fc32`, `*.cfile` - Complex 32-bit floating point samples (GNU Radio, osmocom_fft)
 * `*.cf64`, `*.fc64` - Complex 64-bit floating point samples
 * `*.cs32`, `*.sc32`, `*.c32` - Complex 32-bit signed integer samples (SDRAngel)
 * `*.cs16`, `*.sc16`, `*.c16` - Complex 16-bit signed integer samples (BladeRF)
 * `*.cs8`, `*.sc8`, `*.c8` - Complex 8-bit signed integer samples (HackRF)
 * `*.cu8`, `*.uc8` - Complex 8-bit unsigned integer samples (RTL-SDR)
 * `*.f32` - Real 32-bit floating point samples
 * `*.f64` - Real 64-bit floating point samples (MATLAB)
 * `*.s16` - Real 16-bit signed integer samples
 * `*.s8` - Real 8-bit signed integer samples
 * `*.u8` - Real 8-bit unsigned integer samples

If an unknown file extension is loaded, inspectrum will default to `*.cf32`.

inspectrum can automatically set the sample rate and center frequency from filenames using common SDR naming patterns such as `NAME_CENTERFREQ_SAMPLERATE.ext` or `NAME_CENTERFREQ_SAMPLERATE_TAG.ext`.

Note: 64-bit samples will be truncated to 32-bit before processing, as inspectrum only supports 32-bit internally.

## Build from source
### Prerequisites

 * C++14 compiler
 * cmake >= 3.15
 * fftw 3.x
 * [liquid-dsp](https://github.com/jgaeddert/liquid-dsp) >= v1.3.0
 * pkg-config or pkgconf
 * Qt 6 or Qt 5

### Build instructions
The commands below use Qt 6. The CMake project also supports Qt 5 and will
use it if Qt 6 is not installed.

#### Debian 12/13, Ubuntu 22.04/24.04/26.04 LTS, and Linux Mint 22.x

    sudo apt-get update
    sudo apt-get install build-essential git cmake pkg-config libfftw3-dev libliquid-dev qt6-base-dev

#### Fedora 43/44

    sudo dnf install gcc-c++ git make cmake pkgconf-pkg-config fftw-devel liquid-dsp-devel qt6-qtbase-devel

Do not mix package repositories from unrelated distro releases to obtain
`libliquid-dev`. If your distro does not provide liquid-dsp development files,
build liquid-dsp separately or use a supported distro release.

#### Build

    git clone https://github.com/ng88/inspectrum.git
    cd inspectrum
    cmake -S . -B build
    cmake --build build --parallel
    sudo cmake --install build

#### Building on macOS - Homebrew

    brew install qt fftw cmake pkgconf liquid-dsp
    git clone https://github.com/ng88/inspectrum.git
    cd inspectrum
    cmake -S . -B build -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
    cmake --build build --parallel
    cmake --install build

#### Building on macOS - MacPorts

    sudo port install qt6 fftw-3-single cmake pkgconfig liquid-dsp
    git clone https://github.com/ng88/inspectrum.git
    cd inspectrum
    cmake -S . -B build
    cmake --build build --parallel
    sudo cmake --install build
