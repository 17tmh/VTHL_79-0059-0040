# ThrottleController

## Copyright

```
// Copyright (c) 2024 J.M. Voith SE & Co. KG | VTHL
// All rights reserved.
//
// This source code is the property of:
// J.M. Voith SE & Co. KG | VTHL
// Schuckertstraße 15
// 71277 Rutesheim, Germany
//
// Unauthorized copying, distribution, modification, or any form of reuse of this material
// is strictly prohibited without prior permission from J.M. Voith SE & Co. KG | VTHL.
```

## Introduction

ThrottleController is a function block designed for Beckhoff PLCs and a suitable Beckhoff stepper motor terminal, enabling the operation of an adjustable, stepper motor-driven hydraulic throttle. The following figure shows the typical application.

![FileNotFound](./Docs/ThrottleController_TypicalApplication.png)

Features:
- Easy integration
- Complete handling of stepper motor terminal data including warnings and errors
- Compatible with any Beckhoff stepper motor terminal with Positioning Interface
- Ability to calibrate the motor against a mechanical stop

ThrottleController is provided as part of a sample project for Beckhoff Twincat 3 (Build 4024.55). In this project, it is possible to choose between the following two Beckhoff stepper motor terminals:
- [EL7031-0030](https://www.beckhoff.com/en-en/products/i-o/ethercat-terminals/el-elm7xxx-compact-drive-technology/el7031-0030.html)
- [EL7041](https://www.beckhoff.com/de-de/produkte/i-o/ethercat-klemmen/el-elm7xxx-kompakte-antriebstechnik/el7041.html)

## Interface and operation

### Function block illustration

![FileNotFound](./Docs/ThrottleController_IOs.png)

### Operation and internal state machine

![FileNotFound](./Docs/ThrottleController_StateMachine.png)

## Tools

- Files with the extension `*.uxf` are opended with the open-source tool`UMLet`: https://www.umlet.com/
  - This tool needs a Java Runtime Environment (JRE). Get it via software installation workflow.

## TODO

- MultiGateManager
  - Make use of state `Started` default and better introduce option `SkipStartedState` (inverted logic!)
  - Implementation of state `Started` may be overcopmlicated
  - Create own function block for every gate which handles `Run()` (DRY!)

- TerminalCoeAccessor:
  - Implement Terminal "Restore default parameters" by writing `0x64616F6C` to COE object `1011:01`
  - Verification of success may be a problem here...
  
- Introduce emergency stop:
  - Currently, in case of an error, Enable is simply set to FALSE
  - This causes a terminal error in case of an unfinished travel
  - Which in turn causes a strange sound plus - and maybe worse - loss of correct counter tracking
  - That is, after such an event Phase zero of the counter wil in general not correspond the the expected current values
  - Mitigation Ideas:
    - Was passiert, wenn ich während Positionierung Run = False mache?
    - Nimmt Execute weg. Was passiert? Fehler?
    - Das muss irgendwie von weiter oben gesteuert werden. Irgendwas, was selbst keinen Fehler haben kann?! Wirklich?
    - Die aktuelle Vorgehensweise mit `DisableUnconditionally()` ist definitiv falsch...