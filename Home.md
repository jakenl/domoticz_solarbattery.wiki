# Welcome to the Domoticz Simulated Solar Battery wiki!

- [Background](#background)
  * [History](#history)
  * [Accumulator / Battery](#accumulator---battery)
  * [Domoticz to the rescue](#domoticz-to-the-rescue)
- [Principle of the script](#principle-of-the-script)
- [Script features](#script-features)
- [Installation](#installation)
  * [prerequisites](#prerequisites)
  * [New virtual devices to be created](#new-virtual-devices-to-be-created)
  * [Script](#script)
- [Recommended settings](#recommended-settings)
  * [Battery example](#Battery-example)
  * [Battery size](#battery-size)
  * [Battery inverter capacity](#battery-inverter-capacity)
  * [Script interval](#script-interval)
- [Device log analysis](#device-log-analysis)
- [Reduce logging](#reduce-logging)
  * [Script level](#script-level)
  * [Domoticz level](#domoticz-level)

## Background
### History
With new legislation in The Netherlands, starting from 2022-2023?, it is likely that (solar) energy that is fed back to the grid, will be of less value than the energy that is used from that same electricity grid. 

Currently, solar panel owners can use the electricity grid as one big solar battery with a 100% efficiency. The value of the ‘generate’ meter will be deducted from the ‘usage’ meter, meaning that both meters are considered to be equal in value per kWh. However, the biggest portion of the kWh price is (energy) taxes, but also partially usage of the electricity grid. Considering the value of generated and used electricity equal in value can be considered as subsidies. Unfortunately for solar panel owners the Dutch government wants to use those subsidies to develop other opportunities for clean energy, since solar energy is considered to be mature by now.

### Accumulator / Battery
Since this forum is not meant for political topics, but for technical solutions, let’s move on to 'counter measures', how to optimize our systems for maximum financial / electrical profit. With a solar system it is inevitable that generation and usage of electricity is not balanced. A battery, like for instance the Tesla Powerwall, will be a good solution to store the surplus of generated energy locally ‘behind the meter’. There where the solar panel owner is in charge.

The question is, what size battery should I buy? It is not recommended to buy too small, the battery will be full and empty too quickly. Not too big either, it doesn’t make sense to fill a battery on a sunny summer day to the top, use it for the nightly consumption and find the battery the next morning still half full, leaving only half the battery available for charging on day 2. Ideally the battery tips the ‘full’ and the ‘empty’ point each day without overshoot in both directions.

### Domoticz to the rescue
Well, Domoticz can be used for making the right choice. With 3 virtual devices the presence of a solar battery behind the meter can be simulated. It is up to the user to tweak the capacity of the virtual battery to find the sweet spot for max use of the battery through the year. In my case I started with a 4000 Wh virtual battery. Already in the spring I saw that the battery reached ‘full’ and ‘empty’ point on a lot of days in a row. I therefore increased the battery (for free 😉 ) to 5000Wh, in order to store more solar energy and consume from it as well. In my situation the 5000 Wh battery works much better than the 4000Wh one.

The script doesn’t take into consideration the cost/reward for a bigger/small battery. The meter logs can be exported to Excel for more precise financial calculation.

## Principle of the script
- Compare new meter values with previous values and calculate the difference
- Add or subtract this difference to/from the solar battery.
- When the solar battery is at max capacity or is empty, no more solar energy can be stored or used. This is lost energy

## Script features
- Free choice of the capacity of the solar battery. How does a larger or smaller setup perform in your household? After initial creation of the domoticz variable, this is easily changed through the GUI of domoticz.
- Free choice of inverter power that is connected to the battery. When for instance a 2000W inverter is simulated and a 3000W applicance is used, the battery will only deliver 2000W, the remaining 1000W will come from the grid. This 1000W from the grid will be registered as 'lost energy'.
- Multiple simulated batteries are possible by creating unique devices for each copy of the LUA script
- Both a P1-meter or 2 separate energy meters (for production and consumption) in Domoticz can be used with this script.
- Measuring of energy losses due to an empty battery can be turned on and off.

## Installation
### prerequisites
An existing energy meter in Domoticz. This may be a P1-meter or 2 separate energy meters for consumption from the grid and production to the grid.

### New virtual devices to be created
4 virtual devices need to be added

1. Custom sensor that only displays the current value of the solar battery: important to see mininmum, average and maximum values over the days
2. P1-meter that shows within 1 device power and energy usage of the solar battery in both directions
* usage1 = Energy taken from the battery
* return1 = Energy put into the battery
3. P1-meter that shows the lost energy due to a limited battery size
* usage 1 =  Lost energy to the grid when battery is full
* usage2 = Energy from the grid when battery is empty. Can be disabled
4. P1-meter that shows the lost energy due to a limited **battery** inverter (NOT: solar panel inverter(s))
* usage 1 = Energy from the grid when usage > inverter capacity
* usage 2 = Energy from the grid when usage > inverter capacity (when battery is empty. Can be disabled)
* return1 = Lost energy to the grid when production > inverter capacity
* return2 = Lost energy to the grid when production > inverter capacity (when battery is full. Can be disabled)

2 Domoticz user variables need to be added in th Domoticz GUI
1. The capacity of the the simulated battery
2. The maximum power of the simulated inverter for the battery

2 user variables can be changed within the dzVents script:
1. Measure Lost Energy when battery is empty
2. Measure Lost Energy due to limited inverter capacity, when battery is empty

### Script
* Download the script
* Place the script in the folder: \domoticz\scripts\dzVents\scripts
* Update the script regarding the self-chosen device names (as is explained in the script text)
* Choose to enable / disable counting 'lost energy' when energy is consumed while the battery is empty:
   emptyBatteryIsLostEnergy = 1 (1 =  yes, 0 = no)
* Choose to enable / disable counting 'lost inverter energy' when the battery is full or empty:
   emptyFullBatteryCountLostInverterEnergy = 1 (1 = yes, 0 = no)
* Choose a script interval: some P1-meters update every second, others every 10 seconds. For accuracy it is not important to update the battery devices with a high frequency

## Recommended settings
### Battery example
[Panasonic Residential Storage Battery System LJ-SK84A](https://www.panasonic.com/au/support/product-archives/energy-solutions/residential-storage-battery-system/lj-sk84a.specs.html):
* Capacity: 8.0kWh (script uses Wh: 8000 Wh)
* Maximum power (inverter size): 2kW, script uses W: 2000W)

[Tesla Powerwall](https://www.tesla.com/sites/default/files/pdfs/powerwall/Powerwall%202_AC_Datasheet_nl.pdf):
* Capacity: 13.5kWh
* Maximum Power: 5kW (continious), 7kW for 10 seconds

### Battery size
Although a virtual battery is 'free', a physical one isn't, both in size and cost. In countries with a clear winter and summer season and PV as the energy generator, it might be better to choose a smaller battery:
* Winter months: PV generates only little energy. Most of this is consumed instantly, only some can be stored in the battery. In these months there won't be enough energy generated to even fill the battery
* summer months: PV generates lots of energy, but the energy consumption is rather low: less lights on due to 'longer' days. Less usage of appliances due to spending time outdoor, less heating related usage, summer holidays away from home etc. The battery will be full in a short time, but it won't get emptied over night. The next day it can only be 'topped up'. Think about it, in this situation it doesn't make sense whether you have 5kWh battery, or 50kWh. That next day you can only 'top it up' with the same amount!

### Battery inverter capacity
Battery inverters cost money, the bigger, the more expensive. Check peak usage (peak production is usually known, based on the installation) if it makes sense to cover all usage by the battery or use the grid for these peaks. After all, a small peak won't translate into a lot of kWh and won't cost a lot either.

### Script interval
Normally the situation is that the more measuring points you have, the more accurate the results are. The flip side is that it takes more CPU-time and database capacity to store all information.

For the solar battery, 2 things have to be taken into consideration:
1. When the script interval is small, every usage and consumption Wh will be 'caught'. With a higher interval this will be missed, but check out this example: with a small interval it is measured that in the 1st interval there is a usage of 10Wh. In the second interval there is a return of 10Wh. The result is 0Wh. With a bigger interval the result would be the same. Only when the battery is nearly full, or nearly empty, it would make a difference for a moment in time: the produced / used energy would just fit / not fit the battery. The results will be minor, since most times the consumption or production is quite stable and than passing the full or empty mark of a battery will be counted correctly anyway
2. P1-meters only output in Wh. This is the smallest amount. When a small 'virtual battery inverter' is used, there is a chance that with a small script interval there will be inaccuracies. A small example: a 1800W inverter will only deliver 0,5Wh / second (0,5Wh/sec x 3600sec = 1800Wh). With a 1 second script interval, the 1st second will register 1Wh, the 2nd second 0Wh, the 3rd second 1Wh etc. By increasing the script interval, the accuracy will increase: 10 second interval will give 5Wh (= 5 +/-0.5Wh accuracy = +/-10%), a 20 second interval reduces this to 10+/-0,5Wh = +/-5%

## Device log analysis
Some analysis can be done straight from the produced graphs by Domoticz, for other analysis it is better to export the results to a spreadsheet program instead. For a better insight, it is recommended to only start analysing after some months, ideally after a full year of running the script.

- The Solar Battery log will show how often the battery reaches it maximum capacity. Equally important are also the times when the battery is not emptied over a 24hr period and the times where there is not enough energy generated to reach the maximum capacity. A big battery will prevent some losses when multiple days need to be covered by a low energy production. However, this is very costly in purchasing such a battery and the benefits might be limited to just a few days a year
- The energy consumption from the battery is the financial benefit. For the chosen capacity and inverter power, the log will tell the amount of energy that was avoided from the grid. Battery investment can be compared to the savings in buying/selling energy from/to the grid
- Lost energy can be monitored. By comparing this data in a spreadsheet with the battery usage, it can be seen whether an upgrade in battery capacity or inverter power will be useful.

## Reduce logging
### Script level
Change the log level within the script to LOG_ERROR to have the least amount of logging

### Domoticz level
Change the dzvents settings in the Domoticz Settings (Tab 'Other'), scroll down to 'dzVents'
* Reduce overall logging of dzVents, by changing the Log level to 'Errors only'
* Avoid frequent 'Event announcements' in the log file, by disabling the 'log event script triggers' switch
![dzVents logging settings](<img src="https://www.domoticz.com/forum/download/file.php?id=26053" alt="logging.png"/>)
