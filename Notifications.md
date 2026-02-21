# Notifications

_KindredCard_ has a built-in Discord Notification engine, allowing you to notify yourself when your contacts' events occur!

It also supports emailed notifications if you have an smtp server.

## Discord Prerequisites

Generate a webhook integration in your personal Discord server

For explicit instrutions, visit the [support.discord.com](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) article

Feel free to use these icons for your integration's avatar (use 192x192):

<details>
  <summary><b>View Branding Assets (Favicons & Icons)</b></summary>
  <br>
  <table>
    <tr>
       <td align="center" valign="bottom">
         <img src="https://github.com/steveredden/KindredCard/wiki/assets/branding/kc-favicon-16x16.png" height="32" alt="16x16"/><br>
         <sub>16x16</sub>
       </td>
       <td align="center" valign="bottom">
         <img src="https://github.com/steveredden/KindredCard/wiki/assets/branding/kc-favicon-32x32.png" height="32" alt="32x32"/><br>
         <sub>32x32</sub>
       </td>
       <td align="center" valign="bottom">
         <img src="https://github.com/steveredden/KindredCard/wiki/assets/branding/kc-apple-touch-icon.png" height="64" alt="180x180"/><br>
         <sub>180x180</sub>
       </td>
       <td align="center" valign="bottom">
         <img src="https://github.com/steveredden/KindredCard/wiki/assets/branding/kc-android-chrome-192x192.png" height="64" alt="192x192"/><br>
         <sub>192x192</sub>
       </td>
       <td align="center" valign="bottom">
         <img src="https://github.com/steveredden/KindredCard/wiki/assets/branding/kc-android-chrome-512x512.png" height="64" alt="512x512"/><br>
         <sub>512x512</sub>
       </td>
    </tr>
  </table>
</details>

## Discord Workflow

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

## SMTP Prerequisites

You must "bring your own" SMTP server to send emails.

## Gmail Example

### Step 1: Enable 2-Step Verification

You cannot create an App Password unless your Google Account is secured with 2FA.

1. Go to your [Google Account](https://myaccount.google.com/).
1. Select **Security & sign-in** on the left menu.
1. Under "How you sign in to Google," ensure **2-Step Verification** is **On**.

### Step 2: Generate the App Password

1. Click **Home** and in the search bar in the middle of the screen, type **"App Passwords"**.
1. Give the password a name (e.g., `KindredCard-Home-Server`).
1. Click Create.
1. A window will appear with a 16-character code (e.g., `abcd efgh ijkl mnop`). **Copy this immediately**; you won't be able to see it again.

### Step 3: Update your `.env`

Update your configuration using the code you just generated. Note: Remove any spaces from the 16-character code.

```bash
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=myname@gmail.com
SMTP_PASS=abcdefghijklmnop
SMTP_FROM="KindredCard <myname@gmail.com>"
```

## Email Workflow

The setup is nearly identical to the [Discord Workflow](#discord-workflow), except you will be specifying the recipient email address (the `To:` of your notification).

Similarly, you can **Test** the notification to ensure your SMTP configuration is correct.

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/smtp-test.png"/>
