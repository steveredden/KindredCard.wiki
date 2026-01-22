# Contact Utilities

Accessed from the **Settings** > **Contacts** tab, various Utilities help manage the hygiene of your contacts

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/contact-utils.png"/>

## Seeding Data

A dummy [.vcf file is available here](https://github.com/steveredden/KindredCard/blob/55755d1a4a6500fdc6b19b5b6e0fae0875d3a577/seed/kindredcard-demo-data.vcf) - which you can import into your KindredCard environment to test utilities.

## Utility: Assign Genders

Managing your contacts' genders is easily accomplished with a "Tinder"-style interface:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/util-gender.png"/>

The Utility grabs up to `50` contacts that do not have a Gender assigned, and will loop through them.

If you reach the end you can come back later or refresh for the next ~50!

## Utility: Format Phone Pattern

If you would like to standardize the format of your contacts' phone numbers, this Utility can help!

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/util-phone.png"/>

Choose your desired format and a batch of up to `50` phone numbers will be previewed to you, and you can decide to update the format.

The batch is comprised of the [least-recently formatted phone numbers](https://github.com/steveredden/KindredCard/blob/cd9e865a0f8d9d8524169c65245acbfe118580d5/internal/db/utilities.go#L59), so if you change your mind on what format you'd like, you can run it again!

## Utility: Releationship Proposer

If your _KindredCard_ is aware that **James Wilson** is **Aaron D. Miller's** _father_, and **Leah Miller** is **Aaron D. Miller's** _daughter_, then you can assign **Leah Miller** as **James Wilson's** _Granddaughter_

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/util-relationship.png"/>

The utility helps refine and define the following immediate-family relationships:

* Parents <-> Children
* Siblings <-> Siblings
* Grandparents <-> Grandchildren

## Utility: Anniversary Sync

If two contacts are married, they likely have the same anniversary, right?

Use this utility to synchronize the date (with or without year) to the spouse:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/util-anniversary.png"/>
