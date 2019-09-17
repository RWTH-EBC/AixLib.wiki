**AixLib** is intended to be used for building performance simulation by engineers, researchers, and students. In the past, development of Modelica libraries for building performance simulation suffered from uncoordinated parallel development and incompatibility between different libraries. In order to overcome this unsatisfying situation, several developer groups have joined forces within the Annex 60 project (http://www.iea-annex60.org) of the International Energy Agency's Energy in Buildings and Communities Programme. Together, these groups have developed the [Annex 60 library](https://github.com/iea-annex60/modelica-annex60), that was intended as a common base library for other Modelica building libraries for end-users. By using common base classes, the aim is to ensure compatibility between different libraries. The development ran between 2012 and 2017 through the Annex 60 project and continues through the [IBPSA Project 1](https://ibpsa.github.io/project1) of the International Building Performance Simulation Association (IBPSA).  

Taken from the description of the [Annex 60 library](https://github.com/iea-annex60/modelica-annex60):
>The Modelica _Annex60_ library is a free open-source library with basic models that codify
>best practices for the implementation of models for building and community energy and control systems. 
>The library is developed within the Annex 60 project (http://www.iea-annex60.org)
>of the International Energy Agency's Energy in Buildings and Communities Programme.
>
>This library is typically not used directly by end-users. Rather, it
>is integrated by developers of other Modelica libraries for building and
>community energy systems, who then distribute it to end-users as part of their
>respective library.
>Currently, the _Annex60_ library is used as the core of these libraries:
>
> * _AixLib_, from RWTH Aachen University, Germany: https://github.com/RWTH-EBC/AixLib
> * _Buildings_, from LBNL, Berkeley, CA, USA: http://simulationresearch.lbl.gov/modelica
> * _BuildingSystems_, from UdK Berlin, Germany: http://www.modelica-buildingsystems.de
> * _IDEAS_ from KU Leuven, Belgium: https://github.com/open-ideas/IDEAS

This concept is also illustrated by the following figure:
![Scheme of different libraries using the Annex 60 library](https://cloud.githubusercontent.com/assets/5516900/13010562/b3fb9820-d1a2-11e5-8814-fee7ce592e7f.png)


### How to merge the current Modelica IBPSA Library into **AixLib**

In order to merge the current Modelica IBPSA library, make sure your local repositories of [Modelica IBPSA](https://github.com/ibpsa/modelica-ibpsa) and of **AixLib** are up to date. Your Modelica IBPSA repository should be checked out to the current `master` branch. With **AixLib**, you should be on the branch you want to merge with. This branch should be up to date with the current `development` or `master` branch.

Also, make sure that you have the [BuildingsPy](https://github.com/lbl-srg/BuildingsPy) Python library installed on your computer. Although the installation via `pip install` works, we recommend using the version found on GitHub, as this is the most up-to-date: `pip install -e [Path/to/your/BuildingsPy/Clone]`. If when running mergeModelicaIBPSA.py you introduce the wrong paths for the AixLib and Modelica IBPSA libraries, you have to delete the mergePaths.json file where the paths are stored. This file will be stored in the python installation.

Then you can simply run the merge script at `AixLib\AixLib\Resources\Scripts\mergeModelicaIBPSA.py`. More information available under [BuildingsPy Documentation](http://simulationresearch.lbl.gov/modelica/buildingspy/development.html#module-buildingspy.development.merger).

### Lessons learned from latest merge, for release 0.8.0 (2019-09-17)

* Load AixLib in OpenModelica.
* Check whole AixLib.

AixLib: Overall, 7 Errors, 1194 Warnings and 6486 Messages have been issued.
IBPSA: Overall, 6 Errors, 841 Warnings and 8459 Messages have been issued.

1. Script `AixLib\AixLib\Resources\Scripts\mergeModelicaIBPSA.py` works differently than the older script for Annex60 merge, Wiki has been updated.
2. Bugs with the script
	* Some Reference Results files are deleted and added is script runs two times in a row, so just ignore the changes or rerun the script.
	* Package.order files seems not to be updated correctly while running once. Maybe a second run helps.
	* For each UsersGuide package a UsersGuide mention is added in the package.order, which is unnecessary. revert this changes
3. Some models produce errors when checking, this are ModelicaIBPSA models, nothing to be done
	* AixLib.Fluid.HeatPumps.Calibration.BaseClasses.PartialWaterToWater
	* AixLib.Fluid.Humidifiers.SprayAirWasher_X
	* AixLib.Fluid.Humidifiers.SteamHumidifier_X
4. AixLib.Utilities.Sources.NcDataReader on its own produces errors at checking. Load [NcDataReader2](https://github.com/tbeu/netCDF-DataReader) and the errors dissapear.
5. The new Obsolete Package which came with v4.0 of IBPSA is not merged by the merge script yet and had to copied by hand, please hold this in mind. The problem is discussed in IBPSA [here](https://github.com/lbl-srg/BuildingsPy/issues/294).
6. IBPSA now has its own conversion script. This must be copied by hand into AixLib and linked as any other conversion scirpt in the package.mo. You also have to change the paths in the script from IBPSA.Package.model -> AixLib.Package.model. 
***
[Unit Tests](https://github.com/RWTH-EBC/AixLib/wiki/Unit-tests)