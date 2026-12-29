---
title: Optimus — How it works in a server
---

# Optimus in a server

These screenshots show the cards Optimus posts in a server's private moderator channel after it checks an image. Member names and Discord IDs are covered. A card that has been decided no longer shows the image.

## 1. Known scam image, removed automatically

The image matched a fingerprint on the server's own block list. Optimus deleted the message, banned the account and removed its other recent posts, then recorded what it did. Moderators can undo the action with the command shown on the card.

![Card: scam handled automatically, message deleted and account banned](./evidence/01-automatic-removal-and-ban.png)

## 2. Suspicious image, confirmed by a moderator

Optimus flagged the post as a scam and sent it to the moderators for review instead of acting automatically. A moderator chose Confirm scam. Optimus then deleted the message, removed the same account's posts in other channels and added the image's fingerprint to the server's block list.

![Card: scam confirmed by a moderator](./evidence/02-moderator-confirmed-scam.png)

## 3. Unclear image, cleared by a moderator

Optimus was not sure about the image and asked the moderators. A moderator chose False positive, so nothing was removed and the image was added to the server's allow list.

![Card: false positive, image allow-listed](./evidence/03-moderator-false-positive.png)

See also the [Privacy Policy](./privacy) and [Terms of Service](./terms).
