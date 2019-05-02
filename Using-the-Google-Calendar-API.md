# Using the Google Calendar API
Converge integrates with the users' calendar, specifically, the Google Calendar. This raises the need for authorising the application to access data to the user account as explained in the [credentials page](https://github.com/andela/mrm_api/wiki/Credentials-and-all-things-OAUTH).
 The calendar API is used by Converge to achieve various things some of which include:
* ### Querying all the calendars of the user.
   The mrm_api queries all the calendars of the user using the Calendar Api [`calendarList().List()`](https://developers.google.com/calendar/v3/reference/calendarList/list) method. The result might then be [filtered](https://github.com/andela/mrm_api/blob/15038a449e870c5d7a44e02ccc7c871addcd1001/api/room/schema_query.py#L288) to obtain only those that belong to Andela organisation as shown from one of the code snippets from the codebase. [helpers/credentials.py](https://github.com/andela/mrm_api/blob/15038a449e870c5d7a44e02ccc7c871addcd1001/helpers/calendar/credentials.py#L58)
   ```
   def get_google_api_calendar_list(pageToken=None):
       credentials = Credentials()
       try:
           service = credentials.set_api_credentials()
           calendars_list = service.calendarList().list(
               pageToken=pageToken).execute()
       except Exception as exception:
           raise GraphQLError(exception)
       return calendars_list
   ```
* ### Getting all the user events from their Google Calendars.
    To manipulate, calculate and return user events, mrm_api makes use of the Calendar API [`Events.list()`](https://developers.google.com/calendar/v3/reference/events/list) method to query for all the user events available in their calendars as in the code snippet below. [helpers/credentials.py](https://github.com/andela/mrm_api/blob/15038a449e870c5d7a44e02ccc7c871addcd1001/helpers/calendar/credentials.py#L51)
    ```
    def get_all_google_calendar_events(calendarId=None):
        credentials = Credentials()
        service = credentials.set_api_credentials()
        events = service.events().list(calendarId=calendarId).execute()
        return events
    ```

These two functionalities enables achieving the analytics feature, which forms an integral part of Converge as a product.

For in depth detail regarding the Calendar API, go to this [presentation](https://docs.google.com/presentation/d/1RTZRpc7Nl1HjGIYvLFRXK4_2-W0c8YPZO6yBp0JsYtE/edit#slide=id.g50946b829d_0_93).