This procedure is to generate datasets for base level checking of the versioning of objects, methods, adapters and datasets in the BHoM. What this procedure is doing is generating a serialised instance of each of them to be checked against the live code on Pull requests.

1. Install the new beta version you need dataset for.
   - Critical that this is done to ensure you have the exact versions of the assemblies, and that all are present, and no more than that
2. Build the Revit API Mock DLLs to support Revit Versioning.
3. Build Test_Toolkit
4. Update the [Versions used in the verification](https://github.com/BHoM/Versioning_Toolkit/blob/65eb36032eb616acb8731b05f2bc718d847a0c17/.ci/code/Versioning_Test/Verify/FromJson.cs#L51-L53), putting the just released version as the default inclusion in the list, and adding the previous to the top of the list for checking of all versions.
5. Run the `#9a_Generate Versioning Test Dataset R7.gh` in **Rhino 7** to generate the datasets for the versioning toolkit. Make sure to correctly set up the location of you GitHub folder for the versioning toolkit.
   1. Check that ignored types are correct. This should generally be all enums as well as all objects/methods defined in Test_Toolkit
   2. Ensure failed DummyObjects are ok to be skipped from versioning check
   3. Ensure failing from json is fine to be skipped for versioning checks
   4. Hit the toggle to generate the datasets
   <img width="886" height="351" alt="image" src="https://github.com/user-attachments/assets/d9bc8c98-4f51-47e5-a3a7-7a377bc0464c" />
   
   5. Scroll to the right of the script, duplicate the final outputs, internalise and copy over to `#9c_GenerateVersioningDatasets.gh`
   <img width="615" height="519" alt="image" src="https://github.com/user-attachments/assets/ce5a53ea-ec15-485f-b5de-e61a6d408037" />
   <img width="893" height="459" alt="image" src="https://github.com/user-attachments/assets/e65525bd-b706-4aec-9db8-d8a582614cf1" />

   6. Open `Verification.sln` from _(...)\Versioning_Toolkit\.ci\code_, add the following lines at the beginning of `FromJson.cs`, then compile the code:
   ```C#
   string regexFilter = $"^Revit_.*_202.$";
   BH.Engine.Base.Compute.LoadAllAssemblies("", regexFilter);
   ```

   7. Run `C:\ProgramData\BHoM\Assemblies\TestRunner.exe Versioning` from the command line to run local versioning - in the 1st line there will be local temp folder to which all failing datasets will be saved. It is OK to see the errors here. Set this as an input to `#9c_GenerateVersioningDatasets.gh`
   <img width="1271" height="122" alt="image" src="https://github.com/user-attachments/assets/9456fa42-dc24-42c3-94c3-6e79896c4583" />
   <img width="1030" height="555" alt="image" src="https://github.com/user-attachments/assets/6cc216e4-850b-4883-bd47-f33f717dbc96" />

6. Repeat step 4. in **Rhino 8** using `#9b_Generate Versioning Test Dataset R8.gh`.
7. Run the final dataset generation in `#9c_GenerateVersioningDatasets.gh`:
<img width="376" height="666" alt="image" src="https://github.com/user-attachments/assets/a32f3efd-f6c9-4c59-883c-0986aaf71d46" />

8. Make sure the data generated is valid by running `.\TestRunner.exe Versioning` from your `C:\ProgramData\BHoM\Assemblies` folder - it should now throw zero errors.
9. Copy the correct datasets from `C:\ProgramData\BHoM\Datasets\TestSets\Versioning` to the `.ci` folder of the Versioning_Toolkit and PR them.
