# Overview
The global module defines words that are available from every Forthic module.

## Base Words
These are basic words that are used in almost every module.

| Word                  | Brief Description |
|------                 | ----------- |
| VARIABLES             | `(strings --)`<br>Ensures that Variables with the specified names exist in the current module |
| !                     | `(value Variable --)`<br>Sets the value of a variable |
| @                     | `(Variable -- value)`<br>Takes a variable and pushes its value onto the stack |
| [[MEMO\|global.MEMO]] | `(name forthic -- )`<br>Memoizes the execution of a forthic string
| EXPORT                | `(names --)`<br>Marks words in the current module to be exportable to other modules |
| [[USE-MODULES\|global.USE-MODULES]] | `(names --)`<br>`([[name prefix] ...] --)`<br>Imports the words from the specified modules into the current module |
| REC                   | `([[key val] ...] -- Record)`<br>Defines a record from a list of key/vals |
| REC@                  | `(Record key -- val)`<br>Returns the value for a record's key |
| <REC!                 | `(Record val key -- Record)`<br>Sets the value for a record's key |

## Array/Record Words
The following words apply to both Arrays and to Records.

| Word                  | Brief Description |
|------                 | ----------- |
| APPEND                | `(Array item -- Array)`<br>`(Record [key val] -- Record)`<br>Appends an item to an Array.<br>Adds a key/val to a Record. |
| REVERSE               | `(Array -- Array)`<br>`(Record -- Record)`<br>Reverses an Array.<br>No-op for a Record. |
| UNIQUE                | `(Array -- Array)`<br>`(Record -- Record)`<br>Removes duplicates from an Array.<br>Removes keys with duplicated values from a Record. |
| <DEL                  | `(Array index -- Array)`<br>`(Record key -- Record)`<br>Removes element at index of an Array.<br>Removes key from a Record. |
| [[RELABEL\|global.RELABEL]]   | `(Array old_indices new_indices -- Array)`<br>`(Record old_keys new_keys -- Record)`<br>Rearranges elements of an Array.<br>Relabels keys in a Record. |
| GROUP-BY-FIELD                | `(Array field -- field_to_items)`<br>`(Record field -- field_to_items)`<br>Groups an Array of Records by a field.<br>Groups Record values (which must all be Records) by a field. |

        self.add_word(ModuleWord("GROUP-BY", self.word_GROUP_BY))
        self.add_word(ModuleWord("GROUP-BY-w/KEY", self.word_GROUP_BY_w_KEY))
        self.add_word(ModuleWord("GROUPS-OF", self.word_GROUPS_OF))
        self.add_word(ModuleWord("MAP", self.word_MAP))
        self.add_word(ModuleWord("MAP-w/KEY", self.word_MAP_w_KEY))
        self.add_word(ModuleWord("FOREACH", self.word_FOREACH))
        self.add_word(ModuleWord("FOREACH-w/KEY", self.word_FOREACH_w_KEY))
        self.add_word(ModuleWord("ZIP", self.word_ZIP))
        self.add_word(ModuleWord("ZIP-WITH", self.word_ZIP_WITH))
        self.add_word(ModuleWord("KEYS", self.word_KEYS))
        self.add_word(ModuleWord("VALUES", self.word_VALUES))
        self.add_word(ModuleWord("LENGTH", self.word_LENGTH))
        self.add_word(ModuleWord("SLICE", self.word_SLICE))
        self.add_word(ModuleWord("DIFFERENCE", self.word_DIFFERENCE))
        self.add_word(ModuleWord("SELECT", self.word_SELECT))
        self.add_word(ModuleWord("SELECT-w/KEY", self.word_SELECT_w_KEY))
        self.add_word(ModuleWord("TAKE", self.word_TAKE))
        self.add_word(ModuleWord("DROP", self.word_DROP))
        self.add_word(ModuleWord("SHUFFLE", self.word_SHUFFLE))
        self.add_word(ModuleWord("SORT", self.word_SORT))
        self.add_word(ModuleWord("SORT-w/FORTHIC", self.word_SORT_w_FORTHIC))
        self.add_word(ModuleWord("SORT-w/KEY-FUNC", self.word_SORT_w_KEY_FUNC))
        self.add_word(ModuleWord("FIELD-KEY-FUNC", self.word_FIELD_KEY_FUNC))
        self.add_word(ModuleWord("NTH", self.word_NTH))
        self.add_word(ModuleWord("LAST", self.word_LAST))
        self.add_word(ModuleWord("UNPACK", self.word_UNPACK))
        self.add_word(ModuleWord("FLATTEN", self.word_FLATTEN))
        self.add_word(ModuleWord("KEY-OF", self.word_KEY_OF))
        self.add_word(ModuleWord("REDUCE", self.word_REDUCE))

