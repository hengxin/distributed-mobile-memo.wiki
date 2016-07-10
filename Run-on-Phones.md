## To Inject Additional Communication Delays

*Note:* This has been hard-coded in the method `onReceive(msg)` of the class `AtomicityMessagingService`.
Therefore, you have to change the source code as you need and then compile the project. 

- [ ] Option for `Additional delay` on GUI.

## To Launch `dmm`
> *Refer to [Running on a device](http://developer.android.com/tools/building/building-studio.html#RunningOnDeviceStudio).*

- Make sure that your devices are connected via USB.
- `Run > Run [Shift + F10]` (or `Run > Debug`) to install and run the application.
- // TODO: Notice that we set `android:largeHeap="true"` in `AndroidManifest.xml`.

## To Run `dmm`

### Login 
Once `dmm` is installed and launched, a `login` screen pops up.
- `identifier`: an integer. ***Important:*** Make it globally unique.
- `name`: a string. Not necessarily globally unique; but it is highly recommended.
- `ip address`: ip of the phone. Make sure that it is accessible from all others.
- `SWMR_2ATOMICITY | SWMR_ATOMICITY | MWMR_ATOMICITY`: the algorithm to run.

For convenience, `identifier` and `name` are automatically generated. The field `ip address` has also been filled with the currently used ip, if there is one.

### `TIMING` Tab
Since 2-atomicity, as well as atomicity, refers to global real-time, both verification and quantification of it require executions of which operations are associated with well-synchronized clocks. Notice that this global real-time is not accessible to the processes in the 2AM algorithm for 2-atomicity or in the ABD algorithm for atomicity. That is, if you don't need offline analysis (including verification and quantification) of the executions, this `TIMING` step can be safely skipped.
 
#### Mode: Without Global Real-Time
Simply skip this `TIMING` tab.
#### Mode: With Global Real-Time

To enable this mode, 
- Push the `START POLLING` button.          
The tip text now reads `Connection to PC has been established. Wait for Authorization.`.
- Run `io.github.hengxin.distributed_mobile_memo.pc.timing.PCTimeOracle`. The tip text now reads `Permission granted. Now you can poll time from PC.`.
  - Program arguments: 
    - path of `adb` (e.g., `/home/hengxin/Android/Sdk/platform-tools/adb` in Ubuntu; `C:\AndroidSDK\platform-tools\adb.exe` in Wins).
  - VM options: 

    ```
    -XX:+DisableExplicitGC
    -XX:+UseG1GC
    -XX:MaxGCPauseMillis=20
    -XX:GCPauseIntervalMillis=200
    -XX:+UseStringDeduplication
    -XX:-UseGCOverheadLimit
    -Xms2048m
    -Xmx4096m        
    ```

### `GROUP` Tab

#### `Add` 
Add the ips of all the phones involved in `dmm` one by one. 
#### `Load from File`
- [ ] batch add for debug; group file

### `QUORUM` Tab
In this page, 
- [ ] todo

### `MEMO` Tab
The prototype `dmm` supports three kinds of operations: `read`, `write`, and `delete`.
- `read`:
- `write`:
- `delete`:

### `BENCHMARK` Tab
This tab allows to configure and run a benchmark for `dmm`.
- `Writer | Reader`: role of the client.
- `number of requests`: default value is 20,000.
- `number per second`: default value is 50.
- `key range: [0, INPUT)`: default value is 1, meaning that there is only one register in the storage system.
- `value range: [0, INPUT)`: default value is 5, meaning that the possible values of the registers are 0, 1, 2, 3, and 4.

Then fire the `RUN BENCHMARK` button.

When the benchmark finishes, executions are stored as file /sdcard/execution.txt in each phone. In addition, remember to stop `io.github.hengxin.distributed_mobile_memo.pc.timing.PCTimeOracle` if necessary.