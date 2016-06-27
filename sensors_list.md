# Board A

Com-telemetry MCU board (will sit on it's side so we don't need to bend wires up and down). This is a main board which is critical for mission success.

<table>
  <tr>
    <th>G</th>
    <th width="100%">Interface, MCU Pins(Function)</th>
    <th>Price</th>
    <th>Weight</th>
  </tr>
  <tr>
    <td colspan="4">STM32 temperature</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>ADC_IN18</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td colspan="4">Battery voltage</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PA03 (ADC_IN03)</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td colspan="4">Red LED</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PA07</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td colspan="4">Green LED</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PB00</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td colspan="4">Blue LED</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PB01</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td colspan="4">Decoder Latch <a href="http://www.digikey.com/product-search/en?keywords=74HC137">74HC137</a></td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PB07 = A0,<br/>PB06 = A1,<br/>PB12 = A2,<br/>PA15 (CS),<br/>PB03 (SPI1_SCK),<br/>PB04 (SPI1_MISO),<br/>PB05 (SPI1_MOSI)</td>
    <td>1$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4"><a href="http://www.digikey.com/product-detail/en/texas-instruments/LM94022BIMG%2FNOPB/LM94022BIMG%2FNOPBCT-ND/808023">LM94022/Q</a> analogue temperature sensors for batteries</td>
  </tr>
  <tr>
    <td></td>
    <td>PA01 (ADC_IN01)</td>
    <td>1.5$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4"><a href="http://www.digikey.com/product-detail/en/texas-instruments/LM94022BIMG%2FNOPB/LM94022BIMG%2FNOPBCT-ND/808023">LM94022/Q</a> analogue temperature sensors for GPS chip </td>
  </tr>
  <tr>
    <td></td>
    <td>PA00 (ADC_IN00)</td>
    <td>1.5$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">APRS audio out, connects to filter and then to HX1</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PA04 (DAC_OUT1)</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">HX1 enable/disable (<a href="http://www.radiometrix.com/content/hx1">HX1</a>, shop is <a href="http://www.lemosint.com/radiometrix/vhf.php">here</a>)</td>
  </tr>
  <tr>
    <td>Y</td>
    <td>PA05</td>
    <td>$48</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">Copernicus 2 GPS (<a href="https://www.sparkfun.com/products/10922">Chip</a>, <a href="https://www.sparkfun.com/products/11858">Breakout board</a>, <a href="https://www.sparkfun.com/products/177">antenna</a>)</td>
  </tr>
  <tr>
    <td>Y</td>
    <td><b>LPUART1:</b><br/>PB11 (TX) = Copernicus_RXB,<br/>PB10 (RX) = Copernicus_TXB,<br/>PB02 = Copernicus_XSTANDBY,<br/>Copernicus_TXA make a hole for programming,<br/>Copernicus_RXA make a hole for programming</td>
    <td>45$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4"><a href="https://www.sparkfun.com/products/9045">ADXL345</a> 3-Axis Accelerometer</td>
  </tr>
  <tr>
    <td></td>
    <td><b>I2C:</b><br/>PB08 (I2C1_SCL),<br/>PB09 (I2C1_SDA)</td>
    <td>10$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4"><a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-000-001/480-5707-1-ND/4291623">HIH9000 Series</a> payload Humidity/Temperature Sensor</td>
  </tr>
  <tr>
    <td></td>
    <td><b>SPI:</b><br/>Y2 on 74HC137 latch,<br/>PB03 (SPI1_SCK),<br/>PB04 (SPI1_MISO),<br/>PB05 (SPI1_MOSI)</td>
    <td>23$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">SD card</td>
  </tr>
  <tr>
    <td></td>
    <td><b>SPI:</b><br/>Y0 on 74HC137 latch,<br/>PB03 (SPI1_SCK),<br/>PB04 (SPI1_MISO),<br/>PB05 (SPI1_MOSI)</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">LORA <a href="http://www.digikey.com/product-detail/en/semtech-corporation/SX1278IMLTRT/SX1278IMLTRTCT-ND/5226787">SX1278IMLTRT</a></td>
  </tr>
  <tr>
    <td></td>
    <td><b>SPI:</b><br/>Y1 on 74HC137 latch,<br/>PB03 (SPI1_SCK),<br/>PB04 (SPI1_MISO),<br/>PB05 (SPI1_MOSI)</td>
    <td>7$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">GoPro4 camera recording sensor TBD</td>
  </tr>
  <tr>
    <td></td>
    <td>PA02 (ADC_IN02)</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="4">GoPro2 camera recording sensor TBD</td>
  </tr>
  <tr>
    <td></td>
    <td>PA06 (ADC_IN06)</td>
    <td>?</td>
    <td>?</td>
  </tr>
</table>

* Make holes for remaining (low priority):
  * 1x SPI
  * 1x I2C
  * some ADC
  * 3.3V
  * 5.0V
  * GND

# Board B

No-sun sensors board. This board is created to simplify assembly and reduce number of wires.

<table>
  <tr>
    <th>G</th>
    <th>Count</th>
    <th width="100%">Interface, MCU Pins(Function)</th>
    <th>Price</th>
    <th>Weight</th>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-000-001/480-5707-1-ND/4291623">HIH9000 Series SPI</a> or <a href="http://www.digikey.com/product-detail/en/honeywell-sensing-and-productivity-solutions/HIH9131-021-001S/480-5909-ND/4865116">HIH9000 Series I2C</a> external Humidity/Temperature Sensor</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b></td>
    <td>23$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/te-connectivity-measurement-specialties/MS580301BA01-00/223-1623-5-ND/5277628">MS5803-01BA</a> Pressure Sensor</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b></td>
    <td>20$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.ti.com/product/ads1248">ADS1248</a> 8 channel ADC to connect external analogue devices</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>SPI, <b>pins to be determined</b></td>
    <td>12$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.omega.com/section/thermocouples.html">Pick thermocouple</a> analogue temperature sensor for off-sun copper disc</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>analogue to ADS1248 chip on board B</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.digikey.com/product-detail/en/texas-instruments/LM94022BIMG%2FNOPB/LM94022BIMG%2FNOPBCT-ND/808023">LM94022/Q</a> analogue temperature sensors for camera temperatures</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>ADC <b>(pins to be determined)</b></td>
    <td>1.5$</td>
    <td>?</td>
  </tr>
</table>

# Board C

Top of the case sensors board. Added to reduce number of wires and simplify assembly. If we don't make balloon popping camera we might not need this board.

<table>
  <tr>
    <th>G</th>
    <th>Count</th>
    <th width="100%">Interface, MCU Pins(Function)</th>
    <th>Price</th>
    <th>Weight</th>
  </tr>
  <tr>
    <td colspan="6"><a href="http://www.omega.com/section/thermocouples.html">Pick thermocouple</a> analogue temperature sensor for on-sun copper disc</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>analogue to ADS1248 chip on board B</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="6">Ultrasonic temperature sensor <a href="http://www.edn.com/design/analog/4369636/An-introduction-to-acoustic-thermometry">Article</a>, <a href="http://www.senscomp.com/pdfs/series-600-instrument-grade-sensor.pdf">Datasheet</a>
</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>4 GPIO, 5V, GND, <b>pins to be determined</b></td>
    <td>50$</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="5">LORA recovery module (need to get a team to work on it)</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>SPI</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="5">Solar panel</td>
  </tr>
</table>

# Unused ports

* 1x analogue on board A
* 3x analogue on board B or 5 if we don't do camera-on detectors

# Hardware to be placed or without ownership

* batteries (6V)
* balloon popping camera (need to choose parts, etc.)
* LORA [Option 1](https://www.adafruit.com/product/3079), [Option 2](http://www.ebay.com/itm/Arduino-433MHz-LoRa-SX1278-long-range-RF-wireless-module-DRF1278F-/191279482237?rmvSB=true)
* 2x camera recording sensor possible parts (analogue red-light detectors, might also need opamp):
  * [parts A](http://www.digikey.com/product-search/en/sensors-transducers/optical-sensors-photo-detectors-cds-cells/1967023?k=photo+resistor&pv40=31&FV=fff4001e%2Cfff803af&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25)
  * [parts B](http://www.digikey.com/product-search/en/sensors-transducers/optical-sensors-photodiodes/1967048?k=photo&pv252=15&pv252=26&pv252=27&FV=fff4001e%2Cfff803c8%2C17840006&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25)
  * [parts C](http://www.digikey.com/product-search/en/sensors-transducers/optical-sensors-phototransistors/1967049?k=photo&pv40=110&pv40=72&pv40=26&FV=fff4001e%2Cfff803c9&mnonly=0&newproducts=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=25)
