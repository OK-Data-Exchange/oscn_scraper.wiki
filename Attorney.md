# attorney.rb

## Description

Parses Attorney data from the case

[Example Case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)

Screenshot of Data

## Documentation
[YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/parsers/attorney.rb) 

## Expected Output 

```
def parse_attorney
        return attorneys if attorney_html.blank?

        attorney_html.css('tbody tr').each do |a|
          column_one = a.css('td')[0].children[0].text
          name = parse_name(column_one)
          bar_number = parse_bar_number(column_one)
          address = parse_address(a)
          all_parties = a.css('td')[1].children.select { |e| e.node_name == 'text' }
          attorneys[:attorneys] << {
            name: name,
            address: address,
            bar_number: bar_number,
            represented_parties: all_parties.map { |e| parse_parties(e) }
          }
        end
```
## Data Points

| Name          | Data Type     | Description
| ------------- | ------------- | ------------- | 
| `name`  | Content Cell  | Content Cell  |
| `address`  | Content Cell  | Content Cell  |
| `bar_number`  | Content Cell  | Content Cell  |
| `represented_parties`  | Content Cell  | Content Cell  |

## Notes

This would be a section for me to document weird things that I have run across
