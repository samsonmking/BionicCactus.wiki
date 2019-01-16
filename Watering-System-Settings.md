Bionic cactus uses a simple time at watering time / drying out time scheduler. You specify how many hours you want the soil moisture levels maintained before going into a dry period.

Examples:

8hr wet / 16 hr dry : Ensure the plant is properly watered 8 hours / day and allow 16 hr / day drying time. A good configuration for most house plants.

8 hr wet / 160 hr dry : Water the plant once per week for 8 hrs. A good configuration for a cactus.

![Watering Settings Page](https://github.com/samsonmking/BionicCactus/raw/master/images/bc_watering.png)

| Setting | Description |
|---|---|
| Enable | Enable / Disable the watering system |
| Dispersion Time | Immediately after pumping, the moisture sensor may return an artificially high value, until the water has time to disperse into the soil. This setting defines the wait time between pumping cycles to prevent this issue |
| Time At Moisture | The duration of the wet cycle |
| Dry Time | The duration of the dry cycle |
| Max Dispense | The largest volume of water that can be dispensed at any single time. Make sure this is low enough that it's not possible to flood the pot, causing water to run out the bottom |
| mL Per Percent | How many mL of water to pump into the pot for each percent the soil is off from the desired moisture level. Good starting points for normal potting soil are 6-8 for the 140mm planter and 3-4 for the 100mm planter. |
| Set Point | The desired soil moisture level |
| Tolerance | How close to the set point should be considered acceptable |
