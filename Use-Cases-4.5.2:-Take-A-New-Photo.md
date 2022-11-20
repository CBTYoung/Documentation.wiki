### Description
The Patient takes a photo of the form to save on the external server.
### Actors
Patient, External Server.
### Pre conditions
1. The Patient is logged in.
2. The Patient takes a photo in the application.
### Parameters
Photo.
### Post conditions
The photo is saved on an external server.
### Sequence of events
1. The Patient takes a photo.
2. The system sends the photo to the server.
3. The data is saved on the external server.
### Alternative flows
1. In any alternative flow, the photo is not saved to the external server.