# case.rb

## Description
Scrapes [this OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)

Screenshot of Form (if applicable)

## Documentation
[YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/requestor/case.rb)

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