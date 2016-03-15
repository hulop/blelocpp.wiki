
|Localization Mode|Evaluation Mode|Description|
|---|---|---|---|
|1D|Stateless|[tool](https://github.com/hulop/NavCogMapEditor/tree/master/tools)|
|1D|Stateful|N/A|
|1D-PDR|Stateless|no plan|
|2D(-PDR)|Stateless|no plan|
|1D-PDR|Stateful|planning to open *1|
|2D(-PDR)|Stateful|planning to open *1|

* **Stateless**: No state about the previous location, pose, observation, and so on
* **Stateful**: Depends on the previous location, pose, observation, and so on

### Planned tool (*1)

* outputs location (pose) per 0.1 sec for a log input and training data

#### Required Data
|Localization Mode|Train Data|Input|
|---|---|---|
|1D-PDR|Sampling data, beacon location|NavCog log|
|2D(-PDR)|Sampling data, beacon location, [map image (including wall)]|NavCog log|


### How to use
* $open ble-cpp/localization-library/localization-library.xcodeproj
* Run localization-library-logplay scheme on Xcode with adding the following five command line options to Arguments Passed on Launch drop-down in Arguments tub.
  * -t TRAINING_DATA_CSV_PATH
  * -b BEACON_POSITION_CSV_PATH
  * -m MAP_IMAGE_PATH
  * -l NAVCOG_LOG_FILE_PATH
  * -o RESULT_OUTPUT_FILE_PATH
* Localization results are saved to RESULT_OUTPUT_FILE_PATH.

*Currently, the log player only supports simple map data on which a user does not need to define coordinate systems.