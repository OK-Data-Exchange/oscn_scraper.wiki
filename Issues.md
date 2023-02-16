## Description

The data for the Issues is scraped from the **Issues** section of the page on OSCN. This section does not apply to Criminal Cases (CF, CM), but is does appear on Small Claims (SC) cases.

## Documentation

* [OSCN page](https://www.oscn.net/dockets/GetCaseInformation.aspx?db=oklahoma&number=SC-2020-2269)

## Expected Output

Insert Image

## Example Case


```
{
 ...
 :issues=>
  [{
      number: '1',
      issue_name: 'FORCIBLE ENTRY & DETAINER <$5000.00',
      issue_code: 'SCFED1',
      filed_by: 'Granada Village MHC',
      filed_on: '01/31/2020',
      parties: [{
                 name: 'Gomez, Karina',
                 disposition_on: '02/10/2020',
                 verdict: 'DISMISSED',
                 verdict_detail: 'Dismissed- Settled'
               }]
  }]
 ...
}
```

## Data points

##### Issues

| Data Point  | Data Type | Notes |
| ------------- | ------------- | -----------
| `number`  | String | Issue number |
| `issue_name`  | String | Description of issue |
| `issue_code`  | String | Code associated with issue name |
| `filed_by`  | Date | Party who filed issue |
| `filed_on`  | Date | Date issue was filed |
| `parties`  | Array of Objects | Disposition Information. Can have multiple dispositions for a case if there are multiple parties |
| `name`  | String | Party name |
| `disposition_on`  | Date | Date of disposition |
| `verdict`  | String | Outcome of disposition |
| `verdict_detail`  | String | Additional details on outcome of disposition |
