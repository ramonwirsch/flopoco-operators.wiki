When needing the VHDL implementation / a synthesizable implementation, actual Flopoco-generated files are needed with specific file and module names.
These are mostly build by [Flopoco5](https://gitlab.com/flopoco/flopoco) with parameters like the following example for the Add/Sub operator:

`flopoco name=FPAdd_sp_6cyc target=kintex7 clockEnable=1 frequency=300 outputFile=FPAdd_sp_6cyc.vhdl FPAdd wE=8 wF=23`

The module & file names follow the principle of [Flopoco operator name]_[numberFormat]_[latency]cyc. Possibly suffixed with the target architecture for which they are optimized. Different variants with different latencies need to be obtained by choosing different frequencies as that is how Flopoco works.

This is currently only for single-precision, hence wE=8 (exponent bits), wF=23 (fractional bits). And the undocumented clockEnable option needs to be set to 1. If the CMakeSources.txt file and sv_dpi placeholder module names are changed to match, other names are possible, though they should still identify the operator that was built, its latency and number format in the file name to avoid confusion.

