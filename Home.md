CESM1-1-CAM5-CMIP5 (which I think is actually the same data that was produced for the Decadal Prediction Large Ensemble Project; DPLE) didn't archive precipitation.

In terms of options for our analysis of November rainfall, the observational record spans 1900-2021 so assuming there's no long term trend in November precipitation we could analyse the following datasets.

### CAFE

- CAFE-f6: 34,944 samples (96 members, 52 initial dates spanning 1995-2020, 7 independent lead times)

### DCPP (CMIP6)

- CanESM5: 15,960 samples (40 members, 57 initial dates spanning 1961-2017, 10-3=7 independent lead times)
- NorCPM1: 10,440 samples (20 members (`i1` and `i2`), 58 initial dates spanning 1960-2018 (1987 missing one member so is excluded), 11-2=9 independent lead times)
- MPI-ESM1-2-LR [on ESGF]: 6,944 samples (16 members, 62 initial dates spanning 1960-2021, 10-3=7 independent lead times)
- EC-Earth-Consortium: 6,195 or 4,130 samples (10 or 15 (`r[6-10]i2`) members, 59 initial dates spanning 1960-2018, 10-3=7 independent lead times)
- HadGEM3-GC31-MM: 5,900 samples (10 members, 59 initial dates spanning 1960-2018, 11-1=10 independent lead times)
- MIROC6: 4,130 samples (10 members, 59 initial dates spanning 1960-2018, 10-3=7 independent lead times)
  - ESGF: 4,340 samples (10 members, 62 initial dates spanning 1960-2021, 10-3=7 independent lead times)
- IPSL-CM6A-LR: 3,990 samples (10 members, 57 initial dates spanning 1960-2016, 10-3=7 independent lead times)
- BCC-CSM2-MR: 3,024 (8 members, 54 initial dates spanning 1961-2014, 10-3=7 independent lead times)
- MPI-ESM1-2-HR: 2,065 samples (5 members, 59 initial dates spanning 1960-2018, 10-3=7 independent lead times)
  - ESGF: 4,130 samples (10 members, 59 initial dates spanning 1960-2018, 10-3=7 independent lead times)
- CMCC-CM2-SR5: 2,065 (5 members, 59 initial dates spanning 1960-2018, 10-3=7 independent lead times)
  - ESGF: 4,200 (10 members, 60 initial dates spanning 1960-2019, 10-3=7 independent lead times)
- MRI-ESM2-0: 1,800 samples (10 members, 60 initial dates spanning 1960-2019, 6-3=3 independent lead times)
  - ESGF: A (small) assortment of missing runs
- FGOALS-f3-L [on ESGF]: (3 members, 57 initial dates spanning 1960-2016)

### CESM2 Large Ensemble

12,100 samples (100 members, 121 years spanning 1900-2021)

### historical (CMIP6)

https://pcmdi.llnl.gov/CMIP6/ArchiveStatistics/esgf_data_holdings/CMIP/index.html

- EC-Earth3: 12,045 (73 members, 165 years spanning 1850-2014)
- CanESM5: 10,725 (65 members, 165 years spanning 1850-2014)
- 