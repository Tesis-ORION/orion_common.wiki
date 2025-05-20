# Modifications of newer versions of ORION

This Wiki page is oriented for compiling some changes that can be made to version 1.3.2 in order to improve the development, construction and energy capacities of the robot. Currently, under the changes made for hardware version 1.5.1 

## Index

You can find the next information:

- [Replacing the regulator LM2596](#replacing-the-regulator-lm2596)
- [Disassemble the original battery stack](#disassemble-the-original-battery-stack)
- [Assembling the 12 x 18650 battery stack](#assembling-the-12-x-18650-battery-stack)
- [Adding two caster wheels](#adding-two-caster-wheels)
- [Integrating battery energy level system](#integrating-battery-energy-level-system)

## Replacing the regulator LM2596

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Note on regulator</b>
  <p>The LM2596 can be easily changed to the XH-M404 regulator as shown in the image below. Just consider that the regulator may just use the two upper holes for the screws of the regulator support.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A053.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

## Disassemble the original battery stack

Follow the next steps:

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 01</b>
  <p>The change is required as when connecting the RPi, the voltage has a huge change and cannot maintain the nominal 11.1 V of the 18650 batteries on the configuration presented previously. So, start by taking off the regulator wall.</p>## Integrating battery energy level system
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A001.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 02</b>
  <p>Then check that all the connections aren't tangled and that you can take off the battery stack safely.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A002.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 03</b>
  <p>Dismount the nuts that ensure the 3 state switch, take off the batteries wall and disconnect the charging port. Ensure that the robot is turned off.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A003.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 04</b>
  <p>With the help of pliers remove the nuts and washers of the stack. Also with the help of a screw driver, disconnect the ports of the 3 state switch, be careful with the short circuits.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A004.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 05</b>
  <p>Prepare you soldering iron and a copper tap to remove the thin.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A005.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 06</b>
  <p>Place the battery stack as shown in the picture below and remove the insulate tape.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A006.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 07</b>
  <p>By using the soldering iron and the copper tape, remove all the connections of the BMS, thsi is going to be used when building the module again.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A007.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 08</b>
  <p>Do the same process with the cables. Then you can remove the screws and safe the battery holder platform for later.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A008.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

## Assembling the 12 x 18650 battery stack

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 1</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A009.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 2</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A010.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 3</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A011.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 4</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A012.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 5</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A013.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 6</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A014.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 7</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A015.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 8</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A016.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 9</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A017.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 10</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A018.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 11</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A019.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 12</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A020.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 13</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A021.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 14</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A022.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 15</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A023.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 16</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A024.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 17</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A025.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 18</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A026.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 19</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A027.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 20</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A028.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 21</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A029.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 22</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A030.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 23</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A031.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 24</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A032.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 25</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A033.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 26</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A034.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 27</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A035.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 28</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A036.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 29</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A037.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 30</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A038.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 31</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A039.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 32</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A040.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 33</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A041.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 34</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A042.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 35</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A043.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 36</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A044.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 37</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A045.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 38</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A046.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 39</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A047.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 40</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A048.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 41</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A049.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 42</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A050.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 43</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A051.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 44</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A052.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 45</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A053.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 46</b>
  <p>Info...</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A054.jpg" width="400"/><br/>
</div>



Go to [Index](#index).

## Adding two caster wheels

Will be added in the future

## Integrating battery energy level system

If you can acquire a Battery indicator for 18650 x 3 series batteries, you can install it as shown below:

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 1</b>
  <p>Remove the left servo wall (including the arm).</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A057.jpg" width="400"/><br/>
</div>

</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 2</b>
  <p>Add the connector to the ON position, and you can have feedback on your battery.</p>
  <img src="https://github.com/Tesis-ORION/orion_common/blob/main/docs/V1.5.1_com/A060.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

 