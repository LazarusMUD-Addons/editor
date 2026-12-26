# LazarusMUD content editor

An add-on for [LazarusMUD](https://github.com/LazarusMUD/LazarusMUD). Change your world's rooms, monsters, items, shops, spells, and quests in drafts,
play them in a separate copy of the game, and publish them to the live game.

Needs LazarusMUD v0.1.53 or newer. This repository holds the releases.

## Install

1. Download the `.lzaddon` file from the [Releases page](https://github.com/LazarusMUD-Addons/editor/releases).
2. In your server's console, open **Server › Add-ons**.
3. Under **Install an Add-on**, pick the file, read what it may do, press **Install**, and confirm.
4. Turn on its **On** switch, then press **Restart Console**. The game keeps running.

The console checks that the file is signed with the LazarusMUD add-on key before it installs it.

## Your first change

1. In the console's menu, open **Add-ons › Content editor**. You are signed in as the Owner.
2. In **Drafts**, at the bottom of the page, type a name and press **New Draft**.
3. Pick a kind of content on the left, such as Items, then a record. Press **Edit**, change it, and press **Save to Draft**.
4. Press **Check Draft** in Drafts. The results show under **Problems**. Errors stop a publish; warnings do not.
5. Press **Play This Draft**, then **New Test Character…**. Fill in the form, press **Save**, then **Play**. Nothing you do here reaches your players.
6. Press **Publish Preview** to see what changes at once and what waits for a restart, then press **Publish**.

To take a publish back, open **History** from the menu by the world's name, pick the publish, and press **Revert This Publish**. Publish the draft it makes.

## Invite a builder

1. If they are not at this computer, set up an address for builders first: follow **Remote Builders** in the sysop guide.
   It needs your own domain on Cloudflare. Invites made before you do this do not point at the new address.
2. Open **Add-ons › Builders**. Under **Invite Someone**, enter their name and email, pick a role, and press **Invite Someone**.
3. Copy the link and send it to them yourself. It shows only once and works for 7 days.
4. If your console has no mail set up, they read you a sign-in code, and you approve it on the same page under **Sign-ins waiting**.

## More

The console's **Sysop guide** link has the full instructions under **Content editor** and **Builders**: roles, review before
publishing, publishing later, the Assistant, API keys, connecting an AI tool, and working on a copy of the world.

## Problems

Report them on the [LazarusMUD issues page](https://github.com/LazarusMUD/LazarusMUD/issues).
