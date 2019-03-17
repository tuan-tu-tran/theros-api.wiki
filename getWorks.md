# GET `/works`

[api reference](https://app.swaggerhub.com/apis-docs/doc212/Theros/1.0.0#/works/getWorks)

Returns all the works relevant to a teacher.  
Given the current user:
- fetch all of the classes he teaches in
- fetch all the students of all those classes
- fetch all the works related to those students

See also the [query in the legacy app](https://github.com/doc212/theros/blob/master/site/src/AppBundle/Controller/TeacherController.php#L21)