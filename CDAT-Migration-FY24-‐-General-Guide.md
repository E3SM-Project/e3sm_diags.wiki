#  CDAT Migration FY24 - General Guide

**DRAFT**

## Overview

This is a general guide on how to refactor diagnostic sets. It will cover how to get started, how to refactor code (generally), and how to perform regression testing.

* [GitHub Project Tracker](https://github.com/orgs/E3SM-Project/projects/6?query=is%3Aopen+sort%3Aupdated-desc)
  * This project tracker is used to map out progress and milestones.
* Root Development Branch: [cdat-migration-fy24](https://github.com/E3SM-Project/e3sm_diags/tree/cdat-migration-fy24) 
  * This branch stores all of the developmental work for this task. We will merge this branch progressively into `main` when sets are refactored and pass regression testing.

## Getting Started

1. Checkout the CDAT migration development branch
    * `git checkout cdat-migration-fy24`
2. Create a branch stemming from `cdat-migration-fy24`
    * `git checkout -b refactor/<ISSUE#>-<SET-NAME>`
    * Example: `git checkout -b refactor/658-lat-lon-set`
3. Create the development conda environment for your branch
    * `mamba env create -f conda-env/dev.yml -n e3sm_diags_dev_658`
4. Install the local development version of `e3sm_diags` for your branch
    * `python -m pip install .`
    * This ensures supplementary files are installed (e.g., `.cfg` files).
    * **WARNING, if you make any changes to supplementary files AND/OR run e3sm_diags via CLI, you must repeat this command for those changes to be reflected in your environment.**
5. Setup a test script(s) for the set you are refactoring
   * Running a test script provides quicker feedback with your code. 
   * For example, I used [`ex1.py`](https://github.com/E3SM-Project/e3sm_diags/blob/main/examples/ex1-model_ts-vs-model_ts/ex1.py) for refactoring the lat_lon set.
   * Additionally, I combine test scripts with VS Code's debugging capabilities to step through the code for real-time feedback. This results in an even more efficient development experience, compared to waiting for things to break or writing print/logger statements everywhere.
6. Create a draft pull request early using `cdat-migration-fy24` as the base branch

## The Refactoring Process

Look at this [`Google Doc`](https://docs.google.com/document/d/1JDTnJSCesDe55CG9EhFGGOCXOO8jwAs4-EVNzVd7UBw/edit#bookmark=id.3exx6ibw3z70) for an overview of each diagnostic set. 

Here's my process for refactoring the lat_lon set ([PR #677](https://github.com/E3SM-Project/e3sm_diags/pull/677)):

1. The core components of a set consist of a driver, plotter, viewer, and some utilities.
   * We'll figure out how to refactor the viewer at a later time in [#628](https://github.com/E3SM-Project/e3sm_diags/issues/628).
2. Analyze the core components for any direct code or utility imports that use CDAT and make an outline
   * [Example outline](https://github.com/E3SM-Project/e3sm_diags/issues/658)
3. Plan how you will refactor the CDAT portions
   * If possible, write failing unit tests beforehand to cover edge cases (test-driven development)
4. Create new files that will store refactored versions of code (if it doesn't exist already)
   * For example, `dataset_xr.py` is a refactored version of `dataset.py`
5. Start implementing refactored code with Xarray/xCDAT 
   * Focus new implementations for CDAT logic first
   * Reuse general classes and utilities like `dataset_xr.Dataset` and functions in `metrics.py`, `io.py`, `regrid.py
6. Clean up the implementations, if possible.
   * Sometimes legacy code is not written efficiently or is hard to understand.
   * Otherwise just focus on refactoring core CDAT logic and write a TODO: statement to get back to refactoring later if possible.
   * This is risky if you are not confident in your implementation since the codebase has minimal unit test coverage (potential unintentional behaviors, side-effects or regression)
6. Run your test scripts to get feedback (recommended with VS Code's debugger)
   * Read the stack trace, understand how new code is behaving, fix any issues
7. Repeat all prior steps until the diagnostic set can produce metrics and plots

## Regression Testing
Regression testing is performed after your refactored code is able to produce metrics and plots for the diagnostic set.
`auxiliary_tools/issue-658-compare-metrics.py` compares the `.json` of the dev branch against `main`

Overview of this script:
  1. Takes two paths for `.json` files, one for the dev branch and the other for `main`.
  2. It compares the absolute 
  3. Produce an Excel sheet listing the absolute and relative differences for the metrics of each variable
  4. Pinpoint the highest differences (if any) and try debugging why this is happening (again VS Code really helps here).
    - Absolute diff threshold 10^-e5 (0.00001) and relative diff threshold is 10^e-1 (>= 0.01, also >=1% in percentage terms)
    
  

## Regression Testing
It is really difficult to unit test an entire set from end-to-end, especially since there are no unit tests to start with.
We are mainly relying on regression testing by comparing the metric outputs between diagnostic runs. 

## General Tips

### VS Code
1. Follow this guide for getting started with [VS Code](https://xcdat.readthedocs.io/en/stable/contributing.html#get-started) with the recommended extensions. Also grab [Remote SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) to use VS Code with remote machines via SSH.
2. If you are using VS Code, open the `e3sm_diags.code-workspace` file which automatically configures VS Code for you.
3. Create your mamba development environment (should be done already if you followed "Getting Started")
4. Configure VS Code with your mamba environment
   - https://code.visualstudio.com/docs/python/environments#_working-with-python-interpreters

### Development and Debugging with VS Code
VS Code offers the ability to [debug](https://code.visualstudio.com/Docs/editor/debugging) by stepping through the code stack in real-time.
By installing the Python extension, you will automatically have access to this feature. I use this feature a lot with test scripts that call the e3sm_diags package.