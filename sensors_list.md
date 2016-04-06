| Count | Interface        | Range        | Description |
|------:|:----------------:|:------------:|:------------|
| >= 2x | ?                | -60C...+60C  | outside ambient temperature sensors |
|    1x | ?                | -40C...+130C | inside the package ambient temperature sensors |
| >= 2x | ?                | -60C...+130C | contact temperature sensors in contact with metal foil exposed to the sun and hidden from the sun |
|     ? | ?                | -50C...+130C | contact temperature sensor for the battery |
|     1 | ?                | -50C...+130C | contact temperature sensor for GPS chip |
|     1 | ?                | -50C...+130C | contact temperature sensor for GPS antenna |
|     ? | ?                | -50C...+130C | contact temperature sensor for cameras |
|     ? | Built in         | N/A          | built in MCU temperature sensors |
|     1 | ?                | ?            | ultrasonic temperature sensors |
|     1 | UART or SPI      | ?            | thermal vision camera |
|     2 | N/A              | N/A          | panorama cameras (GoPro 2 or similar) |
|     1 | UART or SPI or ? | N/A          | balloon pop camera **will need either GPS coordinates or be controlled by main MCU in case there is no enough power for 2 or so hours** |
