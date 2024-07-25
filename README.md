# ThrottleController

## Introduction

- **ThrottleController** is a function block for Beckhoff PLC written for project `RIMU` in 2024.
- It allows to control the position of a hydraulic throttle with the help of a stepper motor.

## Tools

- Files with the extension `*.uxf` are opended with the open-source tool`UMLet`: https://www.umlet.com/
  - This tool needs a Java Runtime Environment (JRE). Get it via software installation workflow.

## Overview

![](./Docs/ThrottleController_IOs.png)

- Input:
  - `StepperTerminal`: Function block that implements the interface `IStepperTerminal` (Interface to terminal IO-data) [used only in first cycle].
  - `StepperTerminalEthercatMasterNetId`: EtherCAT Master NetId of used stepper terminal [used only in first cycle].
  - `StepperTerminalEthercatSlaveAddress`: EtherCAT Slave Address of used stepper terminal [used only in first cycle].
  - `WriteCoeParametersDuringInitialization`: Specifies whether the internal CoE parameters are written to the terminal during initialization [used only in first cycle].
  - `Init`: Signal to start initialization.
  - `Calibrate`: Signal to start calibration.
  - `Run`: Signal to activate positioning.
  - `Reset`: Signal (rising edge) to perform ThrottleController reset in case of error.
  - `ResetHard`: Signal (rising edge) to perform ThrottleController reset in any case. Must be low for any other action.
  - `ThrottlePositionTarget`: Target position for the throttle.
  
- Output:
  - `StepperTerminalData`: Complete data (input and output) of input `StepperTerminal`. 
  - `State`: State of ThrottleController as `ENUM`
  - `StateName`: State of ThrottleController as human readable `STRING`.
  - `HasError`: True if ThrottleController is in error state
  - `ErrorID`: Full ID of the error (including errors in submodules).
  - `ErrorMessage`: Error message of the error in the top module.
  - `Error`: Complete error as a linked list of elements of type `ErrorFull`.
  - `ThrottlePositionActual`: Actual position of the throttle.

## TODO

- MultiGateManager
  - Make use of state `Started` default and better introduce option `SkipStartedState` (inverted logic!)
  - Implementation of state `Started` may be overcopmlicated
  - Create own function block for every gate which handles `Run()` (DRY!)

- TerminalCoeAccessor:
  - Implement Terminal "Restore default parameters" by writing `0x64616F6C` to COE object `1011:01`
  - Verification of success may be a problem here...