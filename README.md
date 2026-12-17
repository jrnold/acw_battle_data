# American Civil War Battle Data

[![DOI](https://img.shields.io/badge/DOI-10.6084%2Fm9.figshare.1515995-blue.svg)](https://doi.org/10.6084/m9.figshare.1515995)
[![Version](https://img.shields.io/github/v/tag/jrnold/acw_battle_data?sort=semver&label=version)](https://github.com/jrnold/acw_battle_data/tags)
[![Documentation](https://readthedocs.org/projects/acw-battle-data/badge/?version=latest)](http://acw-battle-data.readthedocs.io/en/latest/)
[![Data: ODC-BY 1.0](https://img.shields.io/badge/data-ODC--BY%201.0-lightgrey.svg)](https://opendatacommons.org/licenses/by/1-0/)
[![Text: CC BY 4.0](https://img.shields.io/badge/text-CC%20BY%204.0-lightgrey.svg)](http://creativecommons.org/licenses/by/4.0/)
[![Code: BSD 3-Clause](https://img.shields.io/badge/code-BSD%203--Clause-blue.svg)](LICENSE)

**Status: stable.** Data complete; corrections welcome.

## Download

Download the latest version from [figshare](https://figshare.com/articles/acw_battle_data/1515995). 

Please cite if you use this data.

## Install/Build

A current(ish) version of the data is available [here](http://acw-battle-data.readthedocs.io/en/latest/).

However, you may want to build the data from source. But realistically, I am writing this for future me.

Clone the repository to your machine,
```console
$ git clone  https://github.com/jrnold/acw_battle_data.git
```
[Invoke](http://www.pyinvoke.org/) is used for the workflow management.
The most common tasks is to build the data:
```console
invoke build
```

To see the all the available tasks,
```console
invoke --list
```

## Prerequisites

For python dependencies create and activate a [conda](http://conda.pydata.org/docs/using/envs.html#create-a-separate-environment) environment.

```shell
conda env create -f environment.yml
```

## Licenses

- Data: [ODC-BY 1.0](https://opendatacommons.org/licenses/by/1-0/).
- Documentation and other text: [CC-BY](http://creativecommons.org/licenses/by/4.0/).
- Code: [BSD 3-Clause License](LICENSE).
