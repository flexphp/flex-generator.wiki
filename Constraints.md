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
| `ca`         | Set as [C]reated [A]t column. Only support datetime datetypes                 | all             |
| `ua`         | Set as [U]pdated [A]t column. Only support datetime datetypes                 | all             |
