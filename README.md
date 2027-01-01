# fbf-data

Research data used by the studies and tests of [`fbf-core`](https://github.com/Raikuro/fbf-core).
It is third-party material, kept apart from the code. This repository holds data files and no program: a
checkout of `fbf-core` downloads them.

## Where the data comes from

- The monthly series of returns, inflation, and CAPE, the federal funds rate to 2021-12 (before
  1954-07, a short-term yield), and the Part 52 scenarios were compiled by Karsten Jeske ("Big ERN"),
  the author of the [Safe Withdrawal Rate Series](https://earlyretirementnow.com/).
- CAPE is the measure of [Robert Shiller](http://www.econ.yale.edu/~shiller/data.htm). His files give it
  from 1881, and the origin of the earlier values is not known.
- The federal funds rate from 2022-01 on is the [FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS)
  series of FRED, Federal Reserve Bank of St. Louis.

- The data of the articles, in `data/inputs/articles/<last month>/`, is a reconstruction of the data that the
  author had when each one was published: the author's returns of 2022, deflated with the consumer price index
  of that date. The index is
  [CPIAUCNS](https://alfred.stlouisfed.org/series?seid=CPIAUCNS) or
  [CPIAUCSL](https://alfred.stlouisfed.org/series?seid=CPIAUCSL) of ALFRED, Federal Reserve Bank of St. Louis, whose
  source is the U.S. Bureau of Labor Statistics. The original files of the author are not available.

The authors have not reviewed or endorsed this project. This repository grants no license over
their data; the rights stay with them.

What each file holds, and its limits, is in
[`DATASETS.md`](https://github.com/Raikuro/fbf-core/blob/main/DATASETS.md) of `fbf-core`. Most
series have a `*.provenance.json` file next to them, with their source, number of observations, and hash.

## How to get it

In a checkout of `fbf-core`, run `tools/fetch_data.py`. It downloads the version that Core needs,
checks every hash, and puts each file in the same path that it has here.

To check a copy of this repository: `sha256sum --check SHA256SUMS`.

## Versions

Each version is a tag, `v1`, `v2`, and so on. A published tag never changes. To publish a version,
change the files, their provenance, and `SHA256SUMS`, and add a new tag; then update the version
in `fbf-core`, with the hashes and the values that its provenance tests expect.
