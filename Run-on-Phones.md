## To Run

> *Refer to [Running on a device](http://developer.android.com/tools/building/building-studio.html#RunningOnDeviceStudio).*

- Make sure that your devices are connected via USB.
- `Run > Run [Shift + F10]` (or `Run > Debug`) to install and run the application.

## Mode: Without Global Real-Time

## Mode: With Global Real-Time

### Login 

Once `dmm` is installed and launched, a `login` screen pops up.

- `identifier`: an integer. ***Important:*** Make it globally unique.
- `name`: a string. Not necessarily globally unique; but it is highly recommended.
- `ip address`: ip of the phone. Make sure that it is accessible from all others.
- `SWMR_2ATOMICITY | SWMR_ATOMICITY | MWMR_ATOMICITY`: the algorithm to run.

For convenience, `identifier` and `name` are automatically generated. The field `ip address` has also been filled with the currently used ip, if there is one.

### Timing Tab