## Improvement: Add "Add Member" Functionality to the Blazor Form

Currently, all actions in our application are performed on the old WinForms form. To enhance user convenience, we will implement the "Add Member" action on our Blazor form.

### Step 16.1: Add Form Elements to the Blazor Form and Connect Them to the Model

For this step, we assume that you are familiar with programming Razor pages and have basic knowledge of Blazor. 

#### Step 16.1.1: The Model

The model for our page is a simple `Member` class, which we already have. We can add a `Member` object called `currentMember` to our page:

```C#
private Member currentMember = new();
```

#### Step 16.1.2: The Form

To enable users to enter member data, we need to add a form to our page. To use Blazor's form elements, we need to import the `Microsoft.AspNetCore.Components.Forms` namespace in the `_imports.razor` page:

```
@using Microsoft.AspNetCore.Components.Forms
```

With the import in place, we can add a form to our page and connect it to the model:

```BLAZOR
<EditForm Model="@currentMember">
  <div class="row">
    <div class="col">
      <InputText @bind-Value="currentMember.FirstName" class="form-control" placeholder="First name" />
    </div>
    <div class="col">
      <InputText @bind-Value="currentMember.LastName" class="form-control" placeholder="Last name" />
    </div>
    <div class="col">
      <InputText @bind-Value="currentMember.Address" class="form-control" placeholder="Address" />
    </div>
    <div class="col">
      <button type="button" class="btn btn-outline-primary btn-sm" @onclick="() => AddMember()">Add</button>
    </div>
  </div>
</EditForm>
```

#### Step 16.1.3: The Action

To add a member, the form on the page will call the `AddMember` method. We need to add this method:

```BLAZOR
private void AddMember()
{
  messageBroker.AddMember(currentMember);
  currentMember = new();
}
```

The `AddMember` method executes the `AddMember` action by invoking the appropriate method in the `MessageBroker`. It also clears the `currentMember` variable after the action is complete.

### Step 16.2: Add a New Event to the MessageBroker

As seen from the code, we need to add a new method, `AddMember`, to our `MessageBroker` class:

```C#
public void AddMember(Member member)
{
  AddMemberEvent?.Invoke(this, new MemberEventArgs(member));
}
```

To complement the method, we also need to add a new event, `AddMemberEvent`:

```C#
public event EventHandler AddMemberEvent;
```

### Step 16.3: Add a New EventArgs Class

Up until now, we have been dealing with member IDs (`MemberIdEventArgs`) for editing and deleting members. However, since we are passing the entire `Member` object for adding a member, we need a `MemberEventArgs` class:

```C#
internal class MemberEventArgs : EventArgs
{
	public Member Member { get; init; }

	public MemberEventArgs(Member member)
	{
		Member = member;
	}
}
```

### Step 16.4: Respond to the AddMember Event in the Main Form

Whenever the user clicks the "Add" button on our form, we generate an `AddMember` event with the member's data. In the Main form, we need to respond to this event.

#### Step 16.4.1: Subscribe and Unsubscribe to the AddMember Event

Similar to subscribing and unsubscribing to `EditMemberEvent` and `DeleteMemberEvent`, we need to add a subscription to `AddMemberEvent` in the constructor of `Main.cs`:

```C#
// Subscribe
messageBroker.AddMemberEvent += AddMember;

// Unsubscribe
messageBroker.AddMemberEvent -= AddMember;
```

#### Step 16.4.2: Add Code to Add a Member

As we are working with a legacy codebase, we cannot simply write code to add data to the database. We need to use the existing functions in the codebase. To accomplish this, we populate all three input boxes on the form (as a user would on the original form) and then call the `Add` method:

```C#
private void AddMember(object sender, EventArgs e)
{
	Member member = ((MemberEventArgs)e).Member;

	if (member != null)
	{
		txt_firstname.Text = member.FirstName;
		txt_lastname.Text = member.LastName;
		txt_address.Text = member.Address;
		Add(this, null);
	}
}
```

We now have an "Add" button on the Blazor form, so we can remove the corresponding button on the Main form.

## Result: Adding a New Member from the Blazor Form

When you enter data into the Blazor form and click the "Add" button, the following will occur:
1. The data will be transferred to the Main form and populated into the corresponding text boxes.
2. The data will be written to the database using the existing functions in the legacy application.
3. A message box will appear to indicate the success of the action.
4. The data table will be refreshed to display the newly added member.

All these actions are performed in our legacy application without having to write additional code.



**BACK:** [STEP 15 Make a page prettier by using the Bootstrap library](STEP-15-Make-a-page-prettier-by-using-the-Bootstrap-library)

**FORWARD:** [STEP 17 Implementing Update Action](STEP-17-Implementing-Update-Action)