## Page Overview
This wiki page provides information related to the energy meters that are currently supported by PQC-LEO for energy usage testing. This document provides an overview of the currently supported energy meters and links to detailed documentation and usage guides for each of the supported energy meters. This document also provides a brief guide on how additional energy meters can be integrated into the PQC-LEO energy usage testing tooling and links to more detailed developer documentation for integrating support for additional energy meters.

To due to the potential length of energy meters that could have supported added to PQC-LEO, the individual energy meter pages **will not be listed in the wiki contents table**. Instead this page will serve as the main landing point for accessing the individual energy meter pages and their associated documentation. Please refer to the following sections of this page for information on specific energy meter usage and integration guides.

## Supported Energy Meters
PQC-LEO currently supports energy data collection using the following energy meters:

| **Energy Meter** | **Description**                                                                                                                                              | **Documentation**                                                                  |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| TC66C            | The TC66C is a small USB-C multimeter device that can be used to measure various electrical metrics such as voltage, current, power, and energy consumption. | [TC66C Usage Guide](https://github.com/crt26/PQC-LEO/wiki/TC66C-Meter-Usage-Guide) |

## Integrating Support for Additional Energy Meters
If you have an energy meter that you would like to use with the PQC-LEO energy usage testing tooling that is not currently supported, you can integrate support for the energy meter into PQC-LEO by following the general process outlined in the [Energy Meter Integration Guide](https://github.com/crt26/PQC-LEO/wiki/Integrating-New-Energy-Meter-Support) page.
