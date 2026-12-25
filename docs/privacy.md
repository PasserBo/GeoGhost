---
id: privacy
title: Privacy Policy
---

# GeoGhost Privacy Policy

_Last updated: December 23, 2026_

GeoGhost is a personal field guide for the stickers, graffiti and murals you find on the street. It is built so that your photos and your whereabouts stay with you.

## What the app stores

- **Photos and cutouts** you choose to keep, saved on your device.
- **Location** of each piece, taken from your device's GPS at the moment you take a photo, or from the location embedded in a photo you import. Location is only read while the capture screen is open, and when you mark a piece on the world map as "I've seen this too" (see below).
- **Time, device model and lens** read from the photo's metadata.
- **Notes, tags and types** you enter.

## Where processing happens

Subject detection, cutout, design matching and type suggestion all run on your device using Apple's Vision framework. No image, location or note is sent to us or to any third party. Place names are looked up with Apple's geocoding service, and maps are loaded from Apple Maps; both receive coordinates under Apple's privacy terms, not ours.

## Online features (only when you use them)

Everything above stays on your phone until you use an online feature yourself. Browsing the world map sends nothing about you, unless you already have a guest identity (below): then opening a piece is counted as one view. The app also reads the developer's announcements and the service status (for example, maintenance) from our server; that sends nothing about you either, and which announcements you have already seen is remembered only on your phone.

**A guest identity, not an account.** The first time you publish, like, save, mark "I've seen this too", report or block, GeoGhost creates an anonymous guest identity for you: no name, email address or phone number. A random identifier and a sign-in token are kept in this iPhone's Keychain, so you stay the same guest if you reinstall the app on this phone.

**When you publish a piece.** You publish one piece at a time, after a preview of exactly what others will see. Only this is sent, and it is shown to everyone on the world map:

- the cut-out image, in two sizes, with no photo metadata;
- the rough location, rounded to about 100 m, with the area and country name;
- the day you found it (not the time) and its kind;
- the nickname you chose.

The original photo, the exact location, the time of day, your device, notes and tags are never sent.

**Likes, saves and "I've seen this too".** When you like a piece, save it to your inspiration folder or mark that you've seen it too, that is stored with your guest identity, together with when you did it, until you undo it. If the app already has permission to use your location, "I've seen this too" also sends the name of the city you are in and its country: never your position, and the app never asks for location permission for this. Without permission, or if the city can't be found within a few seconds, it is sent without a city.

**Views.** When you have a guest identity, opening a piece on the world map records that you viewed it on that day (the date only, not the time), once per piece per day, so its author can see how many people looked at it. That record is deleted after a day or two; only the piece's total count is kept.

**What the author sees.** The author of a piece sees how many views, likes, saves and "I've seen this too" it has, the cities it was seen in, and roughly when each reaction came. They never see who reacted or viewed.

**Notifications about reactions (only if you agree).** After you publish, GeoGhost asks once whether you'd like a notification when your pieces are viewed, seen on the street, liked or saved. Only if you agree, the app stores three things with your guest identity: this iPhone's notification address (a device token from Apple, which only lets us send GeoGhost notifications to this phone), your time zone (so nothing arrives at night) and the language the app is shown in (so the notification is written in it). The notifications are delivered by Apple's push notification service. They say how many people reacted and, for "I've seen this too", in which city: never who. Turn them off anytime in **Settings → Online → Notify me about responses**; that removes this iPhone's entry from our server, and so does deleting your online data.

**Reports and blocks.** If you report a post, the reason and any note you write are stored with your guest identity so the developer can review it; the author is not told who reported it, and the post disappears for you right away. If you block someone, that is stored so their posts stay hidden for you; they are not told.

**Moderation.** The first posts of new publishers, and posts reported by several people, are checked by the developer before others can see them. Each moderation decision is recorded (which post, what was decided, when).

**Publishing limits.** The number of posts you publish each day and month is counted to apply the publishing limits.

**Where it is stored.** Online data is stored with [Supabase](https://supabase.com/privacy) (database and sign-in) and [Cloudflare](https://www.cloudflare.com/privacypolicy/) (image storage and the service that receives uploads). Like any web service, they process your IP address to deliver requests. Everything is sent over encrypted connections.

**How long it is kept.** Published pieces stay until you retract them or delete your online data. When you retract a piece, its images are deleted at once; you can put it back within 30 days, after which the remaining record, and the reactions and views it received, are deleted. If you delete your online data, reports you made are kept without your identity, so earlier moderation decisions stay explainable; moderation records are kept as well.

**Deleting it.** **Settings → Online → Delete my online data** deletes your published pieces and their images, your likes, saves, "I've seen this too" marks and view records, your blocks, your nickname, this iPhone's notification entry and your guest identity from our servers. The pieces in your collection stay on your phone and become private.

## Crash and error reports (only if you agree)

GeoGhost asks once whether you'd like to share crash and error reports, and you can change your answer anytime in **Settings → Share crash & error reports**. If you agree, the app sends a short technical report when it crashes, freezes or runs into an error:

- the app version, device model, iOS version and language/region setting;
- the crash or error itself: which part of the app it happened in and the technical call stack provided by Apple's MetricKit.

Reports never contain your photos, cutouts, locations, notes or tags, and are not linked to you: there is no account, name or device identifier in them. Until you decide, reports wait on your device; if you say no, they are deleted there and never sent.

## Usage statistics (from version 1.4; you can turn them off)

To learn where new users get stuck and which features are used, GeoGhost counts a few things that happen in the app and sends the counts to the developer. This is on by default; turn it off anytime in **Settings → Share anonymous usage statistics**. When you turn it off, counting stops at once and anything not yet sent is deleted from your phone.

What is sent:

- **what happened**, from a short fixed list: the app was opened, the capture screen was opened or closed, a photo reached the cutout editor, a cutout was confirmed, a piece was saved, a piece joined a series, a share card was exported and where it went, a piece's cutout was copied or dragged into another app, a publish attempt ended, the world map was opened, a piece was opened on the world map, one of the main pages (collection, series, maps, a piece's page) was viewed, the camera or location permission was answered, an announcement from the developer was shown, closed or its button tapped (which announcement, and what the button does), the feature guide was opened (from where, and on which page), the sticker books were opened, a sticker book was viewed or created, a sticker-book page was edited (how many stickers are on it and roughly how long it took — never which pieces or where they are), the Me page was viewed, a like, save or "I've seen this too" went through (which of the three, and for "I've seen this too" whether a city went along — never which city or which piece), My posts was opened (how many posts it lists and whether any had new reactions), a retracted piece was put back (how many of its 30 days were left);
- **a few plain details of it**, such as the kind of piece, whether the cutout was used as suggested or adjusted, whether the piece has a location (yes or no — never where) and whether it was found outside the country in your region setting (yes or no — never which country or where), where a share card went (one of a few kinds of app, such as photos or messages), and how many pieces are in the collection;
- the app version, iOS version, the app's language and your region setting;
- how many times the app has been opened on this phone, how many days ago it was installed, and whether this is the first time it was opened today.

What is never sent: photos, cutouts, locations, place names, notes, tags, your nickname, your guest identity, or any identifier of you or your phone. The events of one visit to the app share a random number so they can be counted together; that number is thrown away afterwards and never reused. The counts carry no identifier, and we do not link visits to each other, to you, or to anything you publish. We do not store the IP address these counts arrive from.

The counts are stored with Supabase, received through the same Cloudflare service as uploads, kept for 400 days and then deleted. Because nothing in them points to you, we cannot look up or delete "your" counts on request; turning the setting off stops them.

## Feedback you send

**Settings → Send feedback** sends your message, the screenshot you choose to attach (if any) and the email address you enter (if any, so we can reply), together with the app version, device model and iOS version. It is sent only when you press Send.

## Where reports and feedback go

Reports and feedback are sent over an encrypted connection to a small service we run on Cloudflare, which holds them only until they are downloaded to the developer's own computer, then deletes them. They are used only to fix problems and improve GeoGhost, and are never sold or shared.

## What we do not do

- We never receive your original photos, exact locations, notes or tags. For a piece you choose to publish, we receive only its cutout, rough location, day and kind, as described above.
- We do not use any third-party analytics, advertising or tracking SDK, and do not track you across apps or websites. The usage statistics above are collected by GeoGhost itself and carry no identity.
- We do not sell or share data with anyone.

## Purchases

GeoGhost is free and currently has no in-app purchases. If optional purchases are added later, they will be handled entirely by the App Store, and we will receive no payment details. Collecting pieces will stay free and unlimited.

## Your control

- Export everything as a ZIP from **Settings → Export everything**. Sticker books are not in the ZIP yet; they stay on your phone and are never uploaded.
- Delete everything from **Settings → Delete all data**. Deleting the app also removes all data on the device.
- Retract a published piece from its page, or all of them from **Settings → Online**.
- Undo a like, a save or "I've seen this too" by tapping it again.
- Delete everything you put online from **Settings → Online → Delete my online data**.
- Camera and location permissions can be changed at any time in iOS Settings.

## Changes and contact

This policy may change when GeoGhost gains features. The current version is always at this address. Questions: open an issue at [github.com/PasserBo/GeoGhost/issues](https://github.com/PasserBo/GeoGhost/issues).
