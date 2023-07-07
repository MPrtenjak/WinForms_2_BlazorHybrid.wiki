Problem: Application does not compile

During the project build process, you will encounter errors such as _"'The type or namespace name 'SQLite' does not exist in the namespace 'System.Data' (are you missing an assembly reference?)'"_. **This indicates that the project is lacking a necessary NuGet package for SQLite.**

To resolve this issue, follow these steps:

## Step 2.1: Add SQLite Nuget package

**DO:** Add the **NuGet package** `Stub.System.Data.SQLite.Core.NetFramework` to the project. This package provides the required direct access to SQLite functionality within the code.

**RESULT:** As a result of adding the NuGet package, the application should now compile successfully.

## Step 2.2: Remove EntityFramework Nuget package

Additionally, the project references the NuGet package `EntityFramework`, but it does not utilize Entity Framework in any way. Thus, it is safe to remove this unnecessary reference.

**DO:** Remove the EntityFramework NuGet package from the project.

**RESULT:** After removing the EntityFramework package, the application should still compile and function properly.

## Result: Application now compiles

By following these steps, you can ensure that the project builds without errors and remove any unnecessary dependencies that are not being utilized in the application.


**BACK:** [STEP 1 Unzipping the initial project](STEP-1-Unzipping-the-initial-project)

**FORWARD:** [STEP 3 If the database does not exist, then also folder must be created](STEP-3-If-the-database-does-not-exist,-then-also-folder-must-be-created)
