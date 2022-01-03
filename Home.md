Welcome to the oscn_scraper wiki!

# OSCN Scrape


## Notes

To view the parsed data for a case, fork the repository, open up the ruby console `irb` in the project directory and use the following code:

```ruby
html = OscnScraper::Requestor::Case.new({county: 'Oklahoma', number: 'CF-2018-1016'}).fetch_case_by_number
parsed = Nokogiri::HTML(html.body)
OscnScraper::Parsers::BaseParser.new(parsed).build_object
```

## Data

* [Attorney](https://github.com/AyOK-Code/oscn_scraper/wiki/Attorney)
* [Case](https://github.com/AyOK-Code/oscn_scraper/wiki/Case)
* [Case Changes](https://github.com/AyOK-Code/oscn_scraper/wiki/Case-Changes)
* [Counts](https://github.com/AyOK-Code/oscn_scraper/wiki/Counts)
* [Docket Events](https://github.com/AyOK-Code/oscn_scraper/wiki/Docket-Events)
* [Events](https://github.com/AyOK-Code/oscn_scraper/wiki/Events)
* [Judge](https://github.com/AyOK-Code/oscn_scraper/wiki/Judge)
* [Party](https://github.com/AyOK-Code/oscn_scraper/wiki/Party)

## OSCN Reports

* [Reports](https://github.com/AyOK-Code/oscn_scraper/wiki/Report)
  * [Daily Filings](https://github.com/AyOK-Code/oscn_scraper/wiki/Daily-Filings)
  * [Events Scheduled](https://github.com/AyOK-Code/oscn_scraper/wiki/Events-Scheduled)
* [Search](https://github.com/AyOK-Code/oscn_scraper/wiki/Search)
