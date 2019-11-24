# Constraints

[Contraints](http://parsleyjs.org/doc/index.html#validators "Rules Available") applied for input in _Create (C)_ and _Update (U)_ Context.

You can use diff ways to create a constraints:

- `plain`: Use plain text with `|` to separate constraints:

```bash
required
required|min:8
required|min:8|max:10
```

- `array`: Array in php

```php
 ['required']
 ['required', 'min' => 8]
 ['required', 'min' => 8, 'max' => 10]
```

- `json`: JSON format

```json
{"required":true}
{"required":true,"min":8}
{"required":true,"min":8,"max8}
```

Available:

| Rule         | Allowed values                                                                | Input Type      |
|--------------|-------------------------------------------------------------------------------|-----------------|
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
