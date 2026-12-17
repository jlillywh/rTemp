# Changelog

All notable changes to the rTemp project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-17

### Fixed

Brought in line with Ecology's VBA rTemp. Over the 3-month validation case (8,828 steps) water
temperature is now within 0.095 C RMSE of the VBA (0.18 C before) and sediment 0.20 C (0.55 C).

- Sediment conduction is over half the sediment thickness (Hsed/2), as the VBA and QUAL2K.
- Sediment heat capacity comes from its conductivity and diffusivity (rho*Cp = k/alpha), or
  water's when either is zero; it was always water's.
- Temperatures step forward by forward Euler as the VBA: the step to each point uses the rate
  worked out at the previous point (the rate at the end of the step was used). A gap longer than
  4 hours is not stepped across (temperatures reset, as before).
- Hyporheic exchange now changes the sediment temperature as well as the water's.
- Hyporheic and groundwater heat fluxes are rho*Cp*rate*dT (they were divided by depth and used a
  heat capacity 1,000 times too large). Rates stay in cm/day.
- Water surface reflection uses Anderson (1954) as given for QUAL2E (a*elevation^b by cloud class).
- Validation script: reads the VBA parameter file as CSV (labels with commas gave time zone -7 and
  turbidity 5 instead of -8 and 2) and converts its m/day exchange rates to cm/day.

## [1.1.0] - 2025-12-06

### Added

#### GoldSim Integration Example
- Complete GoldSim integration example in `examples/goldsim_integration/`
- Python adapter script with automatic dewpoint estimation (12 inputs, 3 outputs)
- GSPy configuration file for Python 3.14
- Comprehensive integration documentation:
  - Quick start guide (README.md)
  - Complete integration guide
  - Quick reference for inputs/outputs
  - Troubleshooting guide
  - Dewpoint estimation guide
  - Cloud cover estimation from precipitation
  - Visual wiring diagram
  - Setup checklist
  - Migration guide
- Environment validation script
- JSON configuration validator
- Automated setup script
- Technical blog post describing the integration

#### Features
- **Automatic Dewpoint Estimation**: Estimates dewpoint from air temperature using climate-appropriate depression values (eliminates need for dewpoint inputs)
- **Temporal Disaggregation**: Converts daily min/max meteorological data to hourly values using solar position
- **Stateless Physics Engine**: GoldSim manages state while Python performs thermal calculations
- **Dry-Bed Handling**: Gracefully handles shallow water conditions (depth < 0.01 m)
- **State Management**: Uses GoldSim Previous Value elements for feedback loops

#### Documentation
- Project organization documentation (PROJECT_ORGANIZATION.md)
- Examples directory with README
- Link to original Washington State Department of Ecology rTemp model in README

### Changed
- Updated README with GoldSim integration example reference
- Reorganized project structure with dedicated examples directory
- Added .kiro/ to .gitignore

### Fixed
- Corrected examples/goldsim_integration/rtemp_goldsim_adapter.py to use 12 inputs (removed dewpoint inputs)

## [1.0.0] - 2024-12-06

### 🎉 Initial Production Release

First production-ready release of the Python rTemp water temperature model, validated against the original VBA implementation.

### Added

#### Core Features
- Complete Python implementation of rTemp water temperature model
- Multiple solar radiation calculation methods:
  - Bras atmospheric attenuation model
  - Bird-Hulstrom clear sky model
  - Ryan-Stolzenbach simplified model
  - Iqbal spectral model
- Multiple longwave radiation methods:
  - Brunt emissivity model
  - Brutsaert vapor pressure model
  - Swinbank temperature-based model
  - Satterlund, Koberg, Anderson methods
- Multiple wind function models:
  - Brady-Graves-Geyer (default)
  - Ryan-Harleman with stability
  - Marciano-Harbeck linear
  - East Mesa, Helfrich methods
- Comprehensive heat budget calculations:
  - Solar radiation (with cloud, shade, albedo corrections)
  - Longwave atmospheric and back radiation
  - Evaporation and convection
  - Sediment conduction
  - Hyporheic exchange
  - Groundwater inflow

#### Validation & Testing
- Comprehensive validation against VBA rTemp model
- 346 automated tests with 98% code coverage
- Water temperature RMSE: 0.13°C (3-month validation)
- Solar radiation RMSE: 6.82 W/m² (2.4% error)
- Solar position accuracy: 0.02-0.09° elevation difference
- Unit tests for all components
- Property-based tests using Hypothesis
- Integration tests for full model scenarios

#### Documentation
- Complete user guide with validation results
- Comprehensive API reference
- Developer guide with validation methodology
- Configuration guide for all parameters
- Method selection guide
- Troubleshooting guide
- Validation documentation in docs/validation/
- Working examples in examples/ directory

#### Features
- Measured solar radiation support (uses measured data when available)
- Time-varying parameters (depth, shade)
- Diagnostic output mode for debugging
- Input validation with informative warnings
- Stability criteria checking
- Minimum temperature enforcement
- NOAA solar position algorithm
- Anderson albedo calculation
- Cloud cover corrections

### Fixed

#### Critical Bug Fixes
- **Bras Solar Radiation Formula** (3 bugs corrected):
  1. Extraterrestrial radiation: Changed from `I0 * cos(zenith)` to `I0 * sin(elevation)`
  2. Molecular scattering: Changed from constant `0.128` to `0.128 - 0.054 * log10(air_mass)`
  3. Air mass formula: Updated to match VBA implementation
- **Measured Solar Radiation**: Added support for using measured data from input
- **Cloud Corrections**: Now applied to both measured and calculated solar radiation
- **Temperature Update**: Fixed heat capacity unit conversion (1000x error)
- **Longwave Back Radiation**: Fixed sign in net flux calculation

### Validation Results

#### Water Temperature
- RMSE: 0.13°C (3-month validation, 8,828 timesteps)
- Mean Difference: 0.096°C (< 2% error)
- Maximum Difference: 0.39°C (1 day out of 92)
- Status: ✅ Production-ready

#### Heat Flux Components
- Solar Radiation: 6.82 W/m² RMSE (2.4% error)
- Longwave Atmospheric: 0.13 W/m² RMSE (0.07% error)
- Longwave Back: 0.60 W/m² RMSE (0.59% error)
- Convection: 0.64 W/m² RMSE
- Evaporation: 0.71 W/m² RMSE
- Sediment Conduction: 5.44 W/m² RMSE

### Technical Details

#### Dependencies
- Python ≥ 3.8
- numpy ≥ 1.20.0
- pandas ≥ 1.3.0
- python-dateutil ≥ 2.8.0

#### Development Dependencies
- pytest ≥ 7.0.0
- hypothesis ≥ 6.0.0
- pytest-cov ≥ 3.0.0
- black ≥ 22.0.0
- mypy ≥ 0.950
- flake8 ≥ 4.0.0
- isort ≥ 5.10.0

### Credits

Based on the original VBA rTemp model by:
- **Greg Pelletier**, Washington State Department of Ecology
- Concept by **J.E. Edinger Associates**

Primary reference:
- **Edinger, J.E., Brady, D.K. and Geyer, J.C.** (1974). *Heat exchange and transport in the environment*. EPRI publication no. 74-049-00-3, Electric Power Research Institute, Palo Alto, CA.

### Notes

This release represents a complete, production-ready implementation of the rTemp water temperature model in Python. The implementation has been rigorously validated against the original VBA model and is suitable for:
- Research applications
- Regulatory compliance modeling
- Long-term statistical analysis
- Educational purposes

---

## Future Releases

Future releases will include:
- Additional solar radiation models
- Enhanced diagnostic capabilities
- Performance optimizations
- Additional validation datasets
- Extended documentation

---

**For detailed validation results, see:**
- `docs/validation/SOLAR_RADIATION_FIX_SUMMARY.md`
- `docs/validation/COMPREHENSIVE_VALIDATION_RESULTS.md`
- `docs/USER_GUIDE.md#validation-results`

**For migration from VBA, see:**
- `docs/USER_GUIDE.md#comparison-with-original-vba-model`
