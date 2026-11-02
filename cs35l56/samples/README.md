# CS35L56 Sample Applications

## Introduction

This directory contains various sample applications demonstrating a wide variety of the CS35L56's chip/driver functionality. Several target platform and application architectures are shown, with baremetal and zephyr applications targeting a STM32 NUCLEO-F401RE board and an application targetting a CL_MCU board demonstrated.

## Building/Flashing the Sample Applications

All sample applications can be compiled using a unified makefile in the cs35l56/samples directory. This makefile takes in the target platform and target project as parameters for compilation.

For example, building the baremetal "basic_sample" sample application for CS35L56:

```
make baremetal PROJECT=basic_sample
```

This will build the basic_sample application and store the generated .elf file in build/baremetal.elf

Similarly, for building the zephyr "sample_app" sample application for CS35L56:

```
make zephyr PROJECT=sample_app
```

This will build the sample_app zephyr application and store the generated .elf file in build/zephyr/sample_app/zephyr/baremetal.elf

Regardless of project target, once the .elf file is generated it can be flashed to the target platform using a tool such as openOCD, or using west if building the zephyr samples.

Currently supported sample applications can be seen from the samples directory structure.

## Zephyr Applications

In addition to compiling to target the NUCLEO-F401RE, further information about using west and individual python tool scripts to compile zephyr applications can be found in individual application READMEs so that other hardware platforms can be targeted with minimal software changes.
