### Missing dates

Date columns storing missing values as "" cause the following error:

`PG::InvalidDatetimeFormat: ERROR:  invalid input syntax for type date: ""`

Simply opening the CSV file in Li breOffice and re-saving has fixed the problem. Essentially,
removing "" fixes this problem.


### Negative dates

Negative dates cause the following error:

`PG::InvalidDatetimeFormat: ERROR:  invalid input syntax for type date: "-0001-01-03"`

You can use the "BC" suffix instead, e.g. "0001-01-03 **BC**".