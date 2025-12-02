<table>
  <tr>
    <td colspan="3" align="center"><strong>START</strong></td>
  </tr>
  <tr>
    <td colspan="3" align="center">↓</td>
  </tr>
  <tr>
    <td colspan="3" align="center">
      <strong>Laptop / Blynk App</strong><br>
      <em>Control interface via Wi‑Fi</em>
    </td>
  </tr>
  <tr>
    <td colspan="3" align="center">↓</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><strong>ESP32</strong><br>
      Central controller
    </td>
  </tr>
  <tr>
    <td colspan="3" align="center">↙︎ &nbsp;&nbsp; ↓ &nbsp;&nbsp; ↘︎</td>
  </tr>

  <!-- Motors and sensor row -->
  <tr>
    <td align="center" valign="top">
      <strong>DC Motor</strong><br>
      For movement of machine and shooting
    </td>
    <td align="center" valign="top">
      <strong>IR Sensor</strong><br>
      To detect the ball
    </td>
    <td align="center" valign="top">
      <strong>Servo Motor</strong><br>
      For angle adjustment
    </td>
  </tr>

  <!-- Second level descriptions -->
  <tr>
    <td align="center" valign="top">
      ↓<br>
      Movement of machine<br>
      ↓<br>
      Ball reloading
    </td>
    <td align="center" valign="top">
      ↓<br>
      Sends ball‑detect signal to ESP32
    </td>
    <td align="center" valign="top">
      ↓<br>
      Angle adjusting for shooting
    </td>
  </tr>

  <!-- From sensor to display -->
  <tr>
    <td colspan="3" align="center">↓</td>
  </tr>
  <tr>
    <td colspan="3" align="center">
      <strong>Display ball count</strong><br>
      Shows number of balls detected by IR sensor
    </td>
  </tr>
  <tr>
    <td colspan="3" align="center">↓</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><strong>STOP</strong></td>
  </tr>
</table>
<h2>CIRCUIT DIGRAM</h2>
<img width="862" height="464" alt="Screenshot 2025-10-28 154143" src="https://github.com/user-attachments/assets/73a12a3d-1036-46aa-9be9-8a4ab732314a"/>
