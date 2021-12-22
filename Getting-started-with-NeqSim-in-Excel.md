# Getting started

## Create a fluid in NeqSim Excel

**Step 1** Go to the "Fluid" tab, and fill in a value in the mol% column for the components you would like to have in your fluid. To show more components, click the "Show More Comps" button at the bottom of the page.

**Step 2** Select a model (if no choice is made, it is automatically selected) and tick off relevant boxes on the right side of the page.

**Step 3** Click the "Ok" button. You can now choose to do calculations within NeqSim Excel or to export the fluid to Cape-Open.

## TPflash calculation with NeqSim Excel
Go to the "TPflash" tab. Set the temperature and pressure you want to perform the flash calculation for. Click "Calculate". You can set arbitrarily many rows of temperatures and pressures, and the calculation results will appear in order when you scroll down the page. 

##  How to use NeqSim in UniSim/HYSYS
**Step 1** Note that when creating a fluid for use with Cape-Open, the composition of the fluid does not matter. All components with a mole fraction set to a non-zero value will be stored in the fluid package, and the exact composition can be changed from UniSim.

**Step 2** Go to the Startup tab. Select the Import/Export checkbox. A set of new tabs will appear. Go to the "Cape Open" tab. 

If you wish to save the fluid in the fluid database, select "New fluid" in the drop-down list under "Select Cape Open fluid package export ID", and provide a short fluid description. Alternatively, choose an existing fluid ID in the drop-down list to overwrite an old fluid. Ticking off the "Shared" checkbox will make your fluid available to other NeqSim users. Finally, click "Save" to save the fluid.

If you instead would like to save the fluid locally on your computer, provide a fluid name in the description field under "Save to local file". Then, click "Save" to save the fluid.

**Step 3** Open UniSim and open a new or existing UniSim case. Open the Simulation Basis Manager and click "Add" on the "Fluid Pkgs" tab. In the "Property Package Selection" list, click "CAPE-OPEN 1.1". A new window will appear.

**Step 4** Pick your fluid from the drop-down list called "NeqSim Thermo" (or "NeqSim Thermo local" if your fluid is stored locally on your computer). Then click "OK"

**Step 5** In the list below "Model Phase" in the Fluid Package window, choose eThermoFlash for both vapor and liquid.

**Step 6** Now the fluid package is ready for use.