1. Chose an example that does not have a unit test(maybe the example you just implemented).
2. Make sure the example translates without warnings.
3. Set up a simulation, fulfilling the requirements from [https://github.com/ibpsa/modelica-ibpsa/wiki/Unit-Tests](https://github.com/ibpsa/modelica-ibpsa/wiki/Unit-Tests) ("How to include models as part of the unit tests", points 1-6)
   * I recommend using the number of intervals (500) for the output, instead of an interval length.
   * Save the simulation set up in the model in order to get the "experiment" annotation.
4. Make sure the simulation runs without errors or warnings.
5. Chose the relevant variables to plot and plot them in a way you like.
6. Generate a script for the plot (Simulation Window -> File -> Generate script -> Store script for plot setup). Save this script with the name of the example, this will be the script for your unit test.
7. Add your simulation command to this script as the first command (copy/paste from the Dymola command line).
8. Save this script in the corresponding sub-directories under "AixLib\Resources\Scripts\Dymola".  The structure of the sub-directories has to mirror the library package hierarchy.
9. Add a command for running this script (Simulation Window -> Commands -> Add command -> Run script + Description 'Simulate and plot')	
10. Run the BuildingsPy routine runUnitTests.py for your example to check that everything runs correctly and generate reference results
    * Make sure you satisfy the "Software requirements" listed from [https://github.com/ibpsa/modelica-ibpsa/wiki/Unit-Tests](https://github.com/ibpsa/modelica-ibpsa/wiki/Unit-Tests)
    * Go into the folder where you have AixLib (all the packages).
    * Run the following command python ../bin/runUnitTests.py --single-package _PackagePathInAixLib_ --tool dymola. This will run for the whole package where your example is located.
    * When asked to save the reference results say yes.
    * Solve any other warnings which might appear.
11. Commit your script and reference results.