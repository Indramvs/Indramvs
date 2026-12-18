## Hi, I'm Venkata Sai Indra Murala 👋

Embedded software engineer. I write firmware close to the hardware: bootloaders, BSPs, RTOS kernels and register-level drivers.

- 🛩️ **1.5 years at Honeywell** (including a six-month internship) on firmware for ARM Cortex-R, PowerPC and TriCore: secure boot, MPU/MMU memory protection, power-on self-tests and JTAG/SWD debugging
- 🎓 **M.S. in Electrical and Computer Engineering**, University of Massachusetts Amherst
- 🏅 Honeywell Bronze Award for excellent contribution

### Projects

| Project | What it is |
|---|---|
| [**cortex-m3-baremetal-qemu**](https://github.com/Indramvs/cortex-m3-baremetal-qemu) | Bare-metal Cortex-M3 firmware with no vendor HAL: custom linker script and vector table, IRQ-driven UART, lock-free ring buffer, SysTick, a command shell, and host unit tests |
| [**stm32-spi-bmp280**](https://github.com/Indramvs/stm32-spi-bmp280) | Register-level SPI driver (no HAL) for the STM32F401RE and a BMP280 temperature sensor driver |
| [**cache-simulator**](https://github.com/Indramvs/cache-simulator) | Trace-driven L1/L2 cache simulator (LRU, write-back/write-allocate) with miss-rate and 3C analysis on SPEC traces |
| [**branch-predictor**](https://github.com/Indramvs/branch-predictor) | Bimodal, gshare and tournament branch predictors evaluated on 2M-branch traces |
| [**posix-ipc-ring-buffer**](https://github.com/Indramvs/posix-ipc-ring-buffer) | Multi-process producer-consumer queue in POSIX shared memory with named semaphores |
| [**user_level_threadlib**](https://github.com/Indramvs/user_level_threadlib) | Preemptive user-level thread library in C++ on `ucontext`: round-robin scheduler driven by a `SIGALRM` timer, mutexes and Mesa condition variables, with tests and benchmarks |

### Tools and tech

**Languages:** C, C++, Python, ARM Assembly  
**Targets:** TMS570LC (Cortex-R), MPC5777C (PowerPC), TC39x (TriCore), STM32F4 (Cortex-M4)  
**Tools:** Lauterbach Trace32, UDE, PEmicro, CCS, GDB, QEMU, ST-Link, LDRA, Git, Make, CMake, GCC

### Contact

[LinkedIn](https://www.linkedin.com/in/mvsindra/) · [vmurala@umass.edu](mailto:vmurala@umass.edu)
