# Immich & KindredCard Integration

[Immich](https://immich.app) stores your photos and recognizes faces. _KindredCard_ manages your contacts and relationships. What if they could _talk to each other_?

## Prerequisites

You will need to create an API Key in immich:

1. Log in to immich
1. Click your avatar in the top right and choose **Account Settings**
1. In the **API Keys** section, **New API Key**
   1. Give it a descriptive name (e.g., _KindredCard_)
   1. Grant permissions:
      * `person.read`
      * `person.update` - if you want to sync birthdays to → immich (NYI)

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/immich-api-token.png"/>

Copy the API Key and edit your `.env` file to include the following variables:

```sh
IMMICH_URL=https://immich.yourdomain.com
IMMICH_KEY=your-api-token-here
```

## Immich Workflow

After configuration, The Immich Integration is access through the **Settings** > **Contacts** tab, in the bottom section:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/immich-util.png"/>
 
&nbsp;

Start with the **Link Identities** page, where _KindredCard_ will search for its contacts by `Full Name` and `Nickname` and present potential matches for review:

&nbsp;

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/immich-linker.png"/>

&nbsp;

After you've linked identities, you can manage them in the **Manage Links** page:

&nbsp;

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/immich-management.png"/>

&nbsp;

The following **Controls** are available:

* The Immich _person's_ avatar can be synchronized to _KindredCard_
   * **NOTE**: Pulling the avatar will overwrite any existing avatars
* If Immich has a birthday set for a match, you can import that birthday to _KindredCard_
* You can unlink the identities if desired

## Technical Details & Tips

### The Technical Link

Linking a _KindredCard_ contact and an Immich Person creates a new `immich` -type URL on the contact record:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/immich-uri.png"/>

Unlinking removes this URL

### Setting Featured Photo

This is an opportunity to review your `Featured Photo` for each Immich Person!

From the Person's page, at the top right, **Selec featured photo** to update the avatar.

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/immich-featured-photo.png"/>

Now you can use the _KindredCard_ Immich Integration to set the new photo!
