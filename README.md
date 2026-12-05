[![Build Status](https://github.com/pqrs-org/cpp-filesystem/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-filesystem/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-filesystem/blob/main/LICENSE.md)

# cpp-filesystem

Utilities of filesystem.

## Requirements

cpp-filesystem depends the following classes.

- [pqrs::gsl](https://github.com/pqrs-org/cpp-gsl)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
