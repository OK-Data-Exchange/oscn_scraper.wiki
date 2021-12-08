# case.rb

The Case Requestor scrapes [this page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016) of the Oklahoma State Courts Network (OSCN) site.

[YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/requestor/case.rb)

Screenshot of Form (if applicable)

## Examples 

### Initialize Class 

```
def initialize(kwargs = {})
        super()
        @kwargs = kwargs
        valid_params?(kwargs.keys, valid_params)
      end
```
### Create Call Method
```
def self.fetch_case_by_number(kwargs = {})
        new(kwargs).fetch_case_by_number
      end
```

## Valid Arguments

* `county number`

## Notes

This would be a section for me to document weird things that I have run across