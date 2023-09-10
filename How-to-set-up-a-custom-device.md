First of all, it is assumed that you have properbly installed PlatformIO under VSCode.
If not, it is the right time to do this.
Next clone the firmware reposority and create a new branch for your custom device.
Follow the next steps carefully!

## Preparing the firmware

1. A new folder under `/CustomDevices` is required. The foldername should be your (company)Name. This helps to have a better overview between multiple custom device from different users.
2. Copy the `_template` folder into your newly created folder from step 1 and rename this folder to your device name.
3. Rename `MyCustomClass.cpp` and `MyCustomClass.h` to a name which fits to your custom device.
4. Rename `MyCustomDevice_platformio.ini` to a name which fits to your custom device (see step 3) but keep `_platformio.ini`, e.g. `YourChangedName_platformio.ini`
5. Change the include path's from `MyCustomClass.cpp`, `MFCustomDevice.h` and `MFCustomDevice.cpp` from `#include MyCustomClass.h` to `#include YourChangedName.h`
6. Adapt the `YourChangedName_platformio.ini`:
   1. Decide which board should be supported. The _template is set up for the Mega and Pico. Is one of them is not needed, delete this part which is called in the following _environment_.
   2. rename each required environment from `[env:mobiflight_template_mega]` to your custom device. It should be like `[env:YourName_YourCustomDevice_board]`
   3. change `-I./CustomDevices/_template` under `build_flags` to your choosed folder name for all environments.
   4. change `+<../CustomDevices/_template>` under `build_src_filter` to your choosed folder name for all environments.
   5. change `'-DMOBIFLIGHT_TYPE="Mobiflight Template Mega"'` to your needs. It should be like `'-DMOBIFLIGHT_TYPE="YourName_YourDevice_board"'`. This is important and this must match with "MobiFlightType" within the .json files (see below)
7. Adapt the `platformio.ini`:
   1. add your `YourChangedName_platformio.ini` under `extra_configs =` with the complete path, like `./CustomDevices/YourFolderName/YourDeviceNameFolder/YourChangedName_platformio.ini`

Now it's time to test all these settings. Open a teminal window in PlatformIO and type `pio run`. This will compile all environments defined in `platformio.ini` including your newly defined environments. If everything is setup correct, no failure should be reported.

## Setting up the connector files

### custom.board.json files

To get your new defined board recognized from the connector, for each supported board a board.json file has to be set up. Within the copied folder is a sub folder named `connector_files`. Rename both board.json files to your needs. It should be like `YourName_YourDevice_board.board.json`. Both files (or just one if only one board should be supported) must be modified:
* change `"FirmwareBaseName": "mobiflight_template_raspberrypico"` to your defined environment, see point 6.
* change `"FriendlyName": "Mobiflight Template Mega"` to your needs. This will show up as name of the board in the Mobiflight Modules. This can be get overwritten within this dialog.
* change `"MobiFlightType": "Mobiflight Template Mega"` to the type you have defined in the `YourChangedName_platformio.ini` under 6.V. This **must** match the Type you have defined under 6.V. Otherwise the connector will not find your custom board!
* change `"CustomDeviceType": ["MOBIFLIGHT_TEMPLATE","MOBIFLIGHT_TEMPLATE"]` to your custom device type(s). If only one type is supported, delete the second entry. These definitions are used to filter the list of custom devices which are under `/devices` are available, so only custom devices can be added which fit to the custom firmware. This/these entry(ies) must match `"Type": "MOBIFLIGHT_TEMPLATE"` within the `.device.json` file.
* delete/adapt the list of pins if required. E.g. if you have setup an OLED with hardware SPI connection, the pins are predefined by the processor. So this pins would be deleted in this board.json file and would not be in the list of pins in your device.json file (see below).

### custom.device.json files
Pro device ein File, definiert die messages, definiert den Typ der geprüft werden sollte...
1. "Type": "MOBIFLIGHT_TEMPLATE" must match ...
2. Pins ...
3. Message Types ...

### All .json files
1. Copy the `xy.board.json` files to the `/Boards` folder and the `xy.device.json` files to `/Devices`. Both folders are subfolders from your Mobiflight installation.
2. Copy firmware from `.pio/build/YourEnvironmentName/YourEnvironmentName_0_0_1.hex` or/and `.uf2` to `/firmware` folder. You can do a right click on the .hex or .uf2 file and choose "Reveal in File Explorer" to open the folder within the file explorer.

Test flashing and definition of custom devices within the connector.

## Setting up your custom firmware

See all hints in the files. More explanations will come.
See also the examples for the GNC255 for one custom class and KAV's FCU and EFIS Display for two customer classes.
