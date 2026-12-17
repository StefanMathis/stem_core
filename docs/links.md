![][stem_logo.svg]


stem_core
==================

<!-- This file has ben generated with build.rs by concatenating docs/links.md,
docs/main.md and (if available docs/end.md). Do not modify this file, instead
modify the components. -->

[serialize_with_units]: https://docs.rs/dyn_quantity/latest/dyn_quantity/quantity/serde_impl/fn.serialize_with_units.html
[dyn_quantity]: https://crates.io/crates/dyn_quantity
[serialization and deserialization]: https://stefanmathis.github.io/stem_book/serialization_and_deserialization.html
[stem book]: https://stefanmathis.github.io/stem_book/
[stem_magnet]: https://crates.io/crates/stem_magnet
[stem_slot]: https://crates.io/crates/stem_slot
[`LinCore`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/core/rot/struct.LinCore.html
[`RotCore`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/core/lin/struct.RotCore.html
[`AirGap`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/air_gap/trait.AirGap.html
[`PlainAirGap`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/air_gap/plain/struct.PlainAirGap.html
[`SlottedAirGap`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/air_gap/slotted/struct.SlottedAirGap.html
[`StraightIndentsAirGap`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/air_gap/straight_indents/struct.StraightIndentsAirGap.html
[`FluxBarrier`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/flux_barrier/trait.FluxBarrier.html
[`Spoke1FluxBarrier`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/flux_barrier/spoke1/struct.Spoke1FluxBarrier.html
[`V1rFluxBarrier`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/flux_barrier/v1r/struct.V1rFluxBarrier.html
[`V2rFluxBarrier`]: https://docs.rs/stem_core/{{VERSION}}/stem_core/flux_barrier/v2r/struct.V2rFluxBarrier.html

[full_core_assembly.svg]: https://raw.githubusercontent.com/StefanMathis/stem_core/refs/heads/main/docs/img/full_core_assembly.svg
[lin_air_gap_comparison.svg]: https://raw.githubusercontent.com/StefanMathis/stem_core/refs/heads/main/docs/img/lin_air_gap_comparison.svg
[rot_flux_barrier_comparison.svg]: https://raw.githubusercontent.com/StefanMathis/stem_core/refs/heads/main/docs/img/rot_flux_barrier_comparison.svg

[![Documentation](https://docs.rs/stem_core/badge.svg)](https://docs.rs/stem_core)
[![CI](https://github.com/StefanMathis/stem_core/actions/workflows/ci.yml/badge.svg)](https://github.com/StefanMathis/stem_core/actions/workflows/ci.yml)

Magnetic core definition for stem – a Simulation Toolbox for Electric Machines. The
[stem book](https://stefanmathis.github.io/stem_book/) provides a comprehensive
guide to the framework, while this crate's documentation describes its API.

The full API documentation is available at <https://docs.rs/stem_core/{{VERSION}}/stem_core>.


[stem_logo.svg]: https://raw.githubusercontent.com/StefanMathis/stem_material/refs/heads/main/docs/img/stem_logo.svg
