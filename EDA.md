# Utilities for EDA Tools Management

---

## Overview
This script provides a set of utilities to manage **Electronic Design Automation (EDA)** tools using environment modules. It simplifies the process of activating, deactivating, and managing EDA tools in a modular environment. The script is designed to work with either a **system-wide configuration** or a **local configuration file** (user dependet or project dependent, you can use different tools for different projects), depending on the user's setup.

> [!NOTE]
> **It is strongly advised to create a per project configuration file** to avoid conflicts between different projects requiring different EDA tools versions.

> [!NOTE]
> **THEY ARE MUTUALLY EXCLUSIVE** with the proxies function.

---

## Features
- **Activate EDA Tools**:
  - Automatically loads the required environment modules for EDA tools.
  - Supports both system-wide and local configurations.

- **Deactivate EDA Tools**:
  - Unloads all currently loaded modules to reset the environment.

- **Show Loaded EDA Tools**:
  - Displays a list of currently loaded modules.

- **Show Available EDA Tools**:
  - Lists all available modules for EDA tools.

---

## Environment Variables
- **`CAD_PROGRAMS`**: Path to the directory containing EDA tools and environment modules.
  - Default: `/software` or `/eda`.
- **`MODULEPATH`**: Path to the directory containing module files.
  - Default: `${CAD_PROGRAMS}/env_modules/`

---

## Functions

### 1. `activate_eda_tools`
Activates the EDA tools environment by sourcing the appropriate setup file:
- If a local `eda_tools_setup` file exists in the current working directory, it will be used.
- Otherwise, the system-wide configuration file located at `${CAD_PROGRAMS}/env_modules/eda_tools_setup` will be used.

***IMPORTANT*** If you want a custom user-based setup for EDA tools, modity the file [EDA tool setup file](https://github.com/cad-polito-it/env_modules/blob/293d2a69e4e19e243f4787fc4f2a67abb89aaba8/eda_tools_setup) and copy in your project folder.

**Usage**:
```bash
$ activate_eda_tools
```

### 2. deactivate_eda_tools
Deactivates the EDA tools environment by purging all loaded modules. Usage:
**Usage**:
```bash
$ deactivate_eda_tools
```

### 3. show_loaded_eda_tools
Displays a list of currently loaded modules and provides a hint on how to unload specific modules. Usage:
```bash
$ show_loaded_eda_tools

Currently Loaded Modulefiles:
 1) cadence/edi/14.13_000       12) mentor_graphics/questa_cdc_fml/10.3d_2  23) synopsys/fc/2022.12-SP6         34) synopsys/primesim_ra/2022.06-SP2a
 2) cadence/ic/23.10_020        13) mentor_graphics/questa_codelink/10.4_1  24) synopsys/fm/2022.12             35) synopsys/primesim_xa/2022.06-SP2
 3) cadence/indago/18.03_001    14) mentor_graphics/questa_infact/10.3d_2   25) synopsys/hsimplus/2022.06-SP2   36) synopsys/primetime/2023.12-SP4
```
### 4. show_available_eda_tools
Lists all available modules for EDA tools. Usage:
```bash
$ show_available_eda_tools

------------------------------------------------------------------- /software/env_modules --------------------------------------------------------------------
cadence/edi/14.13_000       cadence/xcelium/18.03_010               siemens/tessent/2022.3             synopsys/spyglass/2023.12-SP1   synopsys/zoix/2024.09
cadence/ic/23.10_020        cadence/xcelium/23.03_007               synopsys/coretools/2022.12         synopsys/starrc/2022.12
cadence/incisive/14.10_004  mentor_graphics/questa_cdc_fml/10.3d_2  synopsys/esp/2022.12               synopsys/syn/2022.12
cadence/incisive/15.20_058  mentor_graphics/questa_codelink/10.4_1  synopsys/fc/2022.12-SP6            synopsys/syn/2022.12-SP7-3

```