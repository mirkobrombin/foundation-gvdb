# gvdb

Reads GVDB files, the on-disk hash tables GLib uses for `gschemas.compiled` and for dconf
databases.

- `Open` reads a file from disk; `FromBytes` takes one already in memory. Files written in
  big-endian order are refused.
- `Root` is the top table. `Table` follows a nested table, `Value` returns a stored value as a
  `gvariant.Variant`, `Has` tells whether a key exists.
- `Names` lists the full key names of a table in file order, and `Children` lists the names a
  directory entry holds.

Keys are found by hash as GLib finds them, so lookups agree with `gvdb_table_get_value`. The
tests read a `gschemas.compiled` written by `glib-compile-schemas` 2.88 and compare every value
with what GLib prints for it.

## Use

```
dependency gvdb ^0.1.0 registry foundation
```

```foundation
import gvariant
import gvdb

fn defaultTitle() String {
    const path = "/usr/share/glib-2.0/schemas/gschemas.compiled"
    const file = gvdb.Open(path) else {
        return ""
    }
    const schema = file.Table(file.Root(), "org.example.app") else {
        return ""
    }
    match file.Value(schema, "title") {
        Ok(value): gvariant.Print(value.Child(0), false)
        Err(_): ""
    }
}
```

## License

MIT OR Apache-2.0.
