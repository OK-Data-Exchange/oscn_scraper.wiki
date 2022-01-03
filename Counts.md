## Description

The data for the counts is scraped from the **Counts** section of the page on OSCN

## Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)
* [YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/requestor/case.rb)

## Expected Output

<img width="1014" alt="Counts Explaination" src="https://user-images.githubusercontent.com/8531302/147968581-8a28a6f8-5a1f-47b6-b954-8c241311d2fc.png">

##### Counts Object

```
{
    :party_name=> Box A,
    :offense_on=> Box B,
    :as_filed=> Box C,
    :filed_statute_code=> Box D,
    :filed_statute_violation=> Box E,
    :filed_statute_violation_link=> Box E (link),
    :disposition=>Box F,
    :charge=>Box G,
    :disposition_on=>Box H,
    :disposed_statute_code=> Box I,
    :disposed_statute_violation=> Box J,
    :disposed_statute_violation_link=> Box J (link),
    :plea=>Box K,
    :verdict=>Box L
   }
```

## Example Case

[This case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016) returns the following information for counts (I've only included two out of the four counts listed on the case). Each count will return one object in the array.

```
{
 ...
 counts: [{
    :party_name=>"PIT, ANTHONY LEE",
    :offense_on=>Mon, 30 Oct 2017,
    :as_filed=>"ROBBERY WITH A FIREAM",
    :filed_statute_code=>"RBDW",
    :filed_statute_violation=>"21 O.S. 801",
    :filed_statute_violation_link=>"http://www.oscn.net/applications/oscn/deliverdocument.asp?box1=21&box2=OS&box3=801",
    :disposition=>"CONVICTION, 12/13/2018. Jury Trial",
    :charge=>"ROBBERY WITH A FIREAM(RBDW)",
    :disposition_on=>Thu, 13 Dec 2018,
    :disposed_statute_code=>"RBDW",
    :disposed_statute_violation=>"21 O.S. 801",
    :disposed_statute_violation_link=>"http://www.oscn.net/applications/oscn/deliverdocument.asp?box1=21 &box2=OS&box3=801",
    :plea=>"Jury Trial",
    :verdict=>"CONVICTION"
   },
   {
    :party_name=>"PIT, ANTHONY LEE",
    :offense_on=>Mon, 30 Oct 2017,
    :as_filed=>"BURGLARY - FIRST DEGREE",
    :filed_statute_code=>"BRG1",
    :filed_statute_violation=>"21 O.S. 1431",
    :filed_statute_violation_link=>"http://www.oscn.net/applications/oscn/deliverdocument.asp?box1=21&box2=OS&box3=1431",
    :disposition=>"CONVICTION, 12/13/2018. Jury Trial",
    :charge=>"BURGLARY - FIRST DEGREE(BRG1)",
    :disposition_on=>Thu, 13 Dec 2018,
    :disposed_statute_code=>"BRG1",
    :disposed_statute_violation=>"21 O.S. 1431",
    :disposed_statute_violation_link=>"http://www.oscn.net/applications/oscn/deliverdocument.asp?box1=21 &box2=OS&box3=1431",
    :plea=>"Jury Trial",
    :verdict=>"CONVICTION"}]
 ...
}
```

## Data points

| Data Point  | Data Type | Notes |
| ------------- | ------------- | -----------
| `party_name`  | String | This field is can be matched with the names from the Parties section |
| `offense_on`  | Date | Date of the actual offense |
| `as_filed`  | String | Description of the offense when filed |
| `filed_statute_code`  | String | Code of the offense. Helpful for grouping like offenses. |
| `filed_statute_violation`  | String | Abbreviation of the Oklahoma statute |
| `filed_statute_violation_link`  | String | Link that takes you to the Oklahoma statute. Link is often broken - [example](https://www.oscn.net/applications/oscn/deliverdocument.asp?box1=21%20%20%20%20%20%20%20%20&box2=OS&box3=801) |
| `disposition`  | String | Full disposition string (Red Text). Contains date of disposition (`disposition_on`), plea, and verdict  |
| `charge`  | String | Description of the offense when disposed |
| `disposition_on`  | Date | Date of the disposition |
| `disposed_statute_code`  | String | Code of the charged offense. Same codes as `filed_statute_code` |
| `disposed_statute_violation`  | String | Abbreviation of the Oklahoma statute |
| `disposed_statute_violation_link`  | String | Link that takes you to the Oklahoma statute. Link is often broken - [example](https://www.oscn.net/applications/oscn/deliverdocument.asp?box1=21%20%20%20%20%20%20%20%20&box2=OS&box3=801) |
| `plea`  | String | Data is categorical |
| `verdict`  | String | Data is categorical |
