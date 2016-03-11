## Overview
The offline analysis of executions may be both space-consuming and time-consuming. So we collect executions from separate mobile phones and analyze them in a PC host.

All the analysis tasks are in class `pc.analysis.script.AllInOne`. Run it with two program arguments: one for path of adb, and another for path of storing data. 

> For example, in my Windows system, they are `C:\AndroidSDK\platform-tools\adb.exe` and `D:\AndroidStudioProjects\Distributed-Mobile-Memo\app\src\experimental-data`, respectively; in Ubuntu, they are `` and ``, respectively.

## Collect Executions and Preprocessing
Executions are stored as file `/sdcard/execution.txt` in each phone.

## Read Latency

### Evaluation

## Verification

## Quantification

### Quantifying 2AM executions (`Quantifying2Atomicity`)

#### Methodology for quantifying 2AM executions with respect to atomicity

### Quantifying RWN executions (`QuantifyingRWN`)

#### Methodology for quantifying RWN executions with respect to atomicity

#### Algorithm for quantifying RWN executions with respect to atomicity

1. Order all the writes by their start-time timestamps (i.e., program order).
2. Order all the reads by their start-time timestamps.