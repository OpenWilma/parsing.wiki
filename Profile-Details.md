In order to get user's
* name
* type
* id
* school
* does this user have role support

We need to parse HTML code from `https://<wilmaurl>/`

## Parsing:
### Name and school
Name could be parsed from (almost) every page as it's displayed in the upper toolbar.

To get the name, search for element with class `teacher` (why `teacher` for the name element? ¯\_(ツ)_/¯).

School name is retrievable similarly, just search for an element with class name `school`.

***


### ID and user type:
To get those details, we need to find an input field with a name `formkey`. (formkey is like visma's CSRF token but only changes when you log in and log out. formkey is used in POST requests.)

Formkey has this kind of structure: `usertype:userid:sessiontoken/key`

In order to extract user type and ID, we need to do a split with an delimiter `:`.
First entry is the type, second is the ID.

Now we need to know what does that type string mean right?

Here's a list what each value means (list is still incomplete, as we haven't discovered all used type strings in Wilma):
* `teacher`: Teacher
* `student`: Student
* `personnel`: School personnel
* `guardian`: Parent of the student
* `instructor`: Workplace instructor
* `management`: Management
* `passwd`: Wilma Account (this type means that account has to choose a role before continuing, for example if the account's type is guardian with multiple students "owned" by it)

There you have it, ID, Type, school and user name.