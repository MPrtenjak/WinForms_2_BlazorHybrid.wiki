## Improvement: Move the Last Button from the Main Form

In this improvement, we will move the last button from the Main form to the Blazor form. 

### Step 19.1: Update the Blazor Form

#### Add a Button

```HTML
<button type="button" class="btn btn-outline-success btn-sm" style="margin-left: 0.5rem" @onclick="() => OpenNewView()">New View</button>
```

#### Implement the OpenNewView Action

```C#
private void OpenNewView()
{
  messageBroker.OpenNewView();
}
```

### Step 19.2: Update the MessageBroker

```C#
public event EventHandler OpenNewViewEvent;

public void OpenNewView()
{
  OpenNewViewEvent?.Invoke(this, EventArgs.Empty);
}
```

### Step 19.3: Update the Main Form

The Main form needs to respond to the `OpenNewViewEvent`, so we need to subscribe and unsubscribe accordingly:

```C#
// Subscribe
messageBroker.OpenNewViewEvent += OpenNewView;

// Unsubscribe
messageBroker.OpenNewViewEvent -= OpenNewView;
```

We can remove the code under the "Blazor" button from the Main form.

```C#
private void OpenNewView(object sender, EventArgs e)
{
  var blazorForm = new BlazorForm();
  blazorForm.Show();
}
```

## Result: Move the Last Button to the Blazor Form

By implementing the "OpenNewView" functionality in the Blazor form, we have successfully moved the last button from the Main form to the Blazor form.


**BACK:** [STEP 18 Implementing Clear Action](STEP-18-Implementing-Clear-Action)

**FORWARD:** [STEP 20 Show only the Blazor page on the main from](STEP-20-Show-only-the-Blazor-page-on-the-main-from)