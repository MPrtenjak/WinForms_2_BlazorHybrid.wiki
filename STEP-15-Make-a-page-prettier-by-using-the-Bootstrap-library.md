## Improvement: Enhance HTML Page Appearance with Bootstrap

In our project, we currently have a basic HTML page with a CSS file obtained from the Blazor startup project. To improve the visual appeal of the page, we can leverage the Bootstrap library, an industry-standard CSS framework.

### Step 15.1: Add Bootstrap CSS Link to Index.html

To utilize Bootstrap, we can either download the library or utilize the convenience of a CDN. In this case, we will use the CDN approach. Open the `index.html` file and add the following link within the `<head>` section:

```HTML
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-9ndCyUaIbzAi2FUVXJi0CjmCapSmO7SnpJef0486qhLnuZ2cdeRhO02iuK6FUUVM" crossorigin="anonymous">
```

### Step 15.2: Implement Bootstrap Elements on the Page

Now that we have access to the Bootstrap library, we can enhance the appearance of our page by replacing the plain `<table>` element in the `Member.razor` file with Bootstrap-styled elements. Replace the existing `<table>` element with the following code:

```BLAZOR
<table class="table">
	<thead>
	  <tr>
		<th scope="col">Id</th>
		<th scope="col">First Name</th>
		<th scope="col">Last Name</th>
		<th scope="col">Address</th>
		<th scope="col">Actions</th>
	  </tr>
	</thead>
	<tbody>
	  @foreach (var member in members)
	  {
		<tr>
		  <th scope="row">@member.Id</th>
		  <td>@member.FirstName</td>
		  <td>@member.LastName</td>
		  <td>@member.Address</td>
		  <td>
			<button type="button" class="btn btn-outline-primary btn-sm" @onclick="() => EditMember(member)">Edit</button>
			<button type="button" class="btn btn-outline-danger btn-sm" @onclick="() => DeleteMember(member)">Delete</button>
		  </td>
		</tr>
	  }
	</tbody>
</table>
```

## Result: Aesthetically Enhanced Page

By incorporating the Bootstrap library into our project, we have unlocked the power of Bootstrap's CSS framework. As a result, the `Member` page now boasts a more visually appealing design, thanks to the utilization of Bootstrap-styled elements.


**BACK:** [STEP 14 Adding Blazor form to original form on a legacy application](STEP-14-Adding-Blazor-form-to-original-form-on-a-legacy-application)

**FORWARD:** [STEP 16 Add member functionality to HTML page](STEP-16-Add-member-functionality-to-HTML-page)