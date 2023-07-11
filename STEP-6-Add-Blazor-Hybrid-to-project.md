## PROBLEM: Add Blazor Hybrid to our project

In this step, we will add Blazor Hybrid to our project, and for that, we will just follow the tutorial on creating an empty Blazor Hybrid WinForms Application: [Build a Windows Forms Blazor app](https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/tutorials/windows-forms?view=aspnetcore-7.0)

By following this tutorial, we will add a new form to our project and host Blazor Hybrid in this new form. After that, we will in the following steps integrate this new form into the logic of our program.

Closely following [the tutorial](https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/tutorials/windows-forms?view=aspnetcore-7.0) we implement these steps:
1. Add a **NuGet package**: [Microsoft.AspNetCore.Components.WebView.WindowsForms](https://nuget.org/packages/Microsoft.AspNetCore.Components.WebView.WindowsForms) (**NOTE:** Pay attention to use the 7.X version of this package as we are using .NET 7.0)
2. **Change Project SDK** from `Microsoft.NET.Sdk` to `Microsoft.NET.Sdk.Razor`
3. Add `_Imports.razor `file
4. Add `wwwroot` folder with `index.html` 
5. Add `css` folder under `wwwroot` and add `app.css` file
6. Add `Counter.razor` page
7. As we do not yet have an empty form in our project, we add a new form `BlazorForm`
8. Add [`BlazorWebView`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.webview.windowsforms.blazorwebview) component to our new form
9. Add services code to our `BlazorForm` constructor
10. We also need to show our new form somehow, so we add a new button to our main form and put this code on this new button:
```C#
var blazorForm = new BlazorForm();
blazorForm.Show();
```

**RESULT:** We can run our new form with Blazor Hybrid object.

## Note

In case of any problems it is great if we can debug our Blazor code so add another line of code into Blazor initialization (`services.AddBlazorWebViewDeveloperTools`)

```C#
public BlazorForm()
{
  InitializeComponent();

  blazorWebView1.Dock = DockStyle.Fill;

  var services = new ServiceCollection();
  services.AddWindowsFormsBlazorWebView();

  // ---------- ADD THIS ----------
  services.AddBlazorWebViewDeveloperTools();
  // ---------- ADD THIS ----------

  blazorWebView1.HostPage = "wwwroot\\index.html";
  blazorWebView1.Services = services.BuildServiceProvider();
  blazorWebView1.RootComponents.Add<Counter>("#app");
}
```

## RESULT: We now have an initial Blazor page running in a form


**BACK:** [STEP 5 Upgrading to .NET 7.0](STEP-5-Upgrading-to-.NET-7.0)

**FORWARD:** [STEP 7 Move Services setup from BlazorForm into the main program](STEP-7-Move-Services-setup-from-BlazorForm-into-the-main-program)