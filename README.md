# README – S-type and A2-type Granite Crystallisation Paths

## Overview

This MATLAB Live Script reads AlphaMELTS liquid-composition output files for S-type and A2-type granite models. It plots their crystallisation paths on a K2O–Na2O diagram and displays temperature contours.

The script shown here is set up for the **12 kbar** models.

## Input files

The script reads two AlphaMELTS output files:

- `Liquid_comp_tbl_S_type.txt` – S-type model
- `Liquid_comp_tbl_A2_type.txt` – A2-type model

Update the file paths in the script to match the folders on your computer.

## What the script does

1. Reads the S-type and A2-type liquid-composition tables using `readtable`.
2. Removes the initial rows specified in the script:
   - S-type: starts from row 134.
   - A2-type: starts from row 136.
3. Extracts the required columns:
   - Column 17: K2O
   - Column 16: Na2O
   - Column 3: Temperature
4. Converts the table columns into numeric arrays.
5. Removes records where K2O, Na2O or temperature is not finite.
6. Uses `griddata` with the `natural` interpolation method to interpolate the temperature data onto a grid.
7. Plots the modelled liquid compositions and temperature contours.
8. Adds the representative bulk compositions of the S-type and A2-type granites.

## Running the script

1. Open `Code.mlx` in MATLAB.
2. Update the input file paths.
3. Check the row numbers and column assignments.
4. Run the Live Script.
5. Select the plotting section that produces the figure you want to use.



