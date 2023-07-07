## Problem: Each Blazor Form Creates Its Own Service Collection

Currently, in each `BlazorForm.cs` file, a new `ServiceCollection` is created, leading to redundancy. The code snippet below demonstrates this:

```C#
public BlazorForm()
{
  InitializeComponent();

  blazorWebView1.Dock = DockStyle.Fill;

  var services = new ServiceCollection();
  services.AddWindowsFormsBlazorWebView();
  services.AddBlazorWebViewDeveloperTools();

  blazorWebView1.HostPage = "wwwroot\\index.html";
  blazorWebView1.Services = services.BuildServiceProvider();
  blazorWebView1.Services = Program.serviceProvider;
  blazorWebView1.RootComponents.Add<Counter>("#app");
}
```

To enhance efficiency and maintain clean code, we should centralize the service setup in the `program.cs` file.

## Step 6.1: Repair `program.cs`

**DO:** Move Service Setup to the Main Program

To address this issue, we will create the `ServiceCollection` in the main program and expose it as a property for accessibility throughout the application. Modify the `program.cs` file as follows:

```C#
[STAThread]
static void Main()
{
  // -------------  ADD THIS -------------
  var services = new ServiceCollection();
  services.AddWindowsFormsBlazorWebView();
  services.AddBlazorWebViewDeveloperTools();
  serviceProvider = services.BuildServiceProvider();
  // -------------  ADD THIS -------------

  Application.EnableVisualStyles();
  Application.SetCompatibleTextRenderingDefault(false);
  Application.Run(new Main());
}

// -------------  ADD THIS -------------
public static ServiceProvider serviceProvider;
```

By implementing these changes, we create the `ServiceCollection` and store it in a global static property, `serviceProvider`, making it accessible to other forms in the application.

## Step 6.2: Repair `BlazorForm.cs`

**DO:** Remove the creation of ServiceCollection from BlazorForm.cs

```C#
public BlazorForm()
{
  InitializeComponent();

  blazorWebView1.Dock = DockStyle.Fill;

  // -------------  WE CREATED SERVICES IN program.cs -------------
  // -------------  REMOVE THIS CODE -------------
  var services = new ServiceCollection();
  services.AddWindowsFormsBlazorWebView();
  services.AddBlazorWebViewDeveloperTools();
  // -------------  REMOVE THIS CODE -------------

  blazorWebView1.HostPage = "wwwroot\\index.html";

  // -------------  REPAIR THIS CODE -------------
  blazorWebView1.Services = Program.serviceProvider;  // Access the global services
  blazorWebView1.RootComponents.Add<Counter>("#app");
}
```

In the `BlazorForm.cs` file, remove the creation of the `ServiceCollection`, as it is now handled in the `program.cs` file.

## Result: Improved Functionality

With these modifications, the program maintains the same functionality, but we eliminate the creation of redundant `ServiceCollection` instances with each `BlazorForm` creation. This improves code efficiency and reduces redundancy.


**BACK:** [STEP 6 Add Blazor Hybrid to project](STEP-6-Add-Blazor-Hybrid-to-project)

**FORWARD:** [STEP 8 Create global Counter class](STEP-8-Create-global-Counter-class)