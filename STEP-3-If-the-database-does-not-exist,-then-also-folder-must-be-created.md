## PROBLEM: Missing Database in Release Mode

The initial database is included in the ZIP file under the `/database` folder. However, when compiling the program in release mode, the database is missing. The program contains a function called `GenerateDatabase`, which attempts to create a new database in the `/database` subfolder. However, this subfolder does not exist.

**DO:** Fix the `GenerateDatabase` function

To resolve this issue, modify the `GenerateDatabase` function so that it also creates the `/database` folder if it does not already exist.

```csharp
private void GenerateDatabase() {
  String path = Application.StartupPath + @"\Database\crud.db";
  if (!File.Exists(path))
  {
    // -------------  ADD THIS -------------
    // Create Folder if does not exists
    var dbFolder = Application.StartupPath + @"\Database";
    if (!Directory.Exists(dbFolder))
      Directory.CreateDirectory(dbFolder);
    // -------------  ADD THIS -------------

    conn = new SQLiteConnection(connectString);
    conn.Open();
    string sql = "CREATE TABLE member (ID INTEGER PRIMARY KEY AUTOINCREMENT, firstname TEXT, lastname TEXT, address TEXT)";
    cmd = new SQLiteCommand(sql, conn);
    cmd.ExecuteNonQuery();
    conn.Close();
  }
}
```

## RESULT: Improved Functionality

With this modification, the program will function properly, and if the database is missing, it will be automatically created. This ensures the smooth operation of the program even when the database is absent.


**BACK:** [STEP 2 Repair the Project for a Successful Build](STEP-2-Repair-the-Project-for-a-Successful-Build)

**FORWARD:** [STEP 4 Fill the database with initial members](STEP-4-Fill-the-database-with-initial-members)