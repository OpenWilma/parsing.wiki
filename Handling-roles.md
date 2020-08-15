If account type is "passwd", then Wilma supports many identities per username. See below on how to check the current user's account type.

Without proper handling, Wilma is unable to function. 

Every identity has its "slug", or prefix. In example: /!027454
`02` is the account type, and `7454` is the ID of that role.

Wilma user types:
* 1 = Teacher
* 2 = Student
* 3 = Staff
* 4 = Parent
* 5 = Workplace Instructor
* 6 = Management
* 7 = Wilma-account

## Checking user's role

By making a GET request to `https://<wilmaserver>/overview`, you'll get `Role` in that JSON response.
````
{
    "Role": "passwd",
    "AddAppt": false,
    "Exams": [],
    "Groups": []
}
````
`Role` says "passwd", and "passwd" means roles. 

## Listing identities under "passwd" account role
`/overview` doesn't list the identities, you'll have to parse them from `https://<wilmaserver>/`:

````
<div class="row">
	<input type="hidden" id="role-selection">
		<div class="resp-column col-lg-6 col-md-6 col-sm-12 col-xs-12 left nodrag"></div>
		<div class="resp-column col-lg-6 col-md-6 col-sm-12 col-xs-12 right nodrag"></div>
		<div class="panel">
			<div class="panel-body">
				<h1>
					<a class="text-style-link" href="/!01118/">Heikki Hypoteesi
							
						<small>Esimerkkilän peruskoulu (0-9)</small>
					</a>
				</h1>
			</div>
		</div>
		<div class="panel">
			<div class="panel-body">
				<h1>
					<a class="text-style-link" href="/!044291/">Titta Tapola (huoltaja)
							
						<small>Esimerkkilän peruskoulu (0-9)</small>
						<span class="lem">, 9C</span>
					</a>
				</h1>
			</div>
		</div>
		<div class="panel">
			<div class="panel-body">
				<h1>
					<a class="text-style-link" href="/!024291/">Titta Tapola (opiskelija)
							
						<small>Esimerkkilän peruskoulu (0-9)</small>
					</a>
				</h1>
			</div>
		</div>
	</div>
</div>
````

There's this element: `<input type="hidden" id="role-selection">`. You can use its ID to find it. If it exists, identities can be found by getting its parent. And looking for <a> elements in the parent.

After identity selection, append the slug or the link to the Wilma server URL, i.e. `https://<wilmaserver>/!024291/`