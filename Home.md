# Ambulance Android App

## MQTT

### Login
1. Login in the app with `username`
2. Connect to MQTT; in the following `@username` stands for the user username.
3. Subscribe to `user/@username/ambulances` to retrieve the available ambulances as json. Expected format is
   ```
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
   ```

4. Publish selected `id` (integer) to `user/@username/ambulance`.

## Location update
1. Publish location (json) to `user/@username/location`. Format is:
   ```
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
   ```

## Status update
1. Publish status (string) to `user/@username/status`. Choices are:
   * In Service
   * Available
   * Out of service

## Logout
1. Publish `-1` (integer) to `user/@username/ambulance`