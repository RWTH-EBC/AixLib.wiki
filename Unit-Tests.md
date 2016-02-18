We want to make sure that all models in the library work correctly and that changes do not introduce unwanted side effects to exiting models or break them. Instead of testing each model manually, we use the unit testing functions of the Python package [BuildingsPy](https://github.com/lbl-srg/BuildingsPy) to automate the process. This process is very important for quality control of our library development.

A unit test for a Modelica model in our case consists of an example model that is automatically simulated by a `*.mos`-Script and a Python routine that compares the simulation results of the example model with stored reference results. Thus, if something causes the example model's results to change, this can automatically detected. 

### Setting up your system for running the unit tests

This section assumes you are on a Windows system and have Dymola and Python installed. As [BuildingsPy](https://github.com/lbl-srg/BuildingsPy) currently only supports Python 2, the Python installation should be the most recent version of Python 2.

In order to run the unit tests of **AixLib** you will need the following:

- Installation of [BuildingsPy](https://github.com/lbl-srg/BuildingsPy)
- ...

...this is currently a work in progress.




