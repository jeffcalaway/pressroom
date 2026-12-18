<p align="center"><img src="images/banner.png" alt="PressRoom: manage WordPress updates safely. Review updates, compare changes, and protect your workflow."></p>

<p align="center"><a href="https://github.com/jeffcalaway/pressroom/releases/latest"><b>Download PressRoom for Mac</b></a> · macOS 14 Sonoma or later</p>

---

PressRoom looks after the WordPress sites you build on your Mac. It finds what needs updating, applies updates one at a time with a safety net under each one, checks that your site still works afterward, and lets you undo anything with one click. **Workflows** turn your routine (check, update, test, approve, deploy) into steps PressRoom runs on every site at once. It can also compare your local site with staging or production, and find files left behind on your servers.

Everything happens on your Mac. There's no account, no subscription, and nothing is sent anywhere except the update checks WordPress already makes.

## Contents

- [Install](#install)
- [Your first project](#your-first-project)
- [What PressRoom does](#what-pressroom-does)
  - [Finding your way around](#finding-your-way-around)
  - [Projects and scans](#projects-and-scans)
  - [Groups](#groups)
  - [Selecting several projects](#selecting-several-projects)
  - [When you move your projects folder](#when-you-move-your-projects-folder)
  - [Updates](#updates)
  - [Saved licenses](#saved-licenses)
  - [Applying updates safely](#applying-updates-safely)
  - [Before-and-after screenshots](#before-and-after-screenshots)
  - [Compare environments](#compare-environments)
  - [File Audit: leftover files on your servers](#file-audit-leftover-files-on-your-servers)
  - [Debug log](#debug-log)
  - [Workflows](#workflows)
  - [Tips for trickier checks](#tips-for-trickier-checks)
  - [Activity](#activity)
  - [Notifications](#notifications)
  - [The menu bar icon](#the-menu-bar-icon)
  - [Settings](#settings)
  - [Keeping PressRoom up to date](#keeping-pressroom-up-to-date)
- [Privacy and safety](#privacy-and-safety)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Install

1. [Download the latest **PressRoom DMG**](https://github.com/jeffcalaway/pressroom/releases/latest) (the file ending in `.dmg`).
2. Open it. A window like this appears:

   <p align="center"><img src="images/installer.png" width="495" alt="The PressRoom installer window: PressRoom on the left, an arrow, and the Applications folder on the right"></p>

3. Drag **PressRoom** onto **Applications**.
4. Open PressRoom from your Applications folder (or Launchpad, or Spotlight).

**The first time you open it,** macOS shows a message titled **"PressRoom" Not Opened**, saying *Apple could not verify "PressRoom" is free of malware.* That's because PressRoom isn't registered with Apple's paid developer program, not because anything is wrong. To open it:

1. Click **Done**, not Move to Trash.
2. Open **System Settings › Privacy & Security**.
3. Scroll to the **Security** section near the bottom. Next to *"PressRoom" was blocked to protect your Mac*, click **Open Anyway**.
4. Enter your password or use Touch ID, then click **Open**.

Right-clicking the app and choosing Open doesn't skip this on recent versions of macOS; Open Anyway is the way.

You only need to do this once. After that, PressRoom opens normally and keeps itself up to date.

### What you'll need

- A Mac with **macOS 14 Sonoma** or later.
- WordPress sites on your Mac, run with **[Local](https://localwp.com)**, **[MAMP](https://www.mamp.info)**, **[FlyEnv](https://www.flyenv.com)**, or your own PHP and MySQL.
- **[WP-CLI](https://wp-cli.org)**. Local already includes it. If your Mac doesn't have it, PressRoom installs the official copy for its own use when you add a project (no password needed, and nothing else on your Mac changes).
- For the server features (File Audit, and comparing with staging or production): SSH access to your servers, and optionally a GitLab account.

## Your first project

The first time you open PressRoom, a short welcome introduces it: what it does, how updates work, and a few choices worth making up front (notifications, the menu bar icon, opening at login, and automatic updates). It then offers the **PressRoom Tour**: a guide's cursor sets PressRoom up while you watch, on a few made-up sites, the way a colleague would show you a first session. It adds the sites and groups a client's together, decides how a customized plugin should update, saves a premium plugin's license and adds it to a site in one click, picks the pages each update checks, runs an update (adding that license when the update needs it, catching a broken page, and undoing it in one click), reviews the before-and-after screenshots, cleans up a server's leftover files, compares local with production, and builds a workflow and runs it on every site. Each click lights up where it lands and each step says why in a sentence or two. Steps play on their own (choose Relaxed, Normal, or Brisk, or turn Autoplay off and press Next), Space pauses, Back plays a step again, and the milestones along the bottom jump to any part. When it ends, **Restart** plays it again on fresh made-up sites. It's entirely simulated (your projects, sites, servers, and settings aren't touched, and the made-up sites are deleted afterward), and you can leave it at any point. Take it again any time from **Settings › General › Feature tour** or **Help › PressRoom Tour**, or watch just one feature on its own with **Tour a Feature**; the welcome is under **Help › Welcome Tour**. The **?** in the bottom-right corner of each main screen plays just that screen's part.

<p align="center">
  <img src="images/onboarding-welcome.png" width="400" alt="The tour's first page: Welcome to PressRoom">
  <img src="images/onboarding-preferences.png" width="400" alt="The tour's Make it yours page: notifications, the menu bar icon, open at login, and automatic updates">
</p>

To add a project:

1. Click **Add Your First Project** at the end of the tour, or **Add Project** any time.
2. Choose the folder of a WordPress site on your Mac. PressRoom recognizes Local, MAMP, FlyEnv, and most other setups, and picks the PHP version your site actually uses.
3. If your Mac doesn't have WP-CLI, PressRoom downloads it for you. Then it tests the connection: it checks PHP, WP-CLI, your WordPress files, and the database, without changing anything. If something's off, it tells you what and how to fix it (for example, "Local's database isn't running, so start the site in Local").
4. Click **Add**. PressRoom scans the site and shows what's out of date.

That's it. Until you add one, PressRoom shows this:

<p align="center"><img src="images/welcome.png" width="820" alt="The Welcome screen with an Add Your First Project button"></p>

Every project you add appears in **Projects**, and the sidebar takes you everywhere else.

### Adding several sites at once

Have a folder full of sites? Click **Find Projects…** on the Projects page (or **File › Find Projects…**, ⇧⌘N) and choose **Sites in Local**, **Sites in FlyEnv**, or **Sites in a Folder…**, such as `~/Sites` or MAMP's `htdocs`. PressRoom finds every WordPress site there (looking two levels deep), detects each one's environment, and lists them with a switch each. Sites already in PressRoom are marked so they aren't added twice. Choose a **Group** to put them in, if you like, then click **Add**, and PressRoom scans each new project, a few at a time.

## What PressRoom does

### Finding your way around

- **The sidebar** has six places, each a keystroke away: **Projects** (⌘1), **Updates** (⌘2), **Workflows** (⌘3), **Licenses** (⌘4), **Activity** (⌘5), and **Settings** (⌘6). ⌃⌘S hides it.
- **A project's page** opens when you click a project. Its header has **Scan Project**, **Open Site**, **Run Workflow**, and **More**, and its tabs are **Overview**, **Updates**, **Environments** (Compare, Audit, and Debug Log for your local site and each server), **History** (past update runs, and what changed between scans), and **Settings**.
- **The menus** have the rest: **File › Add Project…** (⌘N), **Find Projects…** (⇧⌘N), **Import Workflows…**, and **Export All Workflows…**; **Project › Scan Project** (⌘R), **Scan All Projects** (⇧⌘R), **Update Projects…** (⇧⌘U), **All Servers**, and **Compare Two Addresses**; and **Help › Welcome Tour**, **PressRoom Tour**, **Tour a Feature**, and **Export Diagnostics…**.
- **Not sure how something works?** Click the **?** in the screen's bottom-right corner to watch it done on made-up sites.

### Projects and scans

A **scan** reads a site and lists its WordPress version, plugins, and themes, with what's out of date. Scans only read; they never change anything.

<p align="center"><img src="images/projects.png" width="820" alt="The Projects page: a summary of what needs attention, and every project with its environment, updates, and status"></p>

- Each project shows its health at a glance: up to date, updates waiting, or a problem to look at.
- PressRoom spots premium plugins whose license isn't active (ACF PRO, Gravity Forms, Elementor Pro, SearchWP, and more) and links straight to the right settings page in your site's admin.
- It notices plugins managed by Composer, files committed to Git, and plugins that need a newer PHP or WordPress, and says so before you try to update them.
- For plugins and themes Composer installs, it asks Composer itself for newer versions (`composer outdated`), so private packages WordPress can't see are covered too. Each shows its version and the one available, or **Up to date**, and the **Composer** list on the Updates tab counts what was found. Apply them with Composer, then scan again.
- **Scan All** on the Updates page scans every project at once, with a progress card for each.
- **Scheduled scans** do it for you. Click **Schedule Scans…** on the Updates page (or open **Settings › Schedules**), turn the schedule on, and choose every day, weekdays, or once a week, at an hour. Each project follows that shared schedule, gets its own, or is left out, in the same window or in the project's **Settings**. Schedules run while PressRoom is open (its menu bar icon is enough); one missed while your Mac slept runs when it wakes, and each run sends one notification summing up what it found. Turn on **Open at login** so they keep running after a restart.

### Groups

Keep related projects together, such as one client's sites, or a team's. Click **New Group** on the Projects page, type its name, and drag projects onto it (or right-click a project and choose **Move to Group**). You can also pick a group when you add a project, or in its **Settings**.

- Each group sits in its own card, edged in its color. Choose **Top** or **Bottom** beside **Groups** to place them above or below the projects outside them.
- Click a group to fold it away; its header still says how many projects it has and how many need attention.
- Drag projects and groups into any order. Dragging switches **Sort by** to **Your order**; other orders sort the projects inside each group.
- Click a group's color square to recolor it: one of the presets, any hex code (such as `#E0563B`), or a color from the color picker. Its menu renames it, scans its projects, or deletes it (its projects stay, in no group).
- PressRoom remembers your groups, their order, and which are folded, even after you quit.

### Selecting several projects

Click **Select** on the Projects page (or ⌘-click a project) to pick several projects and act on them together. Click projects to check them, ⇧-click to pick everything in between, check a group's box to pick all its projects, or press ⌘A for all of them. The bar at the bottom then lets you:

- **Update** just those projects, one at a time, with the usual safety net. The button shows how many of them have updates waiting.
- Put them in a **New Group**, or **Move to Group** together (or take them out of their groups).
- **Run Workflow** on just those projects: pick one of your saved [workflows](#workflows).
- **Scan** them, or remove them from PressRoom (the trash button). Removing never touches their files.

Click **Done** or press Esc to stop. Dragging a selected project moves all of them.

### When you move your projects folder

If a project's folder is no longer where PressRoom expects it (say you moved or renamed your Sites folder), the project shows **Folder not found** and the Projects page offers **Find Moved Projects…**. Choose the folder your sites are in now, and PressRoom finds each missing project there by its folder's name and shows where it is now and which environment runs it. Click **Update Projects** to move them all at once, keeping their settings, groups, and history. For just one project, use **Locate Folder…** on its Overview or in its right-click menu, or **Change…** beside its folder in **Settings**.

Click a project to open it. **Overview** shows what's waiting and anything that needs you first, like a license to activate:

<p align="center"><img src="images/project-overview.png" width="820" alt="A project's Overview: four updates available, a plugin that needs a license, and the last scan"></p>

### Updates

The **Updates** page lists everything that can be updated across all your projects, and each project's **Updates** tab lists its own:

<p align="center"><img src="images/project-updates.png" width="820" alt="A project's Updates tab: WordPress, two plugins, and a theme with updates, one needing a ZIP and a license"></p>

Click any plugin or theme to choose how it should be handled:

- **Update Normally:** PressRoom updates it from WordPress.org or the plugin's own update service.
- **Never Update:** for plugins you've customized or need to keep on a certain version. PressRoom won't touch them, ever.
- **Require Manual Package:** for plugins you download yourself. PressRoom asks for the ZIP and checks it's the right plugin and a newer version before installing it.

**One method and one ZIP for every project.** Turn on **Same for every project** under a plugin's update methods, and the method you choose, and its ZIP, apply to every project with that plugin. For plugins like WP All Import Pro, set **Require Manual Package** once and prepare the ZIP once. Sites whose own license is active still update normally, and any project can choose a method of its own. A shared ZIP is used only where it's newer than the installed version, so an old one is never reinstalled. When a new version comes out, the Updates page's **Shared ZIPs** card readies it in every project with one **Choose ZIP…**, and a ZIP you prepare for one project is offered to the other projects it would update. PressRoom keeps its own copy of shared ZIPs, so clearing your Downloads folder doesn't break them.

You can leave a note on any plugin (for example, "Don't update past 6.2: breaks the booking form"), and PressRoom shows it wherever that plugin appears.

In a hurry? **Right-click** a plugin or theme on the Updates page or a project's Updates tab and choose its update method for that project straight from the menu. Plugins installed by Composer, symlinked ones, must-use plugins, and drop-ins say why theirs can't change.

**See what an update changes first.** A plugin with an update has a **Changelog** section in its details: click **Show Changelog** to see the releases the update brings as a timeline, with a summary of how many there are and what they add, fix, or remove, each release's date, and each note tagged (Added, Fixed, Security, and so on). The newest releases show first, and the rest, and the versions you already have, are a click away. PressRoom gets them the way WordPress's **View details** link does, so premium plugins whose vendors answer there (Gravity Forms and its add-ons, ACF PRO, Rank Math PRO, SearchWP, WP All Import Pro, and more) show theirs too. For a Composer update, PressRoom downloads the new release with Composer and reads the changelog it ships. If a plugin doesn't provide one, **Open in WordPress** takes you to its details page on your local site.

**Updates your local site can't see.** Some premium plugins, such as Rank Math PRO, report updates only where their license is active, and their licenses often can't be active on both production and your local copy. Turn on **Updates from another environment** in a project's **Settings** and choose a server from its `wp-cli.yml` (production is suggested). Each scan then also reads that server's plugins and themes over SSH, and lists updates your local site doesn't see as **Needs update ZIP**, saying where they were reported. Nothing on the server changes: PressRoom reads what the server's own update check found and doesn't refresh it. Download the ZIP from the vendor and prepare it in the plugin's details, or the update run pauses and asks for it.

<p align="center"><img src="images/update-policy.png" width="600" alt="A plugin's details: its note, versions, update source, and the update method to choose"></p>

### Saved licenses

Save a premium plugin's license once, and add it to any project's site in a click. Open **Licenses** in the sidebar and click **Save a License**: choose the plugin (PressRoom lists the premium plugins it found in your projects first), paste the key, and choose which projects may use it. Optional details help you find and renew it: **Tags** (type one and press Return; tags you've used before are suggested, the Licenses page filters by them, and right-clicking one changes its color or deletes it), the **Vendor account** you sign in with on the vendor's website, the **Vendor website** itself (linked from the license), an expiry date, and how many sites it covers.

When a project's plugin needs its license and it may use one you saved, PressRoom asks, on the project's Overview, its Updates tab, the plugin's details, the update plan, and when an update run pauses for that license. **Add Saved License** puts the key into the plugin on your local site (ACF PRO, Gravity Forms, Elementor Pro, SearchWP, WP All Import Pro, and WP All Export Pro), then scans the site to confirm the vendor accepts it. From a paused run, it tries the download again once the license is in. For other plugins, PressRoom copies the key and opens the plugin's license page for you to paste it.

- **Keys are locked with Touch ID.** Each key is sealed by your Mac's Secure Enclave, and only Touch ID (or your Mac's password) opens it, whether PressRoom is adding it to a site or showing or copying it; one fingerprint covers a couple of minutes. Keys are never written in plain text or logged, PressRoom shows only their last four characters, and a copied key is cleared from the clipboard after 90 seconds. Because the Keychain isn't involved, updating PressRoom never asks for your password. (On a Mac without a Secure Enclave, keys are kept in the Keychain.)
- **You decide where each license goes.** Allow it for every project, or only the ones you choose, on the Licenses page or in each project's **Settings › Licenses**.
- The Licenses page lists every site ready for a saved license. **Add All** adds the license to every site at once, then confirms them all together. Each license can show the projects that have its plugin (folded away until you open it, with a one-line summary), what their sites report, and when PressRoom added it.
- Only your local sites are changed, and only when you click. Staging and production aren't touched.

### Applying updates safely

Choose the updates you want and click **Review Updates**. PressRoom shows what will change, what will be backed up, and anything that will need you along the way:

<p align="center"><img src="images/review-updates.png" width="620" alt="The update plan: three updates ready, one that will pause for a ZIP, and one held back by its Never Update policy"></p>

Then it applies the updates one at a time:

1. **Before anything changes,** it checks the site is working, makes sure there's enough disk space, and exports your database (always for WordPress core updates; optional otherwise).
2. **Before each update,** it copies the files that are about to be replaced, uncommitted Git changes included. Like `wp plugin update`, the update goes ahead over uncommitted changes; the report says which files had them, and **Restore Previous Files** brings them back.
3. **After each update,** it checks that WordPress still loads, the right version is installed, your pages respond as they did before, and no new PHP errors appeared.

If an update needs something from you (a license, a ZIP, or your site was stopped partway through), the run **pauses** and asks, rather than failing. If you've saved that plugin's license, one click adds it and tries again. Plugins that depend on another plugin are updated after it, and skipped if it couldn't be updated.

When the run is done you get a **report**: each update with what passed, what failed, and the evidence. Here, a slider plugin's update installed fine but logged a new PHP warning:

<p align="center"><img src="images/update-report.png" width="620" alt="An update run report: two updates verified, and one with a possible problem and the PHP warning it caused"></p>

If something broke, **Restore Previous Files** puts the plugin back as it was, and **Restore Database** restores the export from before the run. If you stopped a run, or quit PressRoom in the middle of one, **Resume Remaining Updates** picks up where it left off.

**Updating several projects.** Click **Update Projects…** on the Updates page (or **Project › Update Projects…**, ⇧⌘U), choose the projects, and PressRoom updates them one at a time, each with the same safety net and its own report. By default it applies only the updates that run without stopping, so you can leave it running; turn on **Include updates that need a ZIP or a license** to have it pause for those. You can close the window while it works: the Updates page shows how far it's got, and **Stop After This Project** finishes the current project and starts no more.

### Before-and-after screenshots

Turn on screenshots when you review updates, and PressRoom takes a picture of each of your key pages before the first update and after the last, on desktop and on a phone-size screen (and a tablet, with a visual profile). When the run ends, **Review Screenshots** shows each page:

- **Side by Side**, a **Slider** you drag across, or **Highlight Changes**, which paints what changed in red.
- **JavaScript errors** each page throws, with any new ones pointed out, and which plugin's script caused them.
- **Ignore Areas:** drag a box over anything that changes on its own (a slider, a date, an ad) and it's left out of every future comparison of that page.

<p align="center"><img src="images/screenshots.png" width="820" alt="Reviewing screenshots side by side: after the update, the homepage's slider is empty and a feature card has moved, with the new JavaScript error from the slider plugin"></p>

**Highlight Changes** makes the difference hard to miss:

<p align="center"><img src="images/screenshots-highlight.png" width="820" alt="Highlight Changes: the missing slider is painted red"></p>

Each page is also checked at phone width, where you can mark areas to ignore:

<p align="center"><img src="images/screenshots-ignore.png" width="820" alt="The phone-width screenshot, ready to drag over areas to ignore"></p>

Click **Looks Good, Next Page** as you go; the list on the left shows what's left to review.

Choose which pages are checked in the project's **Settings** tab. Screenshots are temporary: delete them when you're done, or PressRoom deletes them after 14 days.

**Visual profiles** save you setting this up for every site. A profile holds the pages to check (paths such as `/contact/`, which work on any site), the widths to screenshot (desktop, tablet, and phone), elements to hide, and how much change to flag: **Strict** (any visible change), **Balanced** (more than 1% of the page), or **Relaxed** (more than 5%). Create them in **Settings › Visual Profiles**, then choose one in each project's **Visual checks** card, where you can also turn a project's current settings into a profile. A project can add its own pages and hidden elements on top of its profile's. In the review, changes below the limit are still shown, marked "within limit", but only bigger ones are flagged.

### Compare environments

**Compare** shows the same pages on two versions of a site side by side, such as your local site and staging, staging and production, or any two addresses. It's a quick way to answer "does staging look like my local site?" before you deploy, or "what's different on production?" after.

1. Choose what to compare. Open a project's **Environments** tab and click **Compare** beside a server: it opens with your local site on one side and that server on the other, and either side can be switched to another environment. Servers come from the project's `wp-cli.yml`, and their addresses are filled in when PressRoom can find them (from `wp-cli.yml`, GitLab, or WP Engine). To set or change one, click the pencil or **Add Address** beside the server on the **Environments** tab; workflows use it too. You can still type any address with the project's **Custom** option. To compare two sites that aren't in PressRoom, such as the live site and a redesign, choose **Compare Two Addresses** from the **⋯** menu on the Projects page (or **Project › Compare Two Addresses**) and type any two addresses.
2. Add the pages. The list starts empty. **Add Page** takes a path, like `/contact/`, or a full address from either site. With a project, **Import Project Pages** adds its homepage and pages to check in one click, and **Choose from Site** picks from its published content.
3. Optionally, focus on **sections**: add a CSS selector to a page, such as `header` or `.donate-form`, to compare just that part. Each page loads once, however many sections it has.
4. Optionally, **Ignore** CSS selectors for things that change on their own, like sliders or chat widgets. They're hidden on both sides.
5. Click **Compare**. PressRoom loads each page on both environments (it only looks, like a visitor) and shows which match, which look different, and which have JavaScript errors only one side throws.

<p align="center"><img src="images/compare.png" width="820" alt="The Compare page: Local against Staging, four pages, an ignored selector, and results showing three pages match and one looks different"></p>

Click any page for the side-by-side review. Here, staging's Services page is missing its slider and throws an error the local site doesn't:

<p align="center"><img src="images/compare-review.png" width="820" alt="Reviewing a comparison: the Services page on Local and Staging, with an error only Staging throws and the plugin it came from"></p>

### File Audit: leftover files on your servers

When you delete a plugin or theme from your Git repository and deploy, the old files often stay on the server. **File Audit** finds them.

1. Sign in to GitLab in **Settings › GitLab** (PressRoom only reads; it can't change your repositories). PressRoom uses it to learn which version of your code each server is running.
2. Open a project's **Environments** tab, click **Audit** beside a server, and click **Scan**. The tab shows what each server's last scan found. To see every project's servers at once, choose **All Servers** from the **⋯** menu on the Projects page (or **Project › All Servers**): it lists what each was compared with and what was found, and **Scan All Servers** checks them one after another. PressRoom lists the server's files over SSH and compares them with your repository. If your server doesn't recognize this Mac yet, PressRoom walks you through setting up an SSH key. Hosts that allow SFTP but no shell are noticed and scanned over SFTP.
3. Files your repository deleted that are still on the server are listed by plugin, theme, or folder, with the commit that removed them. Uploads, caches, WordPress itself, and the site's icons are never listed.

   <p align="center"><img src="images/integrity.png" width="820" alt="File Audit on staging: 25,859 files on the server, 582 leftovers, and a removed gallery plugin's folder still on the server with the commit that removed it"></p>

4. To clean up, choose the files and confirm: a whole folder with its switch, or single files after **Show Files**. PressRoom backs them up to your Mac first, checks the backup, removes them, and checks the site still loads. **Restore** puts them back if you need to.

- **No GitLab deployments?** For a server GitLab doesn't deploy to, or if you don't use GitLab, choose the branch or tag it should be running from the environment's **⋯** menu, and PressRoom compares with that.
- **Ignore rules** leave files out of a project's scans for good, written like `.gitignore` lines: `wp-content/backups/` for a folder, `*.log` for names anywhere. Right-click a folder or file to ignore it, or click **Ignore Rules** to edit them.
- **Schedule it.** Click **Schedule…** on All servers to check every server, or just some projects, on a schedule. Scheduled checks only read; nothing is removed without you.

### Debug log

A project's **Environments** tab lists your local site and each server in its `wp-cli.yml`. Click **Debug Log** beside one to see WordPress's `debug.log` from there (you can switch environments at the top). PressRoom reads the log every time, so it's never stale, and your local site's log keeps itself up to date while it's open.

- **What's happening now comes first.** The log opens on the most recent stretch of time that has messages (the last hour, 24 hours, 7 days, or all time), with how many errors, warnings, plugin messages, and notices it holds and a small chart of when they happened.
- **Each problem appears once,** however many times it was logged, with a count, how long ago it last happened, a plain headline, and where it came from: the plugin, theme, or WordPress itself, and the file and line. Click one for the rest: the stack trace, a failed database query, each time it was logged, and the message exactly as written.
- **Notices and deprecations wait behind a filter.** **Important** leaves them out (it says how many) so errors and warnings stand out; choose **All** to see everything. Search, show one plugin or theme at a time, sort by most recent, most frequent, or most serious, or switch to **Timeline** for every message in order. Long logs are split into pages going back in time.
- **No log?** PressRoom checks whether `WP_DEBUG` and `WP_DEBUG_LOG` are on. If logging is off, it says why and gives you the lines to add to `wp-config.php`. If logging is on and nothing's been written, that's all clear.
- **On WP Engine,** when WordPress isn't writing `debug.log`, PressRoom shows the PHP error log WP Engine keeps instead: about the last day, including warnings logged with debugging off, without WP Engine's security auditor events. It's read the way WP Engine's own **Error Log** link reads it, and its API key never leaves the server. Only WP Engine can clear it.
- **Open File** opens the log in the app your Mac uses for `.log` files (Console, unless you've chosen another). For a server, that's PressRoom's copy of what it just read.
- **Clear…** empties the log on that environment after you confirm. There's no backup, and WordPress keeps writing new messages to the same file.

### Workflows

A **workflow** is a routine you build once and run on any of your sites: check for updates, apply them, make sure the pages still load, wait for your OK, deploy, and tell you when it's done. Each step is a **Relay**. Open **Workflows** in the sidebar; the **Builder** tab lists your workflows, and the **Run Center** tab shows them running.

<p align="center"><img src="images/workflows.png" width="820" alt="The Workflows page: Monthly Checkup, Weekly Health Check, and the Update Staging template, each with its Relays"></p>

**Start one.** Click **New Workflow** and choose **Start From Scratch** or a template (a workflow started from scratch is kept only once you click **Save as Draft**; **Cancel** throws it away): *Production Health Check*, *Integrity Check*, or one of the update templates, *Update All Environments*, *Update Staging and Production* (for projects with no Development site), *Update Development*, *Update Staging*, and *Update Production*. The update templates apply updates locally on their own branch, then merge, wait for your deploy pipelines, and check each environment, stopping for your approval along the way.

**Build it.** Click a workflow to open it in the Builder.

<p align="center"><img src="images/workflow-builder.png" width="820" alt="The Builder: the Relay Library on the left, the Monthly Checkup workflow's four Relays in the middle, and the workflow's details on the right, with a Report variable offering Summary or Full details"></p>

- **Drag Relays in** from the **Relay Library** on the left. Search it, or browse by kind:
  - **WordPress:** Check for Updates, Apply Updates, Export Database, Flush Permalinks, Clear Cache, Upgrade Database, and Sync ACF Fields.
  - **Quality & Validation:** Check Pages, Test Interactions, Check Visual Integrity, Capture Before Screenshots, Capture After Screenshots, Compare Screenshots, Clean Up Screenshots, Review Pages, Compare Environments, Audit Files, and Clear Leftover Files.
  - **Git & Deployment:** Check Repository, Check Out Branch, Create Branch, Merge Branch, Revert Merge, Delete Branch, Commit and Push, Wait for Pipeline, Publish Release (for the site, a theme, or a plugin), Roll Back Release, Update Composer Dependency, and Run Composer Update (on the project's composer.json, the active theme's, or a file you name).
  - **Workflow Control:** Check Condition, Request Approval, Ask for Input, Wait, and Exit Workflow.
  - **Utilities:** Send Notification and Run Command. Click a Run Command's script to write it in a full-size editor with shell colors, line numbers, and indenting (Tab, ⌘[ and ⌘], ⌘/ to comment). It's dark unless you change **Script editor** in Settings.
  - **Fun:** Throw Confetti, Rain Emoji, Play Sound, and Read Message Aloud. Click **Demo** to try one as you've set it up.
- **Click a Relay** to set it up on the right: which environment it runs on (your local site, or a server from `wp-cli.yml`), its settings, and whether it runs on its own (**Automatic**), waits for you to start it (**Manual**), or waits for you to look at what it found (**Human Review**).
- **Ask when it runs**, beside any setting you type or pick, leaves it out of the workflow: the Run stops at that Relay and asks you for it, so the same workflow works for a different version, package, or file each time.
- **Conditions** split a workflow into paths, such as "Anything to update?": **Yes** goes on, **No** ends the Run.
- **Test Interactions** does what a visitor would, such as opening a menu or sending a form, and checks what happens. Click **Record** and use your site; PressRoom turns it into steps on a timeline and lists what each one changed, so you can add it to what the test expects. **Add Outcome** has about 80 more to choose from. **Run Test** tries it without starting a Run, and the timeline shows what went wrong, and why. Passwords, codes, and card details are never recorded.
- **Check Visual Integrity** guards a change against breaking the front end. It takes before screenshots, then waits while you make your change; click **Run Relay** when you're done, and it takes after screenshots and shows what changed for you to approve or reject. To make the change part of the workflow instead, click its **Make your changes** step or drop Relays onto it: they take that step's place, and the after screenshots follow on their own. The *Integrity Check* template runs one on your local site and checks the pages still load after.
- **Select several Relays** and right-click to **Group in Section**, or **Save as Relay Group**, a reusable piece that waits in the Relay Library for any workflow. The Development, Staging, and Production groups come built in.
- **Variables**, with nothing selected, are values you fill in each time you run it, such as the release type. A **Choice** offers a set of values to pick from, with one as the default.
- **Each Save is a new version.** **Restore an Earlier Version** goes back, and **Revert** drops unsaved changes.

<p align="center"><img src="images/ask-when-it-runs.png" width="820" alt="The Builder with Update Composer Dependency selected: its Version is set to Ask when it runs, so the workflow keeps no version and asks for one each Run"></p>

**Run it.** Click **Run…** in the Builder, **Run a Workflow** on the Workflows page, **Run Workflow** on a project's page, or **Select** projects on the Projects page and click **Run Workflow** in the bar. Choose the projects and fill in any variables. Under **Options**, choose which steps stop to ask you, and how many projects run at once (all of them, by default). PressRoom checks each project has what the workflow needs before anything starts, and nothing that changes a server runs without your go-ahead.

**The Run Center** lists every Run, with whatever is waiting for you at the top:

<p align="center"><img src="images/run-center.png" width="820" alt="The Run Center: a problem and three reviews waiting, and the Monthly Checkup Run on five projects"></p>

**The Batch Board** shows a Run on several projects: a row per project, a column per Relay. The header sums it up, the chips show just what's **Waiting for You**, **Problems**, or **Active**, and **At a glance** lists who's waiting, what needs a look, and what finished. **Hide At a Glance** gives its space to the steps. A long workflow scrolls sideways, and the board follows the work unless you scroll away. **Retry Failed**, **Pause**, and **Cancel…** act on every project at once, and **At once** changes how many run together, even mid-Run.

<p align="center"><img src="images/batch-board.png" width="820" alt="The Batch Board: Monthly Checkup on five projects, three waiting for review, one completed, and Studio Nine stopped at Check for Updates"></p>

While Relays work, the header plays a short illustration of what they're doing, beside the stops still ahead for you:

<p align="center"><img src="images/batch-live.png" width="820" alt="The Batch Board mid-Run: four projects on Check for Updates, its radar illustration sweeping for updates in the header"></p>

**Run Details.** Click a project on the board (or in the Run Center) for its Run: each Relay down the left, and on the right what the chosen one found, the settings it used, and its log.

<p align="center"><img src="images/run-details.png" width="820" alt="Run Details for Acme Marketing: Check for Updates and Check Pages done, Approve the Report waiting for review"></p>

While a Relay runs, its card plays the same illustration, with what it's working on and for how long:

<p align="center"><img src="images/run-live.png" width="820" alt="Run Details for Harbor Coffee while Check for Updates runs: the radar illustration, Scanning Harbor Coffee, and the live log"></p>

- **When a Run waits for you,** the button is right there: **Review…** to approve, **Choose Updates…** to pick which updates to apply, **Run Relay** for a Manual step, or **Add Login…** when a password-protected site asks for one (the login is kept in your Keychain for next time). A notification tells you, too.
- **When a Relay fails,** it says what happened, what already finished, and whether retrying is safe: **Retry**, **Skip**, or **Continue Anyway**. If it couldn't connect to a server, you can skip every step that needs that server, on one project or all of them.
- **To skip a step before it runs,** right-click it on the board or in Run Details and choose **Skip This Step**. **Don't Skip** puts it back until the Run gets there. Right-click a column's heading to skip that step for every project.
- **Pause** and **Resume** any time. **Cancel Run…** stops it, and **Undo Changes** puts back what the Run had changed, where it can.

**Share them.** Everything you export is a `.pressroom` file. Export a workflow with the round export button in the Builder's bottom-right corner, or right-click it; **File › Export All Workflows…** saves every workflow and Relay Group at once. To bring one in, click **Import…** on the Workflows page, choose **File › Import Workflows…**, or double-click the file. You see everything inside before anything is saved, and if you already have one by that name you can keep both, replace yours, or rename it. To share a test on its own, use **Import** and **Export** in Test Interactions' settings. Files never include your projects, and anything that looks like a password is yours to leave out. Files exported before PressRoom 2.12 can't be imported.

**Pipelines.** Wait for Pipeline follows the deploy your push started, on GitLab CI or GitHub Actions. Sign in under **Settings › GitLab** or **Settings › GitHub** (PressRoom uses the GitHub CLI's sign-in if you have it, or a token that can read Actions). Public repositories work without signing in.

### Tips for trickier checks

In **Test Interactions**, most checks are a **+** under a step, or **Add Outcome** and a click on the page. For the rest, find what you want to check below.

#### Which outcome to choose

| To check that… | Choose |
| --- | --- |
| A slider moved to the next slide | **Has a Class**. [See the example](#example-a-slider-moves-to-the-next-slide). |
| A tab switched | **Attribute Has a Value** on the tab: `aria-selected` is `true` |
| A menu or FAQ opened | **Opens**, or **Appears** on what opened |
| A menu changed the page's class | **Has a Class** on `body`. [See the example](#example-a-menu-that-changes-the-pages-class). |
| A header sticks or shrinks as you scroll | **Has a Class**, such as `is-sticky`, or **Height** |
| A link jumped down the page | **Scrolls Into View** on the section it leads to |
| A filter changed the list | **Changes**, or **How Many There Are** |
| …without reloading the page | **Page Doesn't Reload** |
| The filter shows in the address | **Address Contains**, such as `?category=news` |
| A form was sent | **Page Shows Text** with the thank-you message, or **A Page Opens** |
| The form was cleared | **Field Is Empty** |
| The form really reached the site | **A Request Is Sent** |
| A popup showed by itself | **Appears After a While** |
| A cookie choice is remembered | **A Cookie Is Set** |
| Nothing is tracked before cookies are accepted | **A Request Isn't Sent** |
| Something never shows | **Doesn't Exist**, or **Page Doesn't Show Text** |
| Nothing breaks along the way | **Nothing Breaks** |

#### Choosing an element you can't click

For a slide that's off screen, a closed menu, or the whole page:

1. Choose the outcome in **Add Outcome**.
2. If the page is waiting for your click, click **Cancel** in the blue bar.
3. Under **Which element?**, click **Describe It Instead**.
4. Set **Find it by** to **CSS**, and type the element's selector.

**Finding a selector:** right-click the page near the element and choose **Inspect**. Copy a class name from the highlighted line and put a dot in front: `site-header` becomes `.site-header`. `body` means the whole page. Skip names that look random, like `css-1x2y3z`: they can change whenever the site is rebuilt.

#### Example: a slider moves to the next slide

1. Record a click on the slider's next arrow.
2. In **Add Outcome**, choose **Has a Class**.
3. [Choose the second slide](#choosing-an-element-you-cant-click) with this CSS:
   - Slick: `.slick-slide[data-slick-index="1"]`
   - Swiper: `.swiper-slide:nth-child(2)`
4. Type the class: `slick-current` for Slick, `swiper-slide-active` for Swiper.
5. Click **Add Outcome**.

Slick counts slides from 0, so `1` is the second slide. For a slider that moves by itself, set **When?** to **After a While**, a little longer than it waits between slides.

#### Example: a menu that changes the page's class

1. Record opening the menu.
2. In **Add Outcome**, choose **Has a Class**.
3. [Choose the element](#choosing-an-element-you-cant-click) with the CSS `body`.
4. Type the class the site adds when the menu opens, such as `menu-open`. With the menu open, **Inspect** shows it on the `<body>` line.
5. Click **Add Outcome**.

### Activity

**Activity** is a record of what PressRoom has done: scans, update runs, restores, server cleanups, licenses added, debug logs cleared, and projects added, moved, or removed. The top sums up the last seven days, with how busy each day was. Filter to **Problems**, **Scans**, **Updates**, **Cleanups**, or **Projects and Licenses**, and click **Open** to jump to the project.

<p align="center"><img src="images/activity.png" width="820" alt="Activity: two hiccups this week, a chart of the busiest days, and each scan with its project"></p>

### Notifications

PressRoom can tell you when long work finishes: scans, update runs (and when a run needs you), file audits and cleanups, comparisons, and workflow Runs (and when one needs you). Choose which in **Settings › Notifications**. Each project can follow those settings, choose its own, or stay quiet. By default, notifications only appear when you're working in another app.

<p align="center"><img src="images/notifications.png" width="620" alt="Notification settings: a switch for each kind of work, quiet while PressRoom is in front, and a sound"></p>

### The menu bar icon

The door icon in your menu bar shows what PressRoom is doing:

<p align="center"><img src="images/menu-bar-icon.png" width="560" alt="The menu bar icon idle, with a blue dot while working, and with an orange dot when an update is waiting, on light and dark menu bars"></p>

- **A blue dot** means something is running. Click the icon to see each task's progress, and click a task to jump to it.
- **An orange dot** means a new version of PressRoom is ready. Right-click and choose **Update to PressRoom…**.
- **Right-click** for quick options: open PressRoom, turn notifications on or off, Settings, Check for Updates, and Quit.

<p align="center"><img src="images/menu-bar.png" width="320" alt="The menu bar panel: a PressRoom update ready to install, a comparison in progress, and quick options"></p>

Don't want it? Choose **Hide Menu Bar Icon**; bring it back in **Settings › General**.

### Settings

<p align="center"><img src="images/settings.png" width="640" alt="Settings: appearance, open at login, the menu bar icon, and PressRoom updates"></p>

Open **Settings** in the sidebar (⌘6) or **PressRoom › Settings…** (⌘,). From top to bottom:

- **General:** Light, Dark, or System appearance; open PressRoom at login; show or hide the menu bar icon; and **Take the Full Tour** to have PressRoom show you around again, or **Tour a Feature** to watch just one part, such as cleaning up a server (on made-up sites, so nothing real is touched).
- **Updates:** check for new versions of PressRoom, automatically or with **Check Now**, and download them automatically.
- **Scanning:** how many projects scan at once.
- **Schedules:** scheduled scans and file audits.
- **Notifications:** what PressRoom tells you about.
- **Updates and Recovery:** export the database before update runs, take screenshots by default, and the recovery points kept.
- **Visual Profiles:** the pages, widths, and sensitivity your screenshots use.
- **Screenshots:** how long screenshots and comparisons are kept, and **Delete All…**.
- **File Audit Cleanups:** how long cleanup backups are kept.
- **SSH, GitLab, and GitHub:** PressRoom's SSH key, and your GitLab and GitHub sign-ins.
- **Appearance:** PressRoom's app icon, and whether plugins show their own icons.
- **Detected Tools:** the PHP, WP-CLI, and other tools PressRoom found.
- **Data:** where PressRoom keeps your projects, history, and recovery points.
- **Diagnostics:** PressRoom's log and the reports it saves when something goes wrong, with **Export…** to share them.

### Keeping PressRoom up to date

PressRoom checks for new versions as soon as it opens and every few hours. If the check when it opens finds one, PressRoom asks whether to download it and restart. A version found later just gives the menu bar icon an orange dot, so you're never interrupted mid-work. Right-click it and choose **Update to PressRoom…**: PressRoom downloads the update, checks it's genuinely from PressRoom, installs it, and opens again in a few seconds. You can also choose **PressRoom › Check for Updates…** at any time.

Prefer it hands-off? Turn on **Download updates automatically** in **Settings › Updates**, and new versions download in the background, ready when you are. A version found when PressRoom opens is downloaded first, then PressRoom asks whether to restart to start using it.

## Privacy and safety

- **Everything stays on your Mac.** No account, analytics, or tracking.
- **Scans, comparisons, file audits, and debug logs only read.** Files change only when you apply or restore updates (on your local sites), confirm a cleanup (on a server, after a backup), confirm clearing a debug log, or run a workflow whose Relays change things (such as Apply Updates, Commit and Push, or Publish Release), which you choose and start yourself.
- **License keys are locked with Touch ID.** Keys you save in PressRoom are sealed by your Mac's Secure Enclave and opened only with Touch ID or your password, to add one to a local site (sent to WP-CLI without appearing on any command line) or to show or copy it. Keys already on your sites are never read: license checks look only at whether a license is active.
- **What goes online:** WordPress's own update checks (to WordPress.org and your plugins' vendors), plugin icons (you can turn these off), GitLab and GitHub (only if you sign in, read-only), your servers over SSH or SFTP (only for File Audit, debug logs, and reading another environment's updates if you turn that on), your Composer repositories (to check Composer-installed plugins and themes for updates, and to download a release's changelog), the pages you compare, and GitHub to check for new versions of PressRoom.
- PressRoom never commits, pushes, or fetches with Git unless you click **Fetch from origin** in File Audit, or run a workflow whose Git Relays do (such as Commit and Push, Merge Branch, or Publish Release).

## Troubleshooting

**PressRoom crashed, or a scan or update failed.** PressRoom keeps a diagnostics log of what it does, and saves a report on its own whenever a scan, update run, file audit or cleanup, or comparison fails or is stopped, or when PressRoom quits unexpectedly (with macOS's crash report, when there is one). After an unexpected quit, PressRoom says so when it opens again. To get help, open **Settings › Diagnostics** (or **Help › Export Diagnostics…**), click **Export…**, and share the `.zip` it saves. It includes site names, folder paths, and server addresses, but never passwords, keys, or license keys. Everything stays on your Mac (in `~/Library/Logs/PressRoom`) until you share it.

**macOS says "PressRoom" Not Opened.** See the [first-launch steps](#install) above: **System Settings › Privacy & Security › Open Anyway**, near the bottom.

**"WordPress couldn't connect to its database."** Your local site isn't running. Start it in Local, MAMP, or FlyEnv and try again. If this happens during an update run, the run pauses; click **Retry Update** once the site is running.

**A scan says WP-CLI or PHP wasn't found.** Open the project's **Settings** tab, click **Detect Again**, or choose PHP and WP-CLI yourself. If WP-CLI is missing, PressRoom installs it there for you; if that download fails (for example, you're offline), click **Try Again**.

**A server I added to `wp-cli.yml` doesn't show up.** PressRoom reads a project's aliases when you add it. After editing `wp-cli.yml`, click **Check Again** on the project's Overview, beside WP-CLI aliases (it's also in the project's **⋯** menu, and on its **Environments** tab). New, changed, and removed aliases are listed there, and new servers appear on the Environments tab right away; if nothing changed, a message at the bottom of the window says so.

**File Audit says the server didn't answer.** Some hosts only accept SSH from approved addresses. PressRoom tells you if that's likely, and whether you have a VPN that isn't connected.

**An update didn't install.** Updates install only when PressRoom is in your Applications folder. If it's running from the installer or your Downloads folder, drag it into Applications, open it from there, and update again.

## License

PressRoom is free to use, including professionally, under the [PressRoom Proprietary Freeware License](LICENSE.md). Third-party components are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). WordPress and the WordPress logo are trademarks of the WordPress Foundation. PressRoom is not affiliated with the WordPress Foundation, WP Engine, Local, MAMP, FlyEnv, GitLab, or GitHub.
