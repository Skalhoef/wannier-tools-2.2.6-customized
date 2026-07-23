# WannierTools 2.2.6 — All-Band Bulk Cube Output

A customized version of [WannierTools](https://www.wanniertools.org/) 2.2.6 that writes **all Wannier bands** during a three-dimensional bulk cube calculation.

## Overview

In the original implementation, the `KCUBE_BULK` calculation writes only four energy bands around the number of occupied bands:

```text
Numoccupied - 1
Numoccupied
Numoccupied + 1
Numoccupied + 2
```

This customization changes the cube-mode output to include every band in the Wannier tight-binding Hamiltonian:

```text
1, 2, ..., Num_wann
```

The change is useful when the complete bulk band structure is needed throughout a three-dimensional region of reciprocal space rather than only near the Fermi level.

## What Changed

The only modified source-code file is [`wt-2.2.6/src/ek_bulk.f90`](wt-2.2.6/src/ek_bulk.f90).

The customized `ek_bulk_cube` routine now:

- stores bands `1` through `Num_wann`;
- writes all corresponding energies to `bulkek_cube.txt`; and
- generates a descriptive column heading for each band, such as `E(band1)`, `E(band2)`, and so on.

The line-mode and plane-mode bulk-band calculations are unchanged.

## Output Format

The generated `bulkek_cube.txt` file contains:

1. the dimensions of the k-point mesh (`Nk1`, `Nk2`, and `Nk3`);
2. six k-point coordinate columns (`kx`, `ky`, `kz`, `k1`, `k2`, and `k3`); and
3. one energy column for each of the `Num_wann` bands.

The output header has the following general form:

```text
# kx  ky  kz  k1  k2  k3  E(band1)  E(band2)  ...  E(bandN)
```

where `N = Num_wann`.

> [!NOTE]
> Writing every band increases the size of `bulkek_cube.txt`, particularly for large Wannier bases or dense three-dimensional k-point meshes.

## Building

WannierTools requires a Fortran compiler together with BLAS and LAPACK. MPI builds are also supported.

```bash
cd wt-2.2.6/src
cp Makefile.gfortran Makefile
make
```

Choose a different supplied Makefile when using another compiler or an MPI configuration. After a successful build, the executable is copied to `wt-2.2.6/bin/`.

For complete installation instructions, see [`wt-2.2.6/INSTALL`](wt-2.2.6/INSTALL).

## Usage

Configure a cube-mode bulk-band calculation in `wt.in` by enabling:

```text
BulkBand_cube_calc = T
```

Define the k-space region with the `KCUBE_BULK` block and set the mesh dimensions using `Nk1`, `Nk2`, and `Nk3`. Run WannierTools normally; the complete all-band result will be written to:

```text
bulkek_cube.txt
```

See the examples under [`wt-2.2.6/examples`](wt-2.2.6/examples) and the official [WannierTools documentation](https://wannier-tools.readthedocs.io/) for detailed input-file guidance.

## Upstream Project

WannierTools is an open-source package for studying topological materials using Wannier tight-binding models. The original project is developed by QuanSheng Wu and contributors:

- [WannierTools website](https://www.wanniertools.org/)
- [Upstream GitHub repository](https://github.com/quanshengwu/wannier_tools)
- [Upstream documentation](https://wannier-tools.readthedocs.io/)

This repository is an independent customization of version 2.2.6 and is not an official upstream release.

## Citation

If you use WannierTools in research, please cite:

> Q. Wu, S. Zhang, H.-F. Song, M. Troyer, and A. A. Soluyanov,
>
> “WannierTools: An open-source software package for novel topological materials,”
>
> *Computer Physics Communications* **224**, 405–416 (2018).
>
> [https://doi.org/10.1016/j.cpc.2017.09.033](https://doi.org/10.1016/j.cpc.2017.09.033)

Additional citation guidance is available in the [bundled upstream README](wt-2.2.6/README.md).

## License

WannierTools is distributed under the GNU General Public License v3.0. See [`wt-2.2.6/LICENSE`](wt-2.2.6/LICENSE) for the full license text.
