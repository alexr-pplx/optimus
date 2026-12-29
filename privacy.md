---
title: Optimus — Privacy Policy
---

# Optimus Privacy Policy

Last updated: December 29, 2026

Optimus is a Discord bot that detects scam and phishing images in the servers that add it. It's run by Alex (GitHub: rafs2006). Contact: alexr@perplexity.ai.

## What it does

- Checks images posted or edited into a server: attachments, embedded images, and image links in a message. Each image's fingerprint is compared with the server's list of known scam images (and the shared list, if the server opted in), and text and QR codes inside the image (including selected later frames of animated GIF, WebP and APNG images) are read to spot phishing links, lookalike addresses and disguised or spelled-out scam wording.
- When it joins a server or gets access to a channel again, it checks images from the last 3 days.
- Sends suspicious images to the moderators for review. If the moderators turn it on, it removes known scam images automatically and times out or bans the person who posted them.
- When a scam is confirmed by a moderator or removed automatically, it may also delete the other images it checked from that person in the previous 24 hours, including ones first marked fine, and add them to the server's block list. For the next 24 hours, that person's new posts that match the block list may be deleted too.
- After a ban, it also deletes the banned person's other recent messages. To do this it keeps the IDs (not the text) of recent messages in memory for 5 minutes.
- Lets members report a scam image to the moderators.

## What data it uses

- **Images:** the bot doesn't keep images. It downloads an image, checks it and discards it. Temporary copies made while reading text are deleted when the check ends.
- **Each image checked:** your user ID, the IDs of the server, channel, message and image, the image's fingerprint (a short code that can't be turned back into the picture), the result and any action taken. This is recorded for every image, including ones that turn out fine, because it's what lets the bot find a scammer's other posts.
- **Message text:** read only to find image links. It isn't stored.
- **Text inside an image:** read (including from selected later frames of animated GIF, WebP and APNG images) to score the image for phishing links, lookalike web addresses and disguised or spelled-out scam wording. The bot keeps no copy of it. If the image is suspicious, up to five lookalike web addresses and up to five QR code contents found in it are shown on its review card.
- **Recent messages, in memory only:** the IDs of messages from the last 5 minutes, and the IDs and image links of the most recent images it checked (a few thousand at most), so an edited message isn't checked twice.
- **Reports:** when a member reports an image, the reporter's user ID is shown on the review card posted to the moderators' channel. The bot doesn't store it in its database.
- **Moderators:** their user ID and the actions they take, including images they add to a block or allow list. A server's allow list can be exported by its moderators, with the IDs of the moderators who added each entry.
- **Dashboard sign-in:** moderators sign in with Discord. The bot reads their user ID, username and the list of their servers with their permissions there, to decide which servers they can open. The Discord sign-in token isn't kept. Their user ID, username and the names and IDs of the servers they can open are kept in a signed cookie in their browser for 24 hours.
- **Service logs:** Discord IDs and results, used to keep the bot running. No message text. Logs are kept by the hosting provider.

It doesn't read DMs.

## Who can see it

- **Moderators:** a server's moderators can see that server's checks and action history in the dashboard.
- **The operator:** the person who runs the bot can see the records of all servers.
- **Review cards:** a suspicious image's preview, who posted it, a link to the post, up to five lookalike addresses and up to five QR contents found in it (and, for a member report, who reported it) are posted to the server's review channel on Discord. A review channel the bot creates is private to the server's admins and the moderator role chosen at setup. If the moderators point the bot at an existing channel, that channel keeps its own permissions. Cards stay on Discord until they're deleted there, even after the bot's own records expire.
- **Shared scam list:** servers that opt in are checked against a shared list of confirmed scam fingerprints. In an opted-in server that the operator approved, a moderator's Confirm scam also submits the fingerprint to the shared list. Each entry keeps the IDs of the moderators and servers that submitted and approved it, plus each submitter's counts of confirmed and rejected entries and a score based on them. A match from the shared list never removes a post or bans anyone on its own; it only creates a review card. The one exception: if the same person's scam was handled in that server within the last 10 minutes, the matching post is deleted.
- **Linked servers:** the bot's operator can link servers so they share one block list. An entry added in one, with the moderator's ID, is copied to the others and acted on there.
- **Image links:** when a message links to an image on another website, the bot downloads it from that website to check it.
- **Hosting:** the bot, its database and its logs run on Railway, a cloud hosting provider.

The data is used only to protect servers from scams. It isn't sold, sent to AI providers, or used to train any AI model. Text and QR reading runs in a separate, resource-limited process on the bot's own hosting. If the bot acts on your post, you may get a DM telling you why.

## How long it's kept

- Records of checked images and moderator actions are deleted automatically after 30 days. Server moderators can change this from 1 to 365 days for their server.
- Server settings, block and allow lists and exemptions are kept until they're changed or deleted.
- Shared scam list entries and submitter counts are kept until they're removed.
- Hourly totals with no user IDs are kept for statistics.

If the bot is removed from a server, its records still expire as above. Server settings and lists stay until deleted. While the bot is in the server, a server admin can delete the server's records, settings and lists from the bot's database with /delete_server_data. After the bot is removed, email the address below. Neither removes shared-list entries or approvals the server already made, copies already made to linked servers, or review cards on Discord, which the moderators can delete themselves.

## Opting out

There's no opt-out from the checks, since they protect everyone in a server. The operator can exempt members, roles and channels at the moderators' request.

## Your requests

To ask what's held about you, or to have it corrected or deleted, email alexr@perplexity.ai with your Discord username. You may be asked to confirm the request from that Discord account. Requests are handled within 30 days.

## Changes

This policy may change. The date at the top shows the latest version.

See also the [Terms of Service](./terms).
