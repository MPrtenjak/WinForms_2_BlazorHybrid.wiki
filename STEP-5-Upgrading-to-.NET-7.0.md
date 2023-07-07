## Problem: Upgrading from .NET Framework to .NET 7.0 or Higher

In order to use Blazor, it is essential to upgrade our project from .NET Framework to a newer version of .NET, specifically .NET 7.0 or higher.

## Important Note

**This step is crucial in our project's journey. Upgrading from .NET Framework to a newer version of .NET can present challenges, particularly with external packages used in the project. In a real-world legacy application, compatibility issues may arise with external packages. If a compatible package is not available in .NET 7.0, we will need to modify our code to avoid using incompatible packages or find alternative, compatible packages.**

In our example, we only use one external package, `SQLite`, which has a compatible package for .NET 7.0, so we will not encounter any problems. However, it is important to note that issues may arise during the upgrade process, and if needed, we can choose to partially upgrade the project and proceed incrementally.

For more information on upgrading, please refer to the following link: [Install the .NET Upgrade Assistant](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-install#install-the-visual-studio-extension)

## Upgrading Process

To upgrade our application, follow these steps:

1. Download and install the **Visual Studio Upgrade Assistant** from the official website: [Install the .NET Upgrade Assistant](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-install#install-the-visual-studio-extension)
2. Restart Visual Studio and, **in the Solution Explorer**, right-click on our project. From the drop-down menu, select **Upgrade**.
3. In the Upgrade Wizard, choose the **In-place project upgrade** option.
4. Select **.NET 7.0** as the target framework for the upgrade.
5. Proceed to **upgrade the entire project**, including all files.

## After the Upgrade

After upgrading, our program does not compile anymore. Again there is a problem with an unknown `SQLite` objects, so the **Upgrade Assistant did not select the right package from NuGet.**

When we open NuGet Package Manager, we can see that the Upgrade Assistant adds three unnecessary NuGet packages (`Microsoft.CSharp`, `System.ComponentModel.Annotations`, and `System.Data.DataSetExtension`). Still, it did not install the only package we needed, which is the `SQLite` package.

To resolve this, follow these steps:

1. Open the **NuGet Package Manager**.
2. Uninstall the three unnecessary NuGet packages added by the Upgrade Assistant: `Microsoft.CSharp`, `System.ComponentModel.Annotations`, and `System.Data.DataSetExtension`.
3. Install the `System.Data.SQLite.Core` package, which is the correct package we need.

**RESULT:** A working program

By performing these steps, your program should compile successfully once again.

## RESULT: Now we have our program running in .NET 7.0


**BACK:** [STEP 4 Fill the database with initial members](STEP-4-Fill-the-database-with-initial-members)

**FORWARD:** [STEP 6 Add Blazor Hybrid to project](STEP-6-Add-Blazor-Hybrid-to-project)

