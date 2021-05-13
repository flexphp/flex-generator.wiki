# Constraints

[Contraints](http://parsleyjs.org/doc/index.html#validators "Rules Available") applied for input in _Create (C)_ and _Update (U)_ Context.

You can use format:

- `plain`: Use plain text with `|` to separate constraints:

```bash
required
required|min:8
required|min:8|max:10
```

Available:

| Rule         | Allowed values                                                                | Input Type      |
|--------------|-------------------------------------------------------------------------------|-----------------|
| `pk`         | Set as [P]rimary [K]ey. True and false bool, 'true' or 'false' as string.     | all             |
| `ai`         | Set as [A]uto-[I]ncremental. True and false bool, 'true' or 'false' as string.| all             |
| `fk`         | Set as [F]oreing [K]ey. 'table', 'table,name', 'table,name,id'                | all             |
| `required`   | true and false bool, 'true' or 'false' as string                              | all             |
| `minlength`  | Zero o positive number                                                        | text            |
| `maxlength`  | Positive number                                                               | text            |
| `length`     | `min` and `max` as numbers, where `max` is greater that `min`                 | text            |
| `mincheck`   | Zero o positive number                                                        | radio, checkbox |
| `maxcheck`   | Positive number                                                               | radio, checkbox |
| `check`      | `min` and `max` as numbers, where `max` is greater that `min`                 | radio, checkbox |
| `min`        | Zero o positive number                                                        | number, digits  |
| `max`        | Positive number                                                               | number, digits  |
| `equalto`    | Name's of another field                                                       | text, numbers   |
| `type`       | text, textarea, email, number, integer, digits, alphanum, url, range, pattern | none            |
| `ca`         | Set as [C]reated [A]t column. Only support datetime data types                | all             |
| `ua`         | Set as [U]pdated [A]t column. Only support datetime data types                | all             |
| `cb`         | Set as [C]reated [B]y column. Only support int data types in foreign keys     | -               |
| `ub`         | Set as [U]pdated [B]y column. Only support int data types in foreign keys     | -               |
| `filter`     | Set [filter operator](https://github.com/flexphp/flex-schema/blob/develop/src/Constants/Operator.php) used in Forms Filter                                                                                | all             |
| `format`     | Set as [formatter](https://github.com/flexphp/flex-schema/blob/develop/src/Constants/Format.php) used to show data in views                                                                             | date, number    |
| `trim`       | Trim spaces in data used in create, update request                            | all             |
| `fchars`     | Numbers of chars used in foreign key trigger field of forms                   | foreign keys    |
| `fkcheck`    | Enabled or disable foreign key check on create or update use cases            | foreign keys    |
| `link`       | Enabled or disable foreign key links in views                                 | foreign keys    |
| `show`       | Enabled show field by context, default depends of datatype and constraints    | all             |
| `hide`       | Disable show field by context, default depends of datatype and constraints    | all             |