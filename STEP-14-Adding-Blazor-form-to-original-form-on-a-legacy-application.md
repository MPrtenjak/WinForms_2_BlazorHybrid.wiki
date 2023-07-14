## Improvement: Adding a Blazor Form to the Legacy Application

In this final step, we will enhance our legacy application by integrating the Blazor form. Users can now choose to work with either the traditional `DataGridView` **or the new Blazor form**.

To implement this improvement, we will add a `TabControl` to the `Main` form and include both the `DataGridView` and the Blazor form as separate tabs.

### Step 14.1: Add `TabControl` to the Legacy `Main` Form

1. In the Visual Studio Designer, add a `TabControl` control to the `Main` form. Adjust its position and size to match the existing `DataGridView`.
2. Move the existing `DataGridView` control to the first tab (`tabPage1`) of the `TabControl`.
    - **Note:** When moving the `DataGridView`, make sure to use the Document Outline window to preserve event bindings. Simply drag the `DataGridView` control from the form to `tabPage1` in the Document Outline window.
3. Dock the `DataGridView` component to fill the `tabPage1`.
4. Drag and drop the `BlazorWebView` control to the second tab (`tabPage2`) of the `TabControl`.
5. Rename `tabPage1` to "DataGridView" and `tabPage2` to "Blazor View".

### Step 14.2: Update Code-Behind for the Blazor View

We need to add some code to make our Blazor form work properly within the `Main` form.

Copy the relevant code from the `BlazorForm` constructor to the `Main` form constructor:

```C#
public Main()
{
  // Existing code

  // Add the following code
  blazorWebView1.Dock = DockStyle.Fill;
  blazorWebView1.HostPage = "wwwroot\\index.html";
  blazorWebView1.Services = Program.serviceProvider;
  blazorWebView1.RootComponents.Add<Members>("#app");
}
```

With these changes, users can now choose to work with either the traditional `DataGridView` or the new Blazor form within the legacy application. They can switch between tabs to access the desired functionality.

## Result: Users can now work with the `DataGridView` or the new Blazor form


**BACK:** [STEP 13 Update legacy application to handle EditMember and DeleteMember Events](STEP-13-Update-legacy-application-to-handle-EditMember-and-DeleteMember-Events)

**FORWARD:** [STEP 15 Make a page prettier by using the Bootstrap library](STEP-15-Make-a-page-prettier-by-using-the-Bootstrap-library)