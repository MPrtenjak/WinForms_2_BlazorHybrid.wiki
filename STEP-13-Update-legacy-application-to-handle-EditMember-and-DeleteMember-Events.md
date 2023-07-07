## Problem: In Step 12, we generated the events `EditMember` and `DeleteMember`, but we have not yet implemented them in our legacy application.

Now we need to examine our legacy application and figure out how we can implement these two new events. However, we can write the basic code structure that we will extend further.

## Step 13.1: Respond to `MessageBroker` Events

In the constructor of our legacy application form, we need to subscribe to the `EditMemberEvent` and `DeleteMemberEvent` events. On closing the form, we should unsubscribe from these events. Update the constructor of the Main form as follows:

```C#
public Main()
{
  InitializeComponent();

  connectString = @"Data Source=" + Application.StartupPath + @"\Database\crud.db;version=3";
  var connectionStringHolder = Program.serviceProvider.GetService<ConnectionStringHolder>();
  connectionStringHolder.ConnectionString = connectString;

  GenerateDatabase();

  // -------------  ADD THIS -------------
  var messageBroker = Program.serviceProvider.GetService<MessageBroker>();
  messageBroker.EditMemberEvent += EditMember;
  messageBroker.DeleteMemberEvent += DeleteMember;

  this.FormClosing += (sender, e) =>
  {
    messageBroker.EditMemberEvent -= EditMember;
    messageBroker.DeleteMemberEvent -= DeleteMember;
  };
  // -------------  ADD THIS -------------
}
```

## Step 13.2: Implement the Skeleton of `EditMember` and `DeleteMember` Functions

We referenced these two new functions in the constructor, so now we need to implement them. The current implementation is a skeleton that will be extended later. These functions receive a `MemberIdEventArgs` argument, allowing us to retrieve the ID of the member that we want to modify or delete.

```C#
private void EditMember(object sender, EventArgs e)
{
  long memberId = ((MemberIdEventArgs)e).MemberId;
  
  // To be implemented
}

private void DeleteMember(object sender, EventArgs e)
{
  long memberId = ((MemberIdEventArgs)e).MemberId;
  
  // To be implemented
}
```

## Step 13.3: Implement a Function to Select a DataGridView Row Based on Member ID

The legacy application appears to modify or delete the selected row in the DataGridView. To modify the data, we need to write a function that selects the appropriate row based on the member ID received from the event message.

Here is a simple function using LINQ that finds the first row in the DataGridView that matches the member ID:

```C#
private bool SelectDataRowWithMemberId(long memberId)
{
  var row = dataGridView1.Rows
    .Cast<DataGridViewRow>()
    .FirstOrDefault(row => (long)row.Cells[0].Value == memberId);

  if (row == null)
    return false;

  row.Selected = true;
  return true;
}
```

This function selects the row if found and returns `true`, indicating a successful selection. If the row is not found, it returns `false`.

## Step 13.4: Implement the Delete Record Function

We previously wrote the skeleton of the `DeleteMember` function. Now, with the helper function `SelectDataRowWithMemberId`, we can delete the selected record.

In the legacy application, there is a function called `Delete` that expects the member ID to be stored in a global variable named `id`. Set the `id` variable and call the `Delete` function:

```C#
private void DeleteMember(object sender, EventArgs e)
{
  long memberId = ((MemberIdEventArgs)e).MemberId;
  if (SelectDataRowWithMemberId(memberId))
  {
    id = (int)memberId;
    Delete(this, null);
  }
}
```

## Step 13.5: Implement the Edit Record Function

To edit a record in the legacy application, there is a function called `Edit` that we need to call. Additionally, we can help the user by automatically selecting the TextBox for entering the member name, allowing the user to start typing immediately.

```C#
private void EditMember(object sender, EventArgs e)
{
  long memberId = ((MemberIdEventArgs)e).MemberId;
  if (SelectDataRowWithMemberId(memberId))
  {
    Edit(this, null);
    txt_firstname.Focus();
  }
}
```

## Result: Two-Way Communication between Blazor and Legacy Application

With these changes, we have implemented two-way communication between the Blazor form and the legacy application. Users can select actions in the Blazor form, and the corresponding code will be executed in the legacy application.


**BACK:** [STEP 12 Communicating from Blazor form back to legacy application](STEP-12-Communicating-from-Blazor-form-back-to-legacy-application)

**FORWARD:** [STEP 14 Adding Blazor form to original form on a legacy application](STEP-14-Adding-Blazor-form-to-original-form-on-a-legacy-application)