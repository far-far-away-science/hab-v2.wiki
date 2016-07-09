Used to run telemetry code:

(please note that DAC1 and SPI share the same DMA as they will never run at the same time).

<table>
  <tr>
    <th width="100%">Device / function</th>
    <th>DMA</th>
    <th>channel</th>
    <th>request</th>
    <th>priority</th>
  </tr>
  <tr>
    <td>AFSK signal generation (DAC2)</td>
    <td>1</td>
    <td>2</td>
    <td>9</td>
    <td>VH</td>
  </tr>
  <tr>
    <td>Accelerometer (I2C1, TX)</td>
    <td>1</td>
    <td>6</td>
    <td>6</td>
    <td>M</td>
  </tr>
  <tr>
    <td>Accelerometer (I2C1, RX)</td>
    <td>1</td>
    <td>7</td>
    <td>6</td>
    <td>M</td>
  </tr>
  <tr>
    <td>SD card/sensors (SPI1, TX)</td>
    <td>1</td>
    <td>3</td>
    <td>1</td>
    <td>H</td>
  </tr>
  <tr>
    <td>SD card/sensors (SPI1, RX)</td>
    <td>1</td>
    <td>2</td>
    <td>1</td>
    <td>H</td>
  </tr>
</table>

Used only when running tests:

<table>
  <tr>
    <th width="100%">Device / function</th>
    <th>DMA</th>
    <th>channel</th>
    <th>request</th>
    <th>priority</th>
  </tr>
  <tr>
    <td>Test trace (USART2, TX)</td>
    <td>1</td>
    <td>4</td>
    <td>4</td>
    <td>L</td>
  </tr>
</table>