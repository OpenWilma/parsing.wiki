## WIP!

Exams can be retrieved using two methods.

# JSON (limited data)

`/overview` POST-request provides some exam data, but it's heavily limited compared to offical API with API-key.

Using overview request, you get only limited amounts of data about current month's exam. Offical API returns all exams and upcoming ones too.

Body data:

- `date`: Date of month in format `dd.MM.yyyy`
- `getfullmonth`: `true`
- `formkey`: Form Key of selected user

Response:

```json
{
   "Role":"student",
   "AddAppt":false,
   "Schedule":[],
   "Exams":[],
   "Groups":[]
}
```

Exams are contained in `Exams` array.

Example Exam object:
```json
{
   "Id":175362,
   "ExamId":102727,
   "Course":"OPNWLMA.1",
   "CourseId":16287,
   "Name":"OpenWilma Ohje",
   "CourseTitle":"OpenWilman käyttöohje ja muuta pulinaa",
   "Grade":"10+",
   "VerbalGrade": "Optional verbal grade!",
   "Teachers":[
      {
         "TeacherId":2170,
         "TeacherName":"Testausserveri",
         "TeacherCode":"TSRY"
      }
   ],
   "Date":"2.9.2022",
   "Info":"Tässä jotai infoa \r\nMuista oma läppäri mukaan!"
}
```

# Parsing HTML requests (all data)

### Endpoints

Upcoming exams URL: `/exams/calendar`

Past exams URL: `/exams/calendar/past`

---

### Parsing data for upcoming exams


Each exam is taking up its own `table` element with classes `table table-grey`. 
_Example CSS selector: "table.table.table-grey" _

Example exam table content:
```html
<tbody>
    <tr>
        <td class="col-lg-3 col-md-3">
            <strong>to 22.9.2022</strong>
            Klo 12:00
        </td>
        <td>
            Aihetta tähän : FY FY3 : Fysiikka 9k
        </td>
    </tr>

    <tr>
        <th class="col-lg-3 col-md-3">Opettaja</th>
        <td><a href="/!024291/profiles/teachers/213" class="ope profile-link">AHV (Anssi Ahvena Tuen testiope)</a>, <a href="/!024291/profiles/teachers/118" class="ope profile-link">HYP (Heikki Hypoteesi)</a></td>
    </tr>

    <tr>
        <th class="col-lg-3 col-md-3">Lisätietoja</th>
        <td>
            Jotai lisätietoi tähä<br />
            Multiline tuettuna<br />
            Yes
        </td>
    </tr>
</tbody>
```
First table row:
- First table Row
  - First cell: date and time (optional)
  - Second cell: information about Course name, Course code and exam subject (optional)
- Second table row
  - Second cell: Teachers (hyperlink with class `ope`, URL contains teacher ID appended at the end, and name is in the element)
- Third table row (Optional)
  - Second cell: Extra information contained in `td` element


**NOTICE!**
When parsing information about course name, code and exam subject, check string's split result (split with " : ") before finalizing data.
Three separate strings should be present with subject, and only two without.