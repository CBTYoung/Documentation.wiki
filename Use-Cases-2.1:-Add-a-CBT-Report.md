### Description
A guest can fill a report of what happened, what he did, felt and thought, during an event that happened that day or earlier.

### Actors
 guest user or patient.
### Pre conditions
none.
### Parameters
only required what happened the others are optional. 
### Post conditions 
the user have a new report.
### Sequence of events
1. the user clicks on "add new report"
2. The user enters the required information.
3. the user clicks "done"
4. the report will be saved to their list of reports. (locally for guest and remotely for client) 
### Alternative flows
1. did not write what happened
1. the user clicks on "add new report"
2. The user enters the some information without what happened.
3. the user clicks "done"
4. the user will get an informative error message. 
