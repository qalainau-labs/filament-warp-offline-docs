# Changelog

All notable changes to `qalainau/filament-warp-offline` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.9.5] - 2026-12-30

Run `php artisan filament:assets` after this update.

If you use `tenantKey()`, check that it answers the same company for every request of the panel, also the ones under `{panel}/warp-offline/`. When the answers differ, the page now says that another company is open and keeps the changes on the device instead of sending them.

If the offline list stays empty or syncing stops on one device, open the *Offline* page there and press **Delete offline data**. The device loads the records again; changes that were not sent yet cannot be recovered.

### Fixed

- An edit made while the device was sending changes, for example during a photo upload, could be lost without a message. It is now kept and sent after the change that was on its way. Two edits saved at the same moment are both kept.
- An edit made after a change whose answer never arrived (the connection dropped) could be lost: the server had already saved the first change and did not read the rest. The edit is now sent as a change of its own.
- With the app open in two tabs, an edit could be lost when both sent the same change. One tab at a time now sends the changes.
- When a change was refused, a second edit of the same record sent together with it could be shown as a conflict although nobody else had changed the record. The second edit now waits for the answer to the first.
- A new record that was deleted on the device while its photo was being sent was still created on the server. It is no longer sent.
- An edit made after an action on the same record was sent together with the edit before the action, so the action could overwrite the later value. Changes of a record now reach the server in the order they were made.
- An edit of a new record saved at the moment the server answered its creation could stay on the device and never be sent. It is now sent to the record the server created, also when the app was closed at that moment.
- Changing a photo field again while its first photo was being sent, in a form that was still open after it was sent, or after the answer to it got lost for half a day, could show a conflict although nobody else had changed the record, and choosing your own version could lose the first photo. All changes on the device now use the photo that was sent, and both photos are saved.
- An edit saved at the moment the device was storing records from the server disappeared from the list on the device until it was sent. The next edit of the same field then started from the older value, so a second photo could replace the first. The list now keeps the edit.
- An edit saved at the moment a single change was refused as too large could be lost. It is now a change of its own.
- A change that still named a photo the device had not sent was saved without the photo, and the device was told that it was saved. It is now refused with the reason under the field, and waits under *Changes*.
- When another person signed in on the same browser without a sign-out, a form left open by the person before could be saved as a change of the next one. The page now closes what was open and says that it was not saved, and nothing of the person before is kept on the device for the next one.
- Saving a form after the data on the device was removed in another tab did nothing and said nothing. The page now says that it was not saved and why, and keeps what was written on the screen.
- In a panel with `->spa()`, switching to another company kept working with the storage of the company before: a change made after the switch could go to the wrong company and replace a change that was waiting there. The page now loads once when the company changes. What was waiting in the other company stays on the device and is sent when you go back to it.
- A photo of a checklist went into another record when that record was opened while the photo was being added. It is no longer put there.
- In a panel whose company is not in the URL (`tenantKey()`), a page left open while another tab switched to another company sent its waiting changes and photos to the company of now, and could show that company's records in its own list. The server now refuses what a page of another company sends, and the page says so. The changes stay on the device and are sent once when you go back to their company. Pages that were open before this update keep working.
- With the same record open in two tabs, adding a photo in one tab at the moment the other began to send could remove a photo that was already saved. Both photos are now kept.
- When a panel was opened in two tabs at the same moment on a device that had no data yet, what one of the tabs saved could not be read again and was not sent. Both tabs now use the same key.
- With the same record open in two tabs, changing the same field in both and saving one after the other lost the first value without a message. The second change is now kept apart and shown as a conflict, so you can choose. Edits made one after the other in one tab are still sent as one change.
- Restoring what was typed into a form and saving it put the other fields back to their values of the time it was typed, over what a colleague had changed since. Only what was typed is restored now, and when a colleague changed the same field, it is shown as a conflict.
- A new record that the server had refused, put right with *Fix* in two tabs, was created twice, and so was a deleted record brought back with *Create again* in two tabs. Both are now one record, with what was typed in both tabs.
- Pressing *Discard* for a refused new record that another tab had already put right removed the corrected record from the list, and could remove the edits waiting behind it. They now stay.

## [1.9.4] - 2026-12-28

### Fixed

- A press of an `OfflinePageAction` with `successNotificationTitle()` showed the same notification twice when online. When the press was refused, the message of success appeared next to the reason. One press now shows one notification.

## [1.9.3] - 2026-12-28

Run `php artisan filament:assets` after this update (Composer does this for you when your app has Filament's usual `filament:upgrade` script).

### Fixed

- When the changes waiting on a device were too large for the server to accept at once (HTTP 413), the device sent the same changes again and again, and none of the later changes arrived. They are now sent in smaller parts. A single change that is too large by itself stays on the device under *Changes*, with the reason and the *Fix* and *Discard* buttons, and the other changes are sent.
- A photo or file that the server refused because of its size or type also held back every later change. Now only the change with that file waits under *Changes*. The file is kept until the change is fixed or discarded.
- A photo could be lost when it was sent but its change was not (the change was too large, or there was no connection for days): `warp-offline:prune` deleted the photo on the server after two days, and the device had no copy. The device now keeps its copy until the server has answered the change, and sends the photo again.
- Edits to a new record are no longer sent before the record itself when the server did not accept the new record. They wait until it is fixed.
- *Prepare to go offline* ended with “You are offline” when one photo address on your site redirected to another site that does not allow scripts to read it. The preparation now finishes. That photo is left out and is not available offline until it has been shown once.
- After an update of the plugin or a change of language, a page could stay blank and keep loading: the browser sometimes left the new service worker waiting for about 30 seconds, and a page opened in that time could get no answer. The new version now takes over within about a second.
- *Prepare to go offline* never ended when the browser stopped the service worker while it was saving pages or photos. It now ends with an error after 30 seconds without a sign of life, and you can press *Prepare now* again. Large pages and slow connections are not cut off.
- On a storage disk with `'throw' => false` (Laravel's default), a photo or file that could not be saved was reported to the device as uploaded, and the file was lost. The upload now fails, and a checklist photo is not added.
- Editing a record again after the server refused a change to it saved nothing: the edit came back as a conflict although nobody else had changed the record, and *Fix* showed the older value. The later value is now the one that is saved, and *Fix* keeps it. The same holds for a new record edited after the server refused to create it.
- *Fix* showed no reason under a photo field whose photo the server had refused.

## [1.9.2] - 2026-12-27

After updating, run `php artisan filament:assets` (Composer does this for you when your app has Filament's usual `filament:upgrade` script).

### Security

- Logging out now deletes the offline data of every company and every panel the person opened on the device, not only of the company that was open. This includes data saved by earlier versions. Data of other people in other panels and your app's own browser databases are not touched. *Delete offline data*, five wrong PINs and an administrator's *Delete data on the device* still delete only the records of one company.
- When another person signs in without a logout, the previous person's records are no longer shown while the server is being asked who is signed in, and they are deleted for every company of the panel, including changes that were not sent.
- Another tab no longer saves records again between the deletion and the end of the logout.

### Changed

- The question before a logout also counts unsent changes in the person's other companies and panels.
- If you call `WarpOffline.logout(form)` from your own code, it now asks when another company has unsent changes. Use `await WarpOffline.unsent()` to count them and `WarpOffline.leave(form)` to log out without a question (see “Your own logout” in the README).

## [1.9.1] - 2026-12-27

### Security

- On a device that several people use, saved photos now follow the person who is signed in also when your app moves between pages without loading them (`wire:navigate`), including right after signing in that way.

### Fixed

- *Prepare to go offline* no longer ends with an error when your storage disk gives relative photo addresses (such as `/storage/…`); those photos are now saved.

## [1.9.0] - 2026-12-26

After updating, run `php artisan filament:assets` (Composer does this for you when your app has Filament's usual `filament:upgrade` script).

### Security

- On a device that several people use, pages and photos saved for offline use are now kept separately for each person and company, and deleting them (logging out, a remote delete, wrong PINs, expired data, another person signing in) also covers other open tabs and downloads that are still running. When a device syncs after the update, the pages and photos saved by earlier versions are saved again and the old copies are deleted. If the server cannot answer at that moment, the old copies stay and still open offline for the same person, and the device tries again later. Photos from other sites that do not allow scripts to read them are saved again when they are next shown. Changes not sent yet, their photos and drafts are not touched.
- A signed-in user could get the address of another file on the same storage disk through a checklist or voice note field in an online form, or save its path. The fields now take only files you upload, files directly in the field's own `directory()` that have a generated name, files the record has in that field outside of repeaters and builders, and files your app allows.
- Voice notes in the rows of a repeater or builder follow the same rule in infolists.
- The window of a change in the change log no longer sends the stored form of encrypted values to the browser; it still shows the values.
- **If your models have `hashed` or `encrypted` attributes and you used 1.8.0 or earlier**, change log entries from that time still hold their values, also in the rows of a relationship repeater. Remove them once with the code in the README under “Values stored by earlier versions”. It masks only those values and keeps the entries, so you do not need to delete rows. Updating does not change old entries by itself.
- The change log and conflict answers now show a value from a device exactly as it was sent, and turn back into readable text only the values of attributes that your model casts as `encrypted`.

### Changed

- *Prepare to go offline* no longer says the device is ready when a page or photo could not be saved because the server did not answer or answered with an error; it shows the error, and you can press the button again. Pages and photos the person may not open, or that no longer exist, do not count.
- Outside a record, a checklist or voice note shows and saves an existing file only when it is in the field's `directory()` and has a generated name. `preventFilePathTampering(false)` on the voice note turns the check off.
- **If rows of a repeater or builder hold voice notes or checklist photos from another folder, or with names of your own, they are no longer played or shown until you allow them** with `allowFilePathUsing()` or `allowPhotoPathsUsing()`. A row that is saved without changes keeps its files; when the row changes, saving stops with a message. The README shows an example in “Security of voice notes and checklist photos”.
- If your own code gives the rows of a repeater or builder keys of its own, use letters, digits, spaces, `-`, `_` and `/` in them. With other keys, saving stops with a validation message; nothing is lost. Keys that Filament makes are not affected.

### Added

- `allowPhotoPathsUsing(fn (string $path, ?Model $record): bool => …)` on `Checklist`, and `allowFilePathUsing()` on `VoiceNoteEntry`, accept existing files that your own code put there. On `VoiceNote`, use Filament's own `allowFilePathUsing()`.

## [1.8.1] - 2026-12-25

### Fixed

- The change log no longer keeps the typed value of an attribute that your model casts as `hashed` or `encrypted` (for example a password). A `hashed` value is stored as `••••••`; an `encrypted` value is stored encrypted and still shown in the change log. Rows written before this update keep what they stored: `hashed` values are masked on screen, but they are still in the database. To remove them, delete those rows from `warp_offline_changes` (for example `where model_type = 'App\\Models\\User'`).
- With a table prefix on the database connection (such as `app_`), `php artisan migrate` on MySQL no longer fails because an index name is longer than 64 characters. This changes new installations only; an existing installation keeps its indexes and needs no migration.

## [1.8.0] - 2026-12-25

### Changed

- A change to the rows of a JSON repeater is refused with a message when the server cannot tell which saved row a row belongs to **and** the saved rows hold values the device cannot edit. This can happen to changes made before this update, or when a colleague changed those values meanwhile. Discard the change on the device, let it load the latest data and make it again. Repeaters whose fields can all be edited offline work as before. Devices read the records of forms with a repeater once more after the update.
- `warp-offline:prune` keeps the photos of a conflict or a refused change until the person answers it (or its entry in the change log is deleted, 180 days by default). If you run it with `--changes-after=0`, photos of changes that are never answered stay on the disk.

### Fixed

- Repeaters stored as JSON: changing a row offline no longer removes the values the device cannot edit (nested repeaters, disabled fields, columns that are not in the form or are hidden) from every row. They stay with their row when rows are moved, deleted or added.
- `warp-offline:prune` no longer deletes the photo of a conflict after two days, before anyone chose which version to keep. The device had already removed its own copy, so the photo was lost.

## [1.7.2] - 2026-12-22

### Fixed

- Documents taken along with `references()` are served and opened more strictly. Images, PDFs and videos still open in a new tab; every other type (for example HTML, XML, text and CSV) is now saved as a file instead of being shown in the browser. This also applies to documents already kept on a device.

## [1.7.1] - 2026-12-21

### Fixed

- In a panel with `->spa()`, leaving a table page while the table was still waiting for an answer (the refresh Warp Offline sends when a page opens or after syncing, sorting, searching) no longer fills the browser console with errors such as “getSelectedRecordsCount is not defined” and “isRecordSelected is not defined”. An answer that arrives after you have left a page is no longer applied to that page. Warp Mobile already did this; panels with Warp Offline but without Warp Mobile now get it too.

## [1.7.0] - 2026-12-12

### Added

- `OfflineConfig::saveUsing()` for edit forms that call business operations instead of filling columns, and `SavesWithOfflineConfig` for the same callback on online edit pages.
- `OfflinePress` as the fourth argument of `afterSync()` and `mutateBeforeSave()`, and the second argument of `OfflineAction::using()`, preserving existing callbacks.
- Phone cards inferred from Filament Split/Stack layouts, including text avatars and muted lines without labels.
- Resource-specific `editLabel()`, `saveLabel()`, `saveOfflineLabel()` and `savedOfflineNotification()` settings.
- A translated hint on Painter-enabled photo fields explaining that drawing becomes available online.

### Fixed

- Offline form errors clear when the corresponding field changes, including nested rows, photos, signatures and checklists.
- Sync response rows retain query aggregates such as `withCount()`.
- The status bar stays above the page heading when switching between online and offline work.
- Tables without bulk actions or bulk deletion no longer show unused selection checkboxes.
- In offline forms, a `Hidden` field (also inside a repeater) no longer adds an empty row to the form after you change another field that shows or hides fields, or after a newer form arrives with a sync.

## [1.6.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.
- On SQLite (the default for new Laravel apps), coming back online no longer fails the sync with a server error now and then. When the device reconnects, Livewire, the device check and the sync all reach the server at once, and SQLite answered "database is locked" instead of waiting; the change stayed in the queue with a red notice until the next scheduled sync. The sync now tries the change again (up to 3 times) when the database was busy, and still saves it only once.

## [1.5.0] - 2026-12-05

### Added

- `OfflineReference` carries manuals, drawings and photos encrypted on the device, with scoped downloads, document storage limits and offline viewing.
- `VoiceNote` records and plays audio online and offline, queues encrypted files with photos, and provides `VoiceNoteEntry` for saved recordings.
- `OfflineFilter` shares attribute conditions, calendar periods and inclusive date ranges between online Filament tables and offline tables, with optional default toggles.
- Optional `uploadsOnWifiOnly()` holds changes with files and later changes to the same record on limited connections; text-only changes to other records still send, and *Sync now* sends everything.
- Optional `diagnostics()` lets people send their device status to administrators, who can view the latest report in the device list without receiving typed values or photos.
- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.4.0] - 2026-12-03

### Added

- When Warp Audit is installed, each change synced from a device is recorded as one named operation (`warp-offline.sync`) instead of many separate changes.

## [1.3.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages and the head script that guards failed Livewire requests while offline, and the script that keeps early typing. Without a nonce the HTML is unchanged.

## [1.2.3] - 2026-11-30

### Fixed

- **`WarpOffline.whenIdle()` now waits for a change you just made to be sent**: right after you saved, deleted or resolved a conflict while connected, `whenIdle()` resolved before the change was sent (Warp Offline waits 0.4 seconds before sending), so a browser test that checked the server or the queue after `whenIdle()` could read the old value. It now also waits for the change to be written on the device and sent, and for 150 ms after the last key press or click.
- `whenIdle()` also waits for a text field bound with `wire:model.live` and no debounce of its own (such as a Filament filter with `deferFilters(false)`): Livewire waits 150 ms before sending what you typed, and `whenIdle()` could resolve before that.

## [1.2.2] - 2026-11-26

### Fixed

- Related lists taken offline (relation managers) now break ties on the table's default sort column by primary key, in the same direction. Before, rows with the same sort value could come back in a different order on PostgreSQL, so which rows made it under the row limit could change from one sync to the next.
- Relationship select options taken offline (up to 1,000) are now read in primary key order, so the same options are kept on every sync when there are more than 1,000.

## [1.2.1] - 2026-11-25

### Fixed

- **Text typed in a `ScanInput` before its script finished loading was lost**: the field loads its script when it appears, and on a slow connection or a busy device the first characters typed (or a click on “Create” right away) went nowhere: the field was emptied when the script arrived, and the record could be saved without them. Those characters now reach the form and stay in the field. A re-render while the script was still loading (for example a validation error) also no longer shows the JavaScript error `state is not defined`. Nothing to change in your app.

## [1.2.0] - 2026-11-25

### Added

- `window.WarpOffline.whenIdle()`: a promise that resolves when the device has finished sending and reading (including a sync that starts while it waits). Browser tests can wait for a sync with it instead of a fixed pause. See *Testing it* in the README.

### Fixed

- **A confirmed page button could do nothing after the connection dropped during a sync.** When the reply to a sync request that was already on its way arrived after the connection dropped, the status bar switched back to *Online*. A page button with a confirmation (for example *Clock out*) was then sent to the server instead of the device: no confirmation box appeared and nothing happened. A reply now only marks the device online when the connection did not drop while it was on its way and the browser reports a connection.

## [1.1.0] - 2026-11-22

### Fixed

- **A device's first report could fail with HTTP 500**: with the device list on (`devices()`), when the first two reports of a new device arrived at the same time (for example right after preparing it), both tried to add the device and the second one failed on the unique device ID. The second report now updates the row the first one added.

- **The panel's root page (for example `/admin`, a page with the slug `/` and `HasOfflineActions`) could not be opened offline.** The service worker's scope ended with a slash (`/admin/`), so `/admin` itself was outside it: the page was never saved and showed the browser's offline error. The scope is now `/admin` (the manifest scope and `Service-Worker-Allowed` too), and the home screen still opens `/admin/`. A device registers the new scope the next time the panel is opened online; the root page is saved from the visit after that. Because a scope is a text prefix, a page whose address only begins with the panel's (`/admin-reports`, `/administrator`) is also under the service worker; Warp Offline leaves those pages and their files alone.
- On a page with offline buttons (`HasOfflineActions`), the offline status bar was shown again after every button press on a server that reuses one application for many requests (for example Pest browser tests), so a time clock page could show two, three or more bars. The page now always shows one.
- The confirmation box of a page button (`OfflinePageAction`) used the plugin's own button text while offline (Japanese: *実行する*) and Filament's text while online (Japanese: *確定*). Both boxes now use the same text: Filament's *Confirm* and *Cancel*, or your own `modalSubmitActionLabel()` / `modalCancelActionLabel()`.
- **Page access rules on a replaced page**: when the app replaced a standard page or resource with a subclass (`xxxPage()`/`xxxResource()`), `canAccessUsing()` and `canWriteUsing()` received the subclass as `$page`, so a rule such as `$page !== Projects::class` did not match and a page the app had closed still opened (HTTP 200). `$page` is now always the plugin's own standard class, whatever the app swaps in. A rule that compared `$page` with the app's own subclass must compare with the standard class instead.

### Added

- `offlinePage()` replaces the *Offline* page with your own class (a subclass of `OfflinePage`), keeping the same address and route name. `getOfflinePage()` returns it. `offlinePage(false)` takes the page off, like `page(false)`. See *Your own Offline page* in the README.

### Documentation

- The README's *Limits* now say that a photo saved on the device cannot be edited with Warp Painter without a connection: Painter's editing screen and its save need the server.

## [1.0.2] - 2026-11-20

### Fixed

- The confirmation box of a page button (`OfflinePageAction`, for example *Clock out* on a time clock page) was see-through while offline: the page text behind it showed through the box and overlapped its text, in light and dark mode. The box now has its own white (dark: gray) background wherever it is shown.

## [1.0.1] - 2026-11-20

### Fixed

- Changing the language while *Work offline* is on (for example with a language menu that reloads the page) left the list's column headings, badges, dates and the create button on the device in the previous language. The device now reads the list again in the new language when the page opens, while still working offline. A really offline phone still shows the previous language until its next sync.
- French: the *En attente d'envoi* label of the offline list used a straight apostrophe, unlike the rest of the translation.

## [1.0.0] - 2026-11-20

### Added

- **Buttons on any page, offline.** `OfflinePageAction`, `HasOfflineActions`, `OfflinePress` and `OfflinePendingPresses` queue page buttons with their pressed time, keep local button state, sync once with authorization, and show offline marks and receipt times in the change log. The pages also show the offline status bar. Try it on the demo’s Time clock page.
- The change log and devices lists also ask your app's policy (`viewAny`) when you have one for the model, and removing a device asks `delete`.
- **Restricting the Offline page per role.** `canAccessUsing(fn (User $user, string $page): bool => …)` and `canWriteUsing(…)` on the plugin let your app decide who can open the Offline page (menu, URL and Livewire calls) and who only looks at it. Without them nothing changes.
- **A checklist whose points depend on the record.** `Checklist::itemsFor('service_type_id', fn (): array => [1 => [...], 2 => [...]])` picks the points by another field of the form. The device gets every set and picks one by the record's value, and changes the points at once when that field changes in the form (the online form too). The server checks and saves with the points of the value being saved.
- **Offline actions in the online table.** `HasOfflineSupport::offlineActions()` (or `OfflineAction::toAction()`) makes Filament row actions with the same label, confirmation, `visibleWhen()` and `set()`, applied like a sync (permissions, the form's rules, `mutateBeforeSave()`, `using()`, `afterSync()`). `OfflineAction::run($resource, $record)` applies one in your own code. `OfflineAction::successNotificationTitle()` sets the notification of the online button.
- **Read-only rows.** A row whose record the person cannot edit (the resource's `canEdit($record)`) shows *View* instead of *Edit* in the offline list, opens read-only, and has no offline actions or editable cells.
- **Drawing on a photo, offline.** With Warp Markup 1.4 or later installed, its `MarkupField` works in the offline form: arrows, circles, pen strokes and numbered pins with notes on the first photo of a `FileUpload` (`->imageFrom('photos')`, also a photo that was just taken and has not been sent), or on a fixed picture (`->image('…')`, stored on the device by *Prepare to go offline*). The marks wait on the device with the record and are checked on the server like in the online form. Fields whose picture is decided for each record by a closure stay read-only offline.
- **Cards and swipes on phones, with Warp Mobile.** When Warp Mobile is installed and the resource's table has `mobileCards()`, the offline list shows the same cards on narrow screens (title, subtitle, badge, picture, *Label: value* lines, hidden columns) and `swipeActions()` works offline: offline actions, `edit`, `view` and `delete` become swipe buttons, a full swipe runs the first one (with its confirmation), and names that only work online are left out. Without Warp Mobile, or without `mobileCards()`, the offline list does not change.
- Device list for administrators (`->devices(canView: …)`, off by default): every device that holds offline data, with its user, the changes waiting on it, the changes to fix and the last sync. *Delete data on the device* empties a lost device the next time it reaches the server — also when it is signed out — signs it out and tells the person. Adds the `warp_offline_devices` table to the migration.
- Related lists offline, read-only: `relationManagers()` in `offline()` carries the rows of the resource's relation managers with each record (the columns and sort of their `table()`, their own query, `canViewForRecord()`), and shows them under the offline form — open a piece of equipment and read its past inspections. A resource with a `view` page gets **View** next to **Edit** in the offline table: the record opens read-only, also from its view URL without a signal.
- `Checklist`: a form field for inspection checklists — *OK*, *Not OK* or *N/A* for each point, with a note and photos per point, saved in one JSON column. Works in the online form (photos through Livewire) and offline (photos wait on the device). `required()` asks for every point, `noteRequiredOnFail()` for a note on failed points; `Checklist::count()` adds up the results.
- `Repeater` works offline: rows are added, removed and reordered on the device, with the fields, defaults and rules of the row schema, for a JSON column and for a `relationship()` on a has-many (with `orderColumn()`). The server checks every row and the number of rows, updates, creates and deletes only rows of the record's own relationship, and refuses added or removed rows when the repeater is not `addable()` / `deletable()`. Before, a repeater was shown as text offline.
- Fields that depend on other fields keep working offline: `visible()`, `hidden()`, `required()`, `disabled()` and `options()` closures that read other fields with `Get` — on a field or on the section around it — are tried with every value those fields can have, and the device looks the answer up as the form changes (“ask what is wrong only when the result is *Failed*”). `visibleJs()` and `hiddenJs()` are evaluated on the device. On the server, the real closures are evaluated with the values sent: values for hidden fields are dropped and fields required for those values must be filled. Before, such conditions were evaluated once, for an empty form.
- Offline list pages: register a resource and its own `table()` and `form()` keep working without a signal, drawn in the browser from the records on the device. Online, the normal Filament table is used and the device copy is kept up to date in the background.
- Offline table: search, sorting, select and yes/no filters, pages, editable toggle/checkbox/select/text-input columns, bulk selection, rows marked *Waiting to send*, *Not saved* (refused by the server) or *To resolve*.
- Offline form for creating and editing, with sections and grids, common checks on the device, every rule of the field on the server, and drafts kept if the page closes.
- `OfflineAction`: row and bulk actions that set values offline (`@now`, `@today`, `@user`), with conditions, confirmation and server-side code after saving.
- Queue of changes on the device: sent once (each change has an ID, repeats return the first result), in order, edits of new records folded into their creation, several edits of one record folded together.
- Conflicts compared field by field: changes to different fields are merged; for the same field the person chooses per field, or the resource decides (`ConflictStrategy::ServerWins` / `ClientWins`). Records deleted meanwhile can be created again.
- Changes refused by the server (validation, policies, your own code) are listed with the reason and can be fixed in the form and sent again, or discarded.
- Offline scope per resource (`query()`, `limit()`), changes-only sync with regular full refreshes, records that left the scope removed from the device.
- Photos and files for `FileUpload` fields: kept on the device, shrunk before sending, uploaded to the field's disk and directory, once.
- `ScanInput` (QR codes and barcodes with the camera), `Signature` and `Geolocation` form fields, online and offline; a *Scan* button on the offline table.
- Data on the device encrypted (AES-GCM) with a key the browser cannot export; optional or required PIN with automatic locking and deletion after five wrong tries; deleted on logout (asking first when changes are unsent), when another user signs in, and after days without syncing.
- *Offline* page: prepare to go offline (records, pages and photos), data per list, storage, keep data on the device, PIN, delete, install as an app, and the changes on the device.
- Service worker and web app manifest for the panel; pages not set up for offline use show the *Offline* page or a clear notice.
- *Work offline* switch to use the offline table and form while connected.
- Change log (*Offline changes*): who, which device, when it was made on the device and in which time zone, when it arrived, the values and the result.
- `warp-offline:prune` command for unused uploads and old change records.
- Multi-tenancy: endpoints under the tenant, a separate device database per tenant, records attached to the tenant.
- `tenantKey()`: the tenant (company) for panels without Filament's tenancy. The change log, the uploads and the device database use it like a Filament tenant.
- Uploads store their tenant (`tenant_type`, `tenant_id`) and are only used for changes of the same tenant; both tables have an index that starts with the tenant.
- Interface in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional).
