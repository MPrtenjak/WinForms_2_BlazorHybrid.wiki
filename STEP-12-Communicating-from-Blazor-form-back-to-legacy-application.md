## Problem: Currently, communication between the legacy application and Blazor forms is only one-way. We now want to enable interaction from the Blazor form back to the legacy application.

To achieve this, we will create two actions in the Blazor form: one for modifying a record and another for deleting a record. These actions should trigger changes in the user interface of our legacy application.

## Step 12.1: Implement Actions on the Blazor User Interface

Add two buttons to the `Members.razor` page:

```C#
@inject ConnectionStringHolder connectionStringHolder
@inject MessageBroker messageBroker

<h3>Members</h3>

@if (members == null)
{
  <p><em>Loading...</em></p>
}
else
{
  <table>
    <thead>
      <tr>
        <th>Id</th>
        <th>First Name</th>
        <th>Last Name</th>
        <th>Address</th>

        <!-- Add this -->
        <th>Actions</th> 
      </tr>
    </thead>
    <tbody>
      @foreach (var member in members)
      {
        <tr>
          <td>@member.Id</td>
          <td>@member.FirstName</td>
          <td>@member.LastName</td>
          <td>@member.Address</td>
          <!-- Add this -->          
          <td>
            <button @onclick="() => EditMember(member)">Edit</button>
            <button @onclick="() => DeleteMember(member)">Delete</button>
          </td>
        </tr>
      }
    </tbody>
  </table>
}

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

  // -------------  ADD THIS -------------
  private void EditMember(Member member)
  {
    // To be implemented
  }

  private void DeleteMember(Member member)
  {
    // To be implemented
  }
}
```

## Step 12.2: Extend `EventArgs` to Include Member ID

These two messages, `EditMember` and `DeleteMember`, will have to carry the ID of a member that we want to edit or delete. So we have to extend the generic `EventArgs` class to `MemberIdEventArgs` that will carry the `MemberID` as a payload:

```C#
internal class MemberIdEventArgs : EventArgs
{
  public long MemberId { get; init; }

  public MemberIdEventArgs(long memberId)
  {
    MemberId = memberId;
  }
}
```

## Step 12.3: Implement Events Triggered by the Actions

We already have a Message broker class, so we can extend this class with two events for modifying and deleting a record:

```C#
internal class MessageBroker
{
  public event EventHandler DatabaseChangedEvent;
  public event EventHandler EditMemberEvent;   // Added this
  public event EventHandler DeleteMemberEvent; // Added this

  public void NotifyDatabaseChange()
  {
    DatabaseChangedEvent?.Invoke(this, EventArgs.Empty);
  }

  public void EditMember(long memberId)
  {
    EditMemberEvent?.Invoke(this, new MemberIdEventArgs(memberId));
  }

  public void DeleteMember(long memberId)
  {
    DeleteMemberEvent?.Invoke(this, new MemberIdEventArgs(memberId));
  }
}
```

## Step 12.4: Generate Events on the Blazor Form

Now that we have events ready, we should generate them on our Blazor form. So we should repair our `Members.razor` page by generating these events on a button click:

```C#
private void EditMember(Member member)
{
  messageBroker.EditMember(member.Id);
}

private void DeleteMember(Member member)
{
  messageBroker.DeleteMember(member.Id);
}
```

## Step 12.5: Consume events in our legacy application

This is a bigger step because we will have to examine the legacy application and find a way to implement these two events, and we will solve this in the next step.

## Result: New events on Blazor form

Currently, the user sees new buttons on the Blazor form in our application, but nothing happens if they press one, as actions still need to be implemented.


**BACK:** [STEP 11 Synchronizing data between forms](STEP-11-Synchronizing-data-between-forms)

**FORWARD:** [STEP 13 Update legacy application to handle EditMember and DeleteMember Events](STEP-13-Update-legacy-application-to-handle-EditMember-and-DeleteMember-Events)