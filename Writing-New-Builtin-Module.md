Writing New Builtin Module
==========================

This document provides a guide on how to write a builtin module for IoT.js.

Contents:

* Writing Builtin JavaScript Module
* Writing Native Module Builtin
  - Using native module in JavaScript module
  - Registering native module
  - Native handler
    * Arguments and Return
    * Wrapping native object with JS object
    * Callback

You can see more information on the [Optimization Tips](Optimization-Tips.md) page.

It will be easier to write a new IoT.js module if you have background on:

- [Node.js module](https://nodejs.org/api/modules.html) (for writing IoT.js JavaScript module)
- [Node.js native addon](https://nodejs.org/api/addons.html) (for writing IoT.js native module builtin)

