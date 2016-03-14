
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
