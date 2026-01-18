# Discord Notifications

_KindredCard_ has a built-in Discord Notification engine, allowing you to notify yourself when your contacts' events occur!

## Prerequisites

Generate a webhook integration in your personal Discord server

For explicit instrutions, visit the [support.discord.com](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) article

## Workflow

Navigate to the **Notifications** tab of the **Settings** Page:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/notifications-landing.png"/>

**Add Webhook** and configure as desired:

1. **Webhook Name**:  Free text name for identification
1. **Discord Webhook URL**: The URL to POST to
1. **Notification Timing**:
   1. Select the number of days to "look forward" for events
   1. Select the time of day to execute the search and notification
1. **Options**:
   1. Enable or Disable the current webhook
   1. Choose to include Birthdays and/or Anniversaries
   1. Choose to include Other Events (and optionally, only events whose name match your given [regex](https://regex101.com))

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/discord-modal.png"/>

Upon saving, you can **Test** the webhook integration to verify it works:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/discord-test.png"/>
