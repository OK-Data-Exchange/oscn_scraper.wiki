# case.rb

## Description
Scrapes [this OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)

## Documentation
[YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/requestor/case.rb)

## Examples 

![image](https://user-images.githubusercontent.com/8531302/147933929-604cb515-d762-4b4d-a2f3-a730cc3e13bd.png)

### Initialize Class

```ruby
def initialize(kwargs = {})
  super()
  @kwargs = kwargs
  valid_params?(kwargs.keys, valid_params)
end
```
### Create Call Method

```ruby
def self.fetch_case_by_number(kwargs = {})
  new(kwargs).fetch_case_by_number
end
```

## Valid Arguments

* `county number`

## Notes

This would be a section for me to document weird things that I have run across