# Setups for GOTM 8

The setups here need GOTM 8: they use settings GOTM 7 does not know (e.g. `massflux`,
`data`, NetCDF inputs with `variable`). The configuration format is still version 7 -
the version only changes when a version 7 file would no longer be read correctly - so
GOTM 7 stops on these files with an error naming the unknown setting. Tests of GOTM 7
skip this folder; tests of GOTM 8 run all setups.

| Setup | What it shows |
|---|---|
| `free_convection` | a stratified column cooled at the surface, without wind; `gotm_massflux.yaml` with the convective mass flux (EDMF) |
| `nns_annual` | the case `nns_annual` with ERA5 meteorology (NetCDF, cf-input); all other data from `../../nns_annual` through the data folder `$stable` |
