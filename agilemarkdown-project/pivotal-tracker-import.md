Title: pivotal-tracker-import  
Created: 2018-05-02 02:10 PM  
Modified: 2018-05-02 02:10 PM  
Author: mreider  
Status: hangar  
Assigned: falconandy
Estimate:   

# Problem statement

An existing Pivotal Tracker story should be imported into an agilemarkdown project

## Potential solution

'am import -t pivotal -f filename.csv'

Title-->Title

Labels-->Tags

Current State ---> Status -- parsed by: (accepted = landed) (delivered, finished, started = flying) (unstarted = gate) (unscheduled = hangar)

Owned by ---> assigned

Estimate ---> estimate

Requested by ---> Author

Description ---> (this is the body of the file, underneath all the metadata)

Someday, maybe, we can build importer for other things (JIRA, Trello, etc.)

Here's a [CSV for a sample project](https://docs.google.com/spreadsheets/d/1e4rmJksVa9mXTRYNAFuaJ7ICcHOilvGBiucnmDsSo8w/edit?usp=sharing)
