## KeyModel

A KeyModel is a model that has one or more RecordModels. Its database table contains an id and timestamp.a

## RecordModel

A RecordModel is a model that belongs to a KeyModel. Its database table contains a `key_id` column referencing the key table.