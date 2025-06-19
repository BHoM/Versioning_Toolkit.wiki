This procedure is to generate datasets for base level checking of the versioning of objects, methods, adapters and datasets in the BHoM. What this procedure is doing is generating a serialised instance of each of them to be checked against the live code on Pull requests.

1. Install the new beta version you need dataset for.
   - Critical that this is done to ensure you have the exact versions of the assemblies, and that all are present, and no more than that
1. Build the Revit API Mock DLLs to support Revit Versioning.
2. Build Test_Toolkit
1. Run the `#9_Generate Versioning Test Dataset.gh` to generate the datasets in the versioning toolkit. Make sure to correctly set up the location of you GitHub folder for the versioning toolkit. Make sure you use Rhino 8 or later when you run this, as some methods/objects require to be generated from net core runtime
   1. Check that ignored types are correct. This should generally be all enums as well as all objects/methods defined in Test_Toolkit
   1. Ensure failed DummyObejcts are ok to be skipped from versioning check
   1. Ensure failing from json is fine to be skipped for versioning checks
1. Hit the toggle to generate the datasets
1. Update the [Versions used in the verification](https://github.com/BHoM/Versioning_Toolkit/blob/65eb36032eb616acb8731b05f2bc718d847a0c17/.ci/code/Versioning_Test/Verify/FromJson.cs#L51-L53), putting the just released version as the default inclusion in the list, and adding the previous to the top of the list for checking of all versions.
1. Make sure the data generated is valid
    - Compile the `Verification` solution in the `.ci` folder of the Versioning_Toolkit. The Dataset should now appear in `C:\ProgramData\BHoM\Datasets\TestSets\Versioning`
    - Run `.\TestRunner.exe Versioning` from your `C:\ProgramData\BHoM\Assemblies` folder.
    - Nothing should need versioning yet. So if there is any error, manually fix the datset in your GitHub folder, recompile, and test until no error is returned. 
