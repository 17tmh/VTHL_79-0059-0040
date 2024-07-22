# ThrottleController

## Introduction

- `ThrottleController` is a function block for Beckhoff PLC written for project `RIMU` in 2024.
- It allows to control the position of a hydraulic throttle with the help of a stepper motor.

## Tools

- Files with the extension `*.uxf` are opended with the open-source tool`UMLet`: https://www.umlet.com/

## Overview

![](./Docs/ThrottleController_IOs.png)

- Input:
  - `StepperTerminal`: Function block to implement interface `IStepperTerminal`
  - 

- Output:

## TODO

- MultiGateManager
  - Make use of state `Started` default and better introduce option `SkipStartedState` (inverted logic!)
  - Implementation of state `Started` may be overcopmlicated
  - Create own function block for every gate which handles `Run()` (DRY!)

- TerminalCoeAccessor:
  - Implement Terminal "Restore default parameters" by writing `0x64616F6C` to COE object `1011:01`
  - Verification of success may be a problem here...