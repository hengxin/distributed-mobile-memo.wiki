## Overview
The offline analysis of executions may be both space-consuming and time-consuming. So we collect executions from separate mobile phones and analyze them in a PC host.

### Offline Analysis
All the analysis tasks are in class `pc.analysis.script.AllInOne`. 
Run `AllInOne`:
  - Program arguments: one for path of adb, and the one for path of storing data:
    - In Ubuntu, e.g., `/home/hengxin/Android/Sdk/platform-tools/adb` and `/home/hengxin/android-studio-projects/distributed-mobile-memo/app/src/experimental-data`;
    - In Windows, e.g., `C:\AndroidSDK\platform-tools\adb.exe` and `D:\AndroidStudioProjects\Distributed-Mobile-Memo\app\src\experimental-data`.
 
  - VM options: 

    ```
    -XX:+DisableExplicitGC
    -XX:+UseG1GC
    -XX:MaxGCPauseMillis=50
    -XX:GCPauseIntervalMillis=200
    -XX:+UseStringDeduplication
    -XX:-UseGCOverheadLimit
    -Xms3072m
    -Xmx4096m        
    ```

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

Atomicity provides an illusion that all operations appear to have been executed in sequential order.
Thus we compare RWN executions to atomic ones by some presupposed sequential order. The difficulty is how to choose a sequential order. Fortunately, this is easy for our single-writer case: all writes are totally ordered and that total order over write operations, along with the real-time precedes order over all operations *and* the read-from relation from reads to writes, determines a desirable sequential order. Given this sequential order, we can easily calculate the staleness of each read.
 
#### Algorithm for quantifying RWN executions with respect to atomicity

1. Order all the writes by their start-time timestamps (i.e., program order).
2. Order all the reads by their start-time timestamps.
3. 