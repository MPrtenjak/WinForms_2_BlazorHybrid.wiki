## Problem: Currently, the member data in our Blazor forms is only read when the form is created. If a user changes the data, it is not automatically updated.

To address this problem, we will implement an event mechanism that triggers when the data changes. This event will be triggered in our legacy application, and our Blazor forms will listen for this event and update the data accordingly.

## Step 11.1: Implement an Event for Data Changes

We will create a `MessageBroker` class responsible for handling messages. Initially, it will handle a generic `DatabaseChange` event, but it can be extended to handle other types of events, such as `DataAdded` or `DataModified`.

```C#
internal class MessageBroker
{
  public event EventHandler DatabaseChangedEvent;

  public void NotifyDatabaseChange()
  {
    DatabaseChangedEvent?.Invoke(this, EventArgs.Empty);
  }
}
```

## Step 11.2: Add a Singleton Instance of the `MessageBroker` Class

To use the `MessageBroker` class, we need to register it as a singleton in our startup procedure. 

Add the following line to your `program.cs` file: `services.AddSingleton<MessageBroker>()`.

## Step 11.3: Generate an Event Whenever the Data Changes

Data changes occur in our legacy application. Therefore, we need to identify the places in our legacy application where data changes and generate the `DatabaseChangedEvent` accordingly.

Upon examining our legacy application, we find that data changes trigger the `ReadData` function. Therefore, we will add the event generation code to this function:

```C#
private void ReadData()
{
  try
  {
    conn = new SQLiteConnection(connectString);
    conn.Open();
    
    // ... other code ...
    
    // -------------  ADD THIS -------------
    var messageBroker = Program.serviceProvider.GetService<MessageBroker>();
    messageBroker.NotifyDatabaseChange();
    // -------------  ADD THIS -------------
  }
  catch (Exception ex)
  {
    MessageBox.Show(ex.Message);
  }
}
```

## Step 11.4: Capture the Event and Update the Data

Now that our legacy application generates events when data changes, we need to capture these events in our Blazor forms and update the data accordingly.

In the `Members.razor` page, inject the `MessageBroker` at the top of the page: `@inject MessageBroker messageBroker`. Then, modify the code as follows:

```C#
@code {
  private MemberRepository memberRepository = null;
  private List<Member> members = null;

  protected override void OnInitialized()
  {
    memberRepository = new MemberRepository(connectionStringHolder.ConnectionString);
    messageBroker.DatabaseChangedEvent += StateChanged;
    StateChanged(this, null);
  }

  public void Dispose()
  {
    messageBroker.DatabaseChangedEvent -= StateChanged;
  }

  public void StateChanged(object sender, EventArgs e)
  {
    members = memberRepository.ReadAllMembers();
    StateHasChanged();
  }
}
```

In this code, we subscribe to the event during initialization and unsubscribe during disposal. Whenever we receive a `DatabaseChange` notification, we reread the members from the database and notify Blazor that the data has changed (`StateHasChanged()`).

## Result: Synchronization Between Forms

With these changes, we have implemented synchronization between our forms. If anyone changes the data in our legacy application, all Blazor forms will receive the notification, reread the data from the database, and update the displayed information accordingly.


**BACK:** [STEP 10 Showing members in Blazor form](STEP-10-Showing-members-in-Blazor-form)

**FORWARD:** [STEP 12 Communicating from Blazor form back to legacy application](STEP-12-Communicating-from-Blazor-form-back-to-legacy-application)