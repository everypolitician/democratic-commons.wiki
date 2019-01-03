# boundaries/build/index.json

Example:

  ```
  {
    "directory": "senate-districts",
    "area_type_wikidata_item_id": "Q59678168",
    "associations": [
      {
        "comment": "member of the Senate of Nigeria",
        "position_item_id": "Q19822359"
      }
    ],
    "name_columns": {
      "lang:en": "NAME_EN"
    }
  },
  {
    "directory": "states",
    "area_type_wikidata_item_id": "Q465842",
    "associations": [
      {
        "comment": "governor of abia state",
        "position_item_id": "Q19671478"
      }
    ],
    "name_columns": {
      "lang:en": "NAME_EN"
    },
    "filter": {
      "match": "country:ng/state:ab",
      "column": "MS_FB"
    }
  },
  {
    "directory": "states",
    "area_type_wikidata_item_id": "Q465842",
    "associations": [
      {
        "comment": "governor of adamawa state",
        "position_item_id": "Q19671527"
      }
    ],
    "name_columns": {
      "lang:en": "NAME_EN"
    },
    "filter": {
      "match": "country:ng/state:ad",
      "column": "MS_FB"
    }
  },

  ```

| Key | Value |
|-----|-------|
|directory| name of directory in `boundaries/build` 