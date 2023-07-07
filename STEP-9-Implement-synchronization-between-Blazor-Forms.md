## Problem: Lack of Synchronization in Blazor Forms

Currently, each Blazor form operates independently, resulting in each form displaying its own counter value when changed.

## Step 9.1: Notify Listeners When the Counter Changes

**DO:** Create synchronization among forms so that when the counter changes in one form, it will update the counter value on all open forms.

To achieve this, we need to modify the `CounterData` class by adding an `EventHandler`. Whenever the counter changes, we will notify all listeners by invoking this handler. Here is the updated `CounterData` class:

```C#
internal class CounterData
{
  public int CurrentValue { get; private set; }

  // -------------  ADD THIS -------------
  public event EventHandler CurrentValueChangedEvent;
  // -------------  ADD THIS -------------

  public CounterData() => CurrentValue = 0;

  public void Increment()
  {
    CurrentValue++;

    // -------------  ADD THIS -------------
    CurrentValueChangedEvent?.Invoke(this, EventArgs.Empty);
    // -------------  ADD THIS -------------
  }
}
```

## Step 9.2: Listen to Notifications About Counter Changes and Update the Counter on the Form

**DO:** Update the `Counter.razor` page to listen to counter change events and react accordingly.

To implement this synchronization, we need to subscribe to the event in the `OnInitialized` method and unsubscribe in the `Dispose` method. Additionally, we should implement a method that calls the `StateHasChanged()` function to update the UI. Here is the modified `Counter.razor` page:

```C#
@inject CounterData counterData

<h1>Counter</h1>

<p>Current count: @counterData.CurrentValue</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
  // -------------  ADD THIS -------------
  protected override void OnInitialized()
  {
    counterData.CurrentValueChangedEvent += StateChanged;
  }

  public void Dispose()
  {
    counterData.CurrentValueChangedEvent -= StateChanged;
  }

  public void StateChanged(object sender, EventArgs e)
  {
    StateHasChanged();
  }
  // -------------  ADD THIS -------------

  private void IncrementCount()
  {
    counterData.Increment();
  }
}
```

## Result: Improved Functionality

With these modifications, all forms will display the same counter value. When the counter changes on one form, the change will be synchronized across all open forms, providing consistent counter values.


**BACK:** [STEP 8 Create global Counter class](STEP-8-Create-global-Counter-class)

**FORWARD:** [STEP 10 Showing members in Blazor form](STEP-10-Showing-members-in-Blazor-form)