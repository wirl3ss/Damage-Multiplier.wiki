## General Explanation
To start the "session", period during which the multiplier increases, with a command. For that moment on, if player gets kills or deals a certain amount of damage the multiplier increases (and so does the damege). You can set the threshold, the damage increase, the kill increase, the max multiplier and the max damage.

## Start and End Session

```
/multiplier_stats session start 
```
Starts the session. The plugin will start recording damage dealt, kills and the multiplier will begin to increase.


```
/multiplier_stat session stop
```
Stops the session. Metrics for damage and kills will be reset and won't be recorder anymore. The multiplier will also be reset, with every attack dealing normal damage.

## Set Threshold and Increase


```
/multiplier_stats set_damage_threshold [value]
```
Modifies the amount of damage players must deal before their multiplier increases. Default is set to 100.


```
/multiplier_stats set_damage_increase [value]
```
Modifies how much the multipllier increases after the threshold value is reached. Default is set to 0.01


```
/multiplier_stats set_kill_increase [value]
```
Modifies how much the multiplier increases after every kill. Default is set to 0.05

## Safety: Max Damage Multiplier and MaxDamage


```
/damage setmaxmultiplier
```
Sets the value above which the multiplier cannot increase.


```
/damage setmaxdamage
```
Sets the maximum amount of damage one hit can deal.
