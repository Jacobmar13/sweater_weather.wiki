## Forecast Endpoint

* Get forecast for a given location: `get /api/v1/forecast`

  * Need: A location param with a location attached, like so:
    ```ruby
    get "/api/v1/forecast?location=denver,co"
    ```

  * Response:
    ```json
    {
      "data": {
        "id": null,
        "type": "forecast",
        "attributes": {
          "current_weather": {
            "datetime": "2021-09-29T03:34:55.000-06:00",
            "sunrise": "2021-09-29T06:54:24.000-06:00",
            "sunset": "2021-09-29T18:45:45.000-06:00",
            "temperature": 56.57,
            "feels_like": 54.55,
            "humidity": 56,
            "uvi": 0,
            "visibility": 10000,
            "conditions": "broken clouds",
            "icon": "04n"
          },
          "daily_weather": [
            {
              "date": "2021-09-29",
              "sunrise": "2021-09-29T06:54:24.000-06:00",
              "sunset": "2021-09-29T18:45:45.000-06:00",
              "max_temp": 72.48,
              "min_temp": 52.93,
              "conditions": "heavy intensity rain",
              "icon": "10d"
            },
            ...
          ],
          "hourly_weather": [
            {
              "time": "03:00:00",
              "temperature": 58.24,
              "conditions": "broken clouds",
              "icon": "04n"
            },
            ...
          ]
        }
      }
    }
    ```

## Background Endpoint

* Find Background image for location: `get /api/v1/backgrounds`

  * Need: A location param with a location attached, like so:
    ```ruby
    get "/api/v1/backgrounds?location=denver,co"
    ```

  * Response:
    ```json
    {
      "data": {
        "id": null,
        "type": "image",
        "attributes": {
          "image": {
            "location": "denver,co",
            "image_url": "https://images.unsplash.com/photo-1619856699906-09e1f58c98b1?crop=entropy&cs=srgb&fm=jpg&ixid=MnwyNjM5MjZ8MHwxfHNlYXJjaHwxfHxkZW52ZXIlMkNjb3xlbnwwfHx8fDE2MzI4NTg3MzA&ixlib=rb-1.2.1&q=85",
            "credit": {
              "source": "https://unsplash.com/?utm_source=sweater_weather&utm_medium=referral",
              "photographer": "Ryan De Hamer",
              "photographer_url": "https://unsplash.com/@rdehamer?utm_source=sweater_weather&utm_medium=referral"
            }
          }
        }
      }
    }
    ```

## User Registration Endpoint

* Create User Endpoint: `post /api/v1/users`

  * Need: A post to the above endpoint with a json body like so:
    ```json
    {
      "email": "whatever@example.com",
      "password": "password",
      "password_confirmation": "password"
    }
    ```

  * Response:
    ```json
    {
      "data": {
        "type": "users",
        "id": "user.id",
        "attributes": {
          "email": "user.email",
          "api_key": "random_api_key"
        }
      }
    }
    ```

## User Registration Endpoint

* Create Session Endpoint: `post /api/v1/sessions`

  * Need: An already created user, as well as a post to the above endpoint with a json body like so:
    ```json
    {
      "email": "existing_user_email",
      "password": "password_for_existing_user"
    }
    ```

  * Response:
    ```json
    {
      "data": {
        "type": "users",
        "id": "user.id",
        "attributes": {
          "email": "user.email",
          "api_key": "generated_api_key"
        }
      }
    }
    ```

## Road Trip Endpoint

* Get travel time between two destinations as well as weather forecast for destination at time of arrival: `post /api/v1/road_trip`

  * Need: An API key from session endpoint as described above, as well as a post to the endpoint with a json body like so:
    ```json
    {
      "origin": "Denver,CO",
      "destination": "Pueblo,CO",
      "api_key": "api_key_from_valid_session"
    }
    ```

  * Response:

    * If the travel route is possible:
      ```json
      {
        "data": {
          "type": "roadtrip",
          "id": null,
          "attributes": {
            "start_city": "Denver, CO",
            "end_city": "Pueblo, CO",
            "travel_time": "expected travel time",
            "weather_at_eta": {
              "temperature": "local_temp",
              "conditions": "local_forecast"
            }
          }
        }
      }
      ```

    * If the travel route is impossible:
      ```json
      {
        "data": {
          "type": "roadtrip",
          "id": null,
          "attributes": {
            "start_city": "Denver, CO",
            "end_city": "London, UK",
            "travel_time": "Impossible",
            "weather_at_eta": {}
          }
        }
      }
      ```
