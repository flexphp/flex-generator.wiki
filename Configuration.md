## Configuration

First look up this [recommendations](https://symfony.com/doc/current/best_practices.html "Best Practices")

Options in each page in books are:

| Keyword         | Default Value | Description |
|-----------------|---------------|--------------------------------------------------------------------------|
| __Name__*       | None          | Field Name, it is used in persistence (database, web services, etc). See more info [here](https://dev.mysql.com/doc/refman/8.0/en/identifiers.html "MySQL Reference"). |
| __DataType__*   | None          | Data Type used in validations. See more info [Doctrine Matrix Mapping Types](https://www.doctrine-project.org/projects/doctrine-dbal/en/2.9/reference/types.html#mapping-matrix "Doctrine Mapping Types Reference"). |
| __Type__        | text          | Input Type used in [HTML forms](https://symfony.com/doc/current/reference/forms/types.html "Input Types for HTML"), [Commands](https://symfony.com/doc/current/console/input.html "Input Types for Command") and API/WS. |
| __Label__       | Name          | Label for input, it's used when data is show to "End User".|
| __Default__     | None          | Default value for input in _create (C)_ context. |
| __Constraints__ | None          | [Contraints](http://parsleyjs.org/doc/index.html#validators "Rules Available") applied for input in _create (C)_ and _update (U)_ context. |
| __Header__      | Label ? Name  | Name use in header for input in _index (I)_ context. |
| __Align__       | text=left, number=right | Align for input in _index (I)_ context. |
| __TypeShow__    | text          | Input Type used in _index (I)_ and _read (R)_ context. |
| __Format__      | None          | Determine format to show value's input in context. |
| __Help__        | None          | Help message show to "End User" and _create (C)_, _update (U)_ context. |
| __Context__     | ICRUD         | Define where input is used, See [context](#context) |

> \* Keyword is mandatory

## Context

 - _(I)_: Index
 - _(C)_: Create
 - _(R)_: Read
 - _(U)_: Update
 - _(D)_: Delete
