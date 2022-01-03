## Description

The data for the docket events is scraped from the **Docket Events** section of the page on OSCN

## Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)
* [YARD Documentation]()

## Expected Output

![image](https://user-images.githubusercontent.com/8531302/147980580-787c0efa-d88a-44ba-b9a9-4aed6cd8b3eb.png)


## Example Case

[This case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016) returns the following information for counts (I've only included two out of the many docket events listed on the case). Each docket event will return one object in the array.

```
{
 ...
 docket_events: [{
     :event_number=>0,
     :date=>Tue, 06 Mar 2018,
     :code=>"TEXT",
     :description=>"CRIMINAL FELONY INITIAL FILING. Document Available at Court Clerk's Office",
     :count=>"",
     :party=>"PIT, ANTHONY LEE",
     :amount=>""
   }, {
     :event_number=>1,
     :date=>Tue, 06 Mar 2018,
     :code=>"INFORMATION",
     :description=>"DEFENDANT ANTHONY LEE PIT WAS CHARGED WITH COUNT #1, ROBBERY WITH A FIREAM IN VIOLATION OF 21 O.S. 801",
     :count=>"1",
     :party=>"PIT, ANTHONY LEE",
     :amount=>""
   }]
}
```

## Data points

| Data Point  | Data Type | Notes |
| ------------- | ------------- | -----------
| `event_number`  | Integer | Loop index that is used to distinguish docket events in which all other fields are identical |
| `date`  | Date | Date of the docket event |
| `code`  | String | Code abbreviation related to the docket event |
| `description`  | String | Block of text for the docket event |
| `count`  | String | Used when the docket event is tied to a specific count on the case |
| `party`  | String | Name of party that the docket event applies to. Can be used to match name in parties (identical) |
| `amount` | String | Docket events with money attached |

**Notes**

* `code` is a categorical field, though there are hundreds of categories
* `amount` is sometimes loaded in via javascript and is not always captured in the html. See [issue #11](https://github.com/AyOK-Code/oscn_scraper/issues/11)