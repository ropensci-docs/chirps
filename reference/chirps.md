# API Client for CHIRPS and CHIRTS

Provides access to Climate Hazards Center (CHC) datasets including
CHIRPS v3, CHIRPS v2, CHIRTS-daily and CHIRTS-ERA5, read directly from
the CHC server. 'CHIRPS' is a quasi-global (60°S to 60°N for v3)
high-resolution (0.05 arc-degrees) rainfall data set, which incorporates
satellite imagery and in-situ station data to create gridded rainfall
time series for trend analysis and seasonal drought monitoring. 'CHIRTS'
is a quasi-global (60°S to 70°N), high-resolution data set of daily
maximum and minimum temperatures. Data are returned as rasters or as
time series for points and polygons, ready for climate indices with the
'climatrends' package. For more details on CHC datasets please visit
their official home page <https://www.chc.ucsb.edu/data>.

## Note

While [chirps](https://CRAN.R-project.org/package=chirps) does not
redistribute the data or provide it in any way, we encourage users to
cite Funk et al. (2015) when using CHIRPS and Funk et al. (2019) when
using CHIRTS.

Funk et al. (2015). Scientific Data, 2, 150066.
[doi:10.1038/sdata.2015.66](https://doi.org/10.1038/sdata.2015.66)

Funk et al. (2019). Journal of Climate, 32(17), 5639-5658.
[doi:10.1175/JCLI-D-18-0698.1](https://doi.org/10.1175/JCLI-D-18-0698.1)

## See also

**Useful links:**

- "JOSS paper:":

  [doi:10.21105/joss.02419](https://doi.org/10.21105/joss.02419)

- "Development repository:":

  <https://github.com/ropensci/chirps>

- "Static documentation:":

  <https://docs.ropensci.org/chirps/>

- "Report bugs:":

  <https://github.com/ropensci/chirps/issues>

- "CHC website:":

  <https://www.chc.ucsb.edu>

## Author

Kauê de Sousa and Adam H. Sparks and Aniruddha Ghosh
