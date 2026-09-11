## Hyeonjun Hong

Electrical & Computer Engineering @ University of Seoul · Seoul, South Korea

I build **camera systems from the sensor up** — MIPI capture on FPGA fabric, video pipelines on embedded SoCs, and inference at the edge. Most of my repositories are the working record of that path: bring-up logs, pipeline ports, and measured results rather than polished demos.

---

### What I work on

**Embedded Linux & edge AI**

| Repository | What it is |
|---|---|
| [Jetson-eBPF-Profiler](https://github.com/squid55/Jetson-eBPF-Profiler) | eBPF/bpftrace profiling toolkit for a YOLOv8 inference pipeline on Jetson Orin Nano |
| [Jetson-AI-Camera](https://github.com/squid55/Jetson-AI-Camera) | YOLOv8n TensorRT INT8 at 24 FPS on Orin Nano 4GB + IMX219 |
| [uos-cctv](https://github.com/squid55/uos-cctv) | Multi-board CCTV / edge-AI dashboard with fall detection PoC |
| [Construction-Safety-AI](https://github.com/squid55/Construction-Safety-AI) | YOLOv8-Pose helmet/harness check and fallen-worker warning |
| [rpi-camera-dvr](https://github.com/squid55/rpi-camera-dvr) | Time-shift DVR playback for a Raspberry Pi IP camera (HLS + SD card) |

**FPGA · Zynq video pipelines**

| Repository | What it is |
|---|---|
| [Zybo-FPGA-ISP](https://github.com/squid55/Zybo-FPGA-ISP) | Low-light ISP on Zybo Z7-20 — 3D-DNR + bilateral + histogram EQ |
| [Zybo-Z7-Pcam-MNIST-CNN](https://github.com/squid55/Zybo-Z7-Pcam-MNIST-CNN) | LeNet CNN in VHDL with an AXI Stream bridge, real-time from Pcam-5C |
| [Zybo-Z7-IMX219-Camera](https://github.com/squid55/Zybo-Z7-IMX219-Camera) | MIPI CSI-2 to HDMI, Pcam-5C design ported to IMX219 RAW10 |
| [artyz7-bringup](https://github.com/squid55/artyz7-bringup) | Zynq-7000 bring-up — FSBL + bitstream + U-Boot to BOOT.bin |

**Low-level systems**

| Repository | What it is |
|---|---|
| [cortexm3-baremetal-minimal](https://github.com/squid55/cortexm3-baremetal-minimal) | Smallest ARM bare-metal skeleton — startup assembly, linker script, no libc |
| [arm-kernel-hw-notes](https://github.com/squid55/arm-kernel-hw-notes) | Where the ARM kernel meets hardware: exception entry, syscalls/IRQ, driver boundaries |
| [Tailscale-Internals-Analysis](https://github.com/squid55/Tailscale-Internals-Analysis) | WireGuard protocol, kernel integration, NAT traversal, control plane |
| [IP-Camera-SoC-Analysis](https://github.com/squid55/IP-Camera-SoC-Analysis) | Eyenix EN675X vs Novatek NT98530 for VoIP + on-device AI |

---

### Toolbox

`C` `VHDL` `Verilog` `Python` · Vivado / Vitis · Buildroot · V4L2 · GStreamer · TensorRT · eBPF / bpftrace · Yocto-adjacent embedded Linux

### Currently

RISC-V SoC camera firmware — secure boot, TLS video transport, and hardened web management on a bare BSP.
