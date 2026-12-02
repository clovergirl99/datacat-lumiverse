# Datacat Browser for Lumiverse

Bring the [Datacat](https://datacat.run) character catalogue into Lumiverse.
Browse a large, constantly refreshed selection of characters, find exactly what
you want, import it, and start chatting without leaving your app.

## For Lumiverse users

### Compact import option (v0.7.13)

In Browse, the smaller **Import tags** checkbox sits on the search row. The same saved option remains available on other views that do not show search.

### Collapsible tag filters (v0.7.12)

Choose **Tag filters (count)** above the card grid to collapse or expand selected and blocked tag chips. Collapsing keeps every filter active and remembers the choice when returning to Browse or reloading the current session.

### More description space (v0.7.11)

Browse and creator cards use square covers, 25% shorter than the previous portrait layout. Description previews show up to six lines on both desktop and mobile.

### Card previews (v0.7.10)

Browse and creator grids show a short, plain-text description directly on each card, before opening its details. Previews use the existing list response and show up to three lines on desktop and mobile.

### Quick import from collections (v0.7.9)

Open **Shelf → collection** and choose **Quick import** beside a character to
import it directly into Lumiverse without opening its profile. This uses the
normal import flow and your current **Import tags** choice. Already imported
characters show **Added**, and buttons disable while an import is running to
prevent duplicate requests. Importing does not remove the collection membership.

### Remove characters from collections (v0.7.8)

Open **Shelf**, open a collection, and choose **Remove** beside a character.
Confirm **Remove from collection** to update that collection on DataCat. The
character remains in your DataCat library, other collections, and Lumiverse.
Failed requests keep the character visible and allow retry. Collection covers
refresh after removal, and paging adjusts so the next page does not skip a card.

### Regular extension tab (v0.7.7)

DataCat now uses Lumiverse's regular extension tab alongside your other
extensions, rather than a separate button beside Settings. The heart-card icon
and all browser features are retained.

### Tags off by default (v0.7.6)

**Import tags** starts unchecked when no preference is saved, including when
device storage is unavailable. You can enable it when needed; an explicitly
saved choice is still remembered.

### DataCat Library (v0.7.5)

**Library → DataCat library** now loads your website library, including characters
added by link and characters inside collections, using the same saved website
connection as Shelf. Pages are ordered by when you added the cards. Reopen Library
or use Refresh to load website changes. Search filters the currently loaded rows.
Your existing local imports remain available under **Library → In Lumiverse**.

### Remember blocked tags (v0.7.4)

Blocked catalog tags are saved on this device and restored after closing and
reopening Lumiverse. Existing selections are migrated from the current browser
session when available. Unblocking a tag or choosing **Clear tags** updates the
saved list immediately. This does not sync the list between devices.

### Optional tag imports (v0.7.3)

Uncheck **Import tags** below the browser tabs before importing a character to
leave its Lumiverse tags empty. The choice is remembered on this device and
applies to all character import buttons. As of v0.7.6, it starts unchecked.
Catalog tag filters and already imported characters are unaffected.

### Angel.OS Light palette (v0.7.1)

The storefront now uses white and pale-pink surfaces, baby-pink accents, and
readable rose text. It inherits Angel.OS's `--faye-*` palette variables, with
matching light fallbacks, and uses the theme's Pixelify fonts when available.
Menus, filters, profile details, loading states, and score badges share the
palette. The cat icon is replaced with pixel-heart cards in the sidebar,
header, and loading placeholders. The sidebar still has no active background
or left border.

### Storefront appearance (v0.7.0)

This fork now uses a near-black storefront with subtle purple accents, compact
segmented tabs, and the navigation **Discover / Browse / Library / Shelf**.
Shelf combines collection tiles and followed-creator rows in one view. Tiles
show available card images from the first few collections, with initial mosaics
as a fallback. **See all** opens the paged creator list with its source selector.
Collection contents, search, tag filtering, imports, and existing connections
keep their original behavior. The sidebar button has no yellow active background
or border. The layout is inspired by ShiruStore; its separate local-only
follow and collection storage is not used here. Reference: [ShiruStore](https://github.com/shirunick/lumi-shirustore).

### This fork: native Following and Collections

Version 0.6.0 adds native **Following** and **Collections** views. Following
supports Janitor and Saucepan creators, paging, filtering the loaded list, and
opening creator profiles inside the extension. Collections includes private
collections and their contents, with paging and character profile browsing.
Imports still use the scoped Client API and its existing verification flow;
characters unavailable to that API may be viewable in a collection but cannot
necessarily be imported through the catalog.

DataCat's Client API does not expose these personal lists. Instead, this fork
uses the same authenticated JSON routes as DataCat's website. This needs a
one-time transfer of your **existing website session**, not another login:

1. In the desktop browser where you are already signed in to `datacat.run`,
   open Developer Tools (F12), then Console.
2. Run `copy(localStorage.getItem("liberator_session_token") || "")`.
3. In Lumiverse, open Shelf and paste the value into
   **Existing DataCat website session**, then choose **Save session and load**.

The value is an account credential: paste it only into your own Lumiverse
extension, never into chat or a GitHub issue. It is verified with DataCat and
saved in Lumiverse's encrypted, per-user enclave. It is not stored in browser
local/session storage, included in frontend responses, or sent to other hosts.
The extension's existing Client API account remains separate.

After setup, these views load inside Lumiverse without frames or external
navigation. Android and desktop share the saved session if they use the same
Lumiverse server/user. If they run separate servers, paste the session once
into each. DataCat can expire or revoke website sessions; **Update session**
replaces one, and **Remove saved session** removes only this extension's saved
copy without logging out the website or disconnecting the catalog. Website
routes may change independently of the official Client API.

The request handling is tested with mocked DataCat responses and the native
views are browser-tested with sample data. Real private account results and a
physical Android app must be verified after the user transfers a live session.

### Import metadata

New imports use the creator's display name from DataCat metadata (for example,
Binaria01), rather than a profile URL. The original creator URL stays in import
metadata. DataCat's bracketed retrieval timestamp is removed from Creator Notes;
the author's notes and character prompts are preserved. Both flat cards and
Character Card V2/V3 envelopes are supported. These changes apply to new imports;
they do not edit characters already stored in your Lumiverse library.

### What you can do

- Discover new characters in Fresh, or search and filter the full catalogue.
- Explore tags and creator profiles to find more of what you like.
- Import a character directly into Lumiverse, then open a chat immediately.
- Keep track of your most recent imports in one compact list.
- Leave kudos and comments through your connected Datacat account.

### Install

1. Open Lumiverse's extension manager.
2. Choose the option to install an extension from a Git repository.
3. Paste `https://github.com/clovergirl99/datacat-lumiverse` and install it.
4. Approve the `characters` and `cors_proxy` permissions when Lumiverse asks.
5. Select the yellow cat button beside Settings to open Datacat.

When Lumiverse asks you to connect an account or complete a quick verification,
follow the Datacat page and return to Lumiverse when it finishes. You can then
continue browsing and importing normally.

## For app and extension developers

This project is a working, auditable proof of concept for using the
[Datacat Client API](https://datacat.run) from a chat app or extension. It
demonstrates an end-to-end flow: public discovery, character transfer, account
connection, verification, and community actions.

The editable implementation is in `src/`; `dist/` is the generated package
that Lumiverse loads. Build it with `bun run build` and compare the output when
auditing a release.

### API quick start

The Client API base URL is:

```text
https://datacat.run/api/client/v1
```

Apply for a Client ID at
[Datacat → Creator Management → API Access](https://datacat.run/creatortools/api-access):

1. Sign in to Datacat and submit your app or extension, platform, homepage,
   intended user flow, and requested permissions.
2. After review, copy the approved Client ID from the application page.
3. Send it with every Client API request:

   ```bash
   curl "https://datacat.run/api/client/v1/capabilities" \
     --header "X-Datacat-Client-Id: <approved-client-id>"
   ```

The Client ID is also called an access code. It identifies your approved app
for permissions, attribution, and revocation; it is not a private API secret.

### Endpoints used by this extension

Paths below are relative to `https://datacat.run/api/client/v1`.

| Use case | Endpoints |
| --- | --- |
| Check available features | `GET /capabilities` |
| Browse and search characters | `GET /fresh`, `GET /characters`, `GET /characters/:characterId`, `GET /tags` |
| Browse a creator | `GET /creators/:creatorRef/bootstrap`, `GET /creators/:creatorRef/characters` |
| Import character content and image | `GET /characters/:characterId/card`, `GET /characters/:characterId/avatar` |
| Connect or switch a user | `GET /account/status`, `POST /account-links`, `POST /account-links/:linkId/token`, `DELETE /account` |
| Complete a protected import | `POST /verifications`, `GET /verifications/:verificationId`, `POST /verifications/:verificationId/token` |
| Read or contribute to community | `GET /characters/:characterId/community`, `POST /characters/:characterId/community/kudos`, `POST /characters/:characterId/community/comments` |

### Recommended integration flow

1. Call `GET /capabilities`, then build discovery with `/fresh`, `/characters`,
   `/tags`, and the creator endpoints.
2. Let the user choose `Anonymous account (rate limits apply)` or `Log in to
   Datacat` before opening the account-link URL. For an explicit anonymous link,
   append `anonymous=1`; for login, append `login=1` (and `switch=1` when
   changing accounts). Poll the matching token endpoint until it completes.
3. Before a protected card or avatar transfer, start the hosted verification
   flow when the API asks for it, then exchange the completed verification for
   a lease.
4. Fetch `/card` and `/avatar`, import the result into your host app, and keep
   account tokens, installation IDs, device codes, and verification leases in
   protected application storage rather than frontend page code.

Use the source here as a reference implementation, not as a requirement to
copy the Lumiverse UI. Other apps can use the same API to build their own
catalogue browser, import workflow, or Datacat-connected experience.

## Development

```bash
bun run build
```

