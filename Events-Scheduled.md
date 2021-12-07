Returns all events on the docket for a particular case type

Link to OSCN Page

Link to YARD Documentation (Technical documentation)

Screenshot of form (if applicable)

Example of how to initialize class and call method

requestor = OscnScraper::Requestor::Report.new({ county: 'Oklahoma', date: '2020-01-01' })
html = requestor.fetch_daily_filings
Other stuff if needed

Valid Arguments - List of accepted parameters ( county , date , etc..)

Notes - This would be a section for me to document weird things that I have run across