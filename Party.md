## Description

Initial data for a Party is scraped from the **Parties** section of the case page on OSCN. Additional information for a Party is then scraped from the Party page which is linked to from the **Parties** section of the case page.

## Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)
* [YARD Documentation]()

## Case Page Output

![image](https://user-images.githubusercontent.com/8531302/148060498-c0f8f7aa-0afe-484c-9b33-d68faa454cda.png)

## Example Case

[This case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016) returns the following information for the parties

```
{
 ...
 :parties=>
  [{:name=>"PIT,  ANTHONY  LEE",
    :link=>"GetPartyRecord.aspx?db=oklahoma&cn=CF-2018-1016&id=17336315",
    :party_type=>"Defendant"},
   {:name=>"STATE OF OKLAHOMA",
    :link=>"GetPartyRecord.aspx?db=oklahoma&cn=CF-2018-1016&id=32000",
    :party_type=>"Plaintiff"}]
 ...
}
```

## Data points

| Data Point  | Data Type | Notes |
| ------------- | ------------- | -----------
| `name`  | String | This field is can be matched with the names from the Parties section |
| `link`  | String | Link to the party page. Also contains the OSCN id for the Party |
| `party_type`  | String | Type of party. Categorical data point. |


## Party Page Output

TODO: