# Description

The data for the case is scraped from the top of the page. The `filed_on` and `closed_on` dates are both parsed and attached to the main case object that is sent back.

### Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)
* [YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/requestor/case.rb)

### Expected Output

![image](https://user-images.githubusercontent.com/8531302/147933929-604cb515-d762-4b4d-a2f3-a730cc3e13bd.png)

The case above returns the following information for that case

```
{
 filed_on: Tue, 06 Mar 2018,
 closed_on: Thu, 13 Dec 2018,
 ...
}
```

### Data points

| Data Point  | Return value | Notes |
| ------------- | ------------- | -----------
| `filed_on`  | Returns date object. | |
| `closed_on`  | Returns date object. | Date can be `null` if the case is not closed yet. |


### Notes

```ruby
html = OscnScraper::Requestor::Case.new({county: 'Oklahoma', number: 'CF-2018-1016'}).fetch_c
ase_by_number
parsed = Nokogiri::HTML(html.body)
OscnScraper::Parsers::BaseParser.new(parsed).build_object
```
