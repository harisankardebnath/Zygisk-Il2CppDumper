# REVERSE Package Selector

A standalone KernelSU WebUI settings module.

- Stores one validated Android package name in `/data/adb/reverse_package_selector/package_name`.
- Provides save and clear controls in the WebUI.
- Does not attach to, inspect, inject into, or modify the selected app.

Install using the KernelSU Manager. Open the module's WebUI from the module card. The WebUI requires a KernelSU-compatible manager that exposes the `ksu.exec` JavaScript API. Magisk can install the module package, but its manager does not provide this KernelSU WebUI interface.

Build: GitHub Actions → Build Package Selector WebUI.
