This page collects all the "official" changes to CN24 in chronological order.

**CN24 v1.2.0** *not released yet*
* Added dropout implementation
* Changed weight update formula, now independent of batch size
* Fixed slightly offset localized error function when using patchwise training
* Changed image size compensation method, hyperparameters are now comparable between FCN and patch training
* Fixed a bug that caused the first testing sample to be skipped
* CN24 now displays the current branch and commit SHA1 on startup
* Added support for Intel OpenCL SDK

**CN24 v1.1.1**
* Fix float parsing bug in ConfigParsing

**CN24 v1.1.0**
* Added preliminary support for hybrid training

**CN24 v1.0.2**
* Fixed gradient check for non-default localized error functions

**CN24 v1.0.1**
* Fixed issue #17: Path to OpenCL kernels invalid if working directory != build directory

**CN24 v1.0.0**
* This is the first public release of CN24. Enjoy!