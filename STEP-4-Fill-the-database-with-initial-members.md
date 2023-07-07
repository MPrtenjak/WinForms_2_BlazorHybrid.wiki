## PROBLEM: If we create a new database, it is empty

When creating a new database, it is currently empty, lacking any initial data. The application operates with members, where each member has an ID, First Name, Last Name, and Address. However, there is no object in place to capture this information.

## Step 4.1: Create a Member Data Transfer Object (DTO)

To address this, create a new class called `Member` with four properties: `ID`, `FirstName`, `LastName`, and `Address`. This will serve as a Data Transfer Object (DTO) to represent a member's data.

```C#
public class Member
{
  public long Id { get; set; }
  public string FirstName { get; set; }
  public string LastName { get; set; }
  public string Address { get; set; }
}
```

**RESULT:** `Member` Class Created

With the addition of the `Member` class, there will be a convenient structure to hold the relevant member details.

Additionally, we need some initial member data to populate the database. To achieve this, create a function that returns an array containing 10 randomly generated members.

## Step 4.2: Create a Function for Initial Member Data

Implement a static class called `InitialMembers` with a static public function called `GetInitialMembers`, which returns an array of 10 randomly generated members.

```C#
internal static class InitialMembers
{
  public static Member[] GetInitialMembers()
  {
    return new Member[]
    {
      new Member { FirstName = "Sophia", LastName =  "Johnson", Address =   "123 Maple Street"},
      new Member { FirstName = "Ethan", LastName =  "Anderson", Address =   "456 Oak Avenue"},
      new Member { FirstName = "Olivia", LastName =  "Wilson", Address =   "789 Pine Lane"},
      new Member { FirstName = "Liam", LastName =  "Thompson", Address =   "321 Elm Road"},
      new Member { FirstName = "Ava", LastName =  "Martinez", Address =   "987 Cedar Court"},
      new Member { FirstName = "Noah", LastName =  "Garcia", Address =   "654 Birch Street"},
      new Member { FirstName = "Isabella", LastName =  "Lewis", Address =   "876 Spruce Avenue"},
      new Member { FirstName = "Lucas", LastName =  "Lee", Address =   "543 Walnut Lane"},
      new Member { FirstName = "Mia", LastName =  "Hernandez", Address =   "210 Pineapple Road"},
      new Member { FirstName = "Oliver", LastName =  "Walker", Address =   "135 Oakwood Drive"}
    };
  }
}
```

**RESULT:** `InitialMembers` Class Created

By calling the `GetInitialMembers` function from the `InitialMembers` class, you can obtain an array with 10 initial member data sets.

Furthermore, we require a `MemberRepository` class responsible for interacting with the database.

## Step 4.3: Implement a `MemberRepository` Class

Create a `MemberRepository` class that accepts a connection string in its constructor. The class should include an `Add` function to add a new member to the database. Additionally, for ease of use, add an `AddInitialMembers` function that invokes the `Add` function for each initial member.

```C#
internal class MemberRepository
{
  public MemberRepository(string connectionString)
  {
    _connectionString = connectionString;
  }

  public void Add(Member member)
  {
    using (var conn = createConnection())
    {
      conn.Open();
      using (var cmd = conn.CreateCommand())
      {
        cmd.CommandText = @"INSERT INTO member (firstname, lastname, address) VALUES(@firstname, @lastname, @address)";
        cmd.Parameters.Add(new SQLiteParameter("@firstname", member.FirstName));
        cmd.Parameters.Add(new SQLiteParameter("@lastname", member.LastName));
        cmd.Parameters.Add(new SQLiteParameter("@address", member.Address));
        cmd.ExecuteNonQuery();
      }
    }
  }

  public void AddInitialMembers()
  {
    foreach (var member in InitialMembers.GetInitialMembers())
      Add(member);
  }

  private SQLiteConnection createConnection() => new SQLiteConnection(_connectionString);

  private readonly string _connectionString;
}
```

**RESULT:** `MemberRepository` Class Created

With the implementation of the `MemberRepository` class, you will have a dedicated class for database operations related to members.

Finally, the `GenerateDatabase` function in the original program needs to be modified.

## Step 4.4: Modify the `GenerateDatabase` Function

Revise the `GenerateDatabase` function in the original program to create the database, followed by instantiating a `MemberRepository` object and invoking the `AddInitialMembers` function.

```C#
private void GenerateDatabase()
{
  String path = Application.StartupPath + @"\Database\crud.db";
  if (!File.Exists(path))
  {
    // Create Folder if does not exists
    var dbFolder = Application.StartupPath + @"\Database";
    if (!Directory.Exists(dbFolder))
      Directory.CreateDirectory(dbFolder);

    conn = new SQLiteConnection(connectString);
    conn.Open();
    string sql = "CREATE TABLE member (ID INTEGER PRIMARY KEY AUTOINCREMENT, firstname TEXT, lastname TEXT, address TEXT)";
    cmd = new SQLiteCommand(sql, conn);
    cmd.ExecuteNonQuery();
    conn.Close();

    // -------------  ADD THIS -------------
    // Add initial members
    var memberRepository = new MemberRepository(connectString);
    memberRepository.AddInitialMembers();
    // -------------  ADD THIS -------------  
  }
}
```

## IMPORTANT NOTE

Please note that the original program exhibits various issues, such as not disposing connections, using global commands, and more.

**However, it is essential to remember that we will not modify this code since we assume it is a large application where we fear potential unintended consequences.** Thus, we will only make minor changes, such as calling a newly created function after the database creation process, to avoid any potential issues.

## RESULT: Initial data is added to newly created database


**BACK:** [STEP 3 If the database does not exist, then also folder must be created](STEP-3-If-the-database-does-not-exist,-then-also-folder-must-be-created)

**FORWARD:** [STEP 5 Upgrading to .NET 7.0](STEP-5-Upgrading-to-.NET-7.0)