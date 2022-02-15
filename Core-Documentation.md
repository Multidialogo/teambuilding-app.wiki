## Events
For a simple event you can call 
the function <a href="https://github.com/Multidialogo/teambuilding-app/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/tasks.py#L171" target="_blank">teambuilding.site.tasks.create_event(start_date, end_date, title, description)</a>
```python
from teambuilding.site.tasks import create_event

start_date = a_start_date
end_date = an_end_date
title = "Your fantastic event"
description = "No, this event is really fantastic, I'm super cereal"

create_event(
    start_date,
    end_date,
    title,
    description
)
```
You can extend <a href="https://github.com/Multidialogo/teambuilding-app/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/models.py#L127" target="_blank">teambuilding.site.models.Event</a>
if you need further fields in your model.

<a href="https://github.com/Multidialogo/teambuilding-app/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/tastepurchase/models.py#L197" target="_blank">Example</a> of a class that extends teambuilding.site.models.Event.

## Notifications
For a simple notification you can call 
the function <a href="https://github.com/Multidialogo/teambuilding-app/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/tasks.py#L171" target="_blank">teambuilding.site.tasks.create_notification(recipient, subject, body)</a>
```python
from teambuilding.site.tasks import create_notification

recipient = your_recipient
subject = "Notification"
message = "This is a notification message"

create_notification(
    recipient,
    subject,
    message
)
```
You can extend <a href="https://github.com/Multidialogo/teambuilding-app/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/models.py#L127" target="_blank">teambuilding.site.models.Notification</a>
if you need further fields in your model.

### How to notify an event is created
After an event is created the system should notify every user, with both a notification within the platform notification system 
and with an email. The email should also contain an .ics attachment so the user can add the event to a calendar of choice.

To do this, we use an <a href="https://github.com/Multidialogo/teambuildingapp/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/tasks.py#L204" target="_blank">teambuilding.site.tasks.EventNotificationManager</a> that encapsulates this logic in its method <a href="https://github.com/Multidialogo/teambuildingapp/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/tasks.py#L209" target="_blank">notify(self,event, send_email=True)</a>.

For a simple notification manager you can call 
the function <a href="https://github.com/Multidialogo/teambuilding-app/blob/95eb56f167d499beb5d0a239b9891061ad53c497/teambuilding/site/tasks.py#L171" target="_blank">teambuilding.site.tasks.create_event_notification_manager(recipient, subject, body)</a>
```python
from teambuilding.site.tasks import create_event, create_event_notification_manager


noti_subject = "An event has been created!"
noti_body = "An event has been created, check it out!"
event_noti_manager = create_event_notification_manager(noti_subject, noti_body)

start_date = a_start_date
end_date = an_end_date
event_title = "Your fantastic event"
event_desc = "No, this event is really fantastic, I'm super cereal"
event = create_event(start_date,end_date,event_title,event_desc)

event_noti_manager.notify(event)
```
Feel free to add your custom _create_x_event_notification_manager_ function in your tasks.py module.
