## Description

The data for the Events is scraped from the **Events** section of the page on OSCN

## Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)
* [YARD Documentation]()

## Expected Output

![image](https://user-images.githubusercontent.com/8531302/148058799-0ce4d4c7-1ad8-4b4a-b049-ac570d7b2e9a.png)

## Example Case

[This case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016) returns the following information for events (I've only included two out of the nine events listed on the case). Each event will return one object in the array.

```
{
 ...
 :events=>
  [{:date=>Tue, 20 Mar 2018 09:00:00 -0600,
    :event_type=>"PRELIMINARY HEARING CONFERENCE",
    :party_name=>"PIT,  ANTHONY  LEE",
    :docket=>"Kathryn Savage"},
   {:date=>Thu, 19 Apr 2018 09:00:00 -0600,
    :event_type=>"PRELIMINARY HEARING",
    :party_name=>"PIT,  ANTHONY  LEE",
    :docket=>"Kathryn Savage"}]
 ...
}
```

## Data points

| Data Point  | Data Type | Notes |
| ------------- | ------------- | -----------
| `date`  | Date | Date of the event |
| `event_type`  | String | Categorical data |
| `party_name`  | String | This field is can be matched with the names from the Parties section |
| `docket`  | Date | Judge or Docket name |
