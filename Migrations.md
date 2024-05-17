```json
{
    "id": null,
    "date": null,
    "number": 0,
    "indexes": [],
    "tables": [
        {
            "name": "celebrities",
            "fields": [
                {
                    "name": "name",
                    "params": [
                        "name",
                        "varchar(300)",
                        "not null",
                    ]
                }
            ],
            "indexes": {}
        }
    ]
}
```


## Fields

The `Field` class defines a generic field in a database table. It serves as a base class for more specific field types like `CharField`. It includes various attributes and methods to manage the properties and behavior of database fields.

__Conversion methods__

```python
def to_python(self, data):
    return data
```
Converts the given data to a Python string. If the data is None, it returns None.

```python
def to_database(self, data):
    return data
```

Converts the given data to a string if it is not already one, then calls the superclass method to convert it to the database representation.

__Usage example__

```python

from lorelie.database.base import Database
from lorelie.fields.base import CharField, IntegerField
from lorelie.tables import Table

table = Table(
    'products',
    fields=[
        CharField('name'),
        IntegerField('price', default=0),
        DateTimeField('created_on', auto_add=True)
    ]
)

db = Database(table)
db.migrate()
```