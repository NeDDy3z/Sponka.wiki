Sponka can sync your notes and settings to Filen or Nextcloud. Trash, colours, pins and recents sync too.

> [!WARNING]
> Cloud sync is still being tested. Before you set it up, copy your notes folder somewhere safe.

## Set it up

1. Open Preferences > Cloud sync.
2. Pick a service: Filen or Nextcloud.
3. Sign in:
   - **Filen**: your Filen email and password.
   - **Nextcloud**: the server address, your user name and an app password. Create the app password in Nextcloud under Settings > Security > Devices & sessions.
4. Pick the folder to sync into.
5. Choose **When to sync** and the sync direction: both ways, Sponka to the cloud, or the cloud to Sponka.
6. Set the **Sync frequency**. It is once a day by default. Pick **Never** to sync only by hand.
7. Choose whether to sync only on Wi-Fi.

Only the selected service is active. You can switch services later.

## Sync

- Tap **Sync now** in the sidebar, or pull down on Home.
- Syncs run in the background, also when you close the app. The note you just closed goes first.
- A notification shows a running sync, and tells you when one failed.
- The sidebar shows a progress bar and when the last sync finished. Inside a note, a thin strip shows that a sync is running.

> [!TIP]
> If Android limits Sponka's battery use, the app warns you and offers **Allow**. Background syncs may not run until you allow it.
>
> If a large first sync keeps getting cut off when the screen turns off, turn on **Keep screen on while syncing**, and set battery use to unrestricted in [[General]].

Downloads are written safely. A crash, a cut-off download or a folder without rename support can't damage or lose a note.

## Sync log

Open **Sync log** from the sidebar or from Preferences > Cloud sync. It lists every run with what was uploaded, downloaded and deleted, and any errors. If you report a sync bug, add the matching run.

## Conflicts

If a note was changed on two devices before they synced, Sponka merges it page by page:

- Pages changed on only one device are merged without asking.
- If both devices changed the **same page**, the other device's version is saved next to your note as a "Sync Conflict" copy, marked with an orange triangle.

To sort out a conflict:

1. Open the 3-dot menu of the conflict copy and tap **Sync conflict**. It explains what happened, which pages and on which device.
2. Compare the two notes, copy over what you want to keep.
3. Delete the conflict copy.

When new conflicts come in, a popup on Home lists them with a link to the sync log.
