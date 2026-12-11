# BookOrbit for Umbrel

An independent community app store by **m3ndell**, containing only **BookOrbit 3.12.0**. Not an official store of Umbrel, Big Bear, or BookOrbit.

This package includes **BookOrbit 3.12.0** with separate mounts for books and audiobooks.

## Installation

1. Open the **App Store** in Umbrel and select **Community App Stores** from the menu (the label depends on the umbrelOS version).
2. Add this repository address:

   ```text
   https://github.com/m3ndell/umbrel-bookorbit
   ```

3. Install **BookOrbit** from the **Mendell BookOrbit** store.
4. Open BookOrbit. Enter the app password displayed by Umbrel in the **Setup Token** field and create your own administrator account and password.
5. Upload books or select an existing books folder in the Umbrel app settings; add **`/books`** as a library in BookOrbit. Audiobooks have a separate **Audiobooks** folder selector with the container path **`/audiobooks`**. Folder selection and environment variables in the UI require an umbrelOS version supporting these features. The default folder works independently of these features.

Default address: `http://umbrel.local:8909`, or the device address configured in Umbrel with port `8909`.

## Storage and configuration

The app ID is `mendell-bookorbit`, and the store prefix is `mendell`. The following folders are located under `<Umbrel app data directory>/mendell-bookorbit/data/`:

| Folder | Contents |
| --- | --- |
| `app/` | BookOrbit application data, covers, and internal files |
| `books/` | Default library, mounted at `/books` |
| `audiobooks/` | Default audiobook folder, mounted at `/audiobooks` |
| `postgres/` | PostgreSQL database including pgvector |

Under **Settings → Folders**, you can assign separate existing NAS folders to books and audiobooks. Each selected folder replaces the default mount at `/books` or `/audiobooks`, respectively. Both folders must be writable by UID/GID `1000:1000`; the package does not automatically change ownership of selected external folders. BookOrbit can modify files in these folders when the corresponding features are used.

For audiobooks, add a library for `/audiobooks` in BookOrbit. The folder picker now starts at `/` so both mounts can be selected. Books and audiobooks remain persistently stored in their separate folders.

Under **Settings → Environment**, you can set `APP_URL` and `TZ`, for example `https://books.example.com` and `Europe/Berlin`. For Kobo, email links, and OIDC, `APP_URL` must be the actual reachable address. Setting it does not establish a tunnel. On older Umbrel versions, these values must be adjusted in the Compose configuration; local changes may be overwritten by store updates.

BookOrbit uses its own user accounts. The additional Umbrel proxy login is disabled to allow OPDS, Kobo, and KOReader to work. The database and app do not expose additional direct host ports; Umbrel provides the app proxy.

Secrets are provided by Umbrel or derived separately using `derive_entropy`. They remain stable during normal app updates. A complete restoration requires preserving the original secrets as well as the data.

## Existing Big Bear installation

This app has its own ID and installs as a separate instance. There is **no automatic migration** from an existing installation. The original BookOrbit configuration could not be verified in the available forks and archived material.

Keep the old app for now and back up books, application data, the database, and existing secrets before migrating. For a consistent database backup, use PostgreSQL tools or stop the old instance during a complete file backup. Do not simply copy a running PostgreSQL data directory. Data directory copies are also tied to the PostgreSQL major version; different versions require a logical export/import.

The old `JWT_SECRET` and existing encryption keys must be preserved for a complete migration. For older BookOrbit versions without a separate podcast key, upstream initially requires the existing `JWT_SECRET` as `PODCAST_ENCRYPTION_KEY`. Library paths must also be reconciled. Without the old configuration, this repository cannot offer a safe automatic migration. Only use the new instance as a replacement after successful verification, and remove the old app only after securing a backup.

## Updating from 3.6 to 3.7

**BookOrbit 3.7.0 removes the podcast feature.** On first startup, the
upstream entrypoint automatically runs the migration
[`0132_drop_podcasts.sql`](https://github.com/bookorbit/bookorbit/blob/v3.7.0/server/src/db/migrations/0132_drop_podcasts.sql).
It deletes podcast tables, including feed subscriptions, episode information,
bookmarks, queues, and listening history. Podcast-related columns in the
library, collection, and smart scope tables are also removed. The store update
itself does not perform a migration on your NAS; this happens only when the
new BookOrbit container starts there.

Before installation, create a complete, consistent backup of the database and
application data, including secrets. Switching back to the 3.6 image alone
will not restore deleted data. Anyone who needs to retain podcast data should
stay on 3.6 until that data has been backed up or exported.

Books and audiobooks retain their existing mounts at `/books` and
`/audiobooks`. The PostgreSQL version and existing keys remain unchanged.
Existing podcast keys are not deleted, even though 3.7 no longer uses them.

## Version and scope

- BookOrbit **3.12.0**, pinned to the published multi-architecture image digest (AMD64 verified).
- PostgreSQL **18 with pgvector**, also pinned to a multi-architecture digest.
- `linux/amd64` is the verified target platform; ARM64 is not tested for this update.
- The web reader, library, OPDS, and device integrations are included in the main container.
- The optional separate Kokoro TTS and Read-Aloud workers are not included. Read-Aloud generation requires an additional configured worker.
- Future releases are not automatically installed via a `latest` tag. Updates require changing the manifest and image digest together.

Sources and research limitations are documented in [SOURCES.md](SOURCES.md). The configuration has been statically reviewed; installation and functional testing on actual Umbrel hardware are still pending.
