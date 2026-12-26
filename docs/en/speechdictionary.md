# Speech dictionary packs (`speechDictionary`)

They distribute dictionaries that set how words are read when AHQ reads text aloud. No code is needed: a pack is just `manifest.json` and dictionary files. Set `category` to `speechdictionary` (no hyphen).

```json
{
  "manifestVersion": 1,
  "id": "my-words",
  "name": "My Words",
  "category": "speechdictionary",
  "speechDictionary": {
    "dictionaries": [
      { "id": "it", "name": "IT terms", "file": "it.json" },
      { "id": "names", "name": "Names", "file": "dictionaries/names.json" }
    ]
  }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `dictionaries[].id` | ✓ | Local ID within the pack. Must be unique in the pack. The user's on/off choice is saved under this ID, so do not change it after publishing. |
| `dictionaries[].name` | ✓ | Display name shown in the dictionary editor. |
| `dictionaries[].file` | ✓ | Path relative to the extension's own directory. A path pointing outside the directory (such as `../`) is not allowed. |

At least one entry is required in `dictionaries`.

## Dictionary file

A UTF-8 JSON file.

```json
{
  "schemaVersion": 1,
  "words": [
    { "surface": "worktree", "reading": "ワークツリー" },
    { "surface": "Svelte", "reading": "スベルト" }
  ]
}
```

| Key | Required | Description |
| --- | --- | --- |
| `schemaVersion` | ✓ | `1`. |
| `words[].surface` | ✓ | The word as written. |
| `words[].reading` | ✓ | How to read it. The reading is in Japanese, since the voices are Japanese. |

- A key that is not in the table above makes the file unreadable (comments are not allowed either).
- If even one dictionary file cannot be read, the installation fails.
- A word whose `surface` or `reading` is empty is not used.
- A file exported from AHQ's dictionary editor is in this format, so you can bundle it as is.

## How words are replaced

- Each `surface` found in the text is replaced with its `reading` before the text is read aloud. Case is ignored.
- Longer `surface`s are replaced first. A replaced part is not replaced again.
- A `surface` starting (or ending) with an ASCII letter or digit does not match in the middle of a run of them. For example, `tree` does not match inside `worktree`.
- Context is not considered, so a word that is written the same but read differently depending on context is also replaced where you did not intend.

When several entries have the same `surface`, the first in this order is used.

1. The user's own dictionary
2. The pack that is higher in the extension list (the user can reorder it)
3. Within one pack, the dictionary that comes first in `dictionaries` (within one dictionary, the word that comes first)

## After installation

- All dictionaries are on when installed. In the dictionary editor's 「辞書パック」 (dictionary packs) tab, the user can turn each dictionary on or off and see its words and readings.
- The dictionary editor opens from 「辞書エディタを開く」 (open dictionary editor) under 「読み上げ」 (read aloud) in the settings. It cannot be opened while reading aloud is off.
- Overwrite-installing keeps the on/off choices. Newly added dictionaries are on.
- Installing and uninstalling are applied without restarting AHQ.
