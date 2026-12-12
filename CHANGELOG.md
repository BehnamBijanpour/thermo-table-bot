# Changelog

All notable public changes to **Thermo Table Bot** are documented in this file.

This changelog tracks changes relevant to the public product, scientific capabilities, validation status and documentation.

The production source code and internal development history remain private.

---

## [2.0.0] - 2026-12-12

**Second public release**

### Interactive saturation-property details

- Four property buttons (`v`, `u`, `h`, `s`) are available for supported saturation-state results.
- View saturated-liquid, liquid-to-vapor difference and saturated-vapor values at the solved state without performing another calculation.
- Exact table values retain their source precision; calculated and interpolated values follow consistent property-specific display precision.

### Combustion tables

- Dedicated Table A.9 module based on *Fundamentals of Thermodynamics*, 8th Edition, by Borgnakke and Sonntag.
- Twelve supported chemical species.
- Temperature-based molar-property evaluation: molar mass, standard formation enthalpy at 298 K, sensible enthalpy change relative to 298 K, total molar enthalpy including formation and standard molar entropy at 100 kPa.
- Direct table lookup or linear interpolation; no extrapolation beyond supported data.
- Reference table and calculation method are shown with each result.

### User experience and validation

- Updated guidance, introductory text and project information.
- Targeted validation of exact and interpolated combustion states, saturation-property displays and the corrected display precision.
- Updated scientific documentation and citation information.

The initial v1.0.0 validation results remain documented separately. The production source code, datasets and infrastructure are proprietary and are not distributed with this release.

See [Combustion Table Properties](./docs/combustion.md), [Thermodynamic Properties](./docs/thermodynamic-properties.md) and [Validation](./docs/validation.md).

---

## [1.0.0] - 2026-09-09

**Initial stable release**

Thermo Table Bot reached its intended feature-complete state with version `1.0.0`.

At the time of release, this represented the planned feature set of the project. Its capabilities were subsequently extended in v2.0.0.

### Thermodynamic capabilities

- Thermodynamic property evaluation
- Automatic thermodynamic region detection
- One-dimensional interpolation
- Two-dimensional interpolation
- Saturation-state calculations
- Two-phase liquid-vapor calculations
- Vapor-quality calculations
- Refrigerant property calculations
- Engineering-gas property calculations
- Scientific input validation
- Physical consistency checking
- Reference and calculation-method reporting

### Supported substances

Version `1.0.0` includes thermodynamic property support for:

- Water
- Air
- Ammonia
- Carbon dioxide
- Methane
- Nitrogen
- R134a
- R410A

### Psychrometrics

Version `1.0.0` includes humid-air psychrometric calculations involving properties such as:

- Dry-bulb temperature
- Wet-bulb temperature
- Dew-point temperature
- Relative humidity
- Humidity ratio
- Enthalpy

### Scientific validation

The validated version `1.0.0` project snapshot reports:

- `412` automated tests passed
- `118 / 118` thermodynamic regression cases passed
- `14,000 / 14,000` psychrometric pair evaluations passed
- `10,000 / 10,000` stress-test cases passed
- `0` scientific invariant failures

Detailed methodology and validation scope are documented in [Validation](./docs/validation.md).

### Scientific data integrity

The production scientific data used by the system is tracked through an internal data manifest.

The project includes:

- Production-data file identification
- SHA-256 integrity tracking
- Scientific consistency checks
- Documented data corrections
- Regression testing against validated reference states

Additional public information is available in [Scientific References](./REFERENCES.md).

### Documentation

The public technical documentation for version `1.0.0` includes:

- Project overview
- System architecture and calculation workflow
- Supported fluids
- Thermodynamic properties
- Thermodynamic region detection
- One-dimensional and two-dimensional interpolation
- Psychrometric calculations
- Representative calculation examples
- Scientific validation
- System limitations
- Frequently asked questions
- Scientific references and data provenance
- Citation metadata
- Repository license and usage information

### Public interface

Thermo Table Bot is available through Telegram:

https://t.me/thermo_table_bot

---

## Release policy

Public versions document meaningful changes to product capabilities, scientific behavior and maintenance. Future releases may be issued for:

- New scientific capabilities and user-facing improvements

- Scientific corrections
- Bug fixes
- Reliability improvements
- Compatibility maintenance
- Documentation corrections
- Security or operational maintenance

A future maintenance release does not imply expansion of the project's intended feature set.

---

## Versioning

Public releases use semantic versioning where appropriate:

`MAJOR.MINOR.PATCH`

Public release numbers represent documented product milestones and are distinct from private development builds.

---

## What this changelog tracks

This file may document changes to:

- Scientific behavior
- Calculation correctness
- Supported production behavior
- Validation status
- Reliability
- User-facing behavior
- Public documentation
- Public releases

---

## What this changelog does not expose

Because Thermo Table Bot is proprietary software, this changelog does not provide internal development details such as:

- Private source-code changes
- Internal scientific datasets
- Private test implementation
- Exact internal numerical tolerances
- Security-sensitive implementation details
- Server configuration
- Deployment infrastructure

---

## Related documentation

- [Project Overview](./docs/overview.md)
- [How It Works](./docs/how-it-works.md)
- [Supported Fluids](./docs/supported-fluids.md)
- [Validation](./docs/validation.md)
- [Limitations](./docs/limitations.md)
- [FAQ](./docs/faq.md)
- [Scientific References](./REFERENCES.md)
