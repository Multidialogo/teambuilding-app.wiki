## Notifications

### How to create a notification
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

## Events