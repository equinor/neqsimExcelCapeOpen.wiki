# Getting started
## Installation
See [installation instructions for NeqSim Excel](https://github.com/equinor/neqsim.NET)

## Create a fluid in NeqSim Excel

**Step 1** Go to the "Fluid" tab, and fill in a value in the mol% column for the components you would like to have in your fluid. To show more components, click the "Show More Comps" button at the bottom of the page.

**Step 2** Select a model (if no choice is made, it is automatically selected) and tick off relevant boxes on the right side of the page.

**Step 3** Click the "Ok" button. You can now choose to do calculations within NeqSim Excel or to export the fluid to Cape-Open.

## TPflash calculation with NeqSim Excel
Go to the "TPflash" tab. Set the temperature and pressure you want to perform the flash calculation for. Click "Calculate". You can set arbitrarily many rows of temperatures and pressures, and the calculation results will appear in order when you scroll down the page. 

##  How to use NeqSim in UniSim/HYSYS
**Step 1** Note that when creating a fluid for use with Cape-Open, the composition of the fluid does not matter. All components with a mole fraction set to a non-zero value will be stored in the fluid package, and the exact composition can be changed from UniSim.

**Step 2** Go to the Startup tab. Select the Import/Export checkbox. A set of new tabs will appear. Go to the "Save Fluid" tab. 
Provide a fluid name in the description field under "Save to local file". Then, click "Save" to save the fluid.

**Step 3** Open UniSim and open a new or existing UniSim case. Open the Simulation Basis Manager and click "Add" on the "Fluid Pkgs" tab. In the "Property Package Selection" list, click "CAPE-OPEN 1.1". A new window will appear.

**Step 4** Pick your fluid from the drop-down list called "NeqSim Thermo local". Then click "OK"

**Step 5** In the list below "Model Phase" in the Fluid Package window, choose eThermoFlash for both vapor and liquid.

**Step 6** Now the fluid package is ready for use.

![NeqSim Main Menu](https://github.com/equinor/neqsim.NET/blob/master/icons/NeqSimExcel.JPG)

![Create Fluid Sheet](https://github.com/equinor/neqsim.NET/blob/master/icons/NeqSimFluid.JPG)


## Troubleshooting

Error 1: Can not see the Cape Open fluid created in NeqSim Excel

In this case NeqSim did not register correctly during installation. You will have to run the NeqSimRegistration.exe file in the NeqSim installation directory (C:\Program Files (x86)\Equinor\NeqSimv201). You will need Windows Elevated Installer (available in AccessIT) to run the file.

Error 2: Error when opening a fluid package

It is most likely because the fluid package you are trying to load was created in an older version of NeqSim. Some versions of NeqSim are incompatible, meaning that if you have a new version installed, it cannot read an old fluid object. Solution: create the same fluid using your current version of NeqSimExcel.