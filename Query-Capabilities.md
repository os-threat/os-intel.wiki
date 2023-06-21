# Statistics

## Feeds & Feed
* A list of all the Feeds object as a table
* Each Feeds then expand to the list of Feed objects as a table

# Searching 

## Search observables

The observables from the [documentation](https://stix2.readthedocs.io/en/latest/api/v21/stix2.v21.observables.html).
Glossary:
* exact: a string or number are identical
* regex: uses a regex to match a string
* any(*): any match is required 
* all(*): all matches are required

**AlternateDataStream:**
* name: exact, regex
* hashes: any(exact),all(exact)
* size: exact
