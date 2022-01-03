# Attorney

## Description

Parses Attorney data and the represented parties from the case.

## Documentation
[YARD Documentation](https://github.com/AyOK-Code/oscn_scraper/blob/main/lib/oscn_scraper/parsers/attorney.rb) 

[Example Case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)

![image](https://user-images.githubusercontent.com/8531302/147936679-8afa1d23-95fc-4839-86ca-a843bfcba7bd.png)

## Expected Output

```
attorneys: [{
  name: "ADLER, S THOMAS II",
  address: "",
  bar_number: "19997",
  represented_parties: ["PIT,   ANTHONY  LEE"]
},
{
  name: "GOOD, DAN",
  address:"",
  bar_number:"31067",
  represented_parties: ["PIT,   ANTHONY  LEE"]
}]
...
```

## Data Points

| Name          | Data Type     | Description
| ------------- | ------------- | ------------- | 
| `name`  | String  | Name of the attorney  |
| `address`  | String  | Address of attorney. This parsing   |
| `bar_number`  | String  | Bar Number for the attorney. This data is also pulled from the OK Bar   |
| `represented_parties`  | Array  | An array of the parties that the attorney represents on a case. In most cases, only a single party is returned, but if the attorney does represent multiple parties on a case, it will list all of them.  |
