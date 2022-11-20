### Description
A Patient will be able to see their details.
### Actors
Patient.
### Pre conditions
1. The Patient is logged in yet.
### Parameters
N/A
### Post conditions 
the user is identified as a subscribed user.
### Sequence of events
1. The user enters the required information .
2. find the user's information in database.
3. The user assigned to subscribed user.
### Alternative flows
1. No user with the given user identifier exists.
> 1. The user try to log in with a non existing user identifier or incorrect password.
> 2. The system returns a matching error message to the user. 
