## Improvement: Add "Clear" Functionality to the Blazor Form

In the previous step, we added the "Update" functionality to the Blazor form. Now, we will add the "Clear" functionality.

### Step 18.1: Update the Blazor Form

#### Add a Button

```HTML
<button type="button" class="btn btn-outline-success btn-sm" style="margin-left: 0.5rem" @onclick="() => ClearMember()">Clear</button>
```

#### Implement the ClearMember Action

```C#
private void ClearMember()
{
  messageBroker.ClearMember();
  currentMember = new();
}
```

### Step 18.2: Update the MessageBroker

```C#
public event EventHandler ClearMemberEvent;

public void ClearMember()
{
	ClearMemberEvent?.Invoke(this, EventArgs.Empty);
}
```

### Step 18.3: Update the Main Form

The Main form needs to respond to the `ClearMemberEvent`, so we need to subscribe and unsubscribe accordingly:

```C#
// Subscribe
messageBroker.ClearMemberEvent += ClearMember;

// Unsubscribe
messageBroker.ClearMemberEvent -= ClearMember;
```

We can remove the "Clear" button from the Main form.

```C#
private void ClearMember(object sender, EventArgs e)
{
    Clear(this, null);
}
```

## Result: Clear Data from the Blazor Form

By implementing the "Clear" functionality in the Blazor form, we have successfully moved the clear functionality from the Main form to the Blazor form.


**BACK:** [STEP 17 Implementing Update Action](STEP-17-Implementing-Update-Action)

**FORWARD:** [STEP 19 Moving the last button to Blazor Form](STEP-19-Moving-the-last-button-to-Blazor-Form)