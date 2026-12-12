# POCO X6 Pro (MT6897) diagnostics and GPU test plan

Status: diagnostic notes; no driver or kernel changes are made by this document.

## Confirmed host facts

Collected from a POCO X6 Pro:

- Android reports model `2311DRK48G`.
- SoC platform: `mt6897` (Dimensity 8300-Ultra).
- Kernel: `6.1.138-android14-11`.
- Vendor Vulkan ICD symlink: `/vendor/lib64/hw/vulkan.mali.so -> mt6897/vulkan.mali.so`.
- Vendor GLES library: `/vendor/lib64/egl/libGLES_mali.so -> mt6897/libGLES_mali.so`.
- `ro.hardware.vulkan=mali`.
- `ro.hardware.egl=meow`.

These observations prove that Android has a Mali Vulkan ICD installed. They do not prove that iDroid's gpu-host can load that vendor ICD or that the device meets metal2vulkan's full feature/format floor.

## Important distinction

A Termux `vulkaninfo` error about the missing C++ symbol
`_ZNSt6__ndk113__hash_memoryEPKvm` is a userspace binary / C++ runtime linkage problem.
It is not evidence that the Mali kernel driver or Vulkan ICD is broken.

Likewise, `cmd gpu vkjson` failing with a Binder transaction error only means that diagnostic service call did not return JSON on this ROM. Do not treat it as a GPU failure.

## Current GPU compatibility architecture

iDroid's GPU path uses the Android process `gpu-host`, `libreims_vgpu.so`, and the pinned
`metal2vulkan` source. The source pins and patch series are maintained by
`gpu/sources.lock` and `gpu/patches/metal2vulkan`; edit the working source under
`work/src/metal2vulkan`, commit changes there, then use
`scripts/gpu-sources.sh save` to export them as a patch.

Do not edit ignored generated sources without saving a patch. Do not copy another device's
vendor driver into `/vendor`, replace the system ICD, or require root.

## Known optional-feature behavior

The existing patch `gpu/patches/metal2vulkan/0034-logicOp-and-dualSrcBlend-leave-the-floor.patch`
already makes `logicOp` and `dualSrcBlend` optional at the device floor. If a device reports
either feature absent, only pipelines requiring that capability should be refused. Do not
duplicate or weaken this patch.

## Next required measurements

Collect the following from the actual phone and iDroid app before changing the runtime floor:

1. Run the app once with GPU enabled and save **Share logs** immediately after failure.
2. Include `files/gpu-host.log` from the app's private files where available. Preserve the full
   first device-selection / device-feature report and the first `ERROR_DEVICE_LOST` with nearby
   lines.
3. Record the vendor driver version from the app log or a Vulkan device-properties query executed
   inside the same app process. Termux's separately linked Vulkan loader is not an equivalent
   test of the app's loader.
4. Record Vulkan API version, device name, driver ID/version, enabled extensions, feature chain,
   and format support queried by gpu-host.
5. Run iDroid with its GPU explicitly disabled as a control. Compare network behavior with GPU
   enabled and disabled.

## Safety and acceptance criteria

- Keep the existing CPU-rendering fallback available.
- Do not add absent Vulkan features to the enabled-device chain.
- Do not fake Vulkan version, feature bits, or format support.
- Do not treat `VK_ERROR_DEVICE_LOST` as a feature-floor failure. It occurs after device creation
  and needs a separate validation / driver-crash investigation.
- A GPU change is accepted only after build, unit/fixture tests, and sustained on-device
  rendering beyond the previous failure window with no device loss or corrupted surfaces.
- A network change is accepted only after DNS and TCP/HTTPS tests from multiple iOS applications,
  not merely a successful Safari page load.
- The user is on a non-rooted device; all proposed changes must remain in the app's userspace.
