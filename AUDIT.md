# Thermo Lookup – initial calculation audit

## Checks run

The embedded JavaScript was executed directly in a JavaScript runtime with a minimal DOM shim. The following built-in examples/test cases reproduced the expected values stated in the page's teaching guide:

- Water at 1 MPa and 200 °C: `v = 0.20602 m³/kg`, `u = 2622.3 kJ/kg`, `h = 2828.3 kJ/kg`, `s = 6.6956 kJ/(kg·K)`.
- Water at 100 kPa and `v = 0.5 m³/kg`: `x = 0.29469` (about 29.5%).
- Water at 5 MPa and 100 °C: compressed-liquid approximation `v ≈ 0.001043 m³/kg`, `h ≈ 419.17 kJ/kg`.
- Water at 750 kPa and 170 °C: classified as superheated vapor; calculation returned finite properties.
- Air isentropic compression from 300 K at pressure ratio 8: variable-specific-heat table path returned `T₂ ≈ 541.84 K`.
- Ideal air at 300 K and 100 kPa: `v = 0.861 m³/kg`, `ρ = 1.1614 kg/m³`.

## Limitations and release notes

These are functional and internal consistency checks, not a complete independent validation of every tabulated datum against a specific textbook edition. Water superheated data are limited to the pressure/temperature grid built into the page; compressed-liquid values are approximations using saturated-liquid properties at the same temperature. R-134a superheated properties are not implemented, and its saturation table has a limited range. Ideal-gas properties use included tables where available and constant-specific-heat approximations elsewhere. The van der Waals compressibility result is an estimate. Compare built-in tables and reference states with the exact textbook/edition used in the course before using results for graded work.
