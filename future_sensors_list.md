Ranges are a ballpark for now (I just filled in something close to what might make sense)

|G| Count | Interface        | Range        | Price | Description |
|:-:|------:|:----------------:|:------------:|------:|:------------|
||     1 | 4x GPIO + interrupts | -40..85C [datasheet](http://www.senscomp.com/pdfs/series-600-instrument-grade-sensor.pdf)  | ~ $25-50 for left parts? (ultrasonic transducer already available)| ultrasonic temperature sensor. See this [article](http://www.edn.com/design/analog/4369636/An-introduction-to-acoustic-thermometry) from Jim Williams
||     1 | I2C of SPI       | -10...65C    | $190 | thermal vision camera [LIST1](http://www.digikey.com/product-search/en/sensors-transducers/image-sensors-camera/1966754?k=&pv183=7900&FV=fff4001e%2Cfff802a2&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25) |
||     1 | 14-bit ADC (?)   | 0...5K counts/sec  | Main parts already available, ~$50 left | gamma ray spectrophotometer [Sample project](http://www.diyphysics.com/2012/02/01/open-source-handheld-gamma-spectrometer-on-yahoo-group-gammaspectrometry/) |
||     ? | 3-Wire           | 110-0.1 kPa, 1100-1 hPa, 1.1-0.001 bar, 16-0.01 psi | $25-$31 | pressure [0.15 PSI to 15.95 PSI](http://www.digikey.com/product-search/en/sensors-transducers/pressure-sensors-transducers/1966259?k=pressure+sensor&pv5=2394&FV=3680002%2Cfff4001e%2Cfff800b3%2C24003de%2C24003df%2C24003e0%2C24003e1&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25), [Differential vacuum sensor](http://www.digikey.com/product-detail/en/freescale-semiconductor-nxp/MPXV6115VC6U/MPXV6115VC6U-ND/951851) |

Anything else?