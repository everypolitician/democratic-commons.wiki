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
|directory| name of directory in `boundaries/build`|
|area_type_wikidata_item_id|P31 item in Wikidata which is shared by all boundaries covered by entry|
|associations|P1313 position which has jurisdiction over the area and/or P527 of the legislative body of which boundaries are electoral districts.|
|comment|Associated Position Wikidata entity English Label|
|position_item_id|Associated Position Wikidata entity QID|
|name_columns| map of `language:name of column` for each language which has a name provided|
|filter| column and match to filter if there is more than one area type and/set of associations per directory|
