1. Install the new beta version you need dataset for.
2. Build the Revit API Mock DLLs to support Revit Versioning.
3. Run the [following script](https://burohappold.sharepoint.com/:u:/r/sites/BHoM/02_Current/12_Scripts/05_CI%20CD/GenerateLegacyDataset.gh?csf=1&web=1&e=btYcge) to generate the datasets in the versioning toolkit. Make sure to correctly set up the location of you GitHub folder for the versioning toolkit.
4. Recompute the script after first load to ensure Revit types are loaded in and reflected to be scraped.
5. Make sure the data generated is valid
    - Compile the `Verification` solution in the `.ci` folder of the Versioning_Toolkit. The Dataset should now appear in `C:\ProgramData\BHoM\Datasets\TestSets\Versioning`
    - Run `.\TestRunner.exe Versioning` from your `C:\ProgramData\BHoM\Assemblies` folder.
    - Nothing should need versioning yet. So if there is any error, manually fix the datset in your GitHub folder, recompile, and test until no error is returned. 
