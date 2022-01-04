## Description

The data for judge is scraped from the top of the page and only contains the current judge assigned to the case (not historical).

## Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016)
* [YARD Documentation]()

## Example Case

[This case](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=CF-2018-1016) returns the following information for a judge

```
{
 ...
 :judge=>"Palumbo, Amy"
 ...
}
```

## Data points

| Data Point  | Data Type | Notes |
| ------------- | ------------- | -----------
| `judge`  | String | Name of the Judge |
