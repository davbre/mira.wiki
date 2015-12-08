### Missing dates

Date columns storing missing values as "" cause the following error:

`PG::InvalidDatetimeFormat: ERROR:  invalid input syntax for type date: ""`

Simply opening the CSV file in Li breOffice and re-saving has fixed the problem. Essentially,
removing "" fixes this problem.


### Negative dates

Negative dates cause the following error:

`PG::InvalidDatetimeFormat: ERROR:  invalid input syntax for type date: "-0001-01-03"`

You can use the "BC" suffix instead, e.g. "0001-01-03 **BC**".


### Indexing fails with large strings

`ActiveRecord::StatementInvalid: PG::ProgramLimitExceeded: ERROR:  index row size 3432 exceeds maximum 2712 for index "name_of_table_column_index"
HINT:  Values larger than 1/3 of a buffer page cannot be indexed.
Consider a function index of an MD5 hash of the value, or use full text indexing.`

One solution is to instruct Mira not to index the column by specifying the following within the corresponding field object in the datapackage.json file:

<pre>
    {
        "name" : "name_of_your_long_string_variable",
        "type": "string",
        <strong>"mira": {
            "index": false
        }</strong>
    }
</pre>