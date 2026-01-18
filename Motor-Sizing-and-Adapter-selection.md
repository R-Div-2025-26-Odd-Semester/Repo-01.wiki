<html>
<h1 align="center">MOTOR SIZING AND POWER SUPPLY SIZING</h1>
<h2 align="center">NBA Basketball Machine Prototype</h2>
<h3 align="center"><em>(MSBS – Engineering Design Analysis)</em></h3>

<hr>

<h2>1. INTRODUCTION</h2>

<p align="justify">
In the initial stages of prototype development, external DC adapters were used to power the system for ease of testing and debugging. However, for proper engineering validation, it is necessary to <strong>justify the selection of motors and power supply through systematic calculations</strong>.
</p>

<p align="justify">
The NBA Basketball Machine prototype consists of multiple subsystems such as movement, ball collection, ball shooting, and angle adjustment. Each subsystem imposes different load conditions and hence requires careful motor and power sizing.
</p>

<p align="justify">
The total weight of the prototype was experimentally measured to be approximately <strong>1.5 to 2 kg</strong>. For design safety and worst-case analysis, calculations are carried out by considering the <strong>maximum weight of 2 kg</strong>.
</p>

<hr>

<h2>2. MOVEMENT MECHANISM – MOTOR SIZING</h2>

<p align="justify">
The prototype moves on a flat surface using two driven wheels. The motion is resisted primarily by <strong>friction between the wheels and the ground</strong>.
</p>

<h3>Given / Assumed Parameters</h3>

<ul>
  <li>Total mass of prototype, <em>m</em> = 2 kg</li>
  <li>Acceleration due to gravity, <em>g</em> = 9.81 m/s²</li>
  <li>Coefficient of friction (rubber wheel on floor)<br>
      From MSBS reference table: <strong>μ = 0.5</strong></li>
  <li>Wheel diameter, <em>D</em> = 0.06 m</li>
  <li>Number of drive motors = 2</li>
</ul>

<h3>Step 1: Calculation of Horizontal Force Required</h3>

<p align="justify">
For horizontal motion on a flat surface, the force required to overcome friction is given by:
</p>

<p align="center">
<strong>F = μ × m × g</strong>
</p>

<p align="center">
<strong>F = 0.5 × 2 × 9.81</strong>
</p>

<p align="center">
<strong>F = 9.81 N</strong>
</p>

<p align="justify">
Since two motors are used, the load is shared equally:
</p>

<p align="center">
<strong>F<sub>per motor</sub> = 9.81 / 2 = 4.9 N</strong>
</p>

<h3>Step 2: Torque Required at Each Wheel</h3>

<p align="justify">
Torque required to rotate the wheel is calculated using:
</p>

<p align="center">
<strong>T = (F × D) / 2</strong>
</p>

<p align="center">
<strong>T = (4.9 × 0.06) / 2</strong>
</p>

<p align="center">
<strong>T = 0.147 Nm</strong>
</p>

<p align="justify">
Converting torque into kg-cm (as motor data is provided in kg-cm):
</p>

<p align="center">
<strong>1 Nm = 10.2 kg-cm</strong>
</p>

<p align="center">
<strong>T = 0.147 × 10.2 = 1.5 kg-cm</strong>
</p>

<h3>Step 3: Motor Selection Justification</h3>

<p align="justify">
From the MSBS DC motor specification table:
</p>

<ul>
  <li>A DC geared motor operating around a few hundred RPM typically provides torque in the range of <strong>0.3–0.5 kg-cm</strong>, which is further amplified by its internal gearbox.</li>
</ul>

<p align="justify">
Considering:
</p>

<ul>
  <li>Low prototype weight</li>
  <li>Flat operating surface</li>
  <li>Gear reduction present in BO motors</li>
</ul>

<blockquote>
<p><strong>✓ A 300 RPM BO DC motor is justified for the movement of the prototype.</strong></p>
</blockquote>

<hr>

<h2>3. BALL COLLECTING & RELOADING MECHANISM</h2>

<p align="justify">
The ball collecting mechanism consists of a <strong>nylon rod rotating a conveyor belt</strong>, which lifts and guides the basketball towards the shooting section.
</p>

<h3>Given / Assumed Parameters</h3>

<ul>
  <li>Mass of one basketball, <em>m</em> = 0.6 kg</li>
  <li>Acceleration due to gravity, <em>g</em> = 9.81 m/s²</li>
  <li>Pulley / roller diameter, <em>D</em> = 0.04 m</li>
</ul>

<h3>Step 1: Load Torque Calculation</h3>

<p align="justify">
The torque required to lift the ball using a conveyor is calculated as:
</p>

<p align="center">
<strong>T<sub>L</sub> = (m × g × D) / 2</strong>
</p>

<p align="center">
<strong>T<sub>L</sub> = (0.6 × 9.81 × 0.04) / 2</strong>
</p>

<p align="center">
<strong>T<sub>L</sub> = 0.118 Nm</strong>
</p>

<p align="justify">
Convert to kg-cm:
</p>

<p align="center">
<strong>T<sub>L</sub> = 0.118 × 10.2 = 1.2 kg-cm</strong>
</p>

<h3>Step 2: Motor Selection Justification</h3>

<p align="justify">
From MSBS motor data:
</p>

<ul>
  <li>Low-speed motors (around 150 RPM) provide higher torque compared to high-speed motors.</li>
  <li>Conveyor mechanisms require <strong>moderate torque at low speed</strong> rather than high speed.</li>
</ul>

<p align="justify">
Considering:
</p>

<ul>
  <li>Continuous operation</li>
  <li>Moderate load</li>
  <li>Need for smooth ball movement</li>
</ul>

<blockquote>
<p><strong>✓ A low-speed DC geared motor (~150 RPM) is suitable for the ball reloading mechanism.</strong></p>
</blockquote>

<hr>

<h2>4. SHOOTING MECHANISM – HIGH LOAD ANALYSIS</h2>

<p align="justify">
The shooting mechanism accelerates the basketball forward, making it the <strong>most torque-demanding subsystem</strong>.
</p>

<h3>Given / Assumed Parameters</h3>

<ul>
  <li>Ball mass, <em>m</em> = 0.6 kg</li>
  <li>Required applied force ≈ 2 × <em>mg</em> (moderate shooting force)</li>
  <li>Roller diameter, <em>D</em> = 0.05 m</li>
</ul>

<h3>Step 1: Torque Calculation</h3>

<p align="center">
<strong>F = 2 × 0.6 × 9.81 = 11.8 N</strong>
</p>

<p align="center">
<strong>T = (F × D) / 2</strong>
</p>

<p align="center">
<strong>T = (11.8 × 0.05) / 2</strong>
</p>

<p align="center">
<strong>T = 0.295 Nm</strong>
</p>

<p align="justify">
Convert to kg-cm:
</p>

<p align="center">
<strong>T = 0.295 × 10.2 = 3.0 kg-cm</strong>
</p>

<h3>Step 2: Motor Selection Justification</h3>

<p align="justify">
From MSBS DC motor table:
</p>

<ul>
  <li>Motors with lower RPM ratings provide higher torque.</li>
  <li>Shooting requires <strong>controlled speed with high torque</strong>, not high RPM.</li>
</ul>

<p align="justify">
Considering:
</p>

<ul>
  <li>High instantaneous load</li>
  <li>Need for controlled acceleration</li>
</ul>

<blockquote>
<p><strong>✓ A low-speed, high-torque DC geared motor (~100 RPM) is justified for the shooting mechanism.</strong></p>
</blockquote>

<hr>

<h2>5. ANGLE ADJUSTMENT MECHANISM – SERVO MOTOR</h2>

<p align="justify">
The angle of the shooter is adjusted using a servo motor.
</p>

<h3>Given / Assumed Parameters</h3>

<ul>
  <li>Load acting on servo, <em>m</em> = 0.5 kg</li>
  <li>Lever arm length, <em>l</em> = 0.05 m</li>
</ul>

<h3>Torque Required</h3>

<p align="center">
<strong>T = m × g × l</strong>
</p>

<p align="center">
<strong>T = 0.5 × 9.81 × 0.05</strong>
</p>

<p align="center">
<strong>T = 0.245 Nm</strong>
</p>

<p align="justify">
Convert to kg-cm:
</p>

<p align="center">
<strong>T = 0.245 × 10.2 = 2.5 kg-cm</strong>
</p>

<p align="justify">
From MSBS servo specifications, commonly available servo motors provide torque well above this value.
</p>

<blockquote>
<p><strong>✓ Hence, a standard high-torque servo motor is suitable for angle adjustment.</strong></p>
</blockquote>

<hr>

<h2>6. POWER SUPPLY (ADAPTER) SIZING</h2>

<p align="justify">
Since adapters were used instead of batteries, current consumption is calculated to justify adapter selection.
</p>

<h3>Estimated Current Consumption</h3>

<table>
  <thead>
    <tr>
      <th>Subsystem</th>
      <th>Voltage</th>
      <th>Current</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2 Movement Motors</td>
      <td>12 V</td>
      <td>1.0 A</td>
    </tr>
    <tr>
      <td>Ball Reload Motor</td>
      <td>12 V</td>
      <td>0.5 A</td>
    </tr>
    <tr>
      <td>Shooting Motor</td>
      <td>12 V</td>
      <td>1.0 A</td>
    </tr>
    <tr>
      <td>Servo Motor</td>
      <td>5 V</td>
      <td>1.0 A</td>
    </tr>
    <tr>
      <td>Controller + Sensors</td>
      <td>5 V</td>
      <td>0.3 A</td>
    </tr>
  </tbody>
</table>

<h3>Adapter Rating Calculation</h3>

<p><strong>12V Supply:</strong></p>

<p align="center">
<strong>I<sub>12V</sub> = 1.0 + 0.5 + 1.0 = 2.5 A</strong>
</p>

<p align="justify">
Adding safety margin:
</p>

<p align="center">
<strong>I<sub>rated</sub> ≈ 3 A</strong>
</p>

<blockquote>
<p><strong>✓ 12V, 3A DC adapter selected</strong></p>
</blockquote>

<p><strong>5V Supply:</strong></p>

<p align="center">
<strong>I<sub>5V</sub> = 1.0 + 0.3 = 1.3 A</strong>
</p>

<p align="justify">
With margin:
</p>

<p align="center">
<strong>I<sub>rated</sub> ≈ 2 A</strong>
</p>

<blockquote>
<p><strong>✓ 5V, 2A DC adapter selected</strong></p>
</blockquote>

<hr>

<h2>7. CONCLUSION</h2>

<p align="justify">
Through detailed force, torque, and power calculations based on MSBS principles, the motors and adapters used in the NBA Basketball Machine prototype are fully justified. The selected motors satisfy torque and speed requirements under realistic load conditions, and the adapters provide sufficient current with appropriate safety margins. This systematic approach ensures reliable, efficient, and safe operation of the prototype.
</p>
</html>