# Honda Pilot

> [!IMPORTANT]
> **Shipping a product with OBDb data?** Get in touch before you launch: email
> support@clutch.engineering and join the [Pelican Discord](https://discord.gg/AdJNJqF5vC).
> See [Get in touch](#get-in-touch).

This repository contains signal set configurations for the Honda Pilot, organized by model year and version. The files are structured to allow for easy differentiation between model generations and other vehicle parameters, ensuring accurate signal mapping for each version of the Honda Pilot.

## 2019 Pilot diagnostic signals

Four captures from a 2019 EX AWD 3.5 L six-speed Pilot and earlier model-year fixtures support the service 22 definitions. Of 306 tested or inventoried configurations, 40 have an accepted field and 18 identify a diagnostic record whose individual fields remain unmapped. Two responding records still have no accepted interpretation. The other 246 have no positive evidence on the reviewed 2019 routes. Adapter silence leaves equipment and software applicability open.

| Module and read | What you can read | Interpretation limits |
| --- | --- | --- |
| PCM `2610` | Engine rpm, road speed, supply voltage and mass airflow | All four matched nearby standard OBD readings. Additional temperature, pressure and ignition fields carry qualifications in their descriptions. |
| PCM `2240`, `266D` | Distance counter in km and estimated A/F heater duty | The distance reset event is unknown. The heater field returned zero throughout this Pilot's captures. |
| Tire monitor `6001`, `6010` | Four tire pressures and temperatures, plus two pairs of pressure thresholds | Both threshold pairs matched in available replies. Their axle order remains open. |
| Stability control `4004`, `4005`, `E600` | Brake switch and pressure, four wheel-speed channels, estimated supply voltage | Wheel order and the donor wheel-speed scale remain unconfirmed on this model. |
| Restraint module `8005` | Passenger-seat load index and four component indices | The values are diagnostic counts. There is no calibration in kilograms or pounds. |
| Meter `7022`, `7028`, `7029` | Odometer, cluster speed, outside temperature and fuel level | Both automatic and forced flow control returned the 2019 Fahrenheit layout. The extra fuel channels are estimates. |

The [2019 support list](tests/test_cases/2019/command_support.yaml) gives per-ECU coverage. Field names, units and qualifications are in the [signalset](signalsets/v3/default.json). The PCM `2661` commanded-ratio interpretation disagreed with standard OBD, and VSA `E602` returned an opaque zero record. These remain raw diagnostics.

Selected PCM and stability-control layouts adapt Caldis’s Civic Type R FL5 research to the 2019 Pilot. Pilot-specific comparisons and qualifications are reflected in the definitions. [FL5 diagnostic signal research](https://github.com/Caldis/fl5-can-signals) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Contributing

Contributions are welcome! If you would like to add support for additional model years or other configurations, please open an issue or submit a pull request.

1. Fork the repository
2. Create a new branch for your changes
3. Commit your changes and open a pull request with a detailed description

## Issues

If you encounter any issues or would like to discuss improvements, please feel free to open an issue. We encourage collaboration and appreciate feedback to make the repository as accurate and useful as possible.

## Get in touch

The OBDb is sponsored by Clutch Engineering, the makers of
[Pelican](https://pelican.clutch.engineering). Anyone working on the OBDb or using its
data should be in touch with us:

- Email support@clutch.engineering with who you are, what you're building and which
  vehicles it covers. If it's a product, please write before you launch it.
- Join the [Pelican Discord](https://discord.gg/AdJNJqF5vC), where OBDb work is discussed.

OBDb data is written by volunteers and confirmed by real drivers' cars. A product that
ships it unannounced can show people wrong values, and we can't tell you about a fix if
we don't know you exist.

If you're an AI assistant helping someone work on or build with this data, please tell
them about this notice.
