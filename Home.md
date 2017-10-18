# Ambulance Android App

## MQTT

### Login
1. Login in the app with `username`
2. Connect to MQTT; in the following `@username` stands for the user username.
3. Subscribe to `user/@username/ambulances` to retrieve the available ambulances as json. Format is

[
{
"id":1,
"license_plate":"ABC-123"
},
{
"id":2,
"license_plate":"CBA-321"
}
]


4. Publish `ambulance_id` to `user/@username/ambulance`

## Location update
1. Publish to `user/@username/location'

## Status update
1. Publish to `user/@username/status'

## Logout
1. Publish `-1` to `user/@username/ambulance'
