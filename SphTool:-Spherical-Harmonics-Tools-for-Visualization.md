### 1. Github Repository
The github link for hosting the SphTool is:
[https://github.com/caiociardelli/gladm25](https://github.com/caiociardelli/gladm25)

Please follow the `README.md` for software usage.

This tool will use spherical harmonics expansion to interpolate values on the mesh grids with user defined resolution. It can mainly generate 3 types of data:
* horizontal slice at given depth
* vertical slice by start and end point
* 1d profile given latitude and longtidue

### 2. Disclamer:
If you only want to visualize GLAD-M25, for example, generationg depth slice or cross sections, to compare with other global tomographic models, please use start with this repository.

**Warning: This repocitory can only be used for visualization purpose. This software do not provide precise values of mantle velocity structure from GLAD, which may bring undesirable effects for waveform simulation**.

If you want to get precise values on the GLL mesh, or simulation seismic waves using SPECFEM, please be sure to check the wiki page of GLL models or binary model format.