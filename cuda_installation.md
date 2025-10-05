# Installation guide for the CUDA toolkit
This guide view installation on Linux only. If you're a Windows user, you'll need to install WSL ([Windows Subsystem for Linux][wsl]).

## 0. System requirements
- CUDA-capable GPU (To check, run `nvidia-smi --version`).
- A supported version of Linux with a gcc compiler and toolchain.

## 1. Download from apt (Fastest way)
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y -q \
    git \
    gdb \ 
    cmake \
    ccache \
    ninja-build \
    build-esseintial \
    nvidia-cuda-toolkit
nvcc --version
```
> **Note:** After installation, go to the 3rd section


## 2. Download version from [releases][archive-releases]
### 2.1 Check version driver
```bash
nvidia-smi
```
Find text `Driver Version: xxx.xx.xx`

### 2.2 Select version CUDA Toolkit
The minimum required driver version for CUDA minor version compatibility is shown below. 

<table border="1">
  <tr>
    <th rowspan="2">CTK Version</th>
    <th colspan="2">Driver Range for Minor Version Compatibility</th>
  </tr>
  <tr>
    <th>Min</th>
    <th>Max</th>
  </tr>
  <tr>
    <td>13.x</td>
    <td>>= 580</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>12.x</td>
    <td>>= 525</td>
    <td>< 580</td>
  </tr>
  <tr>
    <td>11.x</td>
    <td>>= 450</td>
    <td>< 525</td>
  </tr>
</table>

### 2.3 Select Target Platform
Example: `Linux` -> `x86-64` -> `Ubuntu` -> `22.04` -> `runfile (local)`.

### 2.4 Installation
> **Note:** In this example, we use CUDA Toolkit version `12.6.3`.
```bash
wget https://developer.download.nvidia.com/compute/cuda/12.6.3/local_installers/cuda_12.6.3_560.35.05_linux.run
sudo sh cuda_12.6.3_560.35.05_linux.run
```
#### If you see a similar output, then the installation was successful.
```
===========
= Summary =
===========

Driver:   Not Selected
Toolkit:  Installed in /usr/local/cuda-12.6/

Please make sure that
 -   PATH includes /usr/local/cuda-12.6/bin
 -   LD_LIBRARY_PATH includes /usr/local/cuda-12.6/lib64, or, add /usr/local/cuda-12.6/lib64 to /etc/ld.so.conf and run ldconfig as root

To uninstall the CUDA Toolkit, run cuda-uninstaller in /usr/local/cuda-12.6/bin
***WARNING: Incomplete installation! This installation did not install the CUDA Driver. A driver of version at least 560.00 is required for CUDA 12.6 functionality to work.
To install the driver using this installer, run the following command, replacing <CudaInstaller> with the name of this run file:
    sudo <CudaInstaller>.run --silent --driver

Logfile is /var/log/cuda-installer.log
```

### 2.5 Setup environment
Exporting environment variables for the current bash instance.
```bash 
export PATH=/usr/local/cuda-12.6/bin/:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-12.6/lib64:$LD_LIBRARY_PATH
```
But it's best to move them to `$HOME/.bashrc`


## 3. First program
> `hello_world.cu`

```cpp
#include <iostream>

#include "cuda.h"
#include "cuda_runtime.h"
#include "device_launch_parameters.h"

__global__ void hello_kernel() {
  printf("Hello World from GPU!\tBlock: %d\tThread: %d\n", blockIdx.x,
         threadIdx.x);
}

int main() {
  std::cout << "Hello World from CPU!\n";

  hello_kernel<<<3, 4>>>();
  cudaDeviceSynchronize();

  return 0;
}
```

#### Compile and run 
```bash
nvcc hello_world.cu -o prog
./prog
```

#### Possible output
```
Hello World from CPU!
Hello World from GPU!   Block: 2        Thread: 0
Hello World from GPU!   Block: 2        Thread: 1
Hello World from GPU!   Block: 2        Thread: 2
Hello World from GPU!   Block: 2        Thread: 3
Hello World from GPU!   Block: 0        Thread: 0
Hello World from GPU!   Block: 0        Thread: 1
Hello World from GPU!   Block: 0        Thread: 2
Hello World from GPU!   Block: 0        Thread: 3
Hello World from GPU!   Block: 1        Thread: 0
Hello World from GPU!   Block: 1        Thread: 1
Hello World from GPU!   Block: 1        Thread: 2
Hello World from GPU!   Block: 1        Thread: 3
```

## Materials
- [Installation WSL][wsl]
- [Official CUDA Installation Guide for Linux][cuda-installation-guide]
- [Releases CUDA][archive-releases]

<!-- LINKS -->
[wsl]: https://learn.microsoft.com/ru-ru/windows/wsl/install
[archive-releases]: https://developer.nvidia.com/cuda-toolkit-archive
[cuda-installation-guide]: https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html
