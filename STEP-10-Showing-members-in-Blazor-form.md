## Problem: Displaying Members in Blazor Forms

Currently, our Blazor forms are displaying counters, but we need to modify them to show members instead.

## Step 10.1: Implement a Function to Read Members from the Database

**DO:** Add a function to the repository to read members from the database.

To display members in our Blazor forms, we require a function that retrieves members from the database. Let's add a function called `ReadAllMembers` to the `MemberRepository` class:

```C#
public List<Member> ReadAllMembers()
{
  var members = new List<Member>();
  using (var conn = CreateConnection())
  {
    conn.Open();
    var sql = "SELECT * FROM member";
    var cmd = new SQLiteCommand(sql, conn);

    var reader = cmd.ExecuteReader();
    while (reader.Read())
    {
      members.Add(new Member
      {
        Id = (long)reader["Id"],
        FirstName = reader["FirstName"].ToString(),
        LastName = reader["LastName"].ToString(),
        Address = reader["Address"].ToString()
      });
    }
  }

  return members;
}
```

## Step 10.2: Create a New Page to Display Members on the Form

**DO:** Implement a new Razor page to display members on the screen.

Now that we have a function to read members, we can create a new Razor page to display them. Here is the code for the `Members.razor` page:

```C#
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
        </tr>
      }
    </tbody>
  </table>
}


@code {
  private MemberRepository memberRepository;
  private List<Member> members;

  protected override void OnInitialized()
  {
    memberRepository = new MemberRepository("<some connection string>");
    members = memberRepository.ReadAllMembers();
  }
}
```

This code creates a table that displays the members on the screen. Initially, it shows a "Loading..." message, and once the members are retrieved from the repository, they are displayed in the table.

**Note:** The connection string in `<some connection string>` should be replaced with the actual connection string to the database.

## Step 10.3: Obtaining the Connection String

Currently, the connection string is created in the constructor of the Main form. However, in a legacy application, constructing the connection string may be complex. To address this, we will create a singleton class to hold the connection string, set it in the legacy application, and use it in our Blazor form.

### Step 10.3.1: Creating a Class for Storing the Connection String

**DO:** Create a class to store the connection string and functions to store and retrieve it:

```C#
internal class ConnectionStringHolder
{
  public string ConnectionString
  {
    get
    {
      if (_connectionString == null)
        throw new ArgumentException("Connection string is not set");

      return _connectionString;
    }
    set
    {
      _connectionString = value;
    }
  }

  private string _connectionString = null;
}
```

This class allows changing the connectionstring while throwing an exception if the connection string is accessed before being set.

### Step 10.3.2: Set the Global Connection String when Known

We will create a singleton class in our `program.cs` and then access this singleton in our legacy application to set the connection string.

**DO:** Create a singleton in the `program.cs` file:

```C#
static void Main()
{
  var services = new ServiceCollection();
  services.AddWindowsFormsBlazorWebView();
  services.AddBlazorWebViewDeveloperTools();
  
  services.AddSingleton<CounterData>();
  services.AddSingleton<ConnectionStringHolder>();
  
  // -------------  ADD THIS -------------
  services.AddSingleton<ConnectionStringHolder>();
  // -------------  ADD THIS -------------
  
  serviceProvider = services.BuildServiceProvider();

  Application.EnableVisualStyles();
  Application.SetCompatibleTextRenderingDefault(false);
  Application.Run(new Main());
}
```

**DO:** Update the ConnectionString singleton in the legacy application

We have determined that the connection string is constructed in the constructor of our main form. In that location, we should update our singleton as well:

```C#
public Main()
{
  InitializeComponent();

  connectString = @"Data Source=" + Application.StartupPath + @"\Database\crud.db;version=3";
  
  // -------------  ADD THIS -------------
  var connectionStringHolder = Program.serviceProvider.GetService<ConnectionStringHolder>();
  connectionStringHolder.ConnectionString = connectString;
  // -------------  ADD THIS -------------
  
  GenerateDatabase();
}
```

### Step 10.3.3: Use the ConnectionString Singleton on the Razor Page

Now that we have set the connection string, we can use it on the `Members.razor` page. Make the following modifications:
* Add `@inject ConnectionStringHolder connectionStringHolder` at the top of the page.
* Use it when creating the repository: `new MemberRepository(connectionStringHolder.ConnectionString)`.

### Step 10.4: Display Data on the Form

We already have a Blazor form, but it currently displays a Counter page. To show members instead of the counter, we simply need to set a different root component:

```C#
public BlazorForm()
{
  InitializeComponent();

  blazorWebView1.Dock = DockStyle.Fill;

  blazorWebView1.HostPage = "wwwroot\\index.html";
  blazorWebView1.Services = Program.serviceProvider;
  
  // -------------  CHANGE THIS -------------
  blazorWebView1.RootComponents.Add<Members>("#app");
  // -------------  CHANGE THIS -------------
}
```

## Result: Displaying Members Data in the Blazor Form

With these changes, the Blazor form will display all the members from the database. 

When users open the form, they will see the members' information.


**BACK:** [STEP 9 Implement synchronization between Blazor Forms](STEP-9-Implement-synchronization-between-Blazor-Forms)

**FORWARD:** [STEP 11 Synchronizing data between forms](STEP-11-Synchronizing-data-between-forms)