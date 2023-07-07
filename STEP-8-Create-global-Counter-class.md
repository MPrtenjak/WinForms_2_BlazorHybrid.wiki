## Problem: Each Blazor Form Has Its Own Counter

Currently, each Blazor form maintains its own counter. To improve efficiency and ensure consistency across forms, we should create a global Counter class that allows each form to count based on a shared counter.

## Step 8.1: Implement Global Counter Class

**DO:** Create a `CounterData` class with a `CurrentValue` property

To address this issue, create a new class called `CounterData` under the Data folder:

```C#
internal class CounterData
{
  public int CurrentValue { get; private set; }

  public CounterData() => CurrentValue = 0;

  public void Increment() => CurrentValue++;
}
```

## Step 8.2: Add a Singleton Counter Service to `ServiceCollection`

**DO:** Modify the `program.cs` file to include a singleton Counter service in the `ServiceCollection`

In the `Main` method of the `program.cs` file, add the following line to the `ServiceCollection`:

```C#
services.AddSingleton<CounterData>();
```

**Result:** Access the Same Counter from Anywhere in the Code

By implementing these changes, we create a global Counter class that can be accessed from anywhere in the code, ensuring that each form counts based on the shared counter.

## Step 8.3: Modify `Counter.razor` to Use the Global Counter

**DO:** Update the `Counter.razor` page to use the global counter

Currently, the `Counter.razor` page creates a private property `currentCount` and increments its value. To use the global counter, make the following modifications:

1. Remove references to `currentCount` and instead inject the `CounterData` class.
2. Update the code to use `counterData.CurrentValue` and `counterData.Increment()`.

Here is the modified `Counter.razor` page:

```C#
@inject CounterData counterData

<h1>Counter</h1>

<p>Current count: @counterData.CurrentValue</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
  private void IncrementCount()
  {
    counterData.Increment();
  }
}
```

**NOTE:** The C# compiler may not recognize the `CounterData` class. To address this, modify the `_Imports.razor` file by adding the following line:

```C#
@using Simple_CRUD.Data;
```

## Result: Improved Functionality

With these changes, each form now uses the same global counter. Opening a new form will continue counting from the current number, providing consistent functionality across forms.


**BACK:** [STEP 7 Move Services setup from BlazorForm into the main program](STEP-7-Move-Services-setup-from-BlazorForm-into-the-main-program)

**FORWARD:** [STEP 9 Implement synchronization between Blazor Forms](STEP-9-Implement-synchronization-between-Blazor-Forms)