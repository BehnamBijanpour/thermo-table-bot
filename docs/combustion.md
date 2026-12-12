# Combustion Table Properties

Thermo Table Bot v2.0.0 introduces a dedicated combustion-table module for the molar thermodynamic properties of selected chemical species.

## Scientific reference

The module uses Table A.9 from Claus Borgnakke and Richard E. Sonntag, *Fundamentals of Thermodynamics*, 8th Edition (formerly Van Wylen).

The production data are private; this document describes the available quantities and their interpretation without reproducing the reference table.

## Supported species

| Species | Name |
|---|---|
| N₂ | Molecular nitrogen |
| N | Atomic nitrogen |
| O₂ | Molecular oxygen |
| O | Atomic oxygen |
| CO₂ | Carbon dioxide |
| CO | Carbon monoxide |
| H₂O | Water vapor |
| OH | Hydroxyl radical |
| H₂ | Molecular hydrogen |
| H | Atomic hydrogen |
| NO | Nitric oxide |
| NO₂ | Nitrogen dioxide |

These twelve species belong to the combustion module, independently of the eight substances supported by the thermodynamic state-property module.

## Inputs and returned quantities

Select a chemical species and enter its temperature in kelvin. The documented table range is 0–6000 K; values outside the supported data are rejected rather than extrapolated.

| Quantity | Meaning | Unit |
|---|---|---|
| $M$ | Molar mass | kg/kmol |
| $\bar{h}_f^\circ$ | Standard molar enthalpy of formation at 298 K | kJ/kmol |
| $\Delta\bar{h}$ | Molar enthalpy change relative to 298 K | kJ/kmol |
| $\bar{h}$ | Molar enthalpy including formation | kJ/kmol |
| $\bar{s}^\circ$ | Standard molar entropy at 100 kPa | kJ/(kmol·K) |

The sensible enthalpy change is the difference between the molar enthalpy at the specified temperature and the reference temperature:

$$
\Delta\bar{h}=\bar{h}(T)-\bar{h}(298\ \mathrm{K})
$$

The molar enthalpy including formation is obtained by adding this change to the standard molar enthalpy of formation:

$$
\bar{h}=\bar{h}_f^\circ+\Delta\bar{h}
$$

The entropy reported by this module is a standard-state molar entropy, not the specific entropy of a real mixture at arbitrary pressure.

## Calculation workflow

    Select Combustion Tables
              ↓
    Select chemical species
              ↓
    Enter temperature (K)
              ↓
    Validate the supported range
              ↓
    Exact table lookup or linear interpolation
              ↓
    Return molar properties, reference table and calculation method

At a tabulated temperature, the corresponding data can be retrieved directly. Between tabulated temperatures, linear interpolation evaluates the temperature-dependent quantities. No extrapolation is performed outside the supported data.

## Scope and limitations

This module supplies property data for use in combustion thermodynamics and energy-balance calculations. It does not solve combustion reactions, determine stoichiometric coefficients, predict equilibrium compositions, or calculate adiabatic flame temperatures automatically. Table A.10 is not included in the supported module.

The user must apply the relevant chemical-reaction balances, physical assumptions and units in the engineering analysis.

## Related documentation

- [Project Overview](./overview.md)
- [Interpolation](./interpolation.md)
- [Examples](./examples.md)
- [Validation](./validation.md)
- [Scientific References](../REFERENCES.md)
- [Limitations](./limitations.md)
