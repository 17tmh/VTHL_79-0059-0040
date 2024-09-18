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
