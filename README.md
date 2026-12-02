# README: AMD GPU (VAAPI) for the ComfyUI LXC (CT 21608188)

## 1. Context & objective

This document describes **how to expose the AMD Radeon RX 6700 XT GPU** of the Proxmox VE server to the **ComfyUI LXC** container (CT **21608188**, Debian 13), and how to **check that the video hardware acceleration (VAAPI) works correctly** inside the container.

> ⚠️ Important:
>
> - This README covers the exposure of the GPU and the **VAAPI (video decoding/encoding)** tests.
> - The **Stable Diffusion / AI acceleration of ComfyUI** on the AMD side additionally requires a **ROCm + PyTorch ROCm** stack, not covered here.

---

## 2. Prerequisites

- Proxmox VE 8 host with kernel:

```bash
uname -a
# Linux pve 6.8.12-16-pve ...
```

- AMD GPU visible on the host:

```bash
lspci -nnk -s 23:00.0
# 23:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. ...
# Kernel driver in use: amdgpu

ls -l /dev/kfd /dev/dri
# /dev/kfd
# /dev/dri/card0
# /dev/dri/renderD128
```

- ComfyUI LXC created through **community-scripts**:
  - ID: **21608188**
  - Hostname: `comfyui`
  - OS: Debian 13 (trixie)

---

## 3. STEP 1: Configuration of the ComfyUI LXC container

Edit the CT configuration on the **PVE** side.

```bash
pct stop 21608188

nano /etc/pve/lxc/21608188.conf
```

**Final** configuration used (adapt only cores/memory if needed):

```ini
arch: amd64
cmode: shell
cores: 4
features: keyctl=1,nesting=1
hostname: comfyui
memory: 32768
nameserver: 192.168.20.1
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:40:40:37,ip=192.168.20.216/24,type=veth
onboot: 1
ostype: debian
rootfs: vm-docker:vm-21608188-disk-0,size=100G
searchdomain: z-server.me
startup: order=15
swap: 512
tags: ai;community-script
unprivileged: 1

# Exposure of the AMD GPU in the CT
dev0: /dev/kfd,gid=993,uid=0
dev1: /dev/dri/renderD128,gid=44
```

Then restart the container:

```bash
pct start 21608188
pct console 21608188
# login: root
```

---

## 4. STEP 2: Check the GPU in the ComfyUI CT

In the container:

```bash
ls -l /dev/kfd /dev/dri/renderD128
grep -w 'video\|render' /etc/group
```

Expected example:

```text
crw-rw---- 1 root video 226, 128 ... /dev/dri/renderD128
crw-rw---- 1 root kvm   234,   0 ... /dev/kfd

video:x:44:root
render:x:992:root
```

👉 This confirms:

- that the two devices are properly **mapped** in the CT,
- that the **root** user can use them.

---

## 5. STEP 3: Install the VAAPI / Vulkan / FFmpeg stack in the CT

Still in the ComfyUI container:

```bash
apt update
apt install -y vainfo mesa-va-drivers mesa-vulkan-drivers ffmpeg
```

---

## 6. STEP 4: VAAPI test with `vainfo`

In the CT:

```bash
export LIBVA_DRIVER_NAME=radeonsi

vainfo --display drm --device /dev/dri/renderD128   | egrep 'Driver version|VAProfile'
```

Expected output (real example):

```text
libva info: VA-API version 1.22.0
libva info: User environment variable requested driver 'radeonsi'
libva info: Trying to open /usr/lib/x86_64-linux-gnu/dri/radeonsi_drv_video.so
libva info: Found init function __vaDriverInit_1_22
libva info: va_openDriver() returns 0
vainfo: Driver version: Mesa Gallium driver 25.0.7-2 for AMD Radeon RX 6700 XT ...
vainfo: Supported profile and entrypoints
      VAProfileH264High               : VAEntrypointVLD
      VAProfileHEVCMain               : VAEntrypointVLD
      VAProfileVP9Profile0            : VAEntrypointVLD
      VAProfileAV1Profile0            : VAEntrypointVLD
      ...
```

👉 If you do see:

- the **RX 6700 XT** in the *Driver version* line,
- the list of **VAProfile***,

then **VAAPI is operational in the ComfyUI LXC**.

---

## 7. STEP 5: Hardware encoding test with FFmpeg (h264_vaapi)

Still in the CT:

```bash
ffmpeg -v verbose   -init_hw_device vaapi=va:/dev/dri/renderD128   -filter_hw_device va   -f lavfi -i testsrc2=size=1920x1080:rate=30   -t 5   -vf 'format=nv12,hwupload'   -c:v h264_vaapi   -f null -
```

Key points in the output:

```text
[AVHWDeviceContext] Initialised VAAPI connection ...
[AVHWDeviceContext] VAAPI driver: Mesa Gallium driver ... for AMD Radeon RX 6700 XT ...
[h264_vaapi] Using VAAPI profile VAProfileH264High ...
[h264_vaapi] Using VAAPI entrypoint VAEntrypointEncSlice ...
frame=150 fps=... Lsize=N/A time=00:00:04.96 ...
video:7100KiB ...
```

👉 If you get these lines with 150 frames encoded and **no error**, the **H.264 encoding through VAAPI** in the ComfyUI LXC is **validated**.

---

## 8. Integration with ComfyUI (principles)

ComfyUI itself (for Stable Diffusion) does not rely on VAAPI but on:

- CUDA (NVIDIA) or
- ROCm / HIP (AMD) + PyTorch ROCm.

This README guarantees that:

- the **AMD GPU is properly exposed** to the ComfyUI container,
- the **video stack** (VAAPI / Mesa / FFmpeg) works.

To use the GPU in ComfyUI for AI (diffusion, etc.), it is necessary to:

1. Install a **ROCm** stack compatible with Debian 13 / RDNA2.
2. Install a **PyTorch ROCm** compatible with this version of ROCm.
3. Configure ComfyUI to use this backend (generally through `torch.device("cuda")` / `"hip"` on the script side).

---

## 9. Quick summary

- ✅ `/dev/kfd` & `/dev/dri/renderD128` mapped in `21608188`
- ✅ `vainfo` sees the **RX 6700 XT** and the H264/HEVC/AV1 profiles
- ✅ `ffmpeg` encodes in **h264_vaapi** from `testsrc2` without error

You therefore have a **ComfyUI LXC with an exposed AMD GPU and a working VAAPI**, ready for the next tests (ROCm / AI) or to process video in suitable ComfyUI workflows.
