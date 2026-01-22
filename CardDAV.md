# CardDAV

CardDAV is an address book client/server protocol designed to allow users to access and share contact data on a server.

_KindredCard_ implements a CardDAV server component to which you can synchronize clients (e.g. your iPhone).

See [RFC 6350](https://datatracker.ietf.org/doc/html/rfc6350) and [RFC 6352](https://datatracker.ietf.org/doc/html/rfc6352) for the IETF specifications.

## Apple iOS Setup Instructions

1. Navigate to the **Settings > Apps > Contacts > Contacts Accounts** screen
1. Choose **Add Account > Add Other Account... > CardDAV Account**
1. Enter your details:
   * **Server:** \<your https://kindredcard web address>/carddav/\<your account email address>
   * **User Name:** \<your account email address>
   * **Password:** \<your account password>
   * **Description:** KindredCard

Example Screenshot: \
<br><img src="https://github.com/steveredden/KindredCard/wiki/assets/images/iosCardDAV.jpg" width="65%">

## Apple iOS: Export All Contacts

1. From within the _Contacts_ app, go to the root menu.
1. Long-hold the **All Contacts** banner and choose **Export**
<br><br>&nbsp; &nbsp; <img src="https://github.com/steveredden/KindredCard/wiki/assets/images/iosExportAll.jpg" width="55%">
1. Choose **Select All Fields** at the bottom then the _Checkmark_ in the top right
1. Choose a destination for yourself (e.g., email to yourself)

## Android Setup Instructions

_Not Yet Tested_
