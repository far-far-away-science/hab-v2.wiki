Confirmed sensors / devices

* [A] com-telemetry MCU board
* [B] no-sun sensors board
* [C] top of the case sensors board

<table>
  <tr>
    <th>G</th>
    <th>Board</th>
    <th>Count</th>
    <th width="100%">Interface, MCU Pins(Function)</th>
    <th>Price</th>
    <th>Weight</th>
  </tr>
  <tr>
    <td colspan="6">APRS audio out (connects to filter and then <a href="http://www.radiometrix.com/content/hx1">HX1</a>, shop is <a href="http://www.lemosint.com/radiometrix/vhf.php">here</a>)</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>A</td>
    <td>1</td>
    <td>DAC1,<br/>PA4</td>
    <td>$48</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6">Copernicus 2 GPS (<a href="https://www.sparkfun.com/products/10922">Chip</a>, <a href="https://www.sparkfun.com/products/11858">Breakout board</a>, <a href="https://www.sparkfun.com/products/177">antenna</a>)</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>A</td>
    <td>1</td>
    <td>USART1, GND, +3.3V,<br/>PB11(TX)=Copernicus_RXB,<br/>PB10(RX)=Copernicus_TXB</td>
    <td>45$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="https://www.sparkfun.com/products/9045">ADXL345</a> 3-Axis Accelerometer</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>A</td>
    <td>1</td>
    <td><b>SPI or I2C</b>, <b>pins to be determined</b></td>
    <td>10$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-000-001/480-5707-1-ND/4291623">HIH9000 Series</a> payload Humidity/Temperature Sensor</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>A</td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b> (also available in I2C but <a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-021-001S/480-5909-ND/4865116">expensive</a>)</td>
    <td>23$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.ti.com/product/ads1247">ADS1247</a> 4 channel ADC to connect internal analogue devices</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>A</td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b></td>
    <td>12$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/texas-instruments/LM94022BIMG%2FNOPB/LM94022BIMG%2FNOPBCT-ND/808023">LM94022/Q</a> analogue temperature sensors for GPS chip and batteries</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>A</td>
    <td>2</td>
    <td>analogue to ADS1247 chip on board A</td>
    <td>1.5$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-000-001/480-5707-1-ND/4291623">HIH9000 Series</a> external Humidity/Temperature Sensor</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>B</td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b> (also available in I2C but <a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-021-001S/480-5909-ND/4865116">expensive</a>)</td>
    <td>23$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/te-connectivity-measurement-specialties/MS580301BA01-00/223-1623-5-ND/5277628">MS5803-01BA</a> Pressure Sensor</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>B</td>
    <td>1</td>
    <td><b>I2C or SPI</b>, <b>pins to be determined</b></td>
    <td>20$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.ti.com/product/ads1248">ADS1248</a> 8 channel ADC to connect external analogue devices</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>B</td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b></td>
    <td>12$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/texas-instruments/LM94022BIMG%2FNOPB/LM94022BIMG%2FNOPBCT-ND/808023">LM94022/Q</a> analogue temperature sensors for off-sun copper disc and 2 cameras</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>B</td>
    <td>3</td>
    <td>analogue to ADS1248 chip on board B</td>
    <td>1.5$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/texas-instruments/LM94022BIMG%2FNOPB/LM94022BIMG%2FNOPBCT-ND/808023">LM94022/Q</a> analogue temperature sensors for sun-side copper disc</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>C</td>
    <td>1</td>
    <td>analogue to ADS1247 chip on board A</td>
    <td>1.5$</td>
    <td>?</td>
  </tr>
</table>

Unused ports:
* 1x analogue on board A

REFORMAT:

Ranges are a ballpark for now (I just filled in something close to what might make sense)

|G| Count | Interface        | Range        | Price | Description |
|:-:|------:|:----------------:|:------------:|------:|:------------|
|| >= 2x | ?                | -60C...+60C  || outside ambient temperature sensors |
||    1x | ?                | -60C...+130C || inside the package ambient temperature sensors |
|| >= 2x | ?                | -60C...+130C || contact temperature sensors in contact with metal foil exposed to the sun and hidden from the sun |
||     ? | ?                | -50C...+130C || contact temperature sensor for the battery |
||     1 | ?                | -50C...+130C || contact temperature sensor for GPS chip |
||     1 | ?                | -50C...+130C || contact temperature sensor for GPS antenna |
||     ? | ?                | -50C...+130C || contact temperature sensor for cameras |
||     ? | Built in         | N/A          || built in MCU temperature sensors |
||     1 | 4x GPIO + interrupts | -40..85C [datasheet](http://www.senscomp.com/pdfs/series-600-instrument-grade-sensor.pdf)  | ~ $25-50 for left parts? (ultrasonic transducer already available)| ultrasonic temperature sensor. See this [article](http://www.edn.com/design/analog/4369636/An-introduction-to-acoustic-thermometry) from Jim Williams
||     1 | I2C of SPI       | -10...65C    | $190 | thermal vision camera [LIST1](http://www.digikey.com/product-search/en/sensors-transducers/image-sensors-camera/1966754?k=&pv183=7900&FV=fff4001e%2Cfff802a2&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25) |
||     2 | N/A              | N/A          || panorama cameras (GoPro 2 or similar) |
||     1 | UART or SPI or ? | N/A          || balloon pop camera **will need either GPS coordinates or be controlled by main MCU in case there is no enough power for 2 or so hours** |
||     2 | ?                | N/A          || sensor to detect if off the shelf cameras are recording, we can use photo diode or photo resistor for that (in case there is no way to get this information from the camera reliably using some UART or USB interface) |
||     ? | SPI or I2C       | ?            | $20 - $70 | outside humidity sensor [PART1](http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-000-001/480-5707-1-ND/4291623) [PART2](http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-021-001S/480-5909-ND/4865116) |
||     ? | SPI or I2C       | ?            | $20 - $70 | inside humidity sensor, see above |
||     1 | 14-bit ADC (?)   | 0...5K counts/sec  | Main parts already available, ~$50 left | gamma ray spectrophotometer [Sample project](http://www.diyphysics.com/2012/02/01/open-source-handheld-gamma-spectrometer-on-yahoo-group-gammaspectrometry/) |
||     ? | 3-Wire           | 110-0.1 kPa, 1100-1 hPa, 1.1-0.001 bar, 16-0.01 psi | $25-$31 | pressure [0.15 PSI to 15.95 PSI](http://www.digikey.com/product-search/en/sensors-transducers/pressure-sensors-transducers/1966259?k=pressure+sensor&pv5=2394&FV=3680002%2Cfff4001e%2Cfff800b3%2C24003de%2C24003df%2C24003e0%2C24003e1&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25), [Differential vacuum sensor](http://www.digikey.com/product-detail/en/freescale-semiconductor-nxp/MPXV6115VC6U/MPXV6115VC6U-ND/951851) |

Anything else?