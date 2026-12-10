# nns_annual with ERA5 forcing

The case `nns_annual` (northern North Sea, 59.33 N 1.28 E, 1998) with the meteorology from
ERA5, read from NetCDF with cf-input. Everything else - profiles, sea surface elevation,
pressure gradients, SST, fabm.yaml - comes from the case itself through the data folder
`stable` (`data: stable: ../../nns_annual`, used as `$stable/...`). Run another state of
gotm-cases with `gotm --data stable=/path/to/nns_annual`.

`era5_nns_annual.nc`: ERA5 hourly on single levels, 59.0-59.75 N, 1.0-1.75 E (4x4 points,
bilinear interpolation to the station), 1998-01-01 00 - 1999-01-02 00: u10 v10 t2m d2m mslp
sp tcc, and the accumulated tp e ssr str ssrd strd sshf slhf ewss nsss (amounts over the
hour ending at the time stamp, see time_bnds and cell_methods). Small negative values of
ssrd, ssr and tp (rounding noise of ERA5) are set to 0.

| GOTM input | ERA5 | |
|---|---|---|
| u10, v10 | u10, v10 | |
| airp | mslp | Pa |
| airt | t2m | K |
| hum | d2m | dew point, K |
| cloud | tcc | |
| precip | tp | m per hour / 3600 s |
| swr | ssrd | downward, J/m2 per hour / 3600 s |
| longwave_radiation | strd | downward, J/m2 per hour / 3600 s |

The accumulated variables are used as rates at the end of their hour (scale_factor
1/3600); converting them in cf-input from cell_methods and time_bnds is to come. The
turbulent fluxes (sshf, slhf, ewss, nsss) and net radiation are in the file for
air-sea tests.

Surface temperature against the observations in `sst_file.dat` (GOTM 8): bias -0.37 K,
rms 0.58 K (the case with its own meteorology: -0.18 K, 0.33 K).

Needs GOTM 8 built with NetCDF input (GOTM_NETCDF_INPUT, on by default).
