# v2.2.43
## 01/02/2027

1. [](#improved)
    * Label and help text for Grav 2.2.52's **Read folders by name** setting in the system configuration

# v2.2.42
## 01/02/2027

1. [](#bugfix)
    * A file removed from a page's own file field (`destination: self@...`) is deleted from the page's folder when the page is saved, as it is in classic Admin. With auto-save on, that happens when you leave the page, so Undo can still bring the file back. A file that another translation or the page's content still uses is kept, and so is one in a shared folder such as `media://`, which other pages may use. Needs API plugin 1.1.46. Thanks [@clivebeckett](https://github.com/clivebeckett) [#248](https://github.com/getgrav/grav-plugin-admin2/issues/248)

# v2.2.41
## 12/31/2026

1. [](#bugfix)
    * Saving and deleting work on hosts that refuse those requests with an empty 403. Admin2 already switched to a form such hosts accept when they answered with an error page, and now does the same when they send nothing. If the save is still refused, the message says the web server answered it [#247](https://github.com/getgrav/grav-plugin-admin2/issues/247)

# v2.2.40
## 12/30/2026

1. [](#bugfix)
    * [security] The page preview runs apart from the admin window: a page's scripts still work in it, but can't reach Admin2, its storage or your sign-in. Needs API plugin 1.1.45, which gives the page its fonts and storage. Thanks [@pecpec52-creator](https://github.com/pecpec52-creator)

# v2.2.39
## 12/30/2026

1. [](#improved)
    * A duplicated page starts unpublished (with API plugin 1.1.44), so it isn't live before you've edited it. Pages below it keep their own setting [getgrav/grav#4496](https://github.com/getgrav/grav/issues/4496)
    * The date picker's week starts on the day your admin language uses: Sunday in English (US), Monday in English (UK) and most European languages [getgrav/grav#4495](https://github.com/getgrav/grav/issues/4495)
    * The language code `fa` maps to `fa-IR`, ready for the Persian translation [getgrav/grav-plugin-admin2#246](https://github.com/getgrav/grav-plugin-admin2/issues/246)
1. [](#bugfix)
    * Going back to a Flex collection from an object, with the back arrow, **After Save: list**, or the trash and create pages, keeps its filters, search, sort and page, with the object you opened in view [flex-objects#252](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/252)
    * A failed request whose answer didn't come from the API, for example a plugin error or a firewall, shows its message or its status instead of an empty error box [#247](https://github.com/getgrav/grav-plugin-admin2/issues/247)

# v2.2.38
## 12/21/2026

1. [](#bugfix)
    * Flex collection dropdowns open above the whole page, so the table's sticky header no longer covers part of the Export menu, the bulk **Set** menu shows instead of being cut down to a sliver, and the row menus on the trash page aren't clipped by the table. The page header also stays above sticky editor toolbars, so its dropdowns aren't covered [flex-objects#251](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/251)

# v2.2.37
## 12/17/2026

1. [](#new)
    * A user's page has a **Send Password Reset** button (with API plugin 1.1.42) that emails the account a link to choose a new password, so nobody has to walk them through "Forgot password". Admin2 sends its own address with the request, so the link opens this Admin2
    * A new user can be created without a password. Their page then shows **Send Invite** in place of Send Password Reset (with API plugin 1.1.42), which emails them a link to choose their password and sign in. The link opens a "Choose your password" page in Admin2, or the site's reset page for an account that can only sign in to the site
    * Translatable Flex collections: a language switcher in the Flex editor and list for collections with `translate: true` fields. In a translation, shared fields are locked (with a lock icon) and each translatable field shows its source-language value; the list gets a Languages column with a badge per language and an "Untranslated in" filter; the collection builder gets a Translatable switch per field and a Source language setting; needs Flex Objects 2.1.0
    * Flex collection labels (titles, field labels, help, options, section titles) can be translated in the Translations section, where each collection is listed under Flex Objects; needs API 1.1.42 and Flex Objects 2.1.0
1. [](#bugfix)
    * Read-only and locked form fields can't be changed by dragging relation chips or array rows, and selectize chips lose their remove buttons
    * The Flex edit page shows why a save was refused (a validation rule, or a plugin refusing it) as the create page does, and marks the fields the message names, instead of only "Failed to save". A refused delete shows its reason there and in a detail panel too [#245](https://github.com/getgrav/grav-plugin-admin2/issues/245)

# v2.2.36
## 12/16/2026

1. [](#bugfix)
    * File pickers keep their files when the page navigator's arrows move to another page. The new page's pickers used to show "Select a file…" and the page counted as changed, so saving it emptied those fields. Moving between flex objects had the same problem

# v2.2.35
## 12/16/2026

1. [](#improved)
    * The **Editor font** preference has a third choice, Prose (full width), which uses the prose font across the whole width of the Markdown editor instead of a centred reading column; needs API 1.1.41 [#243](https://github.com/getgrav/grav-plugin-admin2/issues/243)

1. [](#bugfix)
    * Account links and requests carry the username encoded, so a username with a space, `#` or `%` in it opens and saves that account rather than another one. Thanks [@iambuvanesh](https://github.com/iambuvanesh)

# v2.2.34
## 12/13/2026

1. [](#new)
    * Plugins can tint their own syntax in the Markdown editor, such as a theme's shortcode tags, through the API's new `onApiMarkdownEditorDecorations` event, and a new **Editor font** preference (Monospace or Prose, with a site default) shows the editor in the admin's own font at a reading size and line length; needs API 1.1.40 [#243](https://github.com/getgrav/grav-plugin-admin2/issues/243)
    * Plugin pages and fields can upload files with `window.__GRAV_API.upload(path, file, { fields })`, which gets the same token refresh, environment headers and re-login as Admin2's own uploads. A `FormData` passed to `window.__GRAV_API.post()` is now sent as multipart instead of arriving as `{}` [#242](https://github.com/getgrav/grav-plugin-admin2/issues/242)
    * Image previews can be larger: `thumb_size: 50%` on a flex list column or a `file` field shows the image at that share of the column or field width instead of a small square; needs API 1.1.40 for the field option [flex-objects#248](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/248)
2. [](#bugfix)
    * Markdown lists in a `display` field with `markdown: true` keep their numbers, bullets and indent. They lost them when the page editor was opened directly instead of after visiting the dashboard [#244](https://github.com/getgrav/grav-plugin-admin2/issues/244)
    * The dashboard banner lists the YAML files that fail the strict YAML check and only load with the lenient parser, with a button to the Reports page; needs Grav 2.2.45 and API 1.1.40 [grav#4460](https://github.com/getgrav/grav/issues/4460)
    * Add Page no longer fills every empty date field in the template with the current time as `DD-MM-YYYY HH:MM`, which a `date` field refused and which put a map where a list belongs. The API now dates only the fields whose blueprint asks for it with a text `default:` (`''` or `now`), in the field's own format; needs API 1.1.40 [#241](https://github.com/getgrav/grav-plugin-admin2/issues/241)

# v2.2.33
## 12/11/2026

1. [](#bugfix)
    * The dashboard's private-files check asks a test file again, on its own and with 15 seconds to answer, when it got no answer the first time, so a busy shared host no longer shows "couldn't check" for files that are blocked [grav#4454](https://github.com/getgrav/grav/issues/4454)
    * Dragging modules in a modular page's Modules card works when they have no numeric prefix: the modules are numbered in the order you drop them, and a folder name typed with its prefix (`01._hero`) keeps its dot instead of becoming `01_hero`, which was no longer a module [#240](https://github.com/getgrav/grav-plugin-admin2/issues/240)

# v2.2.32
## 12/10/2026

1. [](#new)
    * Flex Objects Collections page: a card for each collection with its item count and last change. Super admins also see blueprint problems and can enable installed collections
    * Flex Objects lists: a Filter button built from the collection's fields, filter chips, a Columns button, one-click toggles, bulk delete and bulk edit of ticked rows, and export as CSV, JSON or YAML of what the list shows
    * Relation fields use a picker that searches the related collection, with chips you can drag to reorder; a related item that no longer exists shows as "Deleted item". An item lists what points at it in panels under its editor, with an Add button that links the new item to it
    * The account editor picks groups with the relation picker when Flex Objects 2.0 is installed
    * Deleting an item first lists everything else the delete changes, and a blocked delete shows which items block it, with links
    * Collection builder for super admins: create a collection and edit its fields without YAML, with a review of the changes before anything is written
    * Trash page for collections with a trash: search, restore a batch or one item, delete permanently, empty the trash, and Undo after a delete
    * Files can be uploaded on a create screen before the first save
    * Most of these need Flex Objects 2.0.0
2. [](#improved)
    * A Flex Objects list keeps its page, sort, search and filters in the address, so Back and shared links return to the same view
    * Nested detail rows show the way the Users list does, and empty collections and searches offer a next step
3. [](#bugfix)
    * Add Folder: the Ordering toggle no longer snaps back to None, and the success message names the folder [#239](https://github.com/getgrav/grav-plugin-admin2/issues/239)
    * A collection that doesn't exist or isn't enabled shows a not found message instead of a blank page
    * Sidebar counts update after adding or deleting items
    * Date columns show the stored day in timezones west of UTC, and yes/no columns read `0` as off
    * Lists no longer show a slow answer to an older search over a newer one, and an invalid sort or page in the address falls back cleanly
    * Uploads on create screens: previews, removed files, renamed files and Create & Add Another all behave
    * Ticking a row no longer moves the table under the cursor
    * Export shows only when the collection allows it, and the Columns button offers only columns your account may see
    * The audit log diff labels its collapsed lines in the admin language

# v2.2.31
## 12/10/2026

1. [](#bugfix)
    * Links in Flex Objects list columns open only for web addresses (http or https); any other value shows as text

# v2.2.30
## 12/09/2026

1. [](#improved)
    * When the dashboard can't tell whether private folders are blocked, it now lists each test file as a link with what came back, such as an HTTP status, a redirect, a timeout or a page that isn't the file, instead of just the folder names [getgrav/grav#4454](https://github.com/getgrav/grav/issues/4454)
    * A failed backup on the Tools page shows the reason it failed. Needs API 1.1.36 [getgrav/grav#4455](https://github.com/getgrav/grav/issues/4455)
1. [](#bugfix)
    * Opening the admin with a language prefix, such as `/en/admin` on a multi-language site, redirects to `/admin` and keeps the rest of the address, instead of reloading the page forever [#237](https://github.com/getgrav/grav-plugin-admin2/issues/237)
    * The last fields of a long form can be scrolled into view again. The header shrinking as you scroll made the page shorter, so the browser pulled the scroll position back up, and with the debugger on the Debug button covered the bottom of the page [#238](https://github.com/getgrav/grav-plugin-admin2/issues/238)

# v2.2.29
## 12/08/2026

1. [](#bugfix)
    * Update All on the Plugins page updates only plugins and on the Themes page only themes, matching the list in its dialog. The dashboard's Update All still updates both. Needs API 1.1.35 [#236](https://github.com/getgrav/grav-plugin-admin2/issues/236)

# v2.2.28
## 12/07/2026

1. [](#new)
    * Flex Objects lists show a thumbnail for image columns, with a `+N` count when the field holds more than one file. Needs Flex Objects 1.4.21 [#235](https://github.com/getgrav/grav-plugin-admin2/issues/235)

# v2.2.27
## 12/07/2026

1. [](#bugfix)
    * Taxonomy and tag suggestions in the page editor come from the language being edited, so a translation is offered the tags already used in that language [getgrav/grav#4448](https://github.com/getgrav/grav/issues/4448)
    * The markdown editor pastes cells from Excel, Word, PowerPoint or LibreOffice as text instead of uploading the picture of them those apps put on the clipboard. Screenshots, files copied in Finder and a browser's Copy Image still upload [grav-premium-issues#642](https://github.com/getgrav/grav-premium-issues/issues/642)

# v2.2.26
## 12/05/2026

1. [](#new)
    * New settings under Notifications from getgrav.org turn off the dashboard banner, dashboard notices and news notices for the whole site, like classic admin's `notifications` switches. With all three off the site no longer asks getgrav.org for them. Needs API 1.1.33. Thanks @slalabs [#234](https://github.com/getgrav/grav-plugin-admin2/issues/234)
2. [](#improved)
    * The page editor warns when a page's Published setting stops its Published Date or Unpublished Date from working, for example a draft with a publish date that would never go live, and a Publish by date button clears the setting so the dates take over. Thanks @slalabs [#233](https://github.com/getgrav/grav-plugin-admin2/issues/233)

# v2.2.25
## 12/03/2026

1. [](#bugfix)
    * The dashboard's check for downloadable private files now works when Grav sees a different address than the browser, such as http behind a proxy that handles https (Caddy with Anubis, a load balancer). The check runs on the address the admin is open on, so a bot-check proxy's cookie goes along with it [getgrav/grav#4433](https://github.com/getgrav/grav/issues/4433)

# v2.2.24
## 12/01/2026

1. [](#bugfix)
    * Relative times ("5m ago", "2d ago") on the dashboard, the Pages list and tree, Backups and the scheduler's last run, the taxonomy fields' "Add tag..." placeholder, and a few labels in Backups, Logs and new Flex Objects follow the admin language instead of always showing English [#228](https://github.com/getgrav/grav-plugin-admin2/issues/228)
    * Searching in the markdown editor with Ctrl+F scrolls down to a match further in the page, and a match found higher up is no longer hidden behind the toolbar. The cursor stays on screen when moving with the arrow keys too [#231](https://github.com/getgrav/grav-plugin-admin2/issues/231)
    * The dashboard's check for downloadable private files works behind bot-check proxies such as Anubis or a Cloudflare challenge, and when it can't tell whether the files are blocked it says so instead of showing nothing [getgrav/grav#4433](https://github.com/getgrav/grav/issues/4433)

# v2.2.23
## 11/30/2026

1. [](#bugfix)
    * More of Admin2 follows the admin language instead of always showing English: the page editor's side panel, page info, Expert mode tabs and page navigator, the markdown toolbar, the code editors' fold markers and search panel, the Media manager's counts, dialogs and messages, the Add buttons and the notification area's screen reader labels [#228](https://github.com/getgrav/grav-plugin-admin2/issues/228)
    * The Finnish Translation Strings import notice shows its sentence instead of the raw message code

# v2.2.22
## 11/28/2026

1. [](#new)
    * Site Defaults in Settings has a Reset to Admin2 defaults button that puts every site default back to how Admin2 ships. Branding and each user's own preferences are kept
2. [](#improved)
    * Reset to site defaults for your own preferences sits at the top of Settings, so it no longer hides at the bottom of the page
3. [](#bugfix)
    * Reset to site defaults sticks: your colour mode, accent and dark shade were written straight back as personal preferences, and the reset only showed after a reload
    * The accent colour stays readable for every hue: link and accent text get their own colour, made just light or dark enough to reach WCAG AA contrast on the background it sits on, while buttons keep the chosen colour with white labels (bright greens, yellows and oranges in dark mode get near-black labels instead). The default Grav purple no longer fails in dark mode [#229](https://github.com/getgrav/grav-plugin-admin2/issues/229)

# v2.2.21
## 11/27/2026

1. [](#bugfix)
    * Add Page is offered to accounts without site-wide page write access when a page-level create grant lets them add pages under some page. The parent picker only lets them choose those pages, and the site root stays reserved for site-wide write access [#226](https://github.com/getgrav/grav-plugin-admin2/issues/226)
    * The Flex Objects list's row edit button, pagination, record counts, empty message and delete confirmation, and the object editor's Save, Undo and Create buttons, are translated instead of always showing English [#228](https://github.com/getgrav/grav-plugin-admin2/issues/228)

# v2.2.20
## 11/24/2026

1. [](#bugfix)
    * The permission editor shows and keeps a rule that overrides the one above it, such as a denied backup under allowed system access, so saving a group or account no longer drops it

# v2.2.19
## 11/24/2026

1. [](#new)
    * Plugins can add actions to the page editor's Translations panel through `window.__GRAV_TRANSLATION_ACTIONS.register()`, and read or edit the open page through `window.__GRAV_PAGE_EDITOR` (`getData()` and `applyChanges()`). Changes made that way behave like typing in the form: they show as unsaved, go on the undo stack and follow the auto-save setting. AI Translate uses both for whole-page translation
    * Saving a page as a new language now fires a `grav:page:translation-created` window event, so plugins can offer to do something with the new page
    * Dashboard top-banner notices can carry buttons that open an admin page or save a setting in one click, so the trusted-host warning can now set Site Host to the address you're using
2. [](#bugfix)
    * Content inserted or replaced by a plugin (an AI chat widget, say) now always goes into the page's main content editor, not into the first Editor Pro field on the page when the page has more than one
    * Page picker fields now follow `start_route`, `show_all`, `show_fullpath` and `limit_levels` like classic admin, so a picker limited to one part of the site (such as Module Reuse's "Start in" setting) lists only those pages [grav#4425](https://github.com/getgrav/grav/issues/4425)
    * Page picker fields support `multiple: true` (the chosen pages show as removable chips and the picker stays open to pick several) and `options` (extra choices listed above the pages), as classic admin did, and show saved pages by title as soon as the page opens rather than by route

# v2.2.18
## 11/23/2026

1. [](#new)
    * A plugin's markdown editor button that opens a modal now tells the modal what text was selected (and the content language) through an `editorContext` property, puts the result in place of that selection even though the modal took focus, and lets the modal choose what is selected afterwards with `select: { from, to }`
2. [](#bugfix)
    * A list field's `controls: top` or `controls: both` puts the add, expand and collapse buttons above the items as well as (or instead of) below them, and `placement` decides whether a new item goes first or last, as in the classic admin [#225](https://github.com/getgrav/grav-plugin-admin2/issues/225)

# v2.2.17
## 11/22/2026

1. [](#bugfix)
    * Clicking a toggleable field's label turns the field's override on or off again, as it did in the classic admin, instead of only the small checkbox. The help icon still just opens its tooltip [#224](https://github.com/getgrav/grav-plugin-admin2/issues/224)
    * Saving settings, clearing the cache and other changes failed on hosts that refuse PATCH and DELETE requests with their own 403 page, as some OVH shared hosting does, while plugin updates worked. Admin2 now resends such a request in a form those hosts accept and keeps using it for the rest of the session [#219](https://github.com/getgrav/grav-plugin-admin2/issues/219)

# v2.2.16
## 11/20/2026

1. [](#improved)
    * Images that have `@2x`/`@3x` retina versions show a small `@2x @3x` badge in the Media manager (grid and list) and in a page's media, and the file details list them. The Media manager now shows such a set as one image, like page media, and deleting it deletes its retina files. Needs API 1.1.23 [#222](https://github.com/getgrav/grav-plugin-admin2/issues/222)
1. [](#bugfix)
    * Typing the year into a date and time field that already held a date changed the day: half-way through the year the field saved something like `20-06-26`, which read back as day 20. The year is now stored with four digits and read back exactly, and a date saved without a time no longer shows as the day before for anyone west of UTC [#221](https://github.com/getgrav/grav-plugin-admin2/issues/221)
    * Deleting a page media file, or saving its alt and title, reloaded the whole page editor and jumped back to the top, and with unsaved edits it warned that the page had changed elsewhere. The editor now stays where it is, so several files can be deleted in a row [#220](https://github.com/getgrav/grav-plugin-admin2/issues/220)
    * Saving a plugin's or theme's settings when a firewall in front of the site (such as OVH's or Cloudflare's) blocked the request only said "Failed to save configuration." It now gives the same explanation as the system configuration page, or the API's own reason when there is one. A message could also show a raw `{status}` placeholder for languages set with an underscore code such as `pt_BR` [#219](https://github.com/getgrav/grav-plugin-admin2/issues/219)
    * A page media upload stopped by a firewall in front of the site, such as a Cloudflare challenge or mod_security, said "You can't change the media of this page", which sent people looking at their permissions. Only the API's own refusal says that now. A firewall or web server page gets an explanation that something in front of Grav, such as Cloudflare or another WAF, or a security filter on the web server, blocked the request, in the page media panel and when deleting a page's media, and the Media manager and file fields show it in place of a generic network error

# v2.2.15
## 11/18/2026

1. [](#improved)
    * A plugin's settings screen has an Open button in its header for plugins that also have their own admin page, such as Open Cloudflare or Open Git Sync. Needs API 1.1.21
    * The dashboard's System Health widget shows the cache driver Grav is actually using, such as `apcu (auto)`, and warns in amber when the configured driver (Redis, Memcached, APCu) is unavailable and Grav fell back to the file cache. Needs API 1.1.21; with an older API it shows the setting as before [#217](https://github.com/getgrav/grav-plugin-admin2/issues/217)
1. [](#bugfix)
    * An `array` field without `value_only` showed no entries when its saved value was a plain YAML list, and adding an entry then replaced the hidden ones. Lists now show as rows keyed 0, 1, 2 like the classic admin, and a `value_only` field also reads a saved value with gaps in its keys [#218](https://github.com/getgrav/grav-plugin-admin2/issues/218)

# v2.2.14
## 11/16/2026

1. [](#new)
    * Media metadata fields of the new `pages` type get a page picker: search the whole site, pick pages, and their routes are saved with the file, so a download in one folder can be tied to the pages that use it. Set one up under Plugins → API → Editable metadata fields (needs API 1.1.19) [api#80](https://github.com/getgrav/grav-plugin-api/issues/80)
1. [](#improved)
    * Updated to Svelte 5.57, SvelteKit 2.70 and Vite 8, picking up four months of framework fixes, along with a smaller download
    * The admin loads faster: the code and styles it needs before the first screen are about a fifth smaller, the sidebar and menus fill in sooner, and on a slower connection the dashboard is ready about 15% sooner
    * The dashboard loads with two requests to the server instead of about a dozen, so it opens faster on busy hosts and a few quick reloads no longer run into the API's rate limit. Needs API 1.1.19; with an older API the dashboard loads as before
1. [](#bugfix)
    * On hosts with PHP's `proc_open` disabled, the Scheduler's Run buttons work for jobs that call PHP, such as backups, and only command jobs stay disabled, with a note saying why (needs API 1.1.19 and Grav 2.2.30) [grav#4397](https://github.com/getgrav/grav/issues/4397)
    * Updated DOMPurify and js-yaml to pick up their latest security fixes
    * Typing in the filter of a page picker (a blueprint `pages` field such as Parent, and Parent Page on the Add Page screen) searches the whole site, so pages inside folders can be found. It used to find only top-level pages [grav-admin-next#50](https://github.com/getgrav/grav-admin-next/issues/50)

# v2.2.13
## 11/10/2026

1. [](#new)
    * Labels for Grav 2.2.29's log rotation settings (Configuration → System → Error handler)
    * Labels for Grav 2.2.29's "Unpublish child pages too" page option and its site default (Configuration → System → Content)
    * Labels for the Page IDs option and the GFM and table Markdown options in Configuration → System, which Grav 2.2.29 now gives translation keys
    * Pages hidden by a parent show as "Hidden" with their own icon in the tree, list and column views, with the parent named in the tooltip and in the column view's preview. A parent hides them when it is unpublished and set to "Unpublish child pages too" (Grav 2.2.29). Opening such a page shows a notice naming the parent, with a link to it, and Page Info reads "Hidden" instead of a green "Yes". A page that is a draft, scheduled or expired on its own keeps that status, with "and hidden by" the parent in its tooltip
1. [](#improved)
    * The dashboard's announcement banner shuffles its slides each time the dashboard loads, so a different promo leads each visit
1. [](#bugfix)
    * A backup job's Enabled/Disabled switch under Tools → Scheduler is the same setting as Scheduled Backup on its backup profile, and keeps showing the new state after saving [grav#4397](https://github.com/getgrav/grav/issues/4397)
    * A page whose folder is named `languages`, `media`, `compare` or `neighbors` opens, saves and deletes in the page editor again instead of loading forever (needs API 1.1.18) [#213](https://github.com/getgrav/grav-plugin-admin2/issues/213)
    * A row removed from a key/value list in the page editor, such as Page Groups on the Security tab, stays removed after saving instead of coming back [grav-plugin-api#79](https://github.com/getgrav/grav-plugin-api/pull/79)
    * Scheduler jobs can be switched on and off again under Tools → Scheduler. The Enabled/Disabled control in each job's row was only a label, so a job disabled in `user/config/scheduler.yaml` could not be turned back on from the admin
    * The External URL field on a page's Advanced tab shows its help text, and the Debugger Token field (Configuration → System → Debugger) has a proper label and help text instead of a label made up from its key
    * Arabic, Hebrew and Japanese show the current translations of the admin's shared labels. An old copy of about 670 strings was left in those three language files and took priority over the current ones

# v2.2.12
## 11/07/2026

1. [](#new)
    * A user's page and the Users panel now have a "Sign out everywhere" button (with Login 3.13.0) [admin-next#49](https://github.com/getgrav/grav-admin-next/pull/49)
1. [](#improved)
    * When a plugin refuses a settings save, the reason now shows next to the field it's about [admin-next#49](https://github.com/getgrav/grav-admin-next/pull/49)

# v2.2.11
## 11/06/2026

1. [](#new)
    * The dashboard has a slim announcement banner under the stats row that slides through a few promos from getgrav.org, pausing while you hover it. Closing it hides it for a few days
1. [](#improved)
    * The dashboard's Notifications widget is a plain list of news again, now that the promos have moved to the banner
1. [](#bugfix)
    * Copying or inserting a link to a media file with `#`, `?` or `%` in its name now writes those characters percent-encoded, so the link points at the file (needs Grav 2.2.27) [admin-next#48](https://github.com/getgrav/grav-admin-next/issues/48)

# v2.2.10
## 11/05/2026

1. [](#new)
    * New **Strict Content Security Policy** setting (off by default) sends a strict `Content-Security-Policy` header with the admin and puts a fresh nonce on every script, with **Extra Policy Sources** for anything else your site needs. Plugin pages, fields, widgets, panels, modals and reports now load as same-origin modules instead of `blob:` URLs, so they keep working under it. Needs API 1.1.14 [#212](https://github.com/getgrav/grav-plugin-admin2/issues/212)

# v2.2.9
## 11/04/2026

1. [](#improved)
    * The permissions editor on a user, a new user and an invitation locks the **Allowed** toggle on any permission you can't grant because your own account doesn't have it, with a short note saying why. A permission the user already has stays switchable, and **Denied** and **Not set** always work. Super admins see no change. Needs API 1.1.12; with an older API every toggle stays open
1. [](#bugfix)
    * A user manager who isn't a super admin can save a user again. The save sent the user's groups, which only a super admin may change, so the API refused the whole thing

# v2.2.8
## 11/03/2026

1. [](#new)
    * The login screen and the sign-in-again dialog show only the single sign-on buttons when the site turns off **Show Password Form** in the API plugin (API 1.1.11 or later). With an older API, or while no sign-in provider is offered, the password form shows as before. A refused single sign-on now shows its error on the login screen [admin-next#46](https://github.com/getgrav/grav-admin-next/pull/46)
    * The dashboard's Updates widget shows a homepage link and a **What's new** button for each package with an update. It opens only the changelog entries newer than the installed version, which also works for Grav itself. Package links from GPM data only open when they're real http(s) links. Thanks @patschi [admin-next#47](https://github.com/getgrav/grav-admin-next/pull/47)
    * The dashboard's Page Views chart has a time frame picker: 7, 14, 30 or 90 days, or 12 months, remembered per browser. It shows the total for the time frame with the change against the period before it, plus today's views, and labels the date axis. Today (or this month) is drawn dashed, since it's still filling up. The old This Week and This Month figures are gone; they counted different things, so the week could read higher than the month. Needs API 1.1.11; with an older API the chart stays at 14 days
1. [](#improved)
    * The update UI reads better: changelogs show each version and its date on one line, with labelled New, Improved and Bugfix badges and a Security tag on security fixes; the Updates widget lines up versions and icon buttons; and the Plugins and Themes screens use one update badge and a **What's new** link everywhere. The update confirm dialogs and **Update All** are translated

# v2.2.7
## 11/03/2026

1. [](#new)
    * Pages a user can view but not edit, because of the page's own permissions, now open read-only: every field is disabled, there's no Save button, no autosave and no "unsaved changes" prompt, Cmd/Ctrl+S does nothing, and a notice at the top says "You can view this page but not edit it." Content shows in the plain markdown viewer, Expert mode is read-only too, and the page's media can be opened and its links copied but not uploaded, deleted, reordered or described. A file field shows no upload area on such a page. If the user has the right to change media and the page has no rules of its own, the media panel keeps working there even though the fields are read-only. Delete, copy and the other page actions still follow their own permissions. A media change the API refuses now says "You can't change the media of this page" instead of a generic error [#209](https://github.com/getgrav/grav-plugin-admin2/issues/209)
    * The Pages tree, list and columns no longer show pages a user can't read. A folder they can't open is still shown, greyed out with a lock, when one of their pages is inside it, so they can expand down to it; it has no link to the editor and no row actions, and its tooltip says why. (With **Only List Editable Pages** on, a folder the user can read but not edit that leads to pages they can edit is a normal row and opens read-only.) In page pickers and the new-page parent picker such a folder opens but can't be chosen, and the page navigator skips it [#209](https://github.com/getgrav/grav-plugin-admin2/issues/209)
    * New **Only List Editable Pages** setting (`pages.only_editable`, off by default): the Pages screen, page search and the dashboard's recent pages list only the pages each user can edit, plus the folders that lead to them, so an editor who looks after a few pages of a large site gets a short list. It's a listing convenience, not access control [#209](https://github.com/getgrav/grav-plugin-admin2/issues/209)
    * Needs API 1.1.10, which leaves unreadable pages out of page lists, marks the folders kept to reach readable pages, and adds the `editable` list filter. With an older API, pages still open read-only when the API says the user can't update them, but the lists show every page as before
    * Passkeys, with Login 3.12 and API 1.1.10 on a site that has `plugins.login.passkeys.enabled` on. The login screen has **Sign in with a passkey** and offers passkeys in the username field's autofill; a passkey counts as both steps, so no authenticator code follows. At the 2FA step an account with a passkey can use it instead of typing the code
    * A **Passkeys** card on the user page: add, rename and remove your own passkeys (adding or removing asks for your current password), and remove someone else's when their device is lost, if you can edit users
1. [](#bugfix)
    * The Groups screen now has page controls for sites with more than 20 groups, and its search finds groups on every page, not just the first one. The group filter on the Users list, the group choices when inviting someone, and the inherited permissions shown when editing a user now include every group too [#45](https://github.com/getgrav/grav-admin-next/issues/45)

# v2.2.6
## 11/01/2026

1. [](#improved)
    * Needs Grav 2.2.18 and API 1.1.9. When a page's Twig is blocked inside a theme or plugin template it includes, **Tools → Reports → Twig in Content** names the template and offers **Trust this partial**, which adds it to `security.twig_sandbox.trusted_partials` in one click, instead of allowing what the template uses (such as `raw`) for all page content. The report links to the Learn guide on fixing Twig in content, and its hints no longer suggest turning the sandbox off
1. [](#bugfix)
    * Coming back to the admin after more than 30 seconds away no longer looks like a page reload on the Plugins and Groups screens: their lists stay on screen while they refresh, instead of being swapped for a full-page spinner and scrolled back to the top [#206](https://github.com/getgrav/grav-plugin-admin2/issues/206)
    * Names marked with backticks in field help and descriptions, such as `base_url` in the Absolute URLs help, show as code instead of showing the backticks, and help that names a template like `<template>.<extension>.twig` shows the whole sentence again [#207](https://github.com/getgrav/grav-plugin-admin2/issues/207)

# v2.2.5
## 10/30/2026

1. [](#improved)
    * Needs API 1.1.5, which checks the current password the account screen asks for when you change your own email address, and lets every admin user list environments so the switcher shows the right one
    * The environment switcher in the top bar only shows when the site has an environment, one is selected, or you can write config and so create one, instead of an "Env: Default" badge for everyone [admin-next#44](https://github.com/getgrav/grav-admin-next/pull/44)
2. [](#bugfix)
    * Signing in no longer starts on a made-up `localhost` environment, which stuck in the top bar for users who can't list environments
    * The Pages tree, list and columns show a page's menu label again, as classic admin did, with its title in a tooltip when the two differ [#205](https://github.com/getgrav/grav-plugin-admin2/issues/205)

# v2.2.4
## 10/29/2026

1. [](#improved)
    * [security] Changing your own email address on your account screen asks for your current password first, in a small "Confirm it's you" dialog, so someone using a signed-in browser can't move the account to an address they control. A wrong password is answered in the dialog, Cancel saves nothing and keeps the new address typed, and with auto-save on the dialog opens when you leave the email field. Accounts with no password, and admins changing someone else's address, aren't asked. Needs API 1.1.4
2. [](#bugfix)
    * With collaboration on, switching to Expert mode while someone else edits the same page in Editor Pro (or back again while they're in Expert mode) now makes your content editor read-only until you switch back, instead of letting the two editors silently overwrite each other's text [getgrav/grav-admin-next#43](https://github.com/getgrav/grav-admin-next/issues/43)
    * With collaboration on, a change made to a page's file outside the admin (a git pull, a text editor, another API client) now shows in the editor instead of the older text from the editing session, which the next save used to write back over it. When the session also has unsaved changes, those are kept and a warning says that saving replaces the file's version [getgrav/grav-admin-next#43](https://github.com/getgrav/grav-admin-next/issues/43)
    * On a site installed in a subfolder, media files no longer show broken previews or wrong Open and copy links (the subfolder was added twice) in the media panels, the page media list, media and file pickers, and the full-size images Editor Pro shows [#203](https://github.com/getgrav/grav-plugin-admin2/issues/203)

# v2.2.3
## 10/29/2026

1. [](#new)
    * **Undo a delete**: when a plugin keeps deleted pages (Revisions Pro's trash), the toast after deleting a page or one of its translations, from the editor or the Pages list, has an Undo button. From the editor it opens the page again in the language that was deleted; from the list the list refreshes. Needs API 1.1.3
    * A plugin sidebar item can sit in the sidebar's bottom group, above Settings (`placement: footer`), for site-wide tools like a trash, so it isn't mixed in with the plugins' own screens
    * Page media files can be selected and their details edited together, the same way as in Media. Needs API 1.1.3 [getgrav/grav-admin-next#42](https://github.com/getgrav/grav-admin-next/pull/42)
2. [](#improved)
    * With a custom logo set, the sign-in screen no longer prints the admin title as a heading under it, since the logo already names the site. The title is still read out by screen readers and still names the browser tab
    * Deleting a page on a multi-language site says which language goes and that the others are kept ("Delete the German translation of “Rechenoptionen”? The other 6 languages are kept."), and warns when it is the page's only language that the whole folder goes, with its media and child pages. When a plugin keeps deleted pages, the dialog says the page can be restored from Trash instead of "This cannot be undone."
3. [](#bugfix)
    * A plugin page drawn by its own component (Crosspost, Forms Pro, KahunaCart's settings) now asks before you leave with unsaved changes through the sidebar or another admin link, the same as a blueprint page. Admin2 already got the page's `dirty` state for the Save button but never checked it before leaving
    * Saving a form now checks the required fields inside list rows, so a scheduler job added with Add item and saved untouched is stopped with a message naming the row and the missing field instead of being stored with no command [getgrav/grav-plugin-scheduler-webhook#10](https://github.com/getgrav/grav-plugin-scheduler-webhook/issues/10)
    * With collaboration on, Editor Pro no longer shows old content after the page was edited in Expert mode, and no longer saves that old content over the Expert edit [getgrav/grav-admin-next#43](https://github.com/getgrav/grav-admin-next/issues/43)
    * A file field's image preview, such as a theme logo, works again when Grav is installed in a subfolder [#203](https://github.com/getgrav/grav-plugin-admin2/issues/203)

# v2.2.2
## 10/26/2026

1. [](#improved)
    * On phones the top bar moves plugin buttons, quick links, View site, Clear cache and the dark mode toggle into a single ⋯ menu, so every action stays within reach and the bar no longer runs off the screen
2. [](#bugfix)
    * The Media toolbar wraps on phones, so the Folder and Upload buttons are no longer pushed off the screen [#202](https://github.com/getgrav/grav-plugin-admin2/issues/202)

# v2.2.1
## 10/25/2026

1. [](#improved)
    * A `selectize` field with `selectize: create: false` only takes the options it lists, as it did in classic admin. Typing filters the list, Enter picks the best match, and text that isn't an option is dropped rather than saved, so a field like a currency list can't hold a typo
2. [](#bugfix)
    * The arrow beside a plugin's sidebar item folds its shortcuts away again, and the sidebar now remembers that for your account rather than just this browser. Needs API 1.1.1

# v2.2.0
## 10/23/2026

1. [](#new)
    * **Arrange your sidebar**: the pencil at the bottom of the sidebar lets you drag items into the order you want (or move them with the arrow keys), hide the ones you don't use and move the divider. Put KahunaCart right under Dashboard, for example, so it's at the top on a phone. A super admin can save the arrangement for everyone, and anyone can still arrange their own or go back to the site's. Needs API 1.1.0
    * **Sidebar shortcuts**: a plugin can offer its own screens as shortcuts under its sidebar item (KahunaCart's Orders or Licenses, for example). Star the ones you want when arranging the sidebar, or from the plugin's own page when it offers stars; until you do, the plugin's picks show. A plugin page stars them through `window.__GRAV_SIDEBAR` and hears about changes from the `grav:sidebar:shortcuts` event. Needs API 1.1.0
    * **Password card on a user's page**: changing your own password asks for the current one and the new one twice, and keeps you signed in while every other browser and app signed in to your account is signed out. Needs API 1.1.0
2. [](#improved)
    * An admin who manages users sets someone else's password from the same card with just the new one twice, and an account with no password yet (one made by a sign-in service) sets its first without a current one
    * [security] Your own 2-Factor Authentication card has a Regenerate button that asks for your current code before it makes a new secret. Needs API 1.1.0

# v2.1.40
## 10/22/2026

1. [](#new)
    * **Modules in a modular page's editor**: a modular page now lists its modules above its own form, each with its name, its type, a publish toggle and a link to its editor. Drag a module to reorder it (or focus its handle and press Alt+Up or Alt+Down), the same reordering the Tree and Columns views do. **Add module** opens the new-module form with the page already set as the parent
    * **Icon sets for the icon picker**: a blueprint's `iconpicker` field can list a theme's or plugin's own icons instead of Font Awesome with `icons: <set>`, and saves the icon's name. The theme registers the set on the API's `onApiIconSets` event. Needs API 1.0.57
2. [](#improved)
    * The module type list in Add Module, and a module's Page Template select, show each type's blueprint title instead of its file name. Needs API 1.0.57
    * A `pagemedia` field's `label` now heads its media box (a module's "Pictures", say) instead of always "Page Media"
3. [](#bugfix)
    * Add Module no longer offers the site root as the parent, where a module would never show: the form starts with no parent and says a module goes inside a modular page. API 1.0.57 also refuses one there
    * A page that uses the `modular` template got the module templates in its own Page Template select when the list had to be fetched separately
    * A page whose `content.items` is a list (`['@self.modular']`, or a list of selector maps) now counts as a modular page, so its modules panel shows
    * The modules panel says so, with a Retry button, when the modules could not be loaded, instead of looking like a page with no modules, and keeps the rows it already had when a refresh fails
    * The icon picker selects on click instead of on mouse press, so Enter or Space on a focused icon picks it (a theme's own set, Font Awesome and the family tabs)

# v2.1.39
## 10/22/2026

1. [](#improved)
    * Live collaborative editing works with Mercure 1.x hubs as well as 0.x, and the hub token now travels in a request header instead of the web address. Thanks @Gleydar [getgrav/grav-plugin-sync-mercure#2](https://github.com/getgrav/grav-plugin-sync-mercure/issues/2)
1. [](#bugfix)
    * In the Tree view a folder now opens straight away with a loading indicator, offers Retry if its pages fail to load, and stays closed if you close it before they arrive [#200](https://github.com/getgrav/grav-plugin-admin2/issues/200)

# v2.1.38
## 10/22/2026

1. [](#new)
    * Media metadata fields set up as a number, date or yes/no toggle now get a number box, a date picker or a checkbox, and required fields are marked and checked before saving. Needs API 1.0.55. Thanks @phmg701 [getgrav/grav-admin-next#41](https://github.com/getgrav/grav-admin-next/pull/41)
2. [](#bugfix)
    * Applying metadata to several media files at once no longer shows an error after the files were saved, and Reset works again afterwards
    * Plugin fields in the page editor can now refresh what they show after the page is saved: Admin2 sends a `grav:invalidate` window event with the API's invalidation tags (such as `pages:update:/<route>`). SEO Magic 7.0.19 uses it to refresh its panels [grav-premium-issues#630](https://github.com/getgrav/grav-premium-issues/issues/630)

# v2.1.37
## 10/19/2026

1. [](#improved)
    * Images pasted or dropped into a page's content editor are now uploaded to the page's media and linked, with names like `image-k3x9a2bq.png`, instead of inserting a link to a file that was never uploaded. Editor Pro 2.0.17 uses the same upload [grav-premium-issues#628](https://github.com/getgrav/grav-premium-issues/issues/628)
2. [](#bugfix)
    * A Markdown or code (YAML) field now shows its new value when a plugin updates the record and the edit screen refreshes in place, instead of keeping the old text until a page reload. Text typed while a page save is still running is kept in the editor [#198](https://github.com/getgrav/grav-plugin-admin2/issues/198)
    * Clicking the empty space below the last line of the frontmatter editor in Expert mode now places the cursor there in Firefox and Safari too [#61](https://github.com/getgrav/grav-plugin-admin2/issues/61)
    * When the web server or a security filter on it (such as mod_security) blocks a save and answers with its own error page, the message now says so instead of only "Request failed with status 418" [getgrav/grav#4362](https://github.com/getgrav/grav/issues/4362)

# v2.1.36
## 10/17/2026

1. [](#new)
    * A "Grav was coded with love by Trilby Media" credit at the bottom of the sidebar, which can be turned off under Settings → Branding. Requires API plugin 1.0.52
2. [](#improved)
    * The sidebar stays collapsed after a reload once you've collapsed it
    * The debug button sits beside the sidebar instead of over its footer

# v2.1.35
## 10/16/2026

1. [](#new)
    * Label and help text for Grav's new **Remote asset timeout** setting under Configuration → System → Assets
    * A plugin's own buttons and panels can now update the record you're editing and the form refreshes in place, with no page reload. Plugin code calls the API through the new `window.__GRAV_API` [#197](https://github.com/getgrav/grav-plugin-admin2/issues/197)
2. [](#bugfix)
    * The Folder Name field on a page's Advanced tab shows the page's folder again instead of its `slug:` override, and moving or renumbering such a page keeps its folder name. Requires API plugin 1.0.51 for moves made from the page tree [getgrav/grav-admin-next#40](https://github.com/getgrav/grav-admin-next/issues/40)
    * With live collaboration on, reopening a page after reordering it in the page tree no longer offers to save it, and saving it no longer moves it back to its old position [getgrav/grav#4361](https://github.com/getgrav/grav/issues/4361)

# v2.1.34
## 10/15/2026

1. [](#new)
    * A plugin page can now have its own address for each view, such as `/plugin/shop/orders` and `/plugin/shop/customers`, so each view can have its own sidebar entry and bookmarkable link. The plugin's page stays loaded while you move between views and is told which view is showing [#196](https://github.com/getgrav/grav-plugin-admin2/issues/196)
2. [](#bugfix)
    * Sidebar links to one plugin page that differ only by a query string, such as `?view=orders` and `?view=customers`, are now highlighted one at a time instead of all at once [#196](https://github.com/getgrav/grav-plugin-admin2/issues/196)

# v2.1.33
## 10/14/2026

1. [](#new)
    * Settings that the site's environment folder or a server variable overrides are now marked, with a note at the top of the form, so it's clear when a change saved under Default won't take effect. Saving one of them, or switching a plugin on or off when its environment says otherwise, shows a warning with a Remove override button, and the switch keeps showing what the site actually does. Requires API plugin 1.0.50 [getgrav/grav-plugin-sync-mercure#1](https://github.com/getgrav/grav-plugin-sync-mercure/issues/1)
    * A user's email change that is waiting for confirmation now shows under the email field with Resend and Cancel buttons, and saving a new address for your own account says a confirmation link was sent
2. [](#bugfix)
    * The Add Plugin dialog no longer gets stuck on a spinner when the plugin directory comes back with a plugin listed twice, and the Install button no longer installs a plugin you never saw [getgrav/grav-admin-next#38](https://github.com/getgrav/grav-admin-next/issues/38)
    * A plugin's sidebar link is no longer highlighted on another plugin's page whose name starts the same way, such as `foo` on `foo-bar` [#195](https://github.com/getgrav/grav-plugin-admin2/issues/195)
    * The scheduler webhook examples under Tools → Scheduler now use the `X-Webhook-Token` header the Scheduler Webhook plugin expects, so copied commands no longer fail with "Invalid authorization token" [getgrav/grav-plugin-scheduler-webhook#8](https://github.com/getgrav/grav-plugin-scheduler-webhook/issues/8)
    * In the Pages Columns view, the preview pane updates after you publish or unpublish a page, so the toggle works on every click instead of only the first. Thanks @fdruide [getgrav/grav-admin-next#39](https://github.com/getgrav/grav-admin-next/pull/39)

# v2.1.32
## 10/14/2026

1. [](#bugfix)
    * Requires API plugin 1.0.49, which fixes "Save as <language>" failing with `Invalid input in "Subtitle"` when a modular section's subtitle has more than one paragraph

# v2.1.31
## 10/13/2026

1. [](#improved)
    * The page editor's address now carries the content language, like `?lang=fr-fr`. A copied link, or an "Edit this page" link, opens that translation instead of whichever language is remembered in the visitor's browser, as it did in Grav 1.7. Switching language adds a history entry, so Back returns to the previous language. Thanks @fdruide [getgrav/grav-admin-next#37](https://github.com/getgrav/grav-admin-next/pull/37)

# v2.1.30
## 10/13/2026

1. [](#bugfix)
    * Creating a translation of a page that only exists in another language keeps the page's template, instead of falling back to the default template. Thanks @fdruide [#193](https://github.com/getgrav/grav-plugin-admin2/issues/193) [getgrav/grav-admin-next#35](https://github.com/getgrav/grav-admin-next/pull/35)
    * Moving pages in the Tree and Columns views now works across levels, such as moving a child page up next to its parent. Move mode has drop zones at the start and end of every folder and inside pages that have no children, and it no longer adds order numbers to pages that don't have one. Thanks @Gleydar [getgrav/grav-admin-next#36](https://github.com/getgrav/grav-admin-next/issues/36)
    * The Pages list view refreshes after a page changes, instead of staying on "Loading pages...", and Move mode is no longer offered there because a flat list can't show where a page moves
2. [](#improved)
    * A media file's details dialog shows a dropdown for metadata fields that a plugin defines as a select
    * Image watermark settings (image, position, scale and watermark all) can be edited under Configuration, Images

# v2.1.29
## 10/09/2026

1. [](#bugfix)
    * A custom field in a nested list can read and watch values in its parent row, and a field in any list can read the rest of the form, with `getValue()`. Thanks @Sogl [getgrav/grav-admin-next#29](https://github.com/getgrav/grav-admin-next/issues/29)
    * The install modal lists every plugin and theme in the GPM repository, including those past the first 500
    * A number field with `step: any`, such as a latitude, accepts decimal values instead of marking them invalid
    * Red text is readable in dark mode: field errors, error banners and delete actions use a lighter red, and Delete buttons keep their deep red fill
    * Buttons, links, tabs and menu items show a focus ring again while you move around with the keyboard (Tab or the arrow keys), and lose it at the next mouse click. Clicking never leaves a ring behind, and shortcut keys such as a screenshot hotkey don't turn the rings on
    * Confirm dialogs can be answered from the keyboard: focus moves into the dialog when it opens (Cancel for a delete, so Tab then Enter confirms), the focused button has a visible outline so you can see what Enter will do, Tab stays inside it, and focus goes back where it was when it closes
    * On a multi-language site, the columns view preview shows the page in the language you picked instead of always the default one. Thanks @fdruide [getgrav/grav-admin-next#32](https://github.com/getgrav/grav-admin-next/issues/32)
    * On a multi-language site, publishing, deleting and duplicating a page from the pages list or the editor act on the language you're viewing: Delete removes only that translation instead of every language, and Publish and Delete are hidden on a page that has no translation in that language yet. Thanks @fdruide [getgrav/grav-admin-next#33](https://github.com/getgrav/grav-admin-next/issues/33)

# v2.1.28
## 10/06/2026

1. [](#improved)
    * Updated Spanish translation, with about 140 new strings from the Translation Portal. Thanks @pmoreno-rodriguez [#187](https://github.com/getgrav/grav-plugin-admin2/issues/187)
    * The page editor now warns when a module's template isn't in the theme, since the page it belongs to shows a "template not found" error until the template exists [getgrav/grav-plugin-api#55](https://github.com/getgrav/grav-plugin-api/issues/55)
    * Custom fields from plugins and themes can read other values in the form with `getValue()`, scoped to their own row inside a list, and can be told when a value they watch changes, so a field's options can follow a sibling field. See the custom field docs for `watch` and `formChanged()`. Thanks @Sogl [getgrav/grav-admin-next#29](https://github.com/getgrav/grav-admin-next/issues/29)
2. [](#bugfix)
    * Saving a page that was changed elsewhere after you opened it, by an API client, an AI agent or another admin, now stops with "Page was modified elsewhere" instead of silently overwriting those changes. Thanks @onetrev [#189](https://github.com/getgrav/grav-plugin-admin2/issues/189)
    * A file field whose blueprint allows any file with `accept: ['*']` uploads again, and a file the field refuses now shows a message instead of doing nothing [#192](https://github.com/getgrav/grav-plugin-admin2/issues/192)
    * Clicking a checkbox's label in a section now toggles the box, and the box lines up with its label [#191](https://github.com/getgrav/grav-plugin-admin2/issues/191)
    * A collapsed list item is titled by its first field in blueprint order, instead of whichever field happened to be filled first, and a closed collapsible section's header is evenly padded. Thanks @onetrev [#190](https://github.com/getgrav/grav-plugin-admin2/issues/190)
    * In page media reorder mode, dropping an item past the last one, or in the gap between two, now moves it there [getgrav/grav-admin-next#31](https://github.com/getgrav/grav-admin-next/issues/31)
    * Previewing a page in a language other than the default now opens that translation at its own address, such as `/fr/typographie`, instead of the default language or a 404, and previewing the home page in another language works too. Thanks @fdruide [#188](https://github.com/getgrav/grav-plugin-admin2/issues/188)
    * A `selectunique` field in a plugin or theme blueprint now shows as a select that leaves out the values other rows of the list already use, instead of a plain text box [getgrav/grav-admin-next#30](https://github.com/getgrav/grav-admin-next/issues/30)
    * When the server sends back a page in another language than the one selected, the editor now explains that and keeps Save off, instead of pointing at a "Save as" button that isn't there [getgrav/grav#4338](https://github.com/getgrav/grav/discussions/4338)

# v2.1.27
## 10/01/2026

1. [](#improved)
    * Dark mode now uses dark greys instead of near-black by default, which is easier on the eyes. A new Dark shade setting under Appearance, for each user and as a site default, lets you keep the previous near-black look (Onyx) or pick Midnight, a deep blue-black.
    * A new Help text setting under Appearance, for each user and as a site default, lets you show field help in a tooltip behind a small info icon next to the label (the default) or below the label. Plugins can follow the setting with a new `<grav-help>` element, described in the admin-next docs
    * The dashboard's Page Views chart now shows the views and date for any day you point at, anywhere in the chart rather than only on its small dots, and the arrow keys step through the days.
    * The media manager's filter buttons, sort menu and column headers, root breadcrumb, search label and Delete button now follow the admin language. Thanks @pmoreno-rodriguez [getgrav/grav-admin-next#26](https://github.com/getgrav/grav-admin-next/pull/26)
    * A Changelog link beside "Update available" on plugins and themes shows what the new version changes before you update. Thanks @pmoreno-rodriguez [getgrav/grav-admin-next#27](https://github.com/getgrav/grav-admin-next/issues/27)
2. [](#bugfix)
    * Users can now generate and revoke their own API keys on their profile page, as the API already allowed [#182](https://github.com/getgrav/grav-plugin-admin2/issues/182)
    * Custom fields from plugins and themes now show the new value after a save or revert on the Configuration page, instead of keeping their old one [#184](https://github.com/getgrav/grav-plugin-admin2/issues/184)
    * The Taxonomy field in the page editor no longer stays blank on sites that use a number, such as a year, as a tag or category, which includes every site running the Archives plugin [#186](https://github.com/getgrav/grav-plugin-admin2/issues/186)
    * Editing one taxonomy type no longer rewrites the others, so a single value such as `category: blog` stays as written

# v2.1.26
## 09/29/2026

1. [](#improved)
    * On sites with many languages, page rows in the column view now show the current language and a translated count, such as 3/7, instead of one badge per language that squeezed the page title out of view.
    * The column view's page preview has a Translations section listing which languages a page is translated into and which are still missing, and clicking a language switches to it.
    * The Page Info and Translations cards in the page editor sidebar can be collapsed, and the admin remembers your choice on that device.
    * The check that sends visitors to first-run setup when a site has no accounts is now much cheaper on every frontend page. It stops as soon as it finds one account file and only asks the accounts service for a full count when there is none, which matters on sites where a plugin also keeps accounts in a database. The answer is also worked out once per request.

# v2.1.25
## 09/28/2026

1. [](#improved)
    * In tag fields such as a page's taxonomy, Tab now adds the existing tag that best matches what you typed, and existing tags are listed alphabetically.
    * Pasting a comma-separated list into a tag field adds each item as its own tag.
    * The "Update All" dialogs now show each package's installed version next to the new one. Thanks @abesnier [grav-admin-next#25](https://github.com/getgrav/grav-admin-next/pull/25)
2. [](#bugfix)
    * The admin no longer fails to load with a blank page or an error when a host briefly refuses one of its files, which some shared hosts do when many files are requested at once. It now loads about half as many files, fetches a failed one again and reloads once [#181](https://github.com/getgrav/grav-plugin-admin2/issues/181)
    * Your own account no longer shows an Enable/Disable toggle or a Status field, since disabling yourself locked you out of the admin [getgrav/grav-plugin-api#49](https://github.com/getgrav/grav-plugin-api/issues/49)
    * Adding a tag that was already on the page no longer leaves the typed text in the box, where the next word was added onto it [#180](https://github.com/getgrav/grav-plugin-admin2/issues/180)
    * Tag fields no longer act on Enter while an input method is still composing a word, and Backspace no longer removes a tag while text is showing in the box.

# v2.1.24
## 09/26/2026

1. [](#improved)
    * A plugin's settings shown on its own admin screen (`<grav-blueprint-form>`) now put the Save button at the end of the settings tab strip, instead of alone on a row between the plugin's navigation and the tabs. Forms without tabs, or with side tabs, keep the Save row above them.

# v2.1.23
## 09/24/2026

1. [](#improved)
    * The system configuration has a new toggle for fast frontmatter parsing, with help text that explains what it changes.
    * The admin now downloads much less code when it first opens, because the form fields, editors and uploader load only when a screen needs them.
    * The icon search list used by the icon picker no longer loads on every screen, only when a picker is opened.
    * Icons that plugins add to the dashboard banner and page panels now load one small group at a time instead of the whole icon set.
    * The admin's translations are now checked against the server on each visit and only downloaded again when they have changed (requires the matching API update).
    * The admin no longer waits for your preferences to load before fetching its translations, and no longer fetches them more than once after signing in.
    * Saving a page, including autosave, no longer refreshes the sidebar counts, which are now only refreshed when something is added, removed, moved or copied.
    * Saving a page no longer makes the page tree and page lists reload twice.
    * Page searches now show the first 100 matches with a **Show more** button for the rest.
    * The Columns view's "no matches" and "empty" labels can now be translated, and the no-match message already shows in every language the admin ships with.
    * An open dashboard now checks the server for new notifications once a minute instead of reloading every widget, and refreshes the other widgets only when something they show has changed or when you press Refresh.
    * The dashboard, the sidebar counts and the pages list now share one request for site statistics instead of each asking for them.
    * The storage exposure check now runs once per browser session, or when you press Refresh on the dashboard, so it no longer fills the browser console with blocked requests on every visit.
    * The admin font is now split by alphabet, so the browser downloads about 66 KB for English and other Latin-script languages instead of 1.4 MB.
    * Your preferences are now checked every two minutes instead of every 30 seconds, are applied only when they have actually changed, and open tabs in the same browser share one check.
    * A page being edited in a background tab no longer checks for other people's changes every few seconds. It keeps its place in the editing session and catches up as soon as you return.
    * Page blueprints, page types and field options are now reused for a short time instead of being downloaded again on every visit to the editor, and several fields asking for the same list at once now share one request.
    * The page tree, list, columns, search results and page pickers now load a lighter version of each page (requires the matching API update).
    * The page navigator now asks the server only for the pages next to the one being edited instead of loading the whole folder (requires the matching API update; older versions keep working as before).
    * The admin now starts with a single request for your preferences, profile, menus, plugin panels and languages instead of eight separate ones, and skips downloading its translations when the ones it already has are current (requires the matching API update; older versions keep working as before).
    * Large forms such as the page editor and system configuration now build each tab the first time you open it instead of building every tab up front.
    * The pages list now keeps only the rows near what you are looking at on screen, so scrolling through thousands of pages stays smooth.
    * Opening a page, or moving to another page in the editor, now loads its media list once instead of twice.
    * The check for a newer version of the admin now pauses while the tab is in the background.
    * A page being edited in a background tab now times its "still here" signal from the collaboration plugin's own settings.
1. [](#bugfix)
    * Searching in the Columns view now finds pages across the whole site. It only looked at the first 500 pages and could show results from before an edit.
    * Typing quickly in a page search no longer lets the results of an earlier search replace the results of the latest one.
    * The sidebar keeps the last known update counts when the server cannot tell whether updates are available, instead of dropping them.
    * Saving a form with a missing required field now switches to the tab that holds the field, so the message about it is visible.

# v2.1.22
## 09/22/2026

1. [](#bugfix)
    * The media manager now loads every file in a folder, instead of stopping at the first 200. Sorting, searching and reordering now cover the whole folder rather than just the files that happened to load. [getgrav/grav-plugin-admin2#178](https://github.com/getgrav/grav-plugin-admin2/issues/178)
    * The media picker in a form field now lists every file in a folder too, so a picture further down a large folder can be chosen. [getgrav/grav-plugin-admin2#178](https://github.com/getgrav/grav-plugin-admin2/issues/178)
    * Opening the admin with an extra slash in the address, such as `//admin`, no longer loads forever. The browser is now sent to the correct address. [getgrav/grav-plugin-admin2#177](https://github.com/getgrav/grav-plugin-admin2/issues/177)

# v2.1.21
## 09/21/2026

1. [](#new)
    * A custom logo can now be made taller in the sidebar. Choose **Custom** under **Settings → Branding → Sidebar Logo Height** and drag the slider.
1. [](#bugfix)
    * On a brand-new site, opening the admin no longer flashes the sign-in form with placeholder labels such as "Subtitle" before the account setup screen appears. The sign-in and setup screens now wait until they know which one to show and have their text loaded.
    * The environment switcher now only shows the delete button to super admins, the only accounts the API lets delete an environment.
    * File fields now tell the API which field an upload or delete belongs to, so a field that allows `.css` or `.md` files with `allow_extensions` in its blueprint works again (requires API 1.0.38).

# v2.1.20
## 09/18/2026

1. [](#new)
    * The storage warning can now be collapsed to a single line while you work, or snoozed for 24 hours. Either comes back in full if a different set of files is found.

1. [](#bugfix)
    * The dashboard's storage check now bypasses CDN caches such as Cloudflare. It could keep reporting exposed files after the server was fixed, because the CDN was still answering with a copy cached before the change.
    * The storage warning now explains the likely cause from which files could be downloaded: server rules from before `tmp/` was blocked, a static-file layer such as nginx serving some file types ahead of Grav's rules, or rules not applied at all. It also reminds you to purge a CDN's cache after fixing, and checks `.json` files too with API 1.0.37.

# v2.1.19
## 09/18/2026

1. [](#bugfix)
    * The dashboard now reports exposed file types in data, backup and temporary directories, using the expanded API exposure probe. HTTP errors and unrelated response pages are treated as inconclusive instead of evidence that access is blocked. Requires API 1.0.36 for the additional probes. [getgrav/grav#4316](https://github.com/getgrav/grav/issues/4316)
    * **The dashboard's Refresh button now re-runs that check.** It only ran when the dashboard was first opened, so after fixing your server's access rules the warning stayed on screen until a full page reload — which reads as the fix not having worked. Refresh now re-checks; the background refresh that runs every minute deliberately does not, so the site isn't probed on a timer.
    * A page's template name no longer wraps onto two or three lines in the page list and tree views. The column it sits in was fixed at a width narrower than most template names, so anything longer than about twelve characters broke across lines and could run under the status marker beside it, while the space it needed sat empty next to the title. The column is now wide enough for a normal template name, and an unusually long one is shortened with an ellipsis rather than wrapped.
    * Admin2 now loads its scripts and styles from wherever Grav finds the plugin, so it works when the user folder or plugins live outside the default `user/plugins` location, such as in multisite setups.
    * Clicking the Replace field and the buttons in the editor's Find/Replace panel works again. The editor was taking every click back, so the Replace field couldn't be selected and the buttons searched from the wrong place. [getgrav/grav-admin-next#24](https://github.com/getgrav/grav-admin-next/issues/24)

# v2.1.18
## 09/15/2026

1. [](#new)
    * The metadata dialog in a page's Media panel now shows the same file details as the Media manager's side panel: a preview, the path, type, size, dimensions and last-modified date, and copyable rows for the file's URL and markdown snippet. The details sit beside the metadata fields where the screen is wide enough, and stack on a narrow one. It also opens for accounts without media write access, which can read the details but not change them.

1. [](#improved)
    * **Oversized images are shrunk before they are uploaded again.** The old admin has always been able to cap uploaded images to a maximum size and refuse ones outside a resolution range, set under Configuration, and those settings were being ignored here. They now work the same way on every upload in the new admin: page media, the Media manager and file fields in a form [getgrav/grav-plugin-api#41](https://github.com/getgrav/grav-plugin-api/issues/41)
    * **The Pages screen opens in Columns by default.** That was the default in Grav 1.7 and it suits how most sites are organised better than the tree does. Anyone who has already chosen a view keeps it.
    * Thumbnails in a page's Media panel no longer grow with the panel. The grid was three columns wide whatever the space, so a few files on a wide screen became huge tiles; it now adds columns instead, and a tile stops at 176px.
    * The page list now tells apart four publication states instead of two: published, draft, scheduled and expired. Each has its own icon as well as its own colour, so they stay readable in greyscale and for colourblind readers, and hovering a scheduled or expired page names the date it is waiting on. Requires the API plugin 1.0.35 or later; against an older API the list reads published and draft as before. [getgrav/grav-plugin-admin#2523](https://github.com/getgrav/grav-plugin-admin/issues/2523)
    * The tree, list and column views of the page list now share one status marker, so all three read the same and the labels are translatable.

1. [](#bugfix)
    * Adding a page under a parent that declares a `child_type` now preselects that template, the way the old admin did. A blog built on Quark, whose `blog` template asks for `item` children, created plain default pages instead. The template is only preselected, not locked, so a different one can still be chosen, and a `?template=` link still wins. Thanks to @onetrev [getgrav/grav-plugin-admin2#175](https://github.com/getgrav/grav-plugin-admin2/issues/175)

# v2.1.17
## 09/14/2026

1. [](#new)
    * **Two promo banners can share a row on the dashboard.** A `promo` notification in the getgrav.org feed may now carry a `layout`: consecutive `half` promos sit side by side with a gap, and consecutive `joined` promos form one banner divided by a hairline, which is how Grav Premium and KahunaCart share the Notifications widget. Both stack back to one column when the widget is narrow. The widget also reads a second feed location, `dashboard-row`, after `dashboard`, so the second half of a banner can be published without older admins, which read `dashboard` alone, stacking two banners. A promo can also ask for its logo to be drawn taller than the 28px default with `image_height`, 20 to 48 pixels, so a tall mark sits level with a wide one. A promo without a layout is a banner of its own as before

1. [](#bugfix)
    * The Info and Plugins pages no longer go blank on a site that has a plugin or theme whose `blueprints.yaml` gives its version as a plain number, such as `version: 1.0`.

# v2.1.16
## 09/13/2026

1. [](#bugfix)
    * A `selectize` field that lists its own predefined values suggests them again when you click into it. Blueprints that declare those values the way the documentation shows, under `selectize.options`, were left with an empty tag box and nothing to pick. Thanks to @Salvatos [trilbymedia/grav-plugin-flex-objects#243](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/243)
    * Flex list columns holding several values now read as text, such as `EN: Hello, FR: Bonjour`, instead of showing `[object Object]`. Long values are shortened, with the whole value on the cell's tooltip. Thanks to @Salvatos [trilbymedia/grav-plugin-flex-objects#241](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/241)

# v2.1.15
## 09/12/2026

1. [](#bugfix)
    * The session-expired prompt no longer interrupts a session that is still valid. Returning to an admin tab left open in the background, or working with several admin tabs at once, could ask for a password that reloading the page proved was never needed

# v2.1.14
## 09/11/2026

1. [](#improved)
    * When the checks that run before a Grav upgrade stop it, the dashboard now lists the reasons and the plugins and themes involved, with an option to upgrade anyway, instead of a bare "Grav upgrade failed" [getgrav/grav#4299](https://github.com/getgrav/grav/issues/4299)

# v2.1.13
## 09/11/2026

1. [](#bugfix)
    * On a new site with no accounts yet, coming back to the admin before creating the first one shows the account setup screen again, instead of a sign-in form nobody can use. It only affected sites installed at the root of their domain

# v2.1.12
## 09/10/2026

1. [](#new)
    * Labels for the new **Flex Render Hints** debugger setting that arrives with Grav 2.1.0

1. [](#bugfix)
    * The Install Plugin and Install Theme pickers show what went wrong, with a Retry button, when the server's reply can't be read, instead of spinning forever. The browser console logs the start and end of the reply, so stray output from PHP is easy to find. Thanks to @sandymac [#173](https://github.com/getgrav/grav-plugin-admin2/issues/173)
    * Configuration pages say a request failed, with a Retry button, instead of claiming there is no configuration to show
    * A user group without a display name shows up under its own name in a user's Groups field, instead of as a blank entry that can't be picked. Thanks to @Keyskeeper [#172](https://github.com/getgrav/grav-plugin-admin2/issues/172)
    * A lost connection is reported as a network error again, instead of as an error nothing could read
    * The Clear button in the Twig-in-Content report only shows for accounts that can change system settings, the permission API plugin 1.0.30 now asks for [getgrav/grav-plugin-api#35](https://github.com/getgrav/grav-plugin-api/issues/35)
    * Saving a page field that sits inside a list in the page's frontmatter, such as `header.paneles.0.kicker`, no longer replaces the whole list with that one entry. The other entries were deleted from the page. Thanks to @gioxxr [#174](https://github.com/getgrav/grav-plugin-admin2/issues/174)

# v2.1.11
## 09/09/2026

1. [](#improved)
    * Previewing a modular child page now shows the page it lives in, with the module in place, instead of the module's template on its own. A module is only ever a section inside its parent, so previewing one directly produced a bare, doubled fragment with no theme styling. An unpublished module shows up too, and the preview header says when the URL you are looking at is the parent rather than the page being edited. Needs API plugin 1.0.29 or later. Thanks to @onetrev [#170](https://github.com/getgrav/grav-plugin-admin2/issues/170)

# v2.1.10
## 09/08/2026

1. [](#improved)
    * **The scheduler's information banner no longer repeats the security warning printed below it.** Both said that only advanced users should configure custom jobs, so the notices panel counted the same advice twice. The English wording is trimmed; other languages keep the longer sentence until they are translated again

# v2.1.9
## 09/05/2026

1. [](#improved)
    * **The standing notices on Tools → Scheduler are behind a collapsible panel now.** There were up to nine of them stacked above the jobs list, and they say the same thing on every visit, so on a site whose cron has been working for a year they were four hundred pixels of things to scroll past. They are now one row — **Notices**, with a count — that opens when you want them and stays shut when you don't, remembered per browser. Nothing is dismissed and nothing is hidden: a notice that stops being true stops appearing, and while the panel is shut the row takes the colour of the most serious thing inside it, so a red count still says something needs doing

# v2.1.8
## 09/05/2026

1. [](#new)
    * **`<grav-blueprint-form>` takes a `tab` attribute.** The tab the form opens on, and switches to whenever the attribute changes: a tab's blueprint name with or without its `_tab` suffix, so `tab="sending"` opens `sending_tab`. It wins over the tab the form was last left on. It is for a host page that routes to a settings tab, such as an alert's "Set the From address" button that has to land on the tab with the From address rather than on whichever tab the form was left on

2. [](#bugfix)
    * **A hosted form's tabs no longer touch the page hash.** The tab strip read the hash to pick a tab and wrote it back on every click, which is right on the admin's own settings page and wrong inside a plugin page whose router owns that hash: clicking a tab replaced `#/section/newsletter/settings` with `#providers_tab`, and a reload landed on the plugin's front screen. Inside `<grav-blueprint-form>` the tabs now read only the `tab` attribute and the remembered tab, and write nothing
    * **The last white edge is gone from the dropdowns on Settings, in the dark theme on Windows and Linux.** 2.1.4 coloured the rows of an open dropdown, which fixed the white-on-white text, but left a white frame, white padding and a white scrollbar around them. Those are painted from the dropdown control itself rather than from its rows, and the flat controls on Settings and the Pages toolbars had no colour of their own to give. They have one now, and so does any dropdown added later that forgets to set one

# v2.1.7
## 09/05/2026

1. [](#new)
    * **A plugin's settings can now be drawn on another plugin's page.** A page definition that names a `settings_page` beside its `settings_route` sends `/plugins/<slug>` and the Configure button on the Plugins list to `/plugin/<settings_page><settings_route>` instead of the plugin's own page. That is how an add-on with no admin page of its own — a payment provider, a connector — is configured inside the page of the plugin it extends, rather than off on the Plugins list on its own. Needs grav-plugin-api 1.0.26. See `docs/blueprint-form-element.md` in grav-admin-next.
    * **`window.__GRAV_ENVIRONMENT` tells a plugin page or custom field which environment the picker has selected** (`default` for base config), beside `window.__GRAV_API_TOKEN`, so a plugin's own API calls can send `X-Grav-Environment` and `X-Config-Environment` and write where the admin's form would write

# v2.1.6
## 09/03/2026

1. [](#bugfix)
    * Collaborative editing now checks in less often after repeated failures instead of retrying at full speed, so an editor that hits the API's rate limit recovers on its own rather than staying stuck until you reload [getgrav/grav-admin-next#23](https://github.com/getgrav/grav-admin-next/issues/23)

# v2.1.5
## 09/03/2026

1. [](#bugfix)
    * Changing a page's template no longer leaves the editor stuck reloading until it gives up. Thanks to @Gleydar [getgrav/grav-plugin-sync#3](https://github.com/getgrav/grav-plugin-sync/issues/3)
    * When someone else saves the page you have open, you are told about it again — the notice had never been arriving
    * Added the label for Grav's new Progressive JPEGs setting under Media

# v2.1.4
## 09/02/2026

1. [](#new)
    * **Plugin and theme settings get the search box Configuration has had all along.** Type in it and every field that does not match folds away, with the match highlighted and the tabs and sections that are left empty folded away too. It sits where Configuration puts its own box, and works the same way.
    * **A plugin can now render its own settings on its own page.** `<grav-blueprint-form plugin="my-plugin">` is the admin's real settings form as a custom element, so a plugin whose admin page is a web component can put its settings on one of its own screens rather than sending people out to `/plugins/my-plugin`. It is the same blueprint, the same field types, the same required-field checks, the same save and the same per-field revert. It takes a live `filter` attribute so the page can put its own search box above it, a `hide-toolbar` attribute for a page that would rather drive `save()` from its own header button, and a `hide-fields` attribute to leave out a blueprint field that only makes sense on the admin's own settings page. It reports `blueprint-ready`, `blueprint-dirty`, `blueprint-saved` and `blueprint-error` so the page can react. A page definition that names a `settings_route` sends `/plugins/<slug>` and the Configure button on the Plugins list to that screen instead, so there is one set of settings rather than two. A disabled plugin still opens the admin's own page, which is the one with the Enable button on it. Needs grav-plugin-api 1.0.23. See `docs/blueprint-form-element.md` in grav-admin-next.
    * A field filter that matches nothing now says so instead of leaving the form blank, which read as a screen that had failed to load. Same words the Configuration page's Info tab already used.
    * The custom accent picker shows the colour it makes: a swatch, the `hsl()` value for the current colour mode, the hex, and a copy button, so a colour can be shared or written into a site default without guessing.
    * Albert Sans is now one of the font choices under Settings, self-hosted like the others. Pair it with grav-plugin-api 1.0.23, which accepts the value as a site default.
    * New pages can now be created as a draft or published straight from the Add Page form, and start as a draft by default. Thanks to @runnergeek [#22](https://github.com/getgrav/grav-admin-next/pull/22)
1. [](#bugfix)
    * Spell checking works in the page content editor again. The editor library switches it off by default, which suits the YAML and raw-file editors but not the field you write your page text in. Thanks to @3e33 [#169](https://github.com/getgrav/grav-plugin-admin2/issues/169)
    * The settings filter treats hyphens, underscores and spaces as the same thing, so `order-number`, `order_number` and `order number` all find the field, and the highlight covers what matched.
    * A highlighted match in a field label had a gap either side of it, because the label is an inline-flex row and the highlight became its own item in it. The label text now sits in one span, and a `<code>` in the help text keeps its formatting under a filter.
    * The sign-in screen, and a browser that had never signed in, showed the stock purple accent and font until the first login even when the site had its own defaults. The boot config now carries the site's default colour mode, accent, font and font size, so a first visit paints with them.
    * With text branding, the browser tab icon still showed the Grav spaceman. It now shows the same initial as the sidebar chip, in white on the accent colour. A custom favicon still takes precedence.
    * The environment chip in the top bar was hard to read in dark mode. It now uses the same size and accent tint as the active sidebar item, so it is legible in both colour modes.
    * Dropdown lists on the Admin Settings page and the Pages toolbars now follow the admin's dark or light theme. The fix in 2.1.3 covered the lists drawn from a settings form but missed the flat ones, which on Windows and Linux could still open as white text on a white background [#168](https://github.com/getgrav/grav-plugin-admin2/issues/168)

# v2.1.3
## 08/31/2026

1. [](#new)
    * Date and time fields now have a "now" button that fills in the current date and time in one click, covering a page's date as well as its published and unpublished dates [#167](https://github.com/getgrav/grav-plugin-admin2/issues/167)
    * A British English admin language. It is a small overrides file rather than a copy of the American one, so it inherits every string it does not change, and it also gives date fields day-month-year [#166](https://github.com/getgrav/grav-plugin-admin2/issues/166)
1. [](#bugfix)
    * Text a plugin or theme supplies for its settings form — field labels, help text, section and spacer copy — is now cleaned before it is shown, so a package cannot put working HTML into the admin's own pages. The same now applies to the description shown on a plugin or theme's detail panel. Thanks to @alham-rizvi
    * A blueprint `display` field's text is now cleaned before it is shown, the same as labels and help text. A plugin-supplied toolbar button in the markdown editor is too, and the Page File help text under a page's Advanced tab renders its formatting instead of printing the tags
    * Dropdown lists, date pickers, scrollbars and other controls the browser draws itself now follow the admin's dark or light theme instead of the desktop's. On a dark admin with a light desktop, an open dropdown was drawn light and could be unreadable [#168](https://github.com/getgrav/grav-plugin-admin2/issues/168)
    * The Page Date Format setting under System, Content now saves. It was being shown as a multi-pick tag box instead of a single choice, so the value it sent back was discarded and the field reverted to "Guess automatically". The same field on a page's Overrides tab was affected [#166](https://github.com/getgrav/grav-plugin-admin2/issues/166)
    * Date and time fields now put their day, month and year boxes in the order the admin's own language writes them, rather than always the American month-day-year. Typing a day above the twelfth into the first box no longer lands it in the month [#166](https://github.com/getgrav/grav-plugin-admin2/issues/166)
    * The "After Save" heading on a Flex Objects record now appears in the admin's own language. The three choices under it were already being translated, but the heading itself was always shown in English [#236](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/236)

# v2.1.2
## 08/27/2026

1. [](#new)
    * The sign-in form can now show a captcha when the site has one enabled, including the built-in challenge that solves itself in the background while you type [#4254](https://github.com/getgrav/grav/issues/4254)
    * The forgotten-password and first-run setup forms can show the same captcha
    * Blueprints can use a `media` field type, which picks a file from the page's own media, the site library, or a URL you type, and can take several in a set order
    * The Scheduler page can now run jobs on demand: **Run Pending** picks up everything that has missed its scheduled time, **Run All** runs every job regardless of schedule, and each row can be run on its own. Useful on a site with no cron entry set up
    * The job list now shows when each job last ran, whether that run was started by hand, and which jobs are pending, and a run reports what it did and what each job printed
1. [](#bugfix)
    * Field descriptions in blueprints now render HTML again, matching the old admin and matching how field help text already behaved. They were being shown as plain text, so any markup appeared literally [#19](https://github.com/getgrav/grav-admin-next/issues/19)
    * The icon picker now includes brand icons such as WhatsApp, GitHub and Facebook, along with the outline "regular" icons, and can be filtered by family. Only solid icons were listed before [#20](https://github.com/getgrav/grav-admin-next/issues/20)
    * Icons now display in the family they belong to wherever the admin shows one, so a brand icon set in a blueprint, a menubar link or a plugin's sidebar entry renders instead of coming up blank [#20](https://github.com/getgrav/grav-admin-next/issues/20)
    * The "Session expired" prompt now offers single sign-on, and asks for a two-factor code when the account uses one. Anyone signing in with a provider had no way through it, and a two-factor account was left with a session that looked signed in but was not [#21](https://github.com/getgrav/grav-admin-next/issues/21)
    * The "Session expired" prompt now shows the captcha when one is enabled, instead of failing every attempt [#21](https://github.com/getgrav/grav-admin-next/issues/21)

# v2.1.1
## 08/21/2026

1. [](#new)
    * Added a Turkish (tr-TR) translation, contributed and tested by @kazakherif.
1. [](#bugfix)
    * The Markdown editor's Bold, Italic, Strikethrough and Inline Code buttons now remove their formatting when clicked a second time, instead of wrapping the text again [#161](https://github.com/getgrav/grav-plugin-admin2/issues/161)
    * The Bullet List and Ordered List buttons now apply to every line you have selected rather than only the first [#162](https://github.com/getgrav/grav-plugin-admin2/issues/162)
    * The Ctrl+B and Ctrl+I shortcuts the toolbar advertises now work; Ctrl+I previously selected the surrounding paragraph instead [#163](https://github.com/getgrav/grav-plugin-admin2/issues/163)
    * Blueprint fields now show their `description`, `sublabel`, `labelclasses` and `outerclasses`, and `display_label: false` hides the label as documented [#18](https://github.com/getgrav/grav-admin-next/issues/18)
    * The Twig in Content report no longer shows an "XSS output scan" status, which always read "off" because it described a check Grav replaced in 2.0.11 [#4241](https://github.com/getgrav/grav/issues/4241)
    * Choosing an After Save option on a Flex object no longer marks the record as changed, which with auto-save turned on was saving the record on the spot [#160](https://github.com/getgrav/grav-plugin-admin2/issues/160)
    * The Scheduler page now warns, with the corrected cron command, when the scheduler last ran under a different environment than the site, which left jobs defined in `user/env/<host>/` silently never running [#4248](https://github.com/getgrav/grav/issues/4248)
    * Inserting a media file whose name contains spaces now writes a link that renders on the site, for images and other files alike [#4197](https://github.com/getgrav/grav/issues/4197) [#4251](https://github.com/getgrav/grav/issues/4251)
    * Clicking anywhere inside the Markdown editor box now focuses it and places the cursor, not only on existing text [#61](https://github.com/getgrav/grav-plugin-admin2/issues/61)
    * The After Save choice is now remembered between saves, and "Create New" works when editing an existing record instead of doing nothing [#160](https://github.com/getgrav/grav-plugin-admin2/issues/160)

# v2.1.0
## 08/14/2026

1. [](#new)
    * Added a Translations section for rewording any string the site displays, in any language, without editing a plugin or theme's own files.
    * Translations can be browsed by the plugin or theme that provides them, or found by searching for the wording you see on screen rather than the key behind it.
    * Every string shows whether it comes from a plugin or theme, has been changed here, or has no translation yet and is falling back to another language.
    * Missing translations can be filled in by the AI Translate plugin, with each suggestion shown for approval before it is saved.
    * Added a YAML view for editing many strings at once, which warns about keys that nothing on the site actually provides.
    * Sites using the Translation Strings plugin are offered a one-click import of everything stored in it, with a breakdown of what will change shown first, and are then offered to switch that plugin off.
    * Every language now reads down the page rather than across it, so opening several no longer squeezes the text into unreadable columns.
    * The "Twig in Content" report can now show the effective sandbox policy, listing the built-in defaults with any additions or restrictions this site has made.
1. [](#bugfix)
    * Remote collaborators' cursors and selections now stay visible and correctly positioned while co-editing, and no longer disappear right after a save.
    * Messages that quote a name back to you, such as the one confirming a new group, now show the name instead of the literal `{name}` [#159](https://github.com/getgrav/grav-plugin-admin2/issues/159)
    * The French Canadian page-loading counter no longer displays its own template text.

# v2.0.21
## 08/12/2026

1. [](#bugfix)
    * [security] A site title or subtitle containing markup can no longer break out of the admin page's boot data and run in a visitor's browser.

# v2.0.20
## 08/11/2026

1. [](#bugfix)
    * [security] Markdown shown in the admin -- page previews, plugin changelogs, field descriptions and notifications -- is now sanitized before it is rendered, closing a cross-site scripting hole ([GHSA-752r-88j4-vxm3](https://github.com/getgrav/grav/security/advisories/GHSA-752r-88j4-vxm3)).
    * [security] User display names and the password-reset link no longer allow markup to run in an administrator's browser ([GHSA-96xm-c5hr-59rx](https://github.com/getgrav/grav/security/advisories/GHSA-96xm-c5hr-59rx)).
    * Unsaved changes are no longer thrown away about an hour after you sign in, which affected the page, config, plugin, theme, user and flex object editors whenever auto-save was turned off ([#156](https://github.com/getgrav/grav-plugin-admin2/issues/156)).
    * The pages list, tree and column views no longer go blank when two pages end up sharing an address, and show both so the clash can be sorted out ([#154](https://github.com/getgrav/grav-plugin-admin2/issues/154)).
    * A page title written in Cyrillic, Greek, Arabic or accented Latin is again turned into a readable folder name instead of having those letters dropped ([#157](https://github.com/getgrav/grav-plugin-admin2/issues/157)).
    * A page title written entirely in Chinese or Japanese now produces a usable folder name instead of an empty one that left Save disabled.
    * Range and number fields now respect the smallest and largest values set in a blueprint, whichever of the two supported ways they are written ([#155](https://github.com/getgrav/grav-plugin-admin2/issues/155)).
    * Text and text area fields now respect the shortest and longest length a blueprint asks for.
    * The number beside a range slider now matches the slider position when a field has no value saved yet.
    * The Scheduler page no longer comes up empty when the server cannot report its cron status, and lists and edits jobs as usual [getgrav/grav-admin-next#16](https://github.com/getgrav/grav-admin-next/issues/16)
    * The job table now appears even when the status panel above it cannot be filled in
1. [](#improved)
    * The Scheduler page now says plainly when jobs cannot be started on this host, and stops claiming cron is missing when it simply could not check

# v2.0.19
## 08/07/2026

1. [](#bugfix)
    * Creating a Flex object no longer saves a nested field's default onto a top-level field of the same name, which left the record with a value that field could not hold and made it disappear from any list that filtered on it ([#151](https://github.com/getgrav/grav-plugin-admin2/issues/151)).
    * Creating a Flex object no longer adds a stray top-level property for every field nested inside a list.
    * Adding a row to a list now saves the default values it shows on screen, instead of dropping any the user did not type into.
1. [](#new)
    * The Save, Copy and Delete buttons on a page, and the copy, delete and publish actions in the pages list, now follow the permissions set on that page rather than only the account's site-wide page permissions ([#150](https://github.com/getgrav/grav-plugin-admin2/issues/150)).
    * A page whose permissions grant editing to a group is now editable by that group even without site-wide page write access.
    * A page whose permissions deny editing now shows no editing actions at all.

# v2.0.18
## 08/03/2026

1. [](#new)
    * Added a Clear log button to Tools → Logs, so a log can be emptied out without going to the filesystem. Super admins only, and it asks for confirmation first.
1. [](#improved)
    * The tab you were last working in is now reopened on the next page you edit, so changing the same field across many pages no longer means picking that tab every time ([#144](https://github.com/getgrav/grav-plugin-admin2/issues/144)).
    * Table column headings now read in title case throughout, instead of some appearing in capitals and others not.
    * The sidebar badge counting available updates now uses the accent colour rather than a warning amber, since an update is something to act on rather than a problem.
1. [](#bugfix)
    * Cmd+Click, middle-click and "Open Link in New Tab" now work on page, user, group, plugin and theme names, instead of opening the item in the current tab ([#144](https://github.com/getgrav/grav-plugin-admin2/issues/144)).
    * The Title and Modified column headings on the Pages list are now translated instead of always appearing in English.
    * Text fields inside a list or array field now put the cursor where you click in Firefox, instead of jumping to the end of the value ([#146](https://github.com/getgrav/grav-plugin-admin2/issues/146)).
    * List and array rows are now dragged by their grip handle only, rather than from anywhere in the row.
    * The Parent field now shows the real parent of a page that sits under a home page hidden from URLs, instead of falling back to the site root when the API plugin is older than 1.0.12 ([#143](https://github.com/getgrav/grav-plugin-admin2/issues/143)).

# v2.0.17
## 07/30/2026

1. [](#bugfix)
    * Custom fields added to the account form by extending the account blueprint now keep showing their saved value, instead of coming back empty right after you save (requires API plugin 1.0.14) ([#138](https://github.com/getgrav/grav-plugin-admin2/issues/138)).
    * The Parent picker now shows the correct page as selected on sites whose home page is a real folder such as `/blog`, so saving a post no longer moves it to the top level ([#143](https://github.com/getgrav/grav-plugin-admin2/issues/143)).
    * The Parent picker can now be opened into a home page that is hidden from URLs, and lists the pages inside it instead of the top-level ones ([#143](https://github.com/getgrav/grav-plugin-admin2/issues/143)).
    * Clicking a page in the Parent picker now selects it, instead of doing nothing on sites where the home page is listed alongside the other top-level pages ([#145](https://github.com/getgrav/grav-plugin-admin2/issues/145)).

# v2.0.16
## 07/25/2026

1. [](#bugfix)
    * Deleting an access-permission rule from a page now sticks instead of reappearing the next time you open the page ([#142](https://github.com/getgrav/grav-plugin-admin2/issues/142)).
    * The logo and your avatar now stay inside the sidebar when it is collapsed, instead of the logo spilling out and the avatar looking squashed ([#141](https://github.com/getgrav/grav-plugin-admin2/issues/141)).
    * Removing the last category or tag from a page now sticks instead of the old value reappearing after you save ([#140](https://github.com/getgrav/grav-plugin-admin2/issues/140)).
    * The invitation-accept page now loads its translations, so its wording can be customized and it no longer briefly shows raw text like "Accept Heading" on a fresh browser ([#139](https://github.com/getgrav/grav-plugin-admin2/issues/139)).
    * A feature switched on by a plugin, such as the Downloads panel in Downloads Pro, now stays switched on when you reopen the page instead of reverting to off and hiding its settings ([grav-premium-issues#609](https://github.com/getgrav/grav-premium-issues/issues/609)).

# v2.0.15
## 07/20/2026

1. [](#improved)
    * Text a language has not translated yet now reads in English, instead of showing a mangled version of the key name such as "Label" where it should say "Cache" (requires API plugin 1.0.12) ([#129](https://github.com/getgrav/grav-plugin-admin2/issues/129)).
1. [](#bugfix)
    * Confirmation dialogs now translate their title and buttons instead of always showing them in English.
    * The prompt shown when leaving a screen with unsaved changes is now translated instead of always appearing in English.
    * Add buttons, list and picker placeholders, and the media drop zone messages are now translated instead of always appearing in English ([grav-admin-next#13](https://github.com/getgrav/grav-admin-next/issues/13)).
    * An `elements` field now shows its options when nested inside a list ([#130](https://github.com/getgrav/grav-plugin-admin2/issues/130)).
    * The create screen for a Flex object now uses the title configured for that object type ([flex-objects#233](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/233)).
    * Toggle-able fields now show their on/off checkbox when placed inside columns ([#131](https://github.com/getgrav/grav-plugin-admin2/issues/131)).
    * Renaming a folder or deleting a page beneath a Home page that is hidden from URLs now works reliably instead of failing or moving the page to the site root (requires API plugin 1.0.12) ([#132](https://github.com/getgrav/grav-plugin-admin2/issues/132)).
    * A page's publish and unpublish dates now display correctly in the Page Information sidebar instead of showing "Invalid Date" after saving ([#134](https://github.com/getgrav/grav-plugin-admin2/issues/134)).

# v2.0.14
## 07/14/2026

1. [](#new)
    * The Plugins and Themes items in the sidebar now show a badge with the number of available updates alongside the installed count, so outdated extensions stay visible from anywhere in the admin (requires API plugin 1.0.11) ([#124](https://github.com/getgrav/grav-plugin-admin2/issues/124)).
1. [](#bugfix)
    * Inserting a Page Media image with its "+" button now adds it only to the editor you were working in, instead of dropping the same image into every Markdown field on the page such as both Content and Description ([#128](https://github.com/getgrav/grav-plugin-admin2/issues/128)).
    * The dashboard's plugin and theme cards now each show their own update status, and the active-theme card only flags an update when the active theme itself is outdated, instead of lumping every update onto the plugin card.
    * Buttons and links no longer show a stray focus outline after you click them, so the interface and screenshots stay clean.
    * Image uploads on a Flex object's file field no longer fail when the field stores files in the object's own folder.
    * The first image uploaded to a Flex object's file field now records immediately and enables Save, instead of only taking effect after a second upload.
    * Images on a Flex object's file field now stay visible when you reopen the object, instead of vanishing from the field.
    * The message shown after updating all plugins or themes now counts extensions that were brought up to date as a shared dependency, so the total matches the number you asked to update instead of being one short ([#127](https://github.com/getgrav/grav-plugin-admin2/issues/127)).
    * The title shown when editing a Flex object now honors its blueprint's title template even when it uses a translation filter, instead of printing the raw template text ([flex-objects#233](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/233)).

# v2.0.13
## 07/09/2026

1. [](#new)
    * The Pages screen has a new Filter control to narrow the list by published, visible, and routable status or by template, working across the tree, list, and columns views (requires API plugin 1.0.10) ([#121](https://github.com/getgrav/grav-plugin-admin2/issues/121)).
    * The admin now shows a "Demo Mode" banner and turns read-only when signed in with a demo account, hiding save, upload, and delete controls while keeping everything browsable (requires API plugin 1.0.10).
    * Plugins can add action buttons to each row of the Users list, running an operation against that account and showing the result without leaving the page (requires API plugin 1.0.10) ([#115](https://github.com/getgrav/grav-plugin-admin2/issues/115)).
    * Plugin widgets that enhance a specific admin screen now load only on that screen instead of on every page (requires API plugin 1.0.10) ([#116](https://github.com/getgrav/grav-plugin-admin2/issues/116)).
1. [](#improved)
    * Plugin and theme details now show Documentation and Report an Issue links taken from the extension's own blueprint, so they point at the project instead of only offering a changelog (requires API plugin 1.0.10) ([#49](https://github.com/trilbymedia/grav-plugin-page-toc/issues/49)).
    * The homepage link on plugin and theme details now shows the site's actual address instead of a generic "Visit" label.
    * Plugin link columns in the Users list can now show separate visible text from the link they point to, so a phone number can link to a chat URL while still reading as the number (requires API plugin 1.0.10) ([#111](https://github.com/getgrav/grav-plugin-admin2/issues/111)).
1. [](#bugfix)
    * File and media picker fields set to allow multiple selections now let you choose several files instead of only one ([#119](https://github.com/getgrav/grav-plugin-admin2/issues/119)).
    * Editing metadata with more than one media file selected now applies your change to every selected file, not just the last one you clicked (requires API plugin 1.0.10) ([#117](https://github.com/getgrav/grav-plugin-admin2/issues/117)).
    * The backup storage bar now fills correctly when backups are limited by count or age, instead of always showing an almost-empty bar.
    * The page preview popup now keeps its link and close button visible with long preview URLs and shows a clean page URL in the header instead of the internal preview parameters ([#120](https://github.com/getgrav/grav-plugin-admin2/issues/120)).
    * The page editor's Page Info panel now translates the Published, Visible, and Routable values instead of always showing them in English ([#122](https://github.com/getgrav/grav-plugin-admin2/issues/122)).

# v2.0.12
## 07/06/2026

1. [](#new)
    * The Markdown editor's image button now opens a picker to insert one of the page's images or an image URL with alt text, instead of dropping placeholder text ([#114](https://github.com/getgrav/grav-plugin-admin2/issues/114)).
    * The image picker can now browse the site media library by folder and insert a chosen image as a `media://` link ([#114](https://github.com/getgrav/grav-plugin-admin2/issues/114)).
    * Page media items now have a "+" button that inserts them at the editor's cursor, so you no longer have to drag them into a long document ([#114](https://github.com/getgrav/grav-plugin-admin2/issues/114)).
    * The Plugins and Themes lists now show a banner when a Grav update is available, with a one-click button to upgrade Grav without returning to the dashboard ([#113](https://github.com/getgrav/grav-plugin-admin2/issues/113)).
    * The plugin and theme lists now include a Changelog link, in both the card preview and the table row, so you can see what changed without opening the configure page ([#108](https://github.com/getgrav/grav-plugin-admin2/issues/108)).
    * The dashboard's Grav update notice now has a Changelog button that shows what changed in the new Grav version before you upgrade (requires API plugin 1.0.9) ([#109](https://github.com/getgrav/grav-plugin-admin2/issues/109)).
    * Plugins can now add custom columns to the Users list, showing their own per-user data through a set of safe built-in formatters (requires API plugin 1.0.9) ([#111](https://github.com/getgrav/grav-plugin-admin2/issues/111)).
    * Plugins that provide an icon to the admin can now use a shared icon format covering Font Awesome, other loaded icon sets, and safe custom SVG glyphs ([getgrav/grav-admin-next#7](https://github.com/getgrav/grav-admin-next/pull/7)).
1. [](#improved)
    * Inserting an image from the page media field now uses its saved alt text, or title, instead of repeating the filename as the alt (requires API plugin 1.0.9) ([#114](https://github.com/getgrav/grav-plugin-admin2/issues/114)).
    * The clear-cache button in the top bar now shows a "Cache" label and a refresh icon, styled to match the other top-bar buttons.
    * The environment switcher is now labelled "Env:" so it is clear what the button controls.
    * The Accounts Configuration panel now shows a subtitle, so its tab row lines up with the other Users tabs.
1. [](#bugfix)
    * The page list summary preview now shows plain text instead of a slice of raw Markdown, so links and images at the start of a page no longer leave broken fragments (requires API plugin 1.0.9) ([#110](https://github.com/getgrav/grav-plugin-admin2/issues/110)).
    * The Invitations tab in the Users section now highlights while you are viewing pending invitations.
    * Plugin-provided custom fields that use a plain text input (such as SEO Magic's Custom Title and Description) now save correctly, instead of being cleared when you click away from the field.
    * With collaboration enabled but the Sync plugin not installed, the page editor now behaves exactly as if collaboration were off, instead of blocking edits from saving.

# v2.0.11
## 07/04/2026

1. [](#new)
    * You can now edit media metadata such as alt text, title, caption, description, and tags from both the page media field and the site media manager, with the editable fields configurable in the API plugin settings (requires API plugin 1.0.8) ([#99](https://github.com/getgrav/grav-plugin-admin2/issues/99)).
    * The Markdown and code editors now offer optional Vim keybindings, turned on per user in Settings and remembered on your account ([#95](https://github.com/getgrav/grav-plugin-admin2/issues/95)).
    * The page editor's preview now shows an unpublished page instead of a 404, so you can preview drafts without a separate plugin (requires API plugin 1.0.8) ([#100](https://github.com/getgrav/grav-plugin-admin2/issues/100)).
1. [](#improved)
    * The Users list now opens on the filter tab named in the address bar, or a plugin's chosen default, and keeps the address bar updated as you switch tabs so a filtered view survives a refresh and can be bookmarked or shared ([#51](https://github.com/getgrav/grav-plugin-admin2/issues/51)).
    * Filter tabs on the Users list now show their icon, and a plugin can hide the built-in "All Users" tab when it isn't a useful default ([#51](https://github.com/getgrav/grav-plugin-admin2/issues/51)).
    * The bundled default font files are now compressed to woff2, shrinking them by about two thirds for faster loading.
    * Large request bursts, such as opening a long pages list, now flow through the same request limiter as the rest of the admin, avoiding momentary server overload errors.
    * Sidebar badge counts from plugins now load together instead of one after another, so they appear sooner after signing in.
1. [](#bugfix)
    * Opening a page preview no longer logs out a visitor signed in to the public site in the same browser, because the preview now renders the page without disturbing the shared front-end session ([#88](https://github.com/getgrav/grav-plugin-admin2/issues/88), [#79](https://github.com/getgrav/grav-plugin-admin2/issues/79)).
    * A spacer field now shows its text again, matching the classic admin ([#91](https://github.com/getgrav/grav-plugin-admin2/issues/91)).
    * The date format fields now offer a Custom option for entering any PHP date format, and show a saved custom format instead of appearing blank ([#92](https://github.com/getgrav/grav-plugin-admin2/issues/92)).
    * The admin now bundles all its fonts locally instead of loading them from Google Fonts, so it runs fully offline and makes no external network requests ([#97](https://github.com/getgrav/grav-plugin-admin2/issues/97)).
    * Plugin descriptions in the list preview now show special characters such as apostrophes correctly instead of their raw HTML codes ([#103](https://github.com/getgrav/grav-plugin-admin2/issues/103)).
    * A date field now shows its current value again instead of appearing empty when the stored date is a timestamp ([#106](https://github.com/getgrav/grav-plugin-admin2/issues/106)).

# v2.0.10
## 06/30/2026

1. [](#improved)
    * The Backups settings now appear in the Configuration area with their own icon, with the archive list left out of that form since it already lives under Tools → Backups.

# v2.0.9
## 06/29/2026

1. [](#bugfix)
    * The page editor no longer gets stuck on "Connecting to collaboration session…" on the second page opened in a session on a site without the Sync plugin ([#87](https://github.com/getgrav/grav-plugin-admin2/issues/87)).

# v2.0.8
## 06/29/2026

1. [](#new)
    * Tools now has an optional Audit Trail that lists who changed what and when, with a colored before-and-after diff for edits, shown to super admins once it is turned on in the API plugin.
    * The Markdown editor toolbar can now show buttons that plugins add to it.
    * The login screen now shows OAuth sign-in buttons such as GitHub or Google when the Login OAuth2 plugin is set up for the admin, so you can sign in without a password ([getgrav/grav-plugin-login-oauth2#52](https://github.com/trilbymedia/grav-plugin-login-oauth2/issues/52)).
1. [](#improved)
    * Page media reordering is now a clear Reorder toggle in the Page Media panel, so you drag the images themselves to set their order instead of a small grip handle ([#74](https://github.com/getgrav/grav-plugin-admin2/issues/74)).
    * The Media manager now has the same Reorder toggle, so you drag whole cards or rows to set a folder's order and the grip handles are gone ([#74](https://github.com/getgrav/grav-plugin-admin2/issues/74)).
    * Plugin menubar items can now be external links that open in a new tab, not just actions.
    * Plugin menubar buttons now sit in the open space on the left of the toolbar, set apart from the system actions by a divider, so everyday plugin actions are no longer crowded against Clear Cache ([#81](https://github.com/getgrav/grav-plugin-admin2/issues/81)).
    * Plugins can now choose whether a menubar button sits in the left zone or beside the core actions, and set the order buttons appear in ([#81](https://github.com/getgrav/grav-plugin-admin2/issues/81)).
    * The page editor now limits how many requests it makes at once, so opening a page with many panels and fields no longer overwhelms the server.
    * Each plugin's custom field scripts are now downloaded as a single bundle and cached, so the page editor opens with fewer downloads and reuses them on the next visit.
1. [](#bugfix)
    * The page editor no longer loads the page, its blueprint, and its media twice when it opens.
    * Custom fields and the editor no longer occasionally fail to appear when a page opens, now retrying automatically and falling back to a cached copy if the server is briefly busy.
    * Long environment names no longer wrap onto multiple lines in the environment switcher ([#72](https://github.com/getgrav/grav-plugin-admin2/issues/72)).
    * List fields with a single named sub-field, such as an image picker, no longer reload empty after being saved ([#73](https://github.com/getgrav/grav-plugin-admin2/issues/73)).
    * The editor no longer keeps retrying collaboration requests on sites without the Sync plugin, which had been flooding the network with 404s ([#73](https://github.com/getgrav/grav-plugin-admin2/issues/73)).
    * A rejected configuration save now points to the specific field that failed and names it, instead of showing a generic validation error ([getgrav/grav#4176](https://github.com/getgrav/grav/issues/4176)).
    * The page editor no longer loses unsaved work to a background session check: while you are editing content or a configuration form, automatic preference syncs and pending app-update reloads hold off until you save or leave ([#83](https://github.com/getgrav/grav-plugin-admin2/issues/83)).
    * A custom branding title is now applied to the browser tab on the login page on a cold load, such as in a private window, instead of only after signing in once ([#84](https://github.com/getgrav/grav-plugin-admin2/issues/84)).
    * The "Add to allowlist" button in the Twig-in-Content report now removes the resolved block from the recent-blocks list straight away, so the action no longer looks like it did nothing ([#85](https://github.com/getgrav/grav-plugin-admin2/issues/85)).
    * A page that fails to save now flags the specific field that was rejected and why, instead of showing a generic "did not pass blueprint validation" message ([getgrav/grav#4178](https://github.com/getgrav/grav/issues/4178)).

# v2.0.7
## 06/25/2026

1. [](#new)
    * Plugin toolbar buttons can now show a text label, a larger size, and a color such as primary, success, or danger, so custom actions are no longer easy to miss ([#67](https://github.com/getgrav/grav-plugin-admin2/issues/67)).
    * A built-in API debug panel, shown when Grav's debugger is enabled, lists recent admin requests with their timing, a cross-request message console, and a per-request timeline ([#66](https://github.com/getgrav/grav-plugin-admin2/issues/66)).
    * The debug panel now breaks each request's server time into phases and shows the API's own authentication, routing, and controller timings in its timeline, making it clearer where slow requests spend their time ([#65](https://github.com/getgrav/grav-plugin-admin2/issues/65)).
    * Page media can now be drag-reordered, and the order is saved with the page so it controls how images appear in collections.
    * Site-wide media files in the Media manager can now be drag-reordered, with the chosen order saved per folder.
1. [](#bugfix)
    * The Markdown editor now starts editing when you click anywhere in its box, not only on the existing text ([#61](https://github.com/getgrav/grav-plugin-admin2/issues/61)).
    * The unsaved-changes indicator now clears when you undo your edits back to the saved content, matching the Save button ([#62](https://github.com/getgrav/grav-plugin-admin2/issues/62)).
    * Refreshing a page with unsaved changes now shows a single confirmation prompt instead of two ([#63](https://github.com/getgrav/grav-plugin-admin2/issues/63)).
    * The cache purge age setting's help text now correctly refers to days instead of seconds ([#64](https://github.com/getgrav/grav-plugin-admin2/issues/64)).

# v2.0.6
## 06/24/2026

1. [](#bugfix)
    * The Server URL on the sign-in and setup screens no longer doubles up its address after signing out and back in ([#58](https://github.com/getgrav/grav-plugin-admin2/issues/58)).

# v2.0.5
## 06/24/2026

1. [](#new)
    * The admin title shown on the sign-in screen and in the browser tab can now be customised under Settings > Branding ([#54](https://github.com/getgrav/grav-plugin-admin2/issues/54)).
    * The sign-in screen can now show a custom subtitle beneath the title.
    * The "Powered by Grav CMS" line on the sign-in and setup screens can now be hidden.
    * A custom favicon can now be set for the admin, replacing the generated one.
1. [](#bugfix)
    * The sign-in screen now shows the configured logo and admin language on a first or incognito visit, instead of only after signing in once ([#54](https://github.com/getgrav/grav-plugin-admin2/issues/54)).
    * New pages now have their date filled in with the current time when the page template includes a date field, matching the behaviour of the previous admin ([#49](https://github.com/getgrav/grav-plugin-admin2/issues/49)).
    * The admin now works when opened on an alternate host such as www, instead of failing to log in and showing untranslated labels because requests were being sent to the site's canonical address ([#56](https://github.com/getgrav/grav-plugin-admin2/issues/56)).
    * Reopening the admin after closing the browser now keeps you signed in until your session actually expires, instead of sending you back to the sign-in screen while time still remained ([#55](https://github.com/getgrav/grav-plugin-admin2/issues/55)).
    * Signing in now works on a site served from the web root with no subfolder, instead of failing because the admin was sending its requests to the wrong address ([#58](https://github.com/getgrav/grav-plugin-admin2/issues/58)).
    * User and group permissions can now be edited when they start out empty, instead of the toggles doing nothing and the change refusing to save ([#58](https://github.com/getgrav/grav-plugin-admin2/issues/58)).

# v2.0.4
## 06/23/2026

1. [](#bugfix)
    * [security] The admin no longer includes the exact Grav and Admin version numbers or the environment type in the page served to visitors who are not logged in, removing a fingerprint that made it easier to pick version-specific exploits (GHSA-pfjq-chp8-3vgh).
    * The user and group permissions editor no longer reports unsaved changes after you set a permission and then switch it back to Not set ([#50](https://github.com/getgrav/grav-plugin-admin2/issues/50)).
    * Denying or allowing one sub-permission no longer silently removes the access granted by its parent permission group ([#50](https://github.com/getgrav/grav-plugin-admin2/issues/50)).
    * Enabling a toggleable option such as Visible or Routable now saves a real value instead of a blank one, so a page no longer disappears from navigation after saving ([getgrav/grav#4153](https://github.com/getgrav/grav/issues/4153)).
    * Fieldsets in the page and configuration editors now honour their collapsible, collapsed and icon settings, showing a working collapse toggle and the chosen icon ([#52](https://github.com/getgrav/grav-plugin-admin2/issues/52)).

# v2.0.3
## 06/22/2026

1. [](#improved)
    * Corrected the route-override instructions in the README to point at the right config file.

# v2.0.2
## 06/22/2026

1. [](#new)
    * The user editor now shows which permissions a user inherits from their groups, naming the group that grants each one, so you can see a user's effective access at a glance without changing it. Thanks to @Keyskeeper for the report.
1. [](#improved)
    * The update confirmation dialog now lists the actual plugins and themes that will be updated, along with their new versions, instead of only showing a count. Thanks to @Sogl for the report.
1. [](#bugfix)
    * Logging in now works when the API plugin's route has been changed from the default `/api`, instead of failing because requests still went to the old route ([api#8](https://github.com/getgrav/grav-plugin-api/issues/8)). Thanks to @hasancemcerit for the report.

# v2.0.1
## 06/21/2026

1. [](#bugfix)
    * Saving a configuration twice in a row without reloading no longer fails with a conflict error on Apache servers that use Brotli or gzip compression.

# v2.0.0
## 06/20/2026

1. [](#new)
    * Version 2.0 stable release for Grav 2.x
1. [](#bugfix)
    * Links inside dashboard notifications, such as the trusted-host warning's "How to fix this", now appear as visible underlined links instead of looking like plain text.
    * Flex object list views now show formatted dates and select option labels instead of raw timestamps and stored keys ([flex-objects#220](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/220)).
    * Flex object list views now honor a directory's configured default page size and sort order ([flex-objects#221](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/221)).

# v2.0.0-rc.16
## 06/19/2026

1. [](#new)
    * Plugins can now open admin modals, either a quick form built from inline field definitions or their own custom modal component ([#44](https://github.com/getgrav/grav-plugin-admin2/issues/44)).
    * Toolbar buttons added by plugins can now jump straight to a screen, including the new-page form with the parent and template pre-filled ([#44](https://github.com/getgrav/grav-plugin-admin2/issues/44)).
2. [](#improved)
    * Reworded the user-folder exposure warning to be clearer and less alarming, and linked it to a dedicated documentation page that explains the risk and how to fix it on each web server.
3. [](#bugfix)
    * Sites whose accounts use Flex or custom nested storage no longer get the frontend wrongly redirected to the admin as if no users existed ([#7](https://github.com/getgrav/grav-plugin-api/issues/7)).
    * The page template selector in Expert mode now lists the correct templates for modular pages instead of showing an empty selector ([#41](https://github.com/getgrav/grav-plugin-admin2/issues/41)).

# v2.0.0-rc.15
## 06/16/2026

1. [](#new)
    * The Markdown editor can now keep its toolbar pinned in view as you scroll, and optionally hold a fixed height with its own scrollbar, both configurable in Settings ([#37](https://github.com/getgrav/grav-plugin-admin2/issues/37)).
    * The Dashboard now shows a prominent warning when your `user/data`, `user/accounts` and `user/config` folders are downloadable over the web, catching a misconfigured webserver before it leaks certificates, keys or databases.
    * Plugin settings pages can now show a custom save notification supplied by the plugin, including longer-lived or dismiss-required messages, instead of always the generic saved message ([#38](https://github.com/getgrav/grav-plugin-admin2/issues/38)).
    * Plugin sidebar items can now show a live count badge that refreshes on its own, instead of only a fixed number set when the page loads ([#42](https://github.com/getgrav/grav-plugin-admin2/issues/42)).
    * Flex object editors now have an info button that reveals the object's id, directory and storage location in a small copyable panel, so you can reference an object in code without hunting for its id ([getgrav/grav#4130](https://github.com/getgrav/grav/issues/4130)).
    * File upload fields now honor their blueprint's `random_name`, `avoid_overwriting`, `accept`, and `filesize` settings, matching the classic admin.
2. [](#bugfix)
    * **The Save button now disables again the moment you empty a required field**, and the unsaved-changes indicator clears with it, instead of the button staying active ([#34](https://github.com/getgrav/grav-plugin-admin2/issues/34)).
    * **Required custom fields provided by plugins now block saving while they are empty too**, the same as the built-in fields ([#35](https://github.com/getgrav/grav-plugin-admin2/issues/35)).
    * Required custom fields now show the same inline "field is required" message as built-in fields when you empty them ([#35](https://github.com/getgrav/grav-plugin-admin2/issues/35)).
    * The inline error on a required field now uses the custom `validate.message` from the blueprint when one is set, instead of the generic text ([#34](https://github.com/getgrav/grav-plugin-admin2/issues/34)).
    * Dragging an image from the Page Media panel into the markdown editor now inserts a single valid image tag instead of a doubled, corrupted one ([#4123](https://github.com/getgrav/grav/issues/4123)).
    * The Folder Numeric Prefix toggle in a page's Advanced tab now reflects whether the folder actually has a numeric prefix instead of always showing Enabled, and toggling it adds or removes the prefix on save.
    * Turning the Folder Numeric Prefix on now places the page last in its folder by giving it a prefix one past the highest among its siblings.
    * The page editor's Page Info panel now shows the page's folder name, making numeric-prefix and ordering issues easier to spot.
    * Uploading a file or image to a flex object now saves it to that object instead of failing with a Method Not Allowed error ([flex-objects#216](https://github.com/trilbymedia/grav-plugin-flex-objects/issues/216)).
    * A plugin page built as a custom component can now control its own Save button, which previously stayed greyed out and unusable ([#40](https://github.com/getgrav/grav-plugin-admin2/issues/40)).
    * Custom fields shipped by a theme now load in the editor instead of failing with a "Failed to load custom field" error ([#3](https://github.com/getgrav/grav-admin-next/issues/3)). Requires grav-plugin-api ≥ 1.0.0-rc.15.
    * Required fields now show their asterisk marker again, which had gone missing for every field shown in the two-column label layout ([getgrav/grav#4130](https://github.com/getgrav/grav/issues/4130)).
    * The flex object "After Save" control no longer shows its label twice and its radio buttons now line up properly.

# v2.0.0-rc.14
## 06/09/2026

1. [](#new)
    * **The Users area can now be filtered by permission or group** with a type-ahead picker, so you can find every account that holds a given permission, such as all admins. Requires grav-plugin-api ≥ 1.0.0-rc.14.
    * **The users table gains a Permissions column, and both the table and cards views flag accounts that have backend access**, with super admins called out separately.
    * **A user's group memberships now show in their detail panel, and clicking any permission or group filters the list by it.**
2. [](#improved)
    * **Added labels for the new image security settings** (URL-based image actions and the maximum-pixels limit) under Configuration > System > Images. Requires Grav ≥ 2.0.0-rc.8.
    * **Configuration and form field labels and help text can now be translated into the admin's chosen language** instead of always appearing in English, now that the shared admin vocabulary is part of the translatable language set. Requires grav-plugin-api ≥ 1.0.0-rc.14.
3. [](#bugfix)
    * **Configuration and blueprint help text no longer renders as an auto-generated placeholder** such as "Default Theme Help" and now shows the real description, including for admins whose language is a base code like English. Requires grav-plugin-api ≥ 1.0.0-rc.14.
    * **The page editor no longer shows a false unsaved-changes indicator the moment it loads** in collaborative mode.
    * **Forms now block saving when a required field is empty and flag each one inline**, instead of saving silently, across configuration, plugin and theme settings, users, groups, flex objects and pages ([#30](https://github.com/getgrav/grav-plugin-admin2/issues/30)).
    * **Drilling into the home page in Columns view now opens its sub-pages instead of just adding it to the breadcrumb over and over** ([#33](https://github.com/getgrav/grav-plugin-admin2/issues/33)).

# v2.0.0-rc.13
## 06/04/2026

1. [](#new)
    * **Configuration fields that override an inherited default now show a revert icon**, with the default value in its tooltip, and a "Reset overrides" button clears every override for the scope at once. Works across the config sections, plugin and theme settings, for both the base configuration and per-environment overlays. Requires grav-plugin-api ≥ 1.0.0-rc.13.

# v2.0.0-rc.12
## 06/03/2026

1. [](#new)
    * **Invite users by email** from the Users area: pre-set their permissions and groups, send a time-limited invite link, and they choose their own username, name and password when they accept. Requires grav-plugin-api ≥ 1.0.0-rc.12.
2. [](#improved)
    * **The permissions editor now leads with the live API permissions and the super-user crown shows on them too**, groups the sections as Site, API, then Admin (legacy, collapsed), so the deprecated admin-classic permissions stay out of the way.
3. [](#bugfix)
    * **Usernames with periods (e.g. `john.doe`) can now be created**, matching the characters admin classic has always allowed. Requires grav-plugin-api ≥ 1.0.0-rc.12.
    * **Running `bin/gpm` commands no longer aborts with a `Grav::close()` error.** When a site had no user accounts yet, the post-install cache clear could redirect the console command to the admin route and stop it dead. Admin2 now stays out of the way entirely on the command line.

# v2.0.0-rc.11
## 05/29/2026

1. [](#improved)
    * **Pages tree and list views now show Copy and Delete in a permanent column on the right instead of fading in on hover**, so they're reachable on touch devices and stop visually overlapping the page title and date. Fixes [getgrav/grav-plugin-admin2#19](https://github.com/getgrav/grav-plugin-admin2/issues/19).
    * **Common actions are now reachable directly from every list view, without entering the detail / configure screen.** Pages tree, list, and columns views get a publish/unpublish toggle by clicking the status indicator. Plugins table and cards views get an inline Delete (alongside the existing Enable toggle). Themes table and cards views get inline Activate and Delete, including switching themes with one click without leaving the list. Users table and cards views get an inline Enable/Disable toggle (alongside the existing Edit/Delete icons), and the user detail panel gains the same toggle and a Delete button. Each detail / preview pane mirrors the row-level action set for parity. Destructive actions go through the standard confirm dialog. Addresses [getgrav/grav-plugin-admin2#21](https://github.com/getgrav/grav-plugin-admin2/issues/21).
    * **The settings panel's "Default View" section now covers users, plugins, and themes in addition to pages**, so an operator can set the default landing layout (cards vs table) per list type rather than per device. These preferences sync to the server alongside the existing pages-layout preference (uses the four preference keys already added in grav-plugin-api 1.0.0-rc.9).
2. [](#bugfix)
    * **Hebrew and Arabic admin languages render the admin in right-to-left layout again.** Requires grav-plugin-api ≥ 1.0.0-rc.11.
    * **Site Defaults editor's Admin Language dropdown now preselects the right option when the saved value is a short code like `en` instead of `en-US`.**
    * **Media files in subfolders (e.g. `Folder1/image1.png`) can be deleted again.** The client was percent-encoding the whole path including the slashes, producing `Folder1%2Fimage1.png`, which Apache rejects by default before PHP ever sees it. Path segments are now encoded individually so folder boundaries stay as literal `/`. Fixes [getgrav/grav-plugin-admin2#22](https://github.com/getgrav/grav-plugin-admin2/issues/22).
    * **The page editor no longer warns about unsaved changes when leaving a page whose only "changes" were edits a peer already saved.** The dirty indicator and leave-prompt now track local edits only, and reset when the sync plugin broadcasts that a peer's save landed. Requires grav-plugin-sync ≥ 1.1.2. Fixes [getgrav/grav-plugin-admin2#25](https://github.com/getgrav/grav-plugin-admin2/issues/25).
    * **Media files whose names contain `#` or `?` (e.g. `image#1.png`) now render their thumbnail and Open link instead of 404ing.** The characters are percent-encoded when the URL is assembled, in both the media manager (grid/list/inspector) and the page editor's file fields and pickers. Fixes [getgrav/grav-plugin-admin2#26](https://github.com/getgrav/grav-plugin-admin2/issues/26).

# v2.0.0-rc.10
## 05/26/2026

1. [](#new)
    * **File picker fields now honor any Grav stream or scope token in their blueprint `folder:` option.** A field set to `folder: user://media`, `folder: theme://images`, `folder: account://`, `folder: self@:videos`, or any other stream the locator can resolve now lists files from that folder, matching admin classic. Requires grav-plugin-api ≥ 1.0.0-rc.10.
    * **Copy and Delete are now reachable from every Pages view without opening the editor.** Tree and list rows gain a Copy icon next to the existing Delete icon on hover; the columns view's preview pane gets both as small icon-buttons at the end of the badges row (Delete was missing entirely before). The slug + title increment logic is shared with the page-editor's Copy button, so all four entry points yield identical results — `foo` becomes `foo-2`, `foo-3` becomes `foo-4`, and the title's trailing number is bumped or ` 2` is appended. Fixes [getgrav/grav-plugin-admin2#19](https://github.com/getgrav/grav-plugin-admin2/issues/19).
    * Pages tree, list, and columns views now load pages on demand as you scroll, so folders with hundreds or thousands of children open instantly instead of hanging or quietly hiding rows.
    * A new "Chunk" picker in the pages toolbar (50 / 100 / 250 / 500 / 1000) lets you tune how many rows are fetched per scroll request; it replaces the unused "Items per page" setting which has been removed.
    * Returning to the pages view after editing a page now scrolls right back to that page (in tree, list, and columns), so you don't have to re-scroll to find where you were.
    * Reorder / Move in any view now silently loads the full sibling list of the folders being dragged between before sending the change, so the reorder is always correct even on chunked folders.
    * "Reorder / Move" toolbar button is now just "Move" so it stops wrapping onto two lines at common browser widths, and its label + tooltip are now translatable along with the rest of the pages toolbar, footer stats, and delete-confirmation dialog.
2. [](#improved)
    * Media grid cards no longer grow when selected or hovered — the selection outline is now reserved at idle so neighboring cards stop nudging around when you pick one. The hover checkbox has a stronger outline so it reads as a checkbox affordance rather than a small grey square against a busy image.
    * Updated languages from https://translations.getgrav.org
3. [](#bugfix)
    * Pages tree, columns, and navigator views now show every child of a folder, no matter how many there are. Requires grav-plugin-api ≥ 1.0.0-rc.10. Fixes [getgrav/grav#4096](https://github.com/getgrav/grav/issues/4096).
    * **Add Page / Add Module parent picker now works on sites where the home page is aliased to a non-root folder** (e.g. `system.home.alias: /blog`). Selecting the home-aliased page as the parent used to create the new page in `/pages` root, and the same row stayed checked alongside `<root>`. Fixes [getgrav/grav-plugin-admin2#18](https://github.com/getgrav/grav-plugin-admin2/issues/18).

# v2.0.0-rc.9
## 05/21/2026

1. [](#new)
    * **Users page now has Users / Groups / Configuration tabs across the top**, restoring the three-pane shell from admin classic. Users keeps the existing list + detail view; Groups gains full CRUD (list + blueprint-driven edit + create) backed by the new `/groups` API; Configuration is the Flex accounts compatibility + caching form, gated on super-admin. Requires grav-plugin-api ≥ 1.0.0-rc.9.
    * **Cards ↔ Table view toggle on Users, Groups, Plugins, and Themes lists.** Cards view is the current sidebar+detail layout; Table view is the classic admin-style sortable list (Username/Email/Full name/Status for users, Name/Author/Version/Status for plugins, etc.). The choice is a per-user Tier B preference (`usersViewMode`, `groupsViewMode`, `pluginsViewMode`, `themesViewMode`), so it persists across sessions and devices the same way `pagesViewMode` does. Requires grav-plugin-api ≥ 1.0.0-rc.9.
    * **New "Twig in Content" panel in Configuration > Security.** Surfaces the Grav 2.0 master gate, the editor-permission toggle, and the `config` access toggle that govern editor-authored Twig in page content. Requires grav ≥ 2.0.0-rc.4 and grav-plugin-api ≥ 1.0.0-rc.9.
    * Pages with `process: twig: true` that the current user can't edit now show a clear toast explaining why the editor is blocked, instead of just a generic Access Denied screen.
    * **Environment switcher now lets you delete environments inline.** Hover any non-Default, non-active row to reveal a trash icon; clicking it shows an inline Cancel / Delete confirmation, and the whole `user/env/<name>/` folder is removed on confirm. The currently active environment (the one Grav resolved for the current request) is shielded so you cannot yank the config out from under your own session, and legacy `user/<name>/config/` layouts (Grav 1.6 fallback) must still be cleaned up by hand. Create and Delete affordances are gated on `api.config.write` so read-only users only see the selection list. Requires grav-plugin-api ≥ 1.0.0-rc.9.
2. [](#bugfix)
    * **Page editor's "Parent" picker now lists "/" (root) as a selectable option.** The `type: parents` field reuses the generic `type: pages` picker, which defaulted `show_root` to `false` — making it impossible to move a page back to root from the form. Root is now opted-in by default for the parents field type only; the plain pages field keeps the old behaviour unless its blueprint opts in.
    * **Columns view drop indicator now appears in every column during a drag**, including columns to the left of the drag source. Per-row `ondragover` fires unreliably across sibling `overflow-y-auto` containers in Chromium — the source column always gets events, passive columns intermittently don't. Cursor position is now tracked at the window level (always fires) and the drop indicator is rendered as a `position: fixed` purple line snapped to the target row boundary, so it paints in any column regardless of the host browser's repaint throttling.
    * **Columns view same-column drag-drop now lands on the position the indicator showed.** Forward moves (drag a row downwards) used to drop one slot below the intended target because the splice removal shifted the destination index by one. Same-column reorders now adjust `insertAt` by -1 when `currentIndex < targetIndex`.
    * **Columns view cross-column drag-drop into an unordered parent now honors the visual drop position.** Sending only the moved page's position landed it wherever its slug alphabetized to (the existing siblings stayed unordered). The client now renumbers every target-parent sibling to match the drop, which forces an unordered column into ordered state on first positional drop. Folder routes are unchanged; only on-disk folder names gain `NN.` prefixes.
    * **Columns view auto-scrolls a column when the cursor is near its top/bottom edge during a drag**, so the user can drag toward rows that are currently scrolled out of view without manually scrolling.
    * **Page editor no longer flashes a red "Failed to load page" banner after a save-with-rename.** The post-save self-navigation was triggering an immediate API re-fetch on the new route, and Grav's pages cache could briefly fail on the renamed path before reindexing. The editor now consumes a one-shot suppression flag after `goto()` and skips the unnecessary re-fetch — `pageData` was already authoritative from the move response.
    * Inline HTML in section-panel help text (e.g. `<code>`, `<strong>`) now renders again. Help text outside an active search filter was being escaped instead of rendered; the two code paths are now consistent.
    * Toggling a toggleable field whose default is an object (e.g. the page editor's Process group) no longer throws a `DataCloneError`. The form sync helper now falls back to a JSON round-trip when the browser's `structuredClone` rejects a value.
    * After upgrading, humanized labels (e.g. "Twig Content Help" instead of the real translation) no longer linger until you switch language and back. The translation store now force-syncs on the first network load of each session.
    * Toast notifications that name an entity (environment created, plugin installed, user saved, etc.) no longer render with a literal `{name}` placeholder. The translation strings were wrapping the placeholder in single quotes (`'{name}'`), which the ICU MessageFormat parser treats as a quoted literal and drops the substitution; the quotes are removed from every affected string across all shipped languages.
    * Creating a new environment from the topbar switcher now responds instantly. The store was awaiting a blocking refetch that duplicated the X-Invalidates-driven background reload, adding an extra round trip before the success toast could fire.
    * **Page editor Settings panel now actually saves.** Changing the folder name, parent, numeric-prefix toggle, or order from the normal-mode page editor used to silently noop — only Body Classes and the template selector marked the form dirty, and even when forced through, the move request was never sent. All four fields now mark the form unsaved and are committed via a follow-up `/pages/{route}/move` call after the regular header save. Requires grav-plugin-api ≥ 1.0.0-rc.9.
    * **Tree-view reorder drag works again when dropping into another folder.** The frontend used to renumber every source-side sibling regardless of whether they were ordered, which silently force-added `NN.` prefixes to unordered pages; worse, the destination folder itself was included in that renumber list, so on the backend Phase 2 moved the destination away mid-batch and Phase 3 failed with "No such file or directory". The renumber list now skips unordered siblings, skips the destination parent and any ancestor of it, and the toast surfaces the real backend error message instead of a generic "failed to reorganize pages". Page identity uses `raw_route` so the home page is no longer ambiguous when dragged. Requires grav-plugin-api ≥ 1.0.0-rc.9.
    * **Page title column in Tree, List, and Columns views now reads `page.title`.** Was bound to `page.menu`, which is a navigation label and falls back to slug-humanized text when no explicit menu field is set. Visible on pages that defined `title:` but no `menu:` — those used to render as e.g. "Contact-us" instead of "Contact Us". The actual fix that makes titles materialize on the wire is in grav-plugin-api 1.0.0-rc.9 (the flex-indexed listing serializer was preferring an empty in-memory title over the parsed-frontmatter one).
    * **Tree-view expanded-folder state persists across navigation.** Opening a folder, editing a child page, and clicking back used to collapse every node again. Expanded routes are now stored in `sessionStorage` and rehydrated on remount; routes that no longer resolve on the server (page deleted in another tab) are dropped from storage during the rehydrate.
    * **Language-code chip auto-widens for longer codes.** The badge that shows `EN-US` / `FR-FR` / etc. in the language menu and translation listings had a hardcoded `w-6` width, so any code longer than two characters wrapped inside the chip. It's now `width: auto` with 2px horizontal padding plus `shrink-0` + `whitespace-nowrap` so the badge grows to fit the code and never collapses when the parent dropdown is narrow.
    * **Site languages now refresh after a `system.yaml` save.** Changing `languages.supported` or `languages.default_lang` from the Configuration → System page used to require a hard browser reload before the topbar language switcher and content-language selectors picked up the new list. The `contentLang` store now subscribes to the `config:update:system` invalidation tag the API emits on every system-config save and refetches the language list automatically.
    * **Dashboard widgets refresh after any config save.** The dashboard was wired to auto-refresh on `pages:*` / `users:*` / `plugins:*` / `gpm:*` invalidations but not `config:*`, so cache-status / system-health / language-aware widgets could stay stale until the user hit the Refresh button. Now also subscribes to `config:update` and silently reloads when anything in `/config/*` changes.
    * **Sidebar, menubar, floating widgets, context panels, and badge counts now refresh without a page reload.** Installing, removing, or enabling/disabling a plugin or theme used to leave the navigation stale — new sidebar items (e.g. from License Manager) didn't appear, the plugins/themes badges didn't move, and the same was true for the pages/users/media counts after creating or deleting content. All five integration points now react to the relevant `X-Invalidates` events the API already emits ([grav-plugin-admin2#17](https://github.com/getgrav/grav-plugin-admin2/issues/17)).

# v2.0.0-rc.8
## 05/17/2026

1. [](#new)
    * **The "Add Page" button on the Pages page is now a three-way split.** Mirrors classic admin's split-button: the main button still adds a regular page; the chevron opens a menu with **Add Folder** (a routing/grouping folder with no `.md` file) and **Add Module** (a modular sub-page — the folder name is automatically prefixed with `_` per Grav's modular convention, and the template picker shows only modular templates). The Folder form is slimmed down (no Page Title or template selector, just folder name + parent + ordering), and the Module form replaces the "Visible" toggle with an "Ordering" toggle because modular sub-pages never appear in nav. Requires grav-plugin-api ≥ 1.0.0-rc.8.
    * **Admin Language dropdown now reflects actual installed translations.** Was a hardcoded list of ten languages regardless of which translation files were present; now enumerates `user/plugins/admin2/languages/*.yaml` via the new `GET /admin/languages` endpoint and shows each locale's native name. Requires grav-plugin-api ≥ 1.0.0-rc.8.
    * **Initial Arabic and Hebrew translations shipped.** Full machine-quality translations covering every admin2-owned string (~1,470 keys each) with plural-aware ICU: Arabic includes all six CLDR plural categories (zero/one/two/few/many/other), Hebrew includes all four (one/two/many/other). Pro plugins remain English for now; their authors can ship their own translations against the same `window.__GRAV_I18N` contract.
    * **Full RTL support for the admin shell and layout primitives.** `<html>` gains `dir="rtl"` automatically when the active language is Arabic, Hebrew, Persian, or any other locale Grav core flags as RTL, and `window.__GRAV_I18N.dir` is exposed for plugin web components. The sidebar slides in from the right edge on mobile and docks on the right at desktop with its border on the inline-start side; the context panel slides in from the left (with mirrored `@keyframes` for the animation); the floating widget FAB stack dock on the bottom-left; and the segmented-toggle thumb glides in the correct direction.
    * **Codemod-driven migration of admin-next to Tailwind v4 direction-aware utilities.** ~55 components had their physical `ml-*`/`mr-*`/`pl-*`/`pr-*`/`text-left`/`text-right`/`border-l`/`border-r` rewritten to logical `ms-*`/`me-*`/`ps-*`/`pe-*`/`text-start`/`text-end`/`border-s`/`border-e` equivalents — one rule per side instead of physical + `rtl:` overrides. The codemod itself is committed at `scripts/rtl-pairs.mjs` for re-runs and so plugin authors can apply the same transform to their own bundles.
    * **Toast notifications now originate from the inline-end corner.** The svelte-sonner `<Toaster>` `position` follows `i18n.dir` and flips between `bottom-right` (LTR) and `bottom-left` (RTL) when the admin language changes.
    * **Directional icons flip with the language.** Pagination chevrons, "back" arrows on edit screens, drill-in chevrons in breadcrumbs and list items, calendar prev/next buttons, and tree expand chevrons all reverse direction in RTL so a "next" arrow always points the way reading flows. A new `<DirectionalIcon>` component is the canonical wrapper; vertical chevrons (`ChevronUp`/`ChevronDown`) deliberately do not flip.
    * **Page Navigator d-pad swaps sibling semantics in RTL.** In Arabic/Hebrew the floating d-pad's left quadrant navigates to the *next* sibling and the right quadrant to the *previous* one, matching reading direction. The physical chevron arrows on the buttons stay pointing the same way; only their click targets and tooltips swap.
1. [](#bugfix)
    * **Font Size preference now actually scales every part of the admin.** rc.6 added the preference but the sidebar, top toolbar, pages views, dashboard widgets, and many other components used hardcoded pixel sizes that ignored it. All admin text now scales together as designed ([grav-plugin-admin2#11](https://github.com/getgrav/grav-plugin-admin2/issues/11)).
    * **Admin now boots in the user's preferred language.** A pre-existing bug had the i18n store loading without `adminLanguage`, so the admin always booted in English regardless of the user's saved preference until they revisited Settings. Non-English users may now see translation gaps they never noticed before — those keys are being filled iteratively.
    * **Language change just before logout now persists.** Picking a new admin language and clicking Sign Out within ~200 ms used to lose the change — the debounced PATCH fired after auth had been cleared and silently failed. The pending-preferences queue is now flushed before the logout call, and language changes bypass the debounce entirely.
    * **`/translations/{lang}` requests for non-content-language locales now return the right strings.** Caused by a related server-side validation bug — see grav-plugin-api 1.0.0-rc.8.
    * **Sidebar reappears at desktop sizes in RTL.** The initial RTL pass paired the mobile slide-off translate with an `rtl:` variant whose `[dir="rtl"]` attribute selector outranked the `lg:translate-x-0` desktop rule, so at lg+ in RTL the sidebar stayed pushed off-screen. The slide-off is now scoped to `max-lg:` so it only applies on small screens.
    * **Split-button corners now flip correctly in RTL.** The Add Page / Save / plugin-action split buttons used physical `rounded-r-*` / `rounded-l-*` so in Arabic and Hebrew the two halves stayed rounded on the wrong sides and the seam looked off. They use logical `rounded-s-*` / `rounded-e-*` now, and their dropdown menus anchor to the inline-end side so they open under the chevron in both directions.
    * **CodeMirror panels stay LTR in RTL admin languages.** The shared MarkdownEditor and CodeEditor wrappers used by every code-style field now explicitly pin `dir="ltr"` so the gutter, line numbers, and caret movement work as expected when the admin UI runs RTL. Markdown source and code never reverse. Requires grav-plugin-editor-pro ≥ 2.0.6.
1. [](#improved)
    * **Toast notifications across the admin are now translated.** Save / delete / move / reorder / install / update / theme-activation / cache-clear / backup / GPM-refresh and the rest of the everyday toasts (~50 strings) used to be hardcoded English template literals. They now go through `i18n.t()` against a new `ADMIN_NEXT.TOASTS.*` namespace with ICU plural forms where it matters (e.g. "Uploaded 1 file" / "Uploaded 3 files"), and ship with Arabic and Hebrew translations covering all CLDR plural categories. Plugin authors should reuse these keys instead of inlining their own copies — see `docs/RTL.md`.
    * **Plugin RTL contract documented.** New `docs/RTL.md` covers the `window.__GRAV_I18N.dir` contract, `subscribe()` for live language switches, when to reach for Tailwind logical utilities vs `rtl:` pairs, the directional-icon convention, the "code stays LTR" rule, and the `[dir="rtl"]` specificity gotcha. Mirrored in the [admin-next integration skill](https://github.com/getgrav/grav-skills) so plugin authors find it.
    * **FontAwesome directional plugin icons mirror automatically in RTL.** `faIconClass()` in admin-next now appends a `.flip-rtl` utility class for icons whose meaning reverses with reading direction (`long-arrow-left`/`right`, `chevron-left`/`right`, `angle-left`/`right`, etc.). Plugins that ship next/previous icons in their GPM metadata get the right visual orientation in Arabic and Hebrew with no plugin-side changes.
    * **Configuration page header + "Info" config tab now translate.** Two leftover English literals — the big "Configuration" / "Configuration: {scope}" header on `/config/*` pages and the "Info" tab label — went through i18n now. New `ADMIN_NEXT.CONFIG.TITLE` / `TITLE_SCROLLED` keys plus a `PLUGIN_ADMIN.INFO` entry in en/ar/he. The auto-save "Failed to save X" fallback toast also gets a translated form label.
1. [](#improved)
    * **Many shell strings that were hardcoded English are now translated.** Sidebar nav items, settings-page section headings and toggle labels, environment switcher labels and toasts, dashboard stats and system-health widgets, page-creation form headings and toasts, and a handful of confirm-modal overrides. About 60 net-new i18n keys with Arabic and Hebrew translations.
    * **User edit page no longer shows two competing "Language" pickers.** The Grav user blueprint's `language` field (site content language preference) was visible alongside Settings → Admin Language and the two looked identical but did different things. The blueprint field is now suppressed in admin2; classic admin still shows it.

# v2.0.0-rc.7
## 05/14/2026

1. [](#new)
    * **UI preferences now sync across browsers and devices.** Appearance (color mode, accent, font, font size), pages defaults (view mode, items per page), language, and editor mode are saved to the user's account via the new `/admin-next/preferences/user` endpoint instead of localStorage-only. Logging in on another browser picks up your customizations automatically. localStorage is still used as a render-cache so the first paint matches your last-known accent without flashing the Grav default. Legacy localStorage preferences are auto-migrated on first boot after upgrade. Requires grav-plugin-api ≥ 1.0.0-rc.7.
    * **New "Site Defaults" section in Settings for super-admins.** Branding (logo type, text, custom light/dark images), default appearance/pages/language/editor preferences, site-wide editing behavior (auto-save, real-time collab), and menubar links — all editable from one place. Defaults apply to every user as the baseline; users can override the appearance/pages/language/editor pieces in their own preferences above, while the editing and menubar settings are site-wide only.
    * **Site-wide branding replaces per-client logo.** Custom logo (light + dark) and brand text now live in site config and apply to every admin user. Logo files upload through the API to `user://media/admin-next/`, cacheable as real assets, instead of being stored as base64 data URIs in localStorage. Falls back to the built-in Grav logo when nothing is configured.
1. [](#improved)
    * **Cross-instance preference updates without a hard refresh.** Settings changed in one browser propagate to other open windows on the next tab-focus, or via a 30-second background poll while a tab is visible. The poll skips refetches while the user has unsent changes pending so an in-flight slider drag isn't clobbered by a stale server snapshot. The same poll doubles as a session keep-alive — every fetch runs through the JWT freshness check, so idle tabs no longer drift into a logged-out state.
    * **Auto-save toggle, real-time collaboration toggle, and menubar links moved to site-wide configuration.** These were per-user preferences in the previous build; experience showed they make more sense as one decision the admin makes for the whole site. Existing per-user values from before this release are no longer applied — the super-admin sets the site value once for everyone.
    * **Pages default view (Tree/List/Columns) now follows you across devices.** Was a device-local preference; now stored on your user account alongside items-per-page.
    * **Preferences are saved even if you close the tab mid-edit.** Debounced PATCHes that hadn't flushed yet are sent via `fetch(keepalive: true)` on `pagehide`/`visibilitychange`, so changing a font and immediately closing the window no longer loses the change.

# v2.0.0-rc.6
## 05/13/2026

1. [](#new)
    * **Array fields can now constrain rows to a fixed list of options.** Set `create: false` on an array field with `data-options@` and each row renders as a dropdown instead of a free-form input. The "Add item" button hides once every option is already in the list.
    * **Tools → Logs viewer can now switch between log files.** Plugins that subscribe to the new `onApiLogFiles` event in the API plugin (rsync, etc.) get their log file listed in a selector alongside `grav.log`, `email.log`, and `scheduler.log`. The selector is hidden on default installs where only the core logs exist. Requires grav-plugin-api ≥ 1.0.0-rc.6.
    * **Appearance settings now include a Font Size option.** Sits alongside Color Mode, Accent Color, and Font, with Small, Normal, Large, and X-Large presets that scale the root font size via a CSS variable so all rem-based UI scales together ([grav-plugin-admin2#11](https://github.com/getgrav/grav-plugin-admin2/issues/11)).
1. [](#bugfix)
    * **Add Page form picks the right numeric prefix for new pages.** The form always sent `order: 1`, so creating a child under a folder whose siblings were unprefixed still produced `01.foo/`, and adding to an already-ordered group (`01..03`) would collide on `01` instead of becoming `04`. The form now asks the API for `order: "auto"` and the server scans the parent's siblings to pick the next free number (or omit the prefix when no sibling uses one), matching admin-classic's add-page behavior. Requires grav-plugin-api ≥ 1.0.0-rc.6.
1. [](#improved)
    * **Static assets now served directly by the webserver, not PHP.** All ~260 JS chunks, CSS, and fonts in the SPA bundle are loaded directly from `user/plugins/admin2/app/` via Apache/LiteSpeed/Caddy/Nginx, the same way admin-classic has always served its assets. The previous design routed every chunk request through `index.php` and a per-site materialized copy in `cache/`, which tripped per-account concurrent-PHP-process limits on shared hosting (typically LiteSpeed) and produced waves of `508 Loop Detected` errors on fresh installs (getgrav/grav#4080). The materialization codepath is gone; one shared plugin install now serves any number of sites with different routes or subfolder rootUrls. PHP handles only the SPA shell HTML and the once-a-minute `_app/version.json` poll.
    * Markdown editor now shows peer name labels next to cursors during collaborative editing, matching the labeled cursors editor-pro already renders.
    * **Collaborative editing is on by default.** Installing the sync plugin should mean live multi-peer editing "just works"; you no longer have to flip a hidden preference to enable it. Existing users who explicitly turned it off keep their setting. The page editor still degrades cleanly to solo mode when sync isn't installed or the handshake fails, so the default is safe everywhere.
    * **Users list and detail pages are usable without `api.users.read`.** Callers without the read permission used to 403 on `GET /users` and `GET /users/{me}`; the list now auto-filters to just the caller's own row and the self-edit path lets you save your own profile with only `api.access`. Sensitive fields (`access`, `state`) are stripped from the PATCH body and the Permissions section is hidden for non-managers, matching what the API has always enforced for self-edits. Requires grav-plugin-api ≥ 1.0.0-rc.6.
    * **User account form works on sites without admin-classic installed.** Grav core's `account.yaml` references `\Grav\Plugin\Admin\Admin::adminLanguages` and `::contentEditor` for the language and content-editor selects. Admin2 now substitutes those references when the class isn't loadable — English-only for the language picker, and the legacy `onAdminListContentEditors` event for the content-editor picker so editor-pro and other editor plugins still register themselves the way they always have.
1. [](#bugfix)
    * **Permission tri-state toggles on nested rows respond on first click.** Children of crudl permission groups (e.g. `User Accounts` → `Read`/`Update`/`Delete`/`List`) needed the parent row's toggle to be clicked once before any of the children would respond — initial-render handlers weren't binding through the recursive snippet. Rebuilt as a recursive component that takes the access tree as a prop, so each row's events bind on first mount.
    * **Changing a page's template no longer locks the editor in a sync-room reconnect loop.** The Expert-mode template select reseeded the new Y.Doc room with a stale `headerData.name`, which round-tripped through the snapshot applier and flipped the template back — restarting the cycle for thousands of API requests until the rate limiter kicked in. The seed now reflects the destination template, and the field keeps `headerData.name` in lockstep with `template`.
    * **Page editor mounts in solo mode when the collab handshake fails.** If `init` / `pull` return 403 (e.g. the user lacks `api.collab.read`), the content area used to hang on "Connecting to collaboration session…" forever. It now falls through to a single-user mount so the form is at least usable; the collab error still surfaces via the connection-status indicator.
    * **Mercure SSE reconnects after the subscriber JWT expires.** The hub closes the EventSource with 401 once the token baked into the URL expires, and the browser's built-in retry just replayed the dead token. The provider now re-mints the JWT proactively at ~80% of its TTL and reactively on a hard close, then re-opens both streams.
    * **Top progress bar slides cleanly without the visible backwards stutter.** The indeterminate bar shown during long-running dashboard actions ("Update All", Grav self-upgrade, backup) animated `translateX` as a percentage of the bar's own width while simultaneously pulsing the width from 30% → 60% → 30%. In the last quarter of each cycle the shrinking width made the same translateX percentage resolve to a smaller pixel offset, so the bar's left edge briefly moved leftward across about a quarter of the screen before snapping to the next cycle. The bar's width is now constant, so the slide is purely forward.
    * **Toggling Preview off no longer blanks the markdown editor.** The CodeMirror container was wrapped in `{#if showPreview}{:else}`, so toggling preview on unmounted the editor view entirely and toggling back created a fresh empty div. Form state was intact (a refresh restored the content), but the view was gone. Both panes now stay mounted and visibility toggles via CSS, preserving CodeMirror state, cursor position, undo history, and the collab binding ([grav-plugin-admin2#10](https://github.com/getgrav/grav-plugin-admin2/issues/10)).
    * **Radio and checkbox fields inside list items now pre-select from frontmatter.** All radios within a list item shared `name={field.name}`, collapsing every item's radio group into a single browser-level group so only one option could ever appear checked. Each FieldRenderer instance now owns its own radio group, and value comparison coerces both sides through `String()` so YAML integer values match string-coerced option values. Same fix applied to the checkbox block ([grav-plugin-admin2#13](https://github.com/getgrav/grav-plugin-admin2/issues/13)).
    * **Page editor no longer marks the form dirty on initial load.** The dirty tracker takes an immutable snapshot of the loaded header on mount and compares incoming field values against it via deep-equal, so mount-time onchange echoes from custom web components and array fields don't trip the unsaved-changes flag. `switchToNormal` no longer pre-seeds `headerChanges` with every parsed YAML key either, so toggling Expert to Normal on an unedited page stays clean ([grav-plugin-admin2#14](https://github.com/getgrav/grav-plugin-admin2/issues/14)).
    * **File-picker fields with a custom `folder:` no longer silently wipe their saved value.** The auto-clear effect that clears a field when its referenced file goes missing was using the current page's media context as the source of truth, but blueprint fields with a custom folder (`page://videos`, `@self/verter`, etc.) point at files that aren't in that context. The effect always saw the file as "missing" and called `onchange('')`, which tripped the dirty flag on load and would have wiped the value on save (silent data loss). The effect is now gated to only run when the field is bound to the page's own media ([grav-plugin-admin2#14](https://github.com/getgrav/grav-plugin-admin2/issues/14)).
    * **Colorpicker fields now honor `default:` from the blueprint.** The initial-color fallback chain only checked `value` then `placeholder`, skipping `default` entirely, so the swatch always landed on `#000000` regardless of what the blueprint specified. `field.default` now sits between `value` and `placeholder` in the fallback chain, matching the convention every other field component already follows ([grav-plugin-admin2#16](https://github.com/getgrav/grav-plugin-admin2/issues/16)).
    * **Modular child page editor no longer shows a phantom empty tab from `unset@: true` directives.** Themes like Typhoon that extend a parent blueprint and use `hero: unset@: true` to drop an inherited tab leave a placeholder field behind in the merged blueprint (the directive doesn't fully remove the entry). The tabs renderer was matching any entry with a `fields` array as a tab, so the placeholder rendered as a bare lowercase tab with unlabeled values. Tabs now require an explicit `type: tab`, or `fields` plus a title or label.

# v2.0.0-rc.5
## 05/08/2026

1. [](#new)
    * **Canonical `ICU.PLUGIN_ADMIN.*` vocabulary.** Ported every `PLUGIN_ADMIN.*` key referenced by core + 3rd-party blueprints into `languages/en.yaml` under the ICU namespace — 662 keys, covering ~600 admin-classic strings (verbatim port for term continuity) plus 60+ keys authored for net-new Grav 2 sections (Twig sandbox, `read_file()` constraints, scheduler advanced features, flex pages/users config). Admin2 is now self-sufficient for blueprint translation; admin classic no longer needs to be installed for blueprint labels and helps to render correctly. Requires grav-plugin-api ≥ 1.0.0-rc.5 for the matching ICU-first server-side resolver.
1. [](#improved)
    * **Blueprint help, section bodies, and `display` content render HTML.** Field `help:` text and section `text:`/`description:` blueprints now pass through `{@html}` so inline `<code>`, `<strong>`, etc. render as HTML instead of escaped text — matching admin classic. Same trust model as admin classic (blueprint YAML is server-controlled; not user-submitted). 28 field components updated.
    * **`SectionField` now renders `field.text` in addition to `field.description`.** Grav core blueprints use `text:` for section bodies (e.g. the `READ_FILE_SECTION_HELP` paragraph in `system/blueprints/config/security.yaml`), but the renderer was only checking `description`, so those bodies never appeared.
1. [](#tools)
    * **New `scripts/i18n-blueprint-audit.mjs`.** Two modes: the default mode lists every `PLUGIN_ADMIN.*` key referenced by blueprints and reports which are missing from admin2's lang file (with a paste-ready ICU emit option); `--hardcoded` finds blueprint props (`label/help/title/text/description/*_msg`) that hold a literal string instead of a translation key reference. Exits non-zero on missing/hardcoded hits — usable as a CI gate.

# v2.0.0-rc.4
## 05/06/2026

1. [](#bugfix)
    * **Sidebar version label refreshes after a Grav core upgrade.** Updating Grav from the GPM page used to leave the `Grav v…` line in the sidebar stuck at the previous version until the next full reload — only admin/admin2/api self-updates were re-fetching the user profile. The shell now also re-fetches when Grav itself is upgraded. Requires grav-plugin-api ≥ 1.0.0-rc.4.

# v2.0.0-rc.3
## 05/05/2026

1. [](#new)
    * **Color picker overhaul.** Replaced the bare HTML5 color input with a composable picker: saturation pad, hue + alpha sliders, hex input with arrow-key bumping, screen eyedropper, and a preset palette — themed to match admin-next light/dark. Set `alpha: false` on a `colorpicker` field in your blueprint to hide the alpha slider and emit strict 6-digit `#RRGGBB` (the Grav classic colorpicker convention).
1. [](#bugfix)
    * **Stand-alone `column` blueprint fields render their children.** Blueprints that use `type: column` outside a `columns` parent (e.g. the delivernext theme's `_ContentOptions`) used to drop through to the unknown-type debug renderer — field key, `column` type badge, empty textarea. They now render as a transparent group, matching admin-classic.
    * **Sidebar and top bar now stay pinned while editing long pages.** A destructive overflow rewrite in the editor was collapsing the admin shell so the whole layout scrolled with the content; the editor side has been fixed and the admin's flex shell is back to behaving as a fixed frame around a single scrolling content area (requires editor-pro ≥ 2.0.3).
    * **Segmented Yes/No toggles inside blueprint forms no longer punch through the sticky tab strip while scrolling.** The toggle now isolates its own stacking context so its `z-10` button labels can't bleed through pinned bars above them.

# v2.0.0-rc.2
## 05/05/2026

1. [](#bugfix)
    * **Blueprint `display` fields now render their HTML content.** A `type: display` field with HTML in `content:` (e.g. `<p>...</p><code>...</code>`) was being printed as escaped text in admin-next, while admin-classic has always rendered it as parsed HTML ([grav-plugin-admin2#4](https://github.com/getgrav/grav-plugin-admin2/issues/4)). The non-markdown branch of the renderer now uses `{@html}` to match classic behavior.
    * **No more solo→collab flash on the page editor.** When collab was enabled the content editor used to mount in solo mode, then tear down and remount once the room connected — flashing whatever the empty Yjs fragment showed in the meantime (often stale content from a prior session). The page editor now defers just the content field until the room is ready, leaving the rest of the form (title, header, taxonomy, etc.) interactive throughout. A short "Connecting…" placeholder shows in the content area while the room negotiates.
    * Requires grav-plugin-api ≥ 1.0.0-rc.2 for the related blueprint-resolver and page-tree-sort fixes (issues [#1](https://github.com/getgrav/grav-plugin-admin2/issues/1), [#3](https://github.com/getgrav/grav-plugin-admin2/issues/3), [#5](https://github.com/getgrav/grav-plugin-admin2/issues/5)). Requires grav-plugin-sync ≥ 1.0.1 for the storage-layout fix that keeps sync data out of `user/pages/`.

# v2.0.0-rc.1
## 05/03/2026

1. [](#bugfix)
    * **Static `.json` / `.xml` / `.rss` assets under the admin route now serve correctly.** SvelteKit polls `_app/version.json` every minute for hot-reload detection, and any plugin asset using one of those extensions ran into the same wall — Grav core strips known page extensions from the parsed route, so admin2's static-asset matcher was looking for a file with no extension and returning 404. Admin2 now reattaches the original extension before matching, leaving hashed `.js` chunks (and other already-extension-bearing paths) untouched.
    * Minor UI fixes

# v2.0.0-beta.17
## 04/28/2026

1. [](#bugfix)
    * **Fix: 500 errors when navigating after an Admin2 self-update.** Updating Admin2 used to leave the running tab pointing at bundle chunks that had just been overwritten on disk; clicking another page would surface a 500 in the toast until a manual browser reload. The admin now polls for new builds, converts the next navigation into a full page load when the bundle has changed, and hard-reloads immediately after Admin2 is updated so users don't have to wait.

# v2.0.0-beta.16
## 04/28/2026

1. [](#new)
    * **ICU MessageFormat translations via dual-namespace lookup.** Admin2 now looks up every translation key in two places, in order: `ICU.<key>` (passed through ICU MessageFormat — placeholders, plurals, select cases, number/date formatting), then `<key>` (returned raw, as a fallback for legacy strings). The contract is namespace-based, not content-based: a value is reformatted only when its key sits under `ICU.`, so plugins can ship a single language file that works on both Grav 1 / classic admin (which reads only the legacy block) and Grav 2 / Admin2 (which prefers the `ICU:` block when present). CLDR plural categories are applied per-locale automatically, so Polish, Czech, Russian, Arabic etc. get the right form without per-language code. Resolves [getgrav/grav#4064](https://github.com/getgrav/grav/issues/4064). See the [Admin2 Translations docs](https://learn.getgrav.org/2.0/plugins/admin-translations) for the full plugin-author guide.
    * **`languages/en.yaml` shipped with Admin2 plugin.** All `ADMIN_NEXT.*` strings now live in the Admin2 plugin under a root `ICU:` block, merged into Grav's standard language pipeline and served via `GET /api/v1/translations/{lang}`. The admin-next runtime keeps only a 4-key boot fallback (loading / sign-out / boot-failed / offline) for the brief window before the API responds. Plugins can contribute their own `ICU.PLUGIN_FOO.*` keys with no special build step or registration.
    * **Full ICU key coverage of the admin-next UI.** `languages/en.yaml` grew to ~780 strings — every previously-hardcoded toast message, button title, aria-label, placeholder, and inline label across the admin shell, blueprint forms, dashboard widgets, media manager, pages list, plugin / theme / user pages, settings, login / setup / forgot / reset, and tools tabs is now an `ICU.ADMIN_NEXT.*` key. New strings going forward are expected to ship as keys from the start (no English literals in source).
    * **`i18n.tHtml()` markdown renderer.** Companion to `i18n.t()` for paragraphs that need inline `**bold**` / `*italic*` / `` `code` `` / `[link](url)` — runs the translation through `marked.parseInline`, so each user-facing paragraph stays a single translatable string instead of being fragmented around `<strong>` / `<em>` / `<a>` tags. ICU placeholders run first, so `{name}` etc. work the same as in `t()`.
    * **`window.__GRAV_I18N` global bridge** — read-only frozen surface (`t`, `has`, `locale`, `subscribe`) for plugin web-component bundles (e.g. `editor-pro`, `ai-pro`) that aren't built against the admin-next runtime. Lets external bundles call into Admin2's translation cache and react to locale changes without their own i18n stack.
    * **Runtime humanize tracker** — `__GRAV_I18N_DEBUG.enable()` from the browser console (or `?i18n-debug=1` on the URL) logs every translation-key miss to a tracker readable via `__GRAV_I18N_DEBUG.report()` / `.misses()` / `.yaml()`. While debug is on, any humanize fallback is wrapped in `⟦…⟧` brackets so untranslated keys are visible directly in the rendered UI. Persists across reloads via `localStorage`.
    * **User edit page exposes the account-state toggle.** Grav core's `account.yaml` blueprint has no field for `state` (the `enabled` / `disabled` account flag), so admin-classic and admin-next both lacked a way to disable a user without hand-editing YAML. Admin2 now hooks `onApiBlueprintResolved` for the `account` template and injects a `state` select (Enabled / Disabled) directly after the title field, gated to managers (`api.users.write` / `api.super` / `admin.super`). The PATCH endpoint already enforced manager-only writes for `state` (post-GHSA-r945-h4vm-h736), so the field is consistent with the underlying authorization. New i18n keys: `ICU.ADMIN_NEXT.USERS.STATUS`, `ICU.ADMIN_NEXT.USERS.STATUS_HELP` (the existing `ICU.ADMIN_NEXT.ENABLED` / `DISABLED` are reused for option labels). Requires grav-plugin-api ≥ 1.0.0-beta.15 (which fires the event for the user blueprint).
    * **Configuration → Info filter.** The header filter input is now wired to the `Info` scope as well, so PHP settings can be searched the same way as System / Site / Security configuration. Typing into the box auto-expands any PHP Configuration section that contains a match (and hides those that don't), narrows the visible Server Info / PHP Extensions / Plugins / Themes cards to matching rows, and highlights the matching substring in yellow with `<mark>`. When the query has no hits in any panel a "No matches found" empty state is shown. Search is also case-insensitive and matches against keys, values, and section headings. New i18n key: `ICU.ADMIN_NEXT.CONFIG.NO_MATCHES_FOUND`.
    * **List-field filter now matches inside list items.** The blueprint filter previously only matched against field labels / help / name in `BlueprintField` definitions, so on `/admin/config/media` typing `jpg` (an item key) or `application/json` (a value inside a list row) returned an empty list field with no items. `ListField` now receives the active `filter` from the form-level filter input and hides items whose key and string-y values all fail to match. Matching items auto-expand so the matched content is visible immediately, and drag-reorder is suspended while the filter is active (visible-row indices don't map back to the underlying array). Clearing the filter restores the previous expand/collapse state.
2. [](#bugfix)
    * **2FA enrollment section now flips to "Finish enabling 2FA" immediately** after clicking *Enable 2FA*, instead of staying on the off-state until the page is reloaded. The `TwoFactorField` `$effect` that mirrors props into local stage was re-running when the in-flight `busy` flag flipped back to `false` and overwriting the freshly-set `pending` stage with `idle` (because the parent's `user.twofa_secret` prop only updates on enable/disable, not on generate). Effect now skips the `pending → idle` downgrade while we hold a locally-generated QR payload that the parent hasn't observed yet, so the QR + verification-code form appears the moment the secret is generated.
    * **AI Assistant popover sits above the floating-action-button layer.** The widget panel and the FABs both used `z-50`, and FABs rendered after the panel in DOM order — so when the AI Assistant chat was open, the AI Translate / AI Assistant FABs covered the popover's send button. Panel bumped to `z-[60]`. Fixes the unreachable "Send" control on the `Ask anything…` row.
    * **AI Assistant "Replace" now updates the editor under collaborative editing.** Page-edit's `grav:editor:insert-content` handler used to set `editorPro.value = newContent` directly, but Editor Pro's value setter early-returns when a Yjs fragment is bound (so routine prop syncs from peers can't wipe their pending edits). Result: `headerData.content` flipped to the AI output but the visible editor stayed on the previous text. Handler now calls the new `editorPro.replaceContent()` method when present, falling back to `value =` for older Editor Pro builds. Under collab the resulting `setContent` transaction propagates to peers via y-prosemirror. Requires grav-plugin-editor-pro ≥ 2.0.2.
    * **`Verify & Enable` 2FA button no longer renders as `Verify &amp; Enable`.** The i18n approval pipeline captured the literal markup source (`&amp;` — Svelte/HTML's encoded form of `&`) into `entry.text`, then the YAML emitter chose that over the corrected `entry.value` field for one key. Fixed in `languages/en.yaml` (and the upstream `languages-additions.yaml` artifact in admin-next).
    * **Typing inside an expanded list item no longer collapses it.** On `/admin/config/media` (and any blueprint with a list field) every keystroke in a child field round-tripped through `emitChange → onchange → parent → value prop`, where ListField's external-sync `$effect` saw the new value and re-parsed it into fresh items — minting new `id`s, breaking the keyed `{#each}` map (focused input unmounted → focus dropped → page scrolled to the next focusable target), and resetting `collapsed` to the field default. Symptom: opening "default" in Media Types and typing made the panel jump down the page and close. `emitChange()` now stamps `lastExternalJson` with the JSON it just emitted, so the round-trip prop change matches and the `$effect` skips reparsing. External value changes (page reload, undo, collab snapshot) still mint fresh items as before.

# v2.0.0-beta.15
## 04/26/2026

1. [](#new)
    * **Collapsible right rail on the page editor.** The right column on `/pages/edit/*` (Page Info + Translations + Page Media when no blueprint provides a `pagemedia` field) is now toggleable from the page-edit top action bar — between the page-navigator button and the Preview/Copy/Delete cluster. Collapsing fully removes the column (no reserved gutter), so the form fills the full available width; expanding restores the rail at its 280px width. Uses the Tabler `arrow-bar-left` / `arrow-bar-right` icons (inverse of the global sidebar toggle, since this rail closes to the right). State persists per-browser via the existing preferences store as `pageSidebarCollapsed`. Only renders at `lg+` widths — the rail is already a vertical stack on smaller breakpoints.
2. [](#improved)
    * **Mobile / narrow-viewport polish across admin-next.** First sweep through the admin shell to make every page usable down to phone widths without horizontal page scroll or overlapping controls. Concrete changes:
        * **App header** — `View site` collapses to its globe icon below `lg`, with `whitespace-nowrap` to prevent the previous "View / site" two-line wrap.
        * **Configuration page** — top-level scope tabs (System / Site / Media / Security / Info) drag-scroll horizontally instead of pushing the page wide; the wrapper finally has `min-w-0`. Below `sm` the Filter input drops to its own row above the tabs (`flex-col-reverse`) so the tabs aren't squeezed. Inside `TabsField` (side-tabs layout) the active-pane horizontal padding flattens to `py-4` on small screens (`p-4 → py-4 lg:p-4 lg:pl-6`), reclaiming ~32px of content width.
        * **Drag-scroll action** — new `$lib/utils/dragScroll.ts` Svelte action: pointer-drag (mouse / pen, leaves touch alone) with a 4px deadzone, captures pointer once dragging, swallows the trailing click so buttons inside the strip don't fire after a drag. Applied to ConfigNav and TabsField navs.
        * **Users / Plugins / Themes list pages** — single-tap on a row now navigates straight to the detail page when the `lg+` preview pane is hidden (`window.matchMedia('(min-width: 1024px)')`). Previous behavior (single-click selects, double-click opens) silently did nothing on narrow viewports because the preview was `hidden lg:block`.
        * **Plugin / Theme / User detail toolbars** — Update / Remove / Enable / Save / Activate buttons collapse to icon-only below `sm` (text wrapped in `hidden sm:inline`, `aria-label` + `title` for a11y). The header switches to `flex-col` below `sm` so the toolbar drops to its own row under the title block, and the toolbar is `flex-wrap justify-center` on small / `justify-end` on `sm+`. Theme info card and plugin info card stack the screenshot / icon above the description on small screens (`flex-col items-center` → `sm:flex-row sm:items-start`).
        * **Permissions field** — the three-state Allowed / Denied / Not-set picker is now icon-only at every breakpoint (`Check` / `Ban` / `Minus`, 14px). The text labels were too wide to keep three buttons + the action label on one row at `sm` widths.
        * **Pages list / tree views** — Status column is now a single `CircleCheck` (green) / `CircleDashed` (muted) icon in a `w-6` cell instead of the old `Published` / `Draft` text badge. Template column hides below `md`; Modified column hides below `sm`. Row gap dropped from `gap-4` to `gap-2`, row padding dropped from `px-4` to `px-2` below `sm`. The hover-only Delete button is absolute-positioned over the row instead of reserving a `w-10` column slot, so the title gets the freed width. Title row also got the missing `min-w-0` on the inner flex container so `truncate` actually shrinks the page name when long titles co-exist with translation badges (e.g. "Frameworks That Empower Product Teams" + EN/FR/DE).
        * **Pages toolbar search** — focusing the search input on small screens hides the trailing toolbar (language switcher, reorder, view modes) via Tailwind 4's `group-has-[input:focus]:hidden` and the search expands to fill the row, so there's actually room to type. At `sm+` everything stays side-by-side as before.
    * **Tabler-style sidebar icons.** The global sidebar's logout button now uses Tabler `logout` (door + outbound arrow) instead of Lucide `LogOut`, and the bottom-right sidebar collapse / expand toggle uses Tabler `arrow-bar-left` / `arrow-bar-right` instead of plain chevrons. SVGs are inlined (3 icons total) — no new icon dependency. Sized to 18px to read clearly against the sidebar background.
    * **Sidebar version label refreshes after a self-update.** Updating the Admin2 plugin from inside admin2 itself used to leave the bottom-of-sidebar `Admin v…` label showing the previous version until the next page reload — the on-disk `blueprints.yaml` was current, but `auth.adminVersion` (cached on the auth store from `GET /me`) was stale. The app shell now subscribes to `plugins:update:{admin,admin2,api}` invalidation events and re-fetches `/me` when any of them fires, so the label flips to the new version in place. Future plugin self-updates will refresh the label automatically.
3. [](#bugfix)
    * **Editor-pro toolbar pins correctly below the page tabs at every viewport size and row count.** Two issues were stacking up: (1) `StickyHeader.svelte` declared its `bind:this` refs (`headerEl` / `sentinel`) as plain locals rather than `$state`, so the `$effect`s gated on `if (!headerEl) return` ran once with `undefined`, bailed out, and never re-ran — meaning the `ResizeObserver` that publishes `--sticky-header-height` to the page never started, and that variable stayed at `0px`; (2) even with a correct page-header height, the editor toolbar and the blueprint tab strip both pinned at the same `top: var(--sticky-header-height)`, so when the editor-pro toolbar was wrapped to two rows on narrower viewports, its first row hid behind the tabs and only the second peeked below. `TabsField` now redefines `--sticky-header-height` for its own descendants to "inherited value + tab-strip height" (computed in JS — CSS rejects `--x: calc(var(--x) + N)` as a self-referential cycle and would resolve to the guaranteed-invalid value), so any sticky element nested inside the tabs (the editor toolbar, or future nested sticky bars) automatically pins below the tabs without having to know about them. The reapply runs on tab-strip resize and on style mutations of the host that defines the variable, so the offset tracks the page header's expanded↔compact animation. Editor-pro itself drops its JS-driven `position: fixed` fallback when no `overflow: hidden` ancestor blocks sticky and uses pure `position: sticky; top: var(--sticky-header-height)`, so 1-row and 2-row toolbar layouts compose identically with the stack — no per-frame layout reads on scroll. Requires grav-plugin-editor-pro ≥ today's tip.
    * **Page-list row double-click no longer drags a text selection into the destination page.** Double-clicking a page row in the Miller view to open the page-edit detail used to cause every text node on the destination to render with the browser-default text selection highlight applied — the second mousedown selected the row label as a "word/paragraph" and the selection persisted across navigation. The Miller row now `preventDefault`s the second mousedown (so `e.detail > 1` won't initiate text selection) without affecting the single-click path, and the dblclick handler also clears any straggling range before navigating, so the destination page starts clean.

# v2.0.0-beta.14
## 04/25/2026

1. [](#improved)
    * **"Update All" toasts now expand failure reasons inline** instead of just listing slugs. Bulk update on the dashboard, the plugins page, and the themes page used to render `"Updated 3, failed 2: foo, bar"` — leaving the actual constraint (Grav too old, PHP too old, conflicting plugin version) buried in the network panel. Each failed package's reason now appears on its own line under the count: `"foo: One of the packages require Grav >=2.0.0-beta.2. Please update Grav to the latest release."` `UpdateAllResult` also gains `skipped[]` (packages brought current as a cascade dep of an earlier iteration in the same batch) and `cascaded_dependencies[]` (slugs installed/updated as deps of others), surfaced from the new bulk-update dependency resolution. Requires grav-plugin-api ≥ beta.14.

# v2.0.0-beta.13
## 04/25/2026

1. [](#new)
    * **Customizable dashboard.** The dashboard is now a 4-column responsive grid where every widget can be reordered, resized, hidden, or restored. Click the **Customize** pencil in the dashboard header to enter edit mode: each widget grows a small toolbar with a drag handle, a size picker (`SM` / `MD` / `LG` / `XL` per the widget's allowed sizes), and a hide toggle; an "Add a widget" tile lets you bring back hidden ones. Saved per-user via `PATCH /dashboard/layout`. Super-admins additionally get a **Save as site default** action that stamps the layout for everyone via `PATCH /dashboard/site-layout` — site-hidden widgets stay hidden for non-super users and cannot be re-enabled per-user. Three built-in presets are accessible from the customize toolbar:
    * **Default** — balanced layout: stats (full width), Page Views + System Health, Recent Pages + Top Pages + Backups, Notifications + News Feed.
    * **Minimal** — stats + recent pages only.
    * **Compact** — every widget at its smallest supported size.
    Widget sizes are now horizontal-only (column counts), so a smaller widget hugs its content height instead of being padded out to a row span. The grid uses `auto-rows-min` and each widget container is `h-full`, so widgets in the same row align cleanly to the tallest. A new **`xl`** size (full 4-column width) joins `xs` / `sm` / `md` / `lg` (1, 1, 2, 3 columns). Plugin-contributed widgets are picked up via the API's `onApiDashboardWidgets` event with no client changes — they appear in the picker and the customize-mode size selector automatically. Requires grav-plugin-api ≥ beta.14.
    * **Notifications widget rewrite (v2 schema)** — the Notifications widget now renders structured payloads from `https://getgrav.org/notifications2.json` instead of the v1 "embedded HTML in `message`" dump. `promo` notifications render as a gradient card at the top of the widget (image / title, markdown message, action button — accent color picked from `purple` / `blue` / `teal` / `amber` / `rose`), and `info` / `notice` / `warning` items render as a clean row with an emoji icon, optional bold title, markdown-rendered message, and a relative date. Messages support inline bold / italic / code / links via `marked` (existing dep — no new dependencies); links open in a new tab. The TopBanner (top-of-dashboard banner for `top`-located notifications) was rewritten the same way, replacing the previous `{@html message}` dump with a structured icon + title + message + action layout that matches the rest of the admin design language. Auto-rotates between multiple banners with prev/next controls and dismiss; rotation pauses on hover.
    * **Password strength meter + requirements modal** on every password entry surface — first-run setup, password reset, new-user creation, and the user profile edit form. Reads the configured `system.pwd_regex` (or the new optional `system.pwd_rules` list of labeled rules) via `GET /auth/password-policy` and renders a live rule checklist plus a single horizontal meter. Color flips to green only when every required rule passes (so the user knows "this will submit"); fill percentage keeps climbing with a lightweight entropy score, so a barely-passing password sits mid-green and a long, diverse one pushes to full. A small `Requirements` hint button next to the field opens a modal listing each rule with live met/unmet indicators. The setup-status endpoint piggybacks the policy so `/setup` gets it in one round-trip; all three legacy flows cache the policy via a shared Svelte store. Includes a reveal (eye-icon) toggle on every password field. Requires grav-plugin-api ≥ beta.13.
    * **Real-time collaborative editing on pages**, opt-in via Settings → Editing → "Real-time Collaboration". Multiple users can edit the same page simultaneously and see each other's changes character-by-character, with named cursors in the content editor and live presence avatars in the topbar. The whole blueprint is mirrored into a shared Yjs document (not just the markdown body) so concurrent edits to title, taxonomy, options-tab fields, etc. all merge cleanly per-key — long-form text fields (markdown / textarea / yaml / editor) flow through `Y.Text` for character-level CRDT, while toggles, selects and dates use last-write-wins on the enclosing `Y.Map`. The transport is capability-driven: the client probes `GET /sync/capabilities` and prefers `MercureProvider` (sub-100ms SSE) when the server advertises a Mercure hub, falling back to `PollingProvider` (1-second short-poll) otherwise. Editor integration uses y-prosemirror for editor-pro and y-codemirror.next for the markdown CodeMirror; both share the same Y.Doc as the form binding so every editor sees a single source of truth. Requires grav-plugin-api ≥ beta.13, grav-plugin-sync ≥ 1.0, grav-plugin-editor-pro ≥ 2.0.1, and (optionally for low-latency) grav-plugin-sync-mercure.
    * **Page-editor presence + Normal/Expert toggle relocated to the global topbar.** The page edit toolbar was visibly cramped on standard 13–14" laptops: the per-page actions (history, language, drafts/published, page navigator, copy/delete, save/save-as) plus the collab presence cluster and the editor-mode segmented control were fighting for the same row. Presence (user avatars + sync status badge) now sits to the right of the environment selector at the top of the app shell, where it's globally visible and matches the global nature of "who else is here." The Normal/Expert pill moves up next to the View site button — close to the other top-of-window editing chrome and out of the per-page button row. Both slots are populated only by the page edit route (via a small `pageEditorBar` Svelte 5 store) and clear on route teardown so the topbar reverts to its plain shape elsewhere in the admin.
2. [](#improved)
    * **Refresh button force-refreshes notifications and feed caches.** The dashboard's Refresh button (the `RefreshCw` action in the header) now passes `?force=true` to `/dashboard/notifications` and `/dashboard/feed` in addition to the GPM cache flush — so you can immediately pick up a freshly-deployed notification without waiting up to 30 minutes for the per-user cache to expire. Background polls and post-mutation invalidation reloads still use the cached path, so the network footprint of normal use is unchanged. Pairs with the new `notifications2` endpoint on getgrav.org.
3. [](#bugfix)
    * Mixed editor types (the built-in CodeMirror markdown editor vs a custom field like editor-pro) in the same collab session no longer silently split-brain the content. Their underlying CRDT shapes (`Y.Text` vs `Y.XmlFragment`) live in the same `Y.Doc` but don't cross-sync at the character level — a CodeMirror peer's keystrokes never reach the editor-pro peer's TipTap doc and vice-versa. The page editor now arbitrates a first-joiner-wins lock: each peer's editor type ships in the presence heartbeat, the server tracks the original `joinedAt` per peer (preserved across heartbeats), and later joiners with a different editor get a small notice plus a CodeMirror **read-only viewer** in place of their normal content editor. The viewer binds to the same `Y.Text` the form binding uses, so the lock owner's edits stream in live — whether they're typing in CodeMirror (yCollab writes Y.Text directly) or in editor-pro (TipTap's `onUpdate` re-renders markdown, which admin-next diffs into Y.Text). Locked-out users can watch the page evolve in real-time, just not write to it. Window-close / tab-close fires the presence-leave via `keepalive` fetch (`pagehide` listener) so the lock releases within a second of the owner closing their tab rather than waiting up to 30s for the TTL — no ghost locks. Title, options, taxonomies and the rest of the blueprint stay editable for the locked-out user. Requires grav-plugin-sync ≥ today's tip.
    * List/array fields (tags, taxonomies, multi-selects, etc.) now CRDT-merge concurrent additions instead of last-write-wins clobbering them. Two users adding tags to the same page would previously each call `pushLocal` with their own local array — whichever got serialized last won, and the other user's tag silently disappeared on the next sync. The shared form binding now stores arrays as `Y.Array` and `pushLocal` runs a multiset diff so items present in old-but-not-new get deleted, items present in new-but-not-old get appended (with duplicate handling via sentinel marking). Pure reorders and arrays of objects (repeater rows) still wholesale-replace — a per-item refactor on the field-component side is the path forward for those, but the storage shape is now correct for it. Affects every list/array field surfaced through the page editor's blueprint form when collab is enabled.
    * Two users opening the same fresh page at the same time no longer end up with doubled-up content. With the live edit feature on, both browsers would observe an empty Yjs document locally, push their own seed update, and the server would land both copies into the log — for a `Y.Text` field that meant the title and body got duplicated (`"HelloHello"`-style). The sync substrate now arbitrates under an exclusive file lock: a new `POST /sync/pages/{route}/init` endpoint accepts a seed only when the log is empty, and admin-next builds its seed in a throwaway `Y.Doc` so the live document isn't touched until the server confirms a win. Losers receive the canonical state inline, so the second tab catches up in the same request without an extra pull. Requires grav-plugin-sync ≥ today's tip.
    * Cmd-Z / Cmd-Y / the toolbar undo+redo buttons in the markdown CodeMirror editor no longer roll back peer edits when collaborative editing is active. The CodeMirror `history()` extension and `historyKeymap` operate on CM transactions, which include remote ops applied by `yCollab` — so an undo there could erase a co-editor's keystrokes. The editor now substitutes an explicit `Y.UndoManager(yText)` (passed to `yCollab` as the `undoManager` option, with `yUndoManagerKeymap` taking over Cmd-Z bindings) when a shared `Y.Text` is supplied; the toolbar undo/redo also dispatches against that manager. y-codemirror.next's view plugin registers its sync-config origin as the only tracked origin, so peer edits (which arrive with a different origin) are excluded from the undo stack by construction. Pairs with the equivalent fix on the editor-pro side. Requires grav-plugin-editor-pro ≥ 2.0.1.
    * Plugin / theme / config / user / flex-object detail pages no longer return a spurious `409 Conflict` ("Configuration was modified elsewhere. Please reload.") on the first save when the admin sits behind Apache + mod_deflate (or an nginx build with gzip/br). The compression filter weakens the `ETag` response header by appending `-gzip` (or `-br`) to mark it as a compressed variant — but the client echoes that suffixed value back in the next `If-Match`, and PATCH responses (uncompressed) generate the bare hash, so the strict comparison always failed. The API's `validateEtag()` now strips transport suffixes (`-gzip`, `;gzip`, `-br`, `-deflate`) and weak-validator markers (`W/`) before comparing; admin-next also normalizes ETags at extraction time via a shared `extractEtag()` helper. Invisible locally (`php -S`, MAMP) — only repros behind compressing reverse proxies. Requires grav-plugin-api ≥ beta.13.
    * User listing no longer surfaces phantom entries for stray files in `user/accounts/`. Grav's Flex `FileStorage::buildIndex()` indexes every file in the accounts folder without filtering by extension, so backup/snapshot files dropped by other plugins (e.g. revisions-pro's `.rev` snapshots) showed up as clickable "users" in the Users list. `UsersController::indexViaFlex` now constrains the collection to keys matching the username pattern `[a-z0-9_-]+` before search/sort/pagination run.
    * Blueprint password fields in the user profile edit form now render with the strength meter + requirements hint (previously rendered as a plain password input via `TextField`). Size prop is honored so the password input matches the width of neighbouring text inputs.
    * Mutation requests (`DELETE`, `PATCH`, `PUT`) no longer hard-fail on shared-hosting nginx configurations that 405 non-standard verbs at the edge. The API client now detects a 405 on a mutation verb, flips a `sessionStorage` flag, and transparently retries the request as `POST + X-HTTP-Method-Override: <method>`; subsequent requests in the same session skip the failed first attempt and use the compatible path directly. Session-scoped so a deploy swap or new sign-in re-detects from scratch. Requires grav-plugin-api ≥ beta.13 for the server-side rewrite middleware.
    * Theme / plugin / user blueprint `type: file` fields now upload to the location declared by the blueprint's `destination:` property (e.g. `theme://images/logo`, `self@:images`, `user://assets`) instead of always routing through the page-media endpoint. The old path built URLs like `/pages//media` when the form had no owning page, which collapsed on the server and surfaced as a "network error" toast. `FileField` now reads `field.destination` and hands it to a new `POST /blueprint-upload` endpoint along with a `blueprintScope` context (set by the themes/plugins/users/config/pages routes so `self@:` resolves to the right owner). Requires grav-plugin-api ≥ beta.13.
    * File-field removal is now tied to the **save** commit instead of firing a `DELETE` on every ✕ click. Eager deletes left a confusing half-state: the file was gone from disk immediately, but the YAML still referenced it until save — so a reload (or a cancel) would show a broken entry whose image couldn't be retrieved. A new lightweight `formCommit` context lets `FileField` stage removed paths in a `pendingDeletes` set; the host route (themes/plugins/users/config) calls `formCommit.emit()` after a successful PATCH + fresh-config fetch, and only then does `FileField` fire the actual `DELETE /blueprint-upload` calls. Removing a file and then navigating away without saving leaves both the file and the reference intact, so reload restores the expected state.
    * Page-edit view no longer fires phantom `GET /pages//media` requests (404) before the home-alias redirect resolves. When the user lands on `/pages/edit/` without an explicit slug, `route` starts as `/`; the host page resolves the home alias and replaces the URL with the structural route (e.g. `/home`), but `PageMedia` was eagerly calling `getPageMedia('/')` in `onMount` during that window — producing `/pages//media` which nginx collapses to `/pages/media` and FastRoute mis-matches. `PageMedia` now has a `routeReady` guard (`route !== '' && route !== '/'`); the initial load is skipped until `route` flips to a concrete path, and a reactive `$effect` re-fires the load the moment it does. `getPageMedia` / `uploadPageMedia` / `deletePageMedia` also refuse empty routes at the API-client layer as a defense-in-depth.

# v2.0.0-beta.12
## 04/24/2026

1. [](#improved)
    * Require Login version `3.8.2` for security fixes

# v2.0.0-beta.11
## 04/22/2026

1. [](#new)
    * **Environment selector dropdown** in the app shell. The environment badge is now an interactive dropdown that lists every writable target: `Default` (base `user/config/`) and each existing `user/env/*` or legacy `user/<host>/` folder. Switching the selection persists per-user via scoped localStorage and drives a new `X-Config-Environment` header on every API request, so config/plugin/theme saves land exactly where you chose — no more invisible env folder auto-created from the hostname. The dropdown also offers an inline **Create env "<current-host>"…** action that calls `POST /system/environments` to create a fresh `user/env/<name>/config/` folder and switches the target to it; envs carrying existing overrides are flagged. Pairs with server-side differential saves: with an env selected, only the keys that differ from the effective base layer are written to that env's file, matching the hand-edit workflow instead of forking full copies. Requires grav-plugin-api ≥ beta.12.
2. [](#bugfix)
    * Config/plugin/user/page/flex-object detail pages no longer toast `"<Resource> changed elsewhere — save to overwrite or reload"` after every save. The server's `X-Invalidates` response header fires the matching subscriber inside the same `PATCH` that initiated the save, before `handleSave` has had a chance to clear `hasChanges`. The subscriber saw itself as dirty and showed the "out of sync" toast on top of the success toast. All five detail-route subscribers now pass `dirtyGuard: () => saving` (plus `autoSave.saving` where applicable) so the handler skips while our own save is in flight — other tabs saving the same resource still trigger the toast as intended.
    * Custom field web components rendered outside the page-edit route now have access to the active content language via `window.__GRAV_CONTENT_LANG`. Previously this global was only populated on `/pages/edit/*`, which pushed plugins (seo-magic et al.) into reaching for `localStorage.getItem('grav_admin_content_lang')` directly. That key is site-scoped (`grav_admin_content_lang::/<basePath>`) on sub-path installs, so the read returned empty and multi-language checks silently fell back to the default locale. `CustomFieldWrapper` now mirrors `contentLang.activeLang` to the global reactively, so every custom field site (plugin configs, themes, user profiles, flex-objects) gets the live value and picks up language switches without a page reload. Requires grav-plugin-seo-magic ≥ 7.0.0 (and similar) to consume.

# v2.0.0-beta.10
## 04/21/2026

1. [](#improved)
    * Page visibility signal in Tree, List, and Columns views switched from a 60% opacity dim on the title to a two-tone page/folder icon: **visible** pages use the accent color (matches the rest of the admin chrome), **non-visible** pages drop to the muted grey used for secondary text. Keeps titles at full contrast — the previous dim was hard to read against the dark background — while still giving an at-a-glance signal in the same spot readers already look. Miller's active-row white-on-accent treatment still wins when a row is selected.
    * Background refreshes now run **silently** across the admin. Previously, the dashboard's 60-second poll and every mutation-triggered refresh re-entered the same code path as the initial load — flipping the `loading` skeleton and resetting the number-tweens, so counters re-animated from zero and cards re-faded-in every minute (and every time a page was saved anywhere). Pages list / tree / columns views took the same approach: a save anywhere fired a `pages:*` event, and each view wiped its entire children cache, showed a skeleton, and refetched from scratch. Split into explicit "fresh load" vs "background refresh":
    * Dashboard: `loadDashboard({ silent })` — silent path skips the skeleton flip and the animation reset. The poll, all `pages:*` / `users:*` / `plugins:*` / `gpm:*` invalidations, and the post-Update-All / post-Upgrade-Grav refreshes all run silent. Only the first mount and the user-clicked **Refresh** button animate.
    * Tree view: cache-wipe refetch replaced with `silentRefresh(parentRoutes[])`. Uses the invalidation event's id (e.g. `pages:update:/blog/post-1`) to derive the parent route, then refetches just that parent's children into the cache — no `rootLoading` flip. Root is kept fresh as insurance. Tab-refocus silently refreshes all currently-cached parents instead of wiping them.
    * List view: `loadPages(silent)` — invalidations and focus events refetch the current page of results silently; no skeleton flip.
    * Miller (Columns) view: `silentRefreshColumn(parentRoute)` — refetches only the column(s) containing the affected page, preserving the user's selection trail and downstream columns. Previously, any mutation reset the view back to the root column.
    * Result: the dashboard no longer "re-animates" every minute, and the pages browser no longer flashes a skeleton when a page is saved elsewhere on the site.
2. [](#bugfix)
    * Plugin / theme installs now pull in missing blueprint dependencies automatically instead of silently installing only the requested package — e.g. installing `shortcode-ui` now also installs `shortcode-core` if it's missing, with each dependency surfacing as its own success toast ("Plugin '…' installed (dependency)") before the main package's toast. Dependency resolution runs server-side via `GPM::getDependencies()` (same path admin-classic uses, so version constraints and PHP/Grav requirements are checked); the new `dependencies: string[]` field on the `/gpm/install` and `/gpm/update` responses drives the UI side. Applies to `AddPluginModal`, `AddThemeModal`, and the update flow on plugin/theme list + detail pages. Failure modes (needing a newer Grav core, a newer PHP version, an incompatible version constraint, or a mid-install failure after some deps already succeeded) now surface the API's error detail in the toast instead of a generic "Failed to install" message, so users can see exactly why the install stopped and what partial state the system is in. Requires grav-plugin-api ≥ beta.10.
    * Self-hosted font files (`/fonts/*.ttf`) are now served correctly from the admin2 route. The static-asset gate in `admin2.php` previously only intercepted `/_app/` — anything under `/fonts/` fell through to the SPA router and returned the HTML shell, so browsers reported `OTS parsing error: invalid sfntVersion` and the Google Sans option in Settings → Appearance silently fell back to Inter. The gate now also matches `/fonts/`, `/robots.txt`, and `/favicon.ico`, and the MIME map adds explicit `font/ttf` and `font/otf` handlers. The SPA shell declares an inline `<link rel="icon" href="data:,">` to silence the default browser favicon request.
    * Pages **Tree view** no longer crashes with `RangeError: Maximum call stack size exceeded` on sites where the home page has sub-pages. The tree's recursive `treeRow` snippet keyed its expansion/cache state off `page.route`, but the home page's public route is `/` — the same value used as the tree's root-parent marker, which is pre-seeded into `expandedRoutes` so the top-level children render on load. When home had any children, rendering its row satisfied `expandedRoutes.has('/')`, looked up `childrenCache['/']` (which holds the root-level page list — including home itself), and recursively rendered the same set of rows again, blowing the stack within a handful of frames. Identity keys inside the snippet now use `pageApiRoute(page)` (`raw_route || route`), so home is tracked as `/home` in the expansion and cache maps and can no longer collide with the root marker. Expanding home now correctly fetches and displays its children via `getChildren('/home')`.

# v2.0.0-beta.9
## 04/19/2026

1. [](#new)
    * Accent color **Custom** picker in Settings → Appearance — hue (0–360°) and saturation (0–100%) sliders let you dial in any brand color while the theme's lightness clamp keeps contrast consistent across light and dark modes. The gradient-filled sliders preview the result live; the panel auto-expands for users whose stored color doesn't match a preset.
    * Added **Grav** accent preset (hue 271 / sat 91 — the purple used on the new getgrav.org design) and promoted it to the default accent color for new installs.
    * **Font picker** in Settings → Appearance with five built-in variable typefaces: **Google Sans** (self-hosted, new default, matches the marketing site), Inter, Public Sans, Nunito Sans, Jost. Each option renders its label in its own typeface for live preview; the chosen font persists per-install alongside the other appearance preferences and applies globally via a `--font-sans` CSS variable.
2. [](#improved)
    * Dark-mode primary color is now rendered at Tailwind-500 lightness (L=65) instead of L=70 with a +8 saturation boost. Toggles, primary buttons, focus rings and every other `--primary`-driven element now match the canonical 500 shade of the chosen hue (e.g. Grav purple → ~#B166F8) instead of a slightly washed-out neon 400.
    * Dark-mode `--popover` token raised from `hsl(240 10% 3.9%)` (~#09090B, near-black) to `hsl(240 4.5% 14.5%)` so floating surfaces sit in the same grey family as cards and inputs. Fixes the visible inconsistency where custom dropdowns (Selectize, Pages picker, File picker, Icon picker, DateTime calendar, language switcher, cache-clear menu, floating widgets) rendered much darker than native `<select>` controls that used `bg-muted`.
    * Pages **columns (Miller) view** now surfaces per-page publish/visibility state at a glance: an inline amber **Draft** pill renders next to the title for unpublished pages, invisible pages dim to 60% opacity (consistent with Tree and List views), and the preview panel shows a **Visible** badge for pages that appear in nav alongside the existing Published/Draft and Has-children badges.
    * Tree and List views also dim invisible pages (those with `visible: false` in frontmatter or missing an order prefix) to 60% opacity on the title + route block. Composes naturally with the existing italic-muted styling for untranslated pages so the two signals remain distinct.
    * Page Info sidebar on the edit screen now updates immediately after saving a Published or Visible change — previously required a page reload to pick up the new value. Requires grav-plugin-api ≥ beta.9.
    * Draft / hidden pages in Tree, List, and Columns views now correctly report their published / visible state in the API response. Previously the flex-indexed listing endpoint returned stale "true" values so every draft looked published and every hidden page looked visible. Requires grav-plugin-api ≥ beta.9.
    * Dashboard **Refresh** button now flushes the GPM remote-manifest cache (equivalent to `bin/gpm index -f`), so clicking it picks up newly released plugin / theme / Grav versions instead of returning the stale local cache. The 60-second auto-poll and invalidation-triggered reloads still use the cached path.

# v2.0.0-beta.8
## 04/17/2026

1. [](#new)
    * **Copy page** restored in the Pages edit toolbar (parity with admin-classic). Duplicates the current page into the same parent — picks the next free `slug-N`, increments the trailing number in the title (or appends ` 2` if none), then navigates to the new page's edit screen.
2. [](#improved)
    * Pages edit toolbar is now responsive. Below `lg` (1024px) the Normal/Expert toggle, Save and Undo collapse to icon-only; Preview, Copy and Delete are always icon-only and sit to the left of the Normal/Expert toggle. Below `sm` (640px) the toolbar wraps onto its own row beneath the title so it stops crowding the page title on narrow viewports.
3. [](#bugfix)
    * Home page now works correctly in the Pages UI. All page list / tree / columns views, the page-navigator D-pad, and the edit screen address the home page by its structural `raw_route` (typically `/home`) instead of the public `/` alias that the API router doesn't match — fixes the empty preview in columns view and the "Failed to load page" error when editing Home. Direct navigation to `/pages/edit/` also resolves to the home page automatically.
    * Plugin and theme descriptions render inline markdown (links, bold, emphasis) in detail panels instead of showing raw `[text](url)` / `**bold**` syntax. Truncated list-card descriptions strip the markdown to plain text so the one-line summary stays readable. Uses the new `description_html` field from grav-plugin-api beta.8.
    * Pages with template-dependent shortcodes in their body (e.g. `[poll]`) no longer fail to load a preview in the Miller columns view. The page-summary API endpoint now falls back to plain-text when shortcode rendering throws (requires grav-plugin-api beta.8).

# v2.0.0-beta.7
## 04/17/2026

1. [](#new)
    * Symlink indicator in the Plugins and Themes listings — a small VS Code-style corner arrow (↳) renders to the right of each row (next to the Enabled / Disabled / Active pill) for any package installed via symlink, with a native `Symlinked` hover tooltip. Reads the new `is_symlink` field from grav-plugin-api beta.7.
    * Dashboard Updates card redesigned for hierarchy: prominent purple Grav-core callout (version arrow `v{current} → v{available}`, filled-purple **Upgrade Grav** button) sits above an amber package panel (per-row version chips, filled-amber **Update All** button). Distinct button colors differentiate core upgrades from routine package updates at a glance.
    * Grav core card degrades to an explanatory message ("installed via symlink — upgrade manually") and hides the upgrade button when `is_symlink` is reported by the API.
    * **View site** button restored in the top menubar (globe icon + "View site" + external-link glyph) — opens the Grav frontend (`auth.serverUrl`) in a new tab. Had been dropped during the auth transport refactor.
    * **Unsaved-changes indicator** restored and now uniform across every edit surface — a pulsing amber dot in a bordered pill sits in the toolbar whenever there are pending changes. Adopts the shared `UnsavedIndicator` tri-state (saving spinner / green "saved" check / amber pulsing dot) when auto-save is enabled. Wired up on: Pages edit, Config (system / site / media / security), Plugins config, Themes config, Users edit, Flex-objects edit, and the blueprint-mode Plugin page.
    * Pages listing now distinguishes "implicit default" pages (those stored as a bare `default.md` with no language-suffixed variant) from genuinely untranslated pages. Implicit defaults render in normal text with a muted default-language badge; only pages that have explicit translations but lack one for the active language are shown italic + muted. Badge highlighting uses the new `explicit_language_files` signal, so the active-lang badge stays muted when it's served by the `default.md` fallback and highlights only when there's a real `default.<lang>.md` on disk.
    * Miller / columns view reached feature parity with Tree and List: route paths now render below each page title, and translation badges render inline beside the title (same styling + highlighting rules).
    * Page editor Save-as-{lang} dropdown: when the page is a bare `default.md` and the chosen target matches the site's default language, the action now routes through the new `POST /pages/{route}/adopt-language` API — renaming the file in place instead of creating a duplicate `default.<lang>.md` alongside the original. The dropdown correctly surfaces "Save as {defaultLang}" even when Grav reports the default lang in `translated_languages` (it always does when `default.md` exists), using `explicit_language_files` to tell whether the real file exists.
    * Tree and List page views now perform **full-site search** against the server (`GET /pages?search=`) instead of only filtering the currently-visible rows. Previously both views were paginated / lazy-loaded and the search box could only match pages that had already been fetched, which made the search feel broken on large sites. When the search input is empty both views revert to their normal paginated / tree behavior; searches are debounced at 250ms and capped at 500 results.
2. [](#improved)
    * All package update and Grav upgrade actions (single-package update, Update All, Upgrade Grav) now require explicit confirmation through the shared `ConfirmModal`. Previously these fired immediately on button press, which is risky for destructive / long-running writes on a live site.
    * X-API-Token header is now the default JWT transport for all API calls, aligning with grav-plugin-api beta.7. Fixes login / reauth on FastCGI hosts (e.g. MAMP) that strip the `Authorization` header.

# v2.0.0-beta.6
## 04/16/2026

1. [](#new)
    * Updates control surface across the SPA: Dashboard "Updates" card gains an "Update All (N)" button and a prominent amber/orange "Upgrade Grav to vX" button (disabled + tooltip when Grav is installed as a symlink)
    * Plugins page: "Update All (N)" header action plus a per-row "Update to vX.Y" button in the detail panel
    * Plugin config page: amber "Update available" pill next to the version and an "Update to vX.Y" button in the action bar
    * Themes page + theme config page: mirrors the plugin update surface
    * Sidebar footer now shows the running `Grav vX` / `AdminN vX` versions next to the collapse chevron (admin2 injects both into `window.__GRAV_CONFIG__`)
2. [](#improved)
    * Confirmation prompts for updates route through the shared `ConfirmModal` (via `dialogs.confirm`), matching the rest of the SPA
    * Dashboard, Plugins, and Themes polling now reflects the refreshed updatable state immediately after any update / upgrade call
3. [](#bugfix)
    * `GET /gpm/updates` now counts Grav itself in `total`; the dashboard previously said "1 update available" when both a plugin and Grav core had pending releases

# v2.0.0-beta.5
## 04/16/2026

1. [](#new)
    * Server-side bootstrap hijack — frontend requests on sites with zero user accounts are now redirected to the admin route (parity with admin-classic), closing the window where a stranger could reach the admin before the site owner did
2. [](#improved)
    * All admin-next SPA `localStorage` keys (auth tokens, preferences, theme, content language, i18n cache) are now scoped by `__GRAV_CONFIG__.basePath` so multiple Grav installs on the same browser origin (e.g. `localhost/site-a`, `localhost/site-b`) no longer share or clobber each other's session and settings
    * Self-contained `anyUsersExist()` helper so the hijack does not require admin-classic to be installed
3. [](#bugfix)
    * No-user redirect now passes a route-local path to `Grav::redirect()` (the framework prepends the site root itself); previously double-prefixed on installs mounted under a subpath
    * No-user hijack excludes the API plugin's own route prefix so the SPA's `/auth/setup` probe can reach the API

# v2.0.0-beta.4
## 04/15/2026

1. [](#new)
    * Registers `site.login`, `admin.login`, `admin.super` permissions so the user-edit ACL UI works without admin-classic enabled
    * Contextual frontend launcher in the header — opens the current page (when editing) or the site root in a new tab
    * Compact `<UnsavedIndicator>` pill (pulsing amber dot for unsaved, green check for saved, spinner for saving) wired into every save-button view: pages, config, users, plugins, themes, flex-objects
    * Dashboard "Backups" card promoted to a full-width row with filename + "Pre-migration" badge for migration backups
    * Setup wizard route + login-page redirect when no user accounts exist
    * Reauth modal probes `/auth/setup` and bounces to the wizard when the underlying account no longer exists
2. [](#improved)
    * Permissions editor: scoped crowns (`admin.super` → `admin.*` only, `api.super` → `api.*` only), section badges ("Admin Classic is deprecated in Grav 2.0", "API & Admin2 Access"), Admin section collapsed by default
    * Page navigation prefers the API's new `raw_route` so home-page editing resolves to `/home` instead of failing on `/`
    * Brightened dark-mode `--popover` token so dropdowns no longer read as near-black against the slate UI
    * Top Pages widened to `lg:col-span-2` to balance the dashboard grid after Backups moved out
3. [](#bugfix)
    * Edit-page navigation no longer 404s on the home page

# v2.0.0-beta.3
## 04/15/2026

1. [](#new)
    * Support for first user creation

# v2.0.0-beta.2
## 04/15/2026

1. [](#bugfix)
    * Fixed dynamic path issue

# v2.0.0-beta.1
## 04/14/2026

1. [](#new)
    * Initial alpha release
    * SvelteKit single-page application served from `app/` directory
    * PHP wrapper serves static assets and SPA shell, injects runtime config via `window.__GRAV_CONFIG__`
    * Route configurable via `plugins.admin2.route` (defaults to `/admin2`)
    * All data operations routed through the Grav API plugin
    * `bin/build.sh` for building the sibling `grav-admin-next` SvelteKit project into this plugin
