# Changelog — CadmusPwr Linux

---

## [1.0.2] — 2026-05-26

### Added

- **CPU package temperature prioritization** — graph now shows the actual CPU temperature (`x86_pkg_temp` or `cpu-thermal`) instead of the first thermal zone found (which was often a motherboard `acpitz` sensor)
- **Graph title clarification** — temperature graph renamed from `"TEMPERATURE"` to `"CPU TEMPERATURE"` to eliminate user confusion about which sensor is being displayed
- **`get_cpu_package_temp()` helper function** — centralized logic for selecting the correct thermal zone with priority: `x86_pkg_temp` > `cpu-thermal` > any zone containing `"cpu"` > fallback to first zone

### Changed

- **Temperature graph data source** — `push_history()`, `on_draw_temp_graph()`, and `on_draw_zoom_graph()` now call `get_cpu_package_temp()` instead of blindly using `zones[0].temp_c`
- **Temperature card unchanged** — all thermal zones still displayed in the temperature card for complete system visibility (users see both CPU and motherboard sensors)

### Improved

- **Thermal accuracy** — users no longer see a steady motherboard temperature while their CPU is actually running hotter; graph now reflects real CPU thermals
- **User experience** — graph title now clearly indicates it shows CPU temperature, preventing misinterpretation

### Fixed

- **Graph showing wrong temperature** — on systems with multiple thermal zones where `acpitz` appeared before `x86_pkg_temp` in directory enumeration, the graph incorrectly displayed motherboard temperature instead of CPU package temperature

---

## [1.0.1] — 2026-05-26

### Changed

- **`read_u64` parse validation** — now accepts trailing spaces before newline (some kernel versions write `"123 \n"`); previously rejected valid sysfs values on certain kernels
- **Thermal zone path handling** — `temp_path` now cached during discovery instead of rebuilding on every update; eliminates repeated directory scans and `snprintf` calls
- **Heatmap row calculation** — ceiling division formula `(n + COLS - 1) / COLS` replaces incorrect direct `COLS` usage; ensures correct row count for partially filled grids
- **`tdp_path` buffer size** — increased from hardcoded 256 to `PATH_BUF` (512) for consistency with all other sysfs paths

### Improved

- **Per-core power estimation documentation** — physics model (`P ∝ activity × V² × f`) and squared-frequency approximation explained inline
- **`read_proc_stat` formatting** — long `sscanf` split across multiple lines for readability and easier maintenance
- **Heatmap column constants** — `HEATMAP_COLS_WIDE` (16), `HEATMAP_COLS_MEDIUM` (8), `HEATMAP_COLS_NARROW` (4) replace magic numbers
- **`cpu_util_diff` marked `static inline`** — small performance optimisation
- **`update_thermal` simplified** — uses cached `temp_path` instead of re-scanning `/sys/class/thermal` each iteration

### Fixed

- None in this release

---

## [1.0.0] — 2026-04-08

Initial release.

### Added

- Package, core, DRAM, and uncore power via Intel RAPL (`/sys/class/powercap/intel-rapl:*`) — all sub-domains are direct hardware readings, no estimation
- TDP watts and TDP% from `constraint_0_power_limit_uw`
- Per-core frequency from `cpufreq/scaling_cur_freq` for all logical CPUs
- Per-core utilisation from `/proc/stat` diffed between samples
- Per-core estimated power distributed by `util × (freq / max_freq)²` from RAPL core budget
- CPU temperature from all matching thermal zones (`x86_pkg_temp`, `acpitz`, `cpu-thermal`)
- Thermal throttle detection and warning banner — triggers at 100 °C
- 60-second rolling graphs for package power, temperature, and utilisation with HUD aesthetic (glow, scanlines, corner brackets)
- Click-to-zoom: any graph expands to full width
- Per-core row view with segmented VU-meter bars
- Per-core heatmap view with green → amber → red interpolation
- Dark / light theme toggle with full CSS hot-swap via GString
- Pause / resume data collection
- Adjustable refresh rate: 250 ms / 500 ms / 1 s / 2 s via toolbar slider
- `APP_NAME` / `APP_VERSION` / `APP_SUBTITLE` constants — rename the app in one place
- `PATH_BUF` constant — all sysfs path buffers use one consistent size (512 bytes)
- `<inttypes.h>` / `SCNu64` format macros for correct portable `uint64_t` scanning from `/proc/stat`
- `Makefile` with `make`, `make install`, `make desktop`, `make update-icon-cache`, `make udev`, `make uninstall`, `make clean`, `make help`
- `make udev` writes `/etc/udev/rules.d/99-rapl.rules` for permanent RAPL permissions
- `.build/` hidden build directory — prevents Spotlight/IDE indexing of intermediate files
- MIT licence

### Fixed (from development iterations)

- `CoreDrawData` heap allocations tracked in a `GPtrArray` and freed in `on_window_destroy` — no memory leak on exit
- `GtkCssProvider` properly `g_object_unref`'d on window destroy
- Timer correctly stopped via `g_source_remove` before `gtk_main_quit`
- `apply_theme` uses `GString` instead of a fixed-size buffer — safe against long CSS rule additions
- `closedir` always called in all `discover_*` functions regardless of loop exit path
- All `strncpy` calls correctly NUL-terminate the destination buffer
- `gtk_widget_destroy` called on error dialog after `gtk_dialog_run`
- Inline Makefile comment removed from `Icon=` echo line — was being written literally into the `.desktop` file, breaking icon resolution
- `StartupWMClass` added to generated `.desktop` — fixes duplicate icon issue in GNOME
