# Roadmap

The items provided below are ordered arbitrarily and pending priority identification.

### 1. Logging support in generated SDK
* Applicable for snappi / gosnappi
* Enables logging API requests / response and other information that may be needed for debugging
* Allow users to control the logging options (e.g. level, file, etc.) and integrate seamlessly with logger used in projects using snappi / gosnappi

### 2. Instrumentation support in generated SDK
* Applicable for snappi / gosnappi
* Exercise standard approach for embedding instrumentation code using OTLP
* Enable co-relation of instrumentation data between client and server

### 3. Performance CI for generated SDK
* Applicable for snappi / gosnappi
* Track performance regression in generated SDK upon new release
* Maintain CDF plots per release

### 4. Support for typing in generated SDK
* Applicable for snappi
* Incorporate typing for all snappi objects and their properties / methods
* Deprecate support for Python 2.7, since it has poor typing support
* This enables better intellisense in code editors, which is missing today