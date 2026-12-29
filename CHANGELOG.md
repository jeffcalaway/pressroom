# Changelog

## 2.12.1 — 2026-12-29

- **The Batch Board stays smooth with many projects running.** With several workflows going at once, the board stuttered and could slow down your whole Mac. In our tests with seven projects, it now scrolls at 58 frames a second instead of 23 and uses far less of your processor. Run Details is lighter too.
- **PressRoom no longer runs out of open files.** After each command, such as Git, WP-CLI, or SSH, PressRoom kept its connection to that command open for a minute or more. With enough of them, new commands couldn't start and PressRoom could quit unexpectedly. They now close as soon as the command finishes.
- **Clearer wording in Test Interactions.** When you edit which element a step uses, **How It's Found** is now **Describe It Instead**.

## 2.12.0 — 2026-12-17

- **Test what visitors do.** The new **Test Interactions** Relay plays clicks, typing, and scrolling on your site in a browser of its own, then checks that what should happen did. Click **Record** and use your site as a visitor would: open a menu, fill in a form, add something to the cart. PressRoom turns it into steps on a timeline, with a picture of each.
- **Say what should happen.** While you record, PressRoom lists what each action changed, so you can add it to the test with a click. **Add Outcome** has about 80 more to choose from, such as text that appears, a class that's added, or a popup that shows after 30 seconds. When something doesn't happen, the timeline says why, with a screenshot.
- **Try a test before you rely on it.** **Run Test** plays it without starting a Run. In a workflow, a Condition can take a different path depending on how the test went.
- **Passwords and card details are never recorded.** PressRoom asks for them when the test is set up instead. Playing a test on Production always asks you first.
- **Skip steps before they run.** Right-click any step still ahead on the Batch Board or in a Run, or click it and choose **Skip This Step**. Changed your mind? **Don't Skip** puts it back until the Run gets there. Right-click a column's heading to skip that step for every project.
- **One server down? Skip its steps together.** When PressRoom can't connect to a server, **Skip Staging's Server Steps…** lists the steps that need it and skips them on that project or on all of them. Skipping a review never approves what comes after it.
- **Updates that need an answer no longer look stuck.** When an update failed, or needed a license or a ZIP, a workflow could sit at 0% without saying why. It now shows as waiting for you, says what it's asking, and has a button to answer.
- **Pick up after quitting.** If PressRoom quit while a Relay was running, you can now **Retry** or **Skip…** it, including in Runs interrupted before this version.
- **Clearer Relay names.** Every Relay now says what it does: HTTP Check is **Check Pages**, Git Operations is **Commit and Push**, Integrity Check is **Check Visual Integrity**, Visual Review is **Review Pages**, Comparison is **Compare Environments**, File Audit is **Audit Files**, Environment Cleanup is **Clear Leftover Files**, Cache Flush is **Clear Cache**, Manual Approval is **Request Approval**, and Condition is **Check Condition**. Your workflows keep working, and searching for an old name still finds its Relay.
- **One kind of file for sharing.** Workflows, Relay Groups, and tests are all exported as `.pressroom` files, and opening one in the wrong place tells you where it goes. **Workflows and Relay Groups exported from earlier versions can't be imported anymore.** The ones already in PressRoom aren't affected; export them again to share them or keep a copy.
- **Celebrate a good Run.** Four Fun Relays: **Throw Confetti**, **Rain Emoji**, **Play Sound**, and **Read Message Aloud**. Click **Demo** to try one. Confetti and emoji stay off when Reduce Motion is on.
- **A new Relay isn't an error.** Settings you haven't filled in yet are gray and marked **Required**. Red is only for something that's wrong.
- **Three new tours.** Learn to make, import, and export a test under the **?** in the Builder.
- **Local sites with a real-looking address work.** A name your Mac's hosts file sends only to your Mac, such as `example.local.com`, now counts as local, so its self-signed certificate is accepted.

## 2.11.0 — 2026-12-16

- **Screenshots no longer get stuck.** When two sites took screenshots at the same time, one could wait forever on a step such as Local Before Screenshots. Sites now load independently, so several can run at once, and **Cancel** ends a workflow's or comparison's page that's still loading.
- **Set a server's web address yourself.** A project's **Environments** tab now shows the address PressRoom uses for each server. Click the pencil to change it, or **Add Address** if it isn't known. The address you enter is used everywhere, ahead of the one in `wp-cli.yml`, and **Use the Default Address** goes back.
- **Logins work when WP Engine redirects.** When `example.wpengine.com` sends PressRoom on to `example.wpenginepowered.com`, your saved login now works there too, in screenshots, page checks, and HTTP Check. It's never sent to another site. If a redirect leads to a different site that asks for a login, the message now says so.
- **The Batch Board fits its window and follows along.** Long workflows scroll sideways inside the board instead of pushing the sidebar and **At a glance** out of view. Step names stay lined up with their steps, and the board moves ahead as the work does. Scroll away and it leaves you there; scroll back to the running steps and it follows again.
- **More room on the Batch Board.** **Hide At a Glance** gives its space to the steps, and PressRoom remembers your choice. Sections are now just a small label and a faint dashed line, and they stay open.
- **A tidier Environments tab.** File Audit's status shows only when there's something to report, and the buttons move below a server's name in a narrow window.

## 2.10.2 — 2026-12-15

- **Workflow cards fit together.** On the Workflows page, each card now moves up into the open space under the shortest column. Before, one long workflow left a large gap beside it and pushed the next card far down the page, where it was easy to miss.

## 2.10.1 — 2026-12-15

- **Cleaning up the update branch works without a `develop` branch.** After an update was merged into `master`, the last step switched to `develop` before deleting the update branch, so it failed on repositories that don't have one. It now switches to `master`, the branch the update was merged into. Workflows you've already saved are fixed automatically; start a new Run to use the fix.
- **Update a workflow when its template improves.** When a new version of PressRoom improves a template, workflows you made from it show **Update** on their card and **Update Available** in the Builder. See each change first, choose which ones to take, then click **Update**.
- **Your own changes are safe.** Anything you changed yourself is marked **You changed this** and stays as it is unless you choose the template's version. Steps you added are kept, and steps you deleted stay deleted. **Keep Mine** skips the update, and **Restore an Earlier Version** goes back after one.

## 2.10.0 — 2026-12-14

- **Settings used, at a glance.** In a Run, a step's **Settings used** is now a clear card: earlier steps by name instead of a long ID, what was on and off as a checklist, paths and slugs as chips, scripts as code, and commit messages with the Run's real values filled in. What to do if something comes up has its own part.
- **Conditions show where they lead.** Instead of “Take True… Otherwise, take False”, a Condition shows what it checks, what it expects, and the steps on each path, with the one the Run took in green.
- **A log you can read.** A step's **Log** is now a timeline in your local time, with the start and outcome marked in color. Repeated progress, such as “3 of 9 jobs done”, folds into one line. Output from scripts and Composer stays line for line, and **Copy Log** still copies the full log.
- **Nothing left out.** **Settings used** now includes answers you gave when a step ran, along with scripts, Condition rules, and how long a Wait lasts.
- **Better illustrations while steps run.** Export Database streams rows into a .sql file that grows as the export goes, and Cache Flush swipes a page's old layout away to show the fresh one.

## 2.9.0 — 2026-12-14

- **Clearer problems, with the next step one click away.** When a step fails, needs a decision, or warns, the card now says in plain words what happened, whether your live site is affected, and what to do, as numbered steps. Commands to run have a **Copy** button, and buttons take you straight there: **Open in Terminal**, the file with a merge conflict, the pipeline job that failed, the project's Environments or Settings tab, WP Engine's User Portal, the NitroPack dashboard, wp-admin, the pages that failed a check, Compare, File Audit, or **Set Up SSH Access…**.
- **A server whose key changed is one click to fix.** After your host confirms the server was moved or rebuilt, click **Check New Server Key…** on the failed step, in File Audit, or in the Debug Log, compare the key with the one your host shows, and click **Trust the New Key**. No Terminal commands needed.
- **Updates from the Updates tab carry into a workflow.** Updates you installed on the Updates tab and haven't committed show up in Apply Updates as already applied and are committed with the rest. Check Repository can go on when the only uncommitted changes are those updates.
- **Sites without a Staging deploy.** Wait for the Release Deployments no longer fails when a pipeline has no Staging job, and it finishes as soon as Production's deploy is done.
- **Your local release branch stays current.** After Publish Release, a checked-out release branch with no uncommitted changes is brought up to date, so it no longer shows as behind.
- **Gentler database exports.** Exporting a large database no longer locks its tables while it runs.
- **Upgrade Database skips when there's nothing to do**, so WP Engine sites no longer get a cache warning after a no-op upgrade.
- **Cache Flush clears more.** It also clears WP Engine's page cache on WP Engine, and NitroPack's cache when NitroPack is active.

## 2.8.3 — 2026-12-14

- **Trusting a new server no longer asks for a new SSH key.** **Check and Trust Server…** now shows the server's key fingerprint and **Trust This Server**, then connects with the SSH access you already use in Terminal. The SSH key setup appears only if the server doesn't accept this Mac's keys.

## 2.8.2 — 2026-12-14

- **Trust a new server right from a failed step.** When a step stops because PressRoom hasn't connected to a server before, click **Check and Trust Server…**. Check the server's key fingerprint, click **Trust This Server**, then **Retry**. If a server's key has *changed*, there's still no button: confirm that with your host first.
- **Exporting no longer flags Condition rules.** A Condition rule that checks an earlier step's result was listed under "May be private" as "Looks like a key or password" when exporting a workflow. It's just PressRoom's own reference to that step, so it's no longer flagged.

## 2.8.1 — 2026-12-14

- **Release notes can say which version they're for.** In Publish Release's **Release notes**, **Insert Value** now offers the release's own **Version** and **Previous version**, filled in when the release runs. For example, "Released Version" is written as "Released 1.4.1".
- **No empty workflow left behind.** Starting a tour (or going to another page) from a new workflow you hadn't changed no longer leaves an empty "Untitled Workflow" in your list.
- **Paths that end the Run keep their line.** When a Condition's other path is taller, as with a Condition inside a Condition, the shorter path's line now runs all the way down to "Ends the Run" instead of stopping partway.

## 2.8.0 — 2026-12-14

- **Choice variables.** A workflow variable can now be a **Choice**: list its choices one per row with **Add Choice**, and switch on **Default** for the one picked unless you change it. When a Run starts, you pick from them. Variables that already had choices open as Choices.
- **New tours for the Builder.** Open them from the "?" button in the Builder or on the Workflows page:
  - **Build a real workflow, start to finish**: from Start From Scratch to a saved workflow with a Condition, a variable, and a notification.
  - **Use variables in relays**: add variables, offer a set of choices, and use them in settings with **Insert Value**.
  - **Branch with Conditions**: write rules, match all or any, name the paths, and end the Run on one of them.
  - **Sections and Relay Groups**: organize Relays into Sections, save a Relay Group, and share it by export and import.
  - **Check pages with Integrity Check**: screenshot pages before and after a change, then decide what happens based on your approval.
- **Tours show every step.** The guide types names and values, opens menus and picks from them, and clicks each button the way you would, instead of values appearing ready-made.
- **Start From Scratch.** New Workflow's Blank choice is now **Start From Scratch**.
- **Tour fixes.** Pausing a tour dims the guide too. Every example project can run workflows with Git Operations.

## 2.7.0 — 2026-12-14

- **Ask when it runs.** Any setting you type or pick on a Relay now has an **Ask when it runs** button beside its name. Turn it on and the workflow keeps no value for it: when a Run reaches that Relay, it waits and asks you, so one workflow can fit the occasion, such as a different version each time. Click **Enter Values…** in the Run Center (or open the notification), fill them in, and click **Run Relay**. PressRoom checks the values before it runs, such as a version looking like 1.4.0.
- **Update Composer Dependency, your way.** Choose which composer.json it changes: the project's own (the default), the active theme's, or a specific file. If the package is already at that version, it changes nothing and tells you it was skipped. Relays you already have keep the file they used.
- **New Run Composer Update Relay.** Runs `composer update` on the same choice of composer.json, and tells later steps whether composer.lock changed. Composer now runs with your site's own PHP.
- **Both Composer Relays have their own illustrations** while they run: a version tag dropping onto composer.json, and packages locking into composer.lock.
- **Conditions can branch on more.**
  - An Integrity Check now reports whether the change was approved and whether every page matched, so a Condition after it can decide what happens next.
  - "Contains" on a list of updates, jobs, or pages now finds an item by name; before, it never matched.
  - Dates compare as dates: "is 2026-12-14" matches any time that day.
  - An empty value, such as review notes nobody wrote, counts as empty instead of pausing the Run.
  - A Publish Release's or Roll Back Release's version can be compared as greater or less than another.

## 2.6.1 — 2026-12-13

- **See which version you're on.** PressRoom's version now sits quietly at the bottom of the sidebar. Hover over it for the build number, or select it to copy.

## 2.6.0 — 2026-12-13

- **Watch each step do its work.** While a Relay runs, its panel in the Run Center shows a small animated illustration of what it's doing: plugins getting their updates and their new version numbers, a database exported to a file, permalinks swirling away and coming back fresh, ACF fields filling in from their JSON file, a camera capturing your pages, screenshots compared side by side, leftover files flagged and cleared away, branches growing and merging, a rocket for a release, and more. There's one for every Relay.
- **A moment to celebrate.** When a step finishes cleanly, its panel holds for a beat with a check and how long it took before moving on. On a Batch's board, each project that finishes cleanly gets a quick sweep across its row and a check on its picture.
- **The Batch hero shows the action.** While a Batch runs and nothing needs you, the hero at the top plays the step most projects are on, with their initials beside it.
- **Calm when you need it.** With **Reduce Motion** on in macOS, the illustrations hold still. A finished step's illustration stops moving too.

## 2.5.0 — 2026-12-12

- **Integrity is now File Audit.** Finding files left on a server after your repository removed them is now called **File Audit**, with a new icon. On a project's **Environments** tab, the button beside each server is **Audit**. In workflows, the Relay that does this is **File Audit**; workflows you already have keep working, and steps named after the old name, such as "Staging Integrity Check", are renamed to match ("Staging File Audit").
- **New Integrity Check Relay.** It takes before screenshots, waits while you make your change, then takes after screenshots and shows what changed for you to approve or reject. Click **Run Relay** when your change is done. Or drop Relays between the before and after screenshots, and the after screenshots follow them on their own.
- **A bigger script editor for Run Command.** Click a Run Command's script to open it in a large editor with shell syntax colors, line numbers, and auto-indent. Tab and Shift-Tab indent, ⌘] and ⌘[ shift lines, and ⌘/ comments them out. **Save** keeps your changes; **Cancel** asks before throwing them away. The editor is dark by default; change it under **Settings › General › Script editor**.
- **New Integrity Check template.** Runs an Integrity Check on your local site that waits for your change, then checks the pages still load.
- **Workflow cards show their whole description.** No more cut-off descriptions; the step icons of the cards in a row still line up. A Condition's or an Integrity Check's branch now hangs right under its own icon.
- **Cancel asks before throwing away a new workflow.** If you've added anything to a workflow you haven't saved, **Cancel** asks first.

## 2.4.2 — 2026-12-11

- **A notification your settings held back no longer looks like a problem.** When a workflow's Send Notification isn't shown because PressRoom was in front, or because you turned those notifications off, the step now finishes normally instead of with a warning. It still warns when macOS blocks PressRoom's notifications.

## 2.4.1 — 2026-12-11

- **Approve after screenshots in fewer clicks.** In a workflow's screenshot review, clicking **Looks Good** on the last screenshot closes the review and approves the step, so the Run goes straight on to its next step. There's no **Done** or **Approve** to click afterwards.
- **Looks Good stays put.** The button no longer turns into **Mark as Not Reviewed** the moment you click it. That option shows when you go back to a screenshot you've already marked.
- **Leftover files no longer look like a problem.** An Integrity Check that finds leftover files on a server now finishes normally and shows how many it found, instead of an amber **Flagged** warning. It no longer pauses the Run either.
- **Acting on a step carries on a paused Run.** Approving or rejecting a review, answering a question, clicking **Run Relay**, choosing updates, **Skip**, and answering an update's license, ZIP or failed-update question now resume the Run, even if you'd paused it or its batch. No more approving a step and wondering why nothing happened. Other Runs in a paused batch stay paused.
- **Follow a Run again with one click.** After looking at another step, click the step that's running and the panel goes back to following the Run, moving to each next step by itself.
- **Clean Up Screenshots, when you're done.** Reviewing a workflow's screenshots no longer asks whether to delete them when you reach the last one. A new **Clean Up Screenshots** step does that instead, near the end of the update templates: it asks "Delete this Run's screenshots?" with **Delete Screenshots** or **Keep Them**. Its settings choose every earlier step's screenshots (the default) or one step's, and it can run without asking. Workflows already made from a template get it once they're made again from the template.
- **Get a text when a Run needs you.** In **Settings › Notifications**, enter your phone number or Apple ID email under **Text my phone when a Run needs me**. PressRoom then texts you through the Messages app on your Mac whenever a Run is waiting for you or finishes, reminders included, so you can step away from your desk. **Send a Test Text** checks it works; macOS asks once whether PressRoom may control Messages.
- **Upgrade Database no longer fails over WP Engine's cache.** On WP Engine, upgrading the database could fail with "There was an error clearing object cache on webs" even though the upgrade worked. PressRoom now checks, and when the database is up to date the step finishes with a warning instead.

## 2.4.0 — 2026-12-11

- **When an update fails, PressRoom walks you through the fix.** The Run pauses with the site as it was, says what went wrong in plain words, and lists the exact steps for your setup. For PHP running out of memory, that's which php.ini to open, the line to change, and how to restart your local server, whether you use FlyEnv, MAMP, Local or your own PHP. It also covers a site stuck in maintenance mode, an update lock, folder permissions, leftover upgrade files, PHP or WordPress version requirements, and failed downloads. What WordPress printed is under **Details**.
- **Let PressRoom make the fix.** Where it's safe, a button makes the change for you after asking, such as **Raise the Limit to 512M for Me…**, which keeps a backup of php.ini. **Check My Fix** confirms the change took before you carry on.
- **Carry on without starting over.** After fixing a problem an update caused, **Check the Site Again** loads the site again. If it's healthy, the Run carries on by itself; if not, it says what's still wrong. Errors the site already had before the Run aren't counted against the update.
- **Clearer problem cards.** A failed or flagged step says what happened, what it means, what's already done, what to do next, and what retrying or skipping will change. The Run's header has **Go to Problem** and **Copy Summary**, and shows where each environment stands.
- **Know when a Run is waiting on you**, or on another Run, with **Open That Run** to see which.
- **Safer releases.** Trying a release again reuses a version that never reached the server instead of skipping to the next one. A merge you finished by hand is remembered, so undoing it works.
- **Undo after a canceled or rejected Run**, and skipping a step always says what skipping it means first.
- **Clearer notifications** say whether a step failed, was interrupted or needs a decision, and where the live site stands.

## 2.3.3 — 2026-12-11

- **Failed updates can be tried again.** When an update fails during a workflow, the Run pauses and puts its previous files back. You can then **Try Again**, **Skip This Update**, **Stop Run**, or for a plugin, **Use a ZIP Instead…**. If an Apply Updates step already stopped on a failed update, **Try Again** on that step retries only what failed, keeps what already updated, and the commit's release notes still list everything. Undo puts back every attempt.
- **Answer update prompts inside the Run.** A license, ZIP or failed-update question shows in the step's details, so you don't have to open the project.
- **Clicking a step's action resumes a paused Run.** **Retry**, **Try Again** and **Continue Anyway** carry on right away, even when you'd paused the Run or its batch.
- **WordPress downloads work with an outdated php.ini.** When php.ini points at certificate files that don't exist, as some FlyEnv setups do, PressRoom uses the Mac's own certificates for WP-CLI, so downloads no longer fail with cURL error 77. A connection error is also no longer mistaken for a missing license.
- **Old site errors aren't blamed on updates.** An error a page already had before the run, such as PHP running out of memory, is no longer reported as a new problem when it happens again. Memory errors say what limit was hit and how to raise it. When an update is flagged, the message quotes the problem that caused it.
- **Approve screenshot reviews faster.** Pages that look the same and have no new JavaScript errors no longer need marking one by one. Only the changed pages do. A review whose screenshots were deleted can still be approved.
- **Run Center opens first** on the Workflows screen, and is now the first tab.
- **Clearer Run pages.** Apply Updates shows amber, not green, when an update needs a look, and a stopped step has **Show Details** to jump to the results. A stopped Run's header shows a short headline, then your rejection note, then what happened, each on its own line. The branch a Condition took is highlighted in green. **Copy Log** shows that it copied. The running step's pulse is smooth.
- **Clearer wording.** Update commits now say "Apply available WordPress updates". The launch sheet's "Steps that ask first" says what each switch does now. Long workflow names in the picker wrap, and hovering shows the full name and description.

## 2.3.2 — 2026-12-11

- **Never Update plugins no longer ask for a license.** When a plugin is set to **Never Update** on a project, PressRoom stops warning that it needs a license there, since it won't be updated. Its license state is still listed under **Licenses**.

## 2.3.1 — 2026-12-11

- **PressRoom asks to update when it opens.** It checks for a new version as soon as it opens. If there is one, it asks whether to **Download and Restart**. With **Download updates automatically** on, it downloads the update first, then asks whether to **Restart Now** to start using it. Updates found by the later checks every few hours still only show the menu bar dot, so you aren't interrupted mid-work.

## 2.3.0 — 2026-12-11

- **One update method and one ZIP for every project.** In a plugin's details, turn on **Same for every project** and the update method you choose, and its ZIP, apply to every project with that plugin. Set WP All Import Pro or WP All Export Pro to **Require Manual Package** once and prepare the ZIP once. Sites whose own license is active still update normally, and any project can still choose its own method.
- **Shared ZIPs on the Updates page.** When a plugin needs a ZIP in several projects, **Manual Action Required** lists it with the version and how many projects need it. One **Choose ZIP…** checks the file and readies every one of them. A ZIP older than the newest version reported asks before it's used, and a shared ZIP is never used where it isn't newer than what's installed.
- **A ZIP for one project is offered to the rest.** Prepare a ZIP for one project, in the plugin's details or when an update run pauses for it, and PressRoom asks whether to use it in the other projects it would update.
- **WP All Import Pro and WP All Export Pro licenses are activated.** **Add Saved License** used to put the key in the plugin without activating it with the vendor, so the site kept asking for a license. It now activates it, as the plugin's own Activate License button does, and says why if the vendor refuses.
- **Add All adds every license at once**, then confirms every site together, instead of waiting for each site's check before starting the next.
- **Help › Reload Window is gone** from the Help menu.
- **Steadier controls.** Pressing a stat card on the Updates page no longer turns it see-through, and the example email and website in the license editor show as grey placeholders instead of blue links.

## 2.2.0 — 2026-12-11

- **Snappier navigation.** Clicking a sidebar item lights it up at once, and the page follows right after, instead of the whole window pausing first. The highlight no longer slides. Activity and Settings open about twice as fast, since they now build only what's on screen.
- **Cancel or Save as Draft for a new workflow.** A blank workflow from **New Workflow** has **Cancel**, which throws it away, and **Save as Draft**, which keeps it to finish later. Leaving one you never changed no longer leaves an "Untitled Workflow" behind.
- **Group icons fixed and filled out.** Some of the newest group icons (most animals, and several personal-care ones) showed their names as text; they now draw. The icon picker has new **Animals** and **Personal Care** categories, more health, home, nature, and fun icons, and every category now has a similar number to choose from.
- **A canceled Run no longer opens to a blank screen.** Its page draws properly, opens on the Relay where it stopped, its ring counts only what finished, and it stops telling you to open the Run you're already looking at.
- **Help › Reload Window** (⌥⌘R) redraws the window from scratch if a screen ever looks wrong. It asks first when a workflow with unsaved changes is open.

Also new in 2.1.0, but missing from its notes:

- **Publish Release can release a theme or a plugin**, not just the site, bumping that theme's or plugin's version, changelog, and composer.json.
- **Update Composer Dependency**, a new Relay that sets a package's version in composer.json (and updates composer.lock), such as a parent theme's new version straight from Publish Release.
- **Cache Flush**, a new Relay that runs `wp cache flush`. The update templates now flush the object cache wherever they flush permalinks.
- **Update Staging and Production**, a new template for projects without a Development site.
- **Importing a workflow made with a newer PressRoom** asks you to update first, instead of failing.

## 2.1.0 — 2026-12-11

- **Runs that leave you alone.** A long update Run now stops only to pick updates, at each review, and before cleaning up Production. Approving a review also approves the steps its button names, so **Approve and Deploy to Staging** merges and deploys without asking again. Progress notices (deployed, verifying, pushes and merges) go quietly to Notification Center with no banner or sound; anything that needs you, a rejection, and the finish still show a banner.
- **Notifications you can't miss.** New installs show PressRoom's notifications as Alerts, which stay on screen until you answer them. If macOS still shows them as Banners, **Settings › Notifications** says so, with a button to change it. The Dock icon bounces and its badge counts what's waiting for you, and a Run's toast stays longer and opens the Run when clicked.
- **Reminders.** A step, review, or problem you haven't answered is notified again after 30 minutes, then less often. Change it or turn it off in **Settings › Notifications**.
- **Workflow Runs in the menu bar.** The menu bar panel lists each Run that's working or waiting, with what it's doing and its progress. Click one to open it.
- **Ask for Input.** A new Relay that pauses the Run on a question you write, such as "What should the commit message say?", answered with a line, a paragraph, or a pick from a list. Later Relays use the answer in a commit message, a command, or a Condition.
- **Catch problems sooner, and back out.** The update templates load each environment's pages right after it's deployed, so a broken page stops the Run at once. Rejecting Development or Staging offers **Revert Merge**, which takes the updates back out of the branch. Rejecting Production offers **Roll Back Release**, which releases the previous version's files again so Production's pipeline deploys them. Each review's Approve button says what it starts.
- **Databases upgraded after each deploy.** A new **Upgrade Database** step runs WordPress's database upgrade on each environment right after its deploy, so wp-admin doesn't stop at "Database Update Required" after a major WordPress update. It, and flushing permalinks, no longer stop to ask on Production.
- **Release type is a choice.** The update templates ask for Patch, Minor, or Major with buttons, and a workflow's text variables can list their only allowed values.
- **Logins for password-protected sites.** Save the username and password a site asks for in the browser's popup with **Add Login** on the project's **Environments** tab, for the local site and each server. Page checks, Compare, and screenshots all sign in with it, where screenshots used to capture the "401 Unauthorized" page.
- **Two new templates**, both read-only: **Compare Staging with Production**, and **Back Up Production Database**.
- **Sidebar polish.** A thin border sets the sidebar apart from the page, and its highlight always slides to the item you click.

Workflows already made from a template keep their old steps until they're made again from the template.

## 2.0.0 — 2026-12-10

- **Workflows.** Build your update routine once and run it on every site at the same time. Open **Workflows** in the sidebar and drag in **Relays**, each doing one job: check for updates, apply them, export the database, check pages, take before-and-after screenshots, clean up a server, create, merge, and delete branches, wait for a deploy pipeline, publish a release, wait for your approval, and send a notification. Conditions split a workflow into paths, Relay Groups save a few Relays to reuse anywhere, and every save is a version you can go back to.
- **Templates that update and deploy.** Start from **Production Health Check**, or from **Update All Environments**, **Update Development**, **Update Staging**, or **Update Production**. They update WordPress and plugins locally on their own branch, let you pick which updates go in, then deploy each environment in turn, with a database backup, the pipeline watched, leftover files cleaned up, and after screenshots for you to approve before anything goes further.
- **The Run Center.** Every Run, with whatever is waiting for you at the top. The **Batch Board** shows a Run on many sites at once: a row per site, a column per Relay, with progress you can watch. **Run Details** shows what each Relay found and its log, and when something needs you, the button is right there: Review, Choose Updates, Retry, or Skip. Pause, resume, change how many sites run at once mid-Run, and undo what a canceled Run changed.
- **Notifications that keep up.** You hear when a Run needs you, even with PressRoom in front, when a Relay changes something others can see (a push, a merge, a release, a deploy), and how each Run went.
- **Share workflows.** Export a workflow or a Relay Group as a file, or all of them at once, and import a teammate's: you see everything inside before it's saved. Files never include your projects or passwords.
- **GitHub, too.** PressRoom recognizes GitHub repositories as well as GitLab ones. Sign in under **Settings › GitHub** and Wait for Pipeline follows GitHub Actions. Password-protected staging sites can be given a login, kept in your Keychain.
- **A new look.** A new app icon (the classic one is still a choice in **Settings › Appearance**), and a calmer design throughout: one glowing card at the top of each page with what matters most, white surfaces, and color only where something needs you. The Overview starts with what needs you, Activity charts your week, the screenshot review, update reports, Integrity, and scan history are redrawn, and onboarding matches.
- **Everything about a project, in the project.** Integrity, Compare, and Debug Log moved from the sidebar to each project's new **Environments** tab: your local site and each server, with buttons for each. Projects, Updates, Workflows, Licenses, Activity, and Settings are ⌘1 to ⌘6.
- **Help where you are.** A **?** in the corner of each main screen plays that screen's part of the tour, and the tour now builds a workflow and runs it on every site.
- **Readable WP Engine errors.** Fatal errors from WP Engine's log arrived as one long line. They now read as a headline, where it happened, and a numbered stack trace.
- **Fixed:** a project's tabs sometimes couldn't be clicked from its Overview.

## 1.11.0 — 2026-11-29

- **FlyEnv support.** PressRoom now recognizes sites run with FlyEnv (formerly PhpWebStudy), whether FlyEnv serves them with Apache, Nginx, or Caddy. It uses the PHP version and php.ini FlyEnv runs the site with, and the database tools of the MySQL or MariaDB FlyEnv is running, so scans, updates, and database backups work as they do with Local and MAMP. **Find Projects…** can add every FlyEnv site at once.
- **Find moved projects.** If you move or rename the folder your sites live in, the affected projects now say **Folder not found** instead of failing to connect, and the Projects page offers **Find Moved Projects…**: choose where your sites are now and PressRoom finds them all, in one step, keeping their settings, groups, and history. One project can also be pointed to its new folder from its Overview, its right-click menu, or its Settings.
- **Select several projects.** Click **Select** on the Projects page (or ⌘-click a project) to pick several, then update, group, move, scan, or remove them together from the bar at the bottom. ⇧-click picks a range, a group's checkbox picks its projects, and ⌘A picks them all.
- **Add Several… is now Find Projects….** Same sheet, clearer name.
- **No false "couldn't run PHP" with FlyEnv.** FlyEnv's php.ini includes settings PHP 8.4 deprecates, so PHP printed two warnings each time it started, and PressRoom mistook them for PHP not working. They no longer get in the way.

## 1.10.2 — 2026-11-20

- **Production's updates and debug log on WP Engine.** On some WP Engine sites, reading the other environment's updates failed with "Unable to determine the document root", and the Debug Log tab couldn't read the site's settings or WP Engine's error log. PressRoom now runs WP-CLI from the site's own folder, which WP Engine needs, so both work. Nothing needs to change in your `wp-cli.yml`.

## 1.10.1 — 2026-11-17

- **Updates clean up after themselves.** After PressRoom updates, it now deletes the version it replaced and the installer it downloaded, so old copies no longer take up space on your Mac. Your projects and settings aren’t touched.

## 1.10.0 — 2026-11-15

- **Update a whole group at once.** Each group on the Projects list has an **Update Group** button (and an item in its menu) that opens Update Projects with just that group's projects chosen. Update Projects also has a group picker, so you can switch between all projects and any group with updates waiting.
- **A much faster Updates page.** With many projects and many updates, the Updates page used to take seconds to open and stuttered while scans ran. It now opens almost at once and stays smooth.
- **Production's updates, even when WP-CLI is noisy.** When a plugin on the other environment printed warnings or broke WP-CLI's plugin list, PressRoom couldn't list that environment's updates. It now tries again in simpler ways, including with plugins and themes switched off for the read, and tells you when it had to. If it still can't, it shows what WP-CLI actually said, and only suggests trusting the server when that's really the problem.
- **The right reason for a waiting add-on update.** An add-on like Gravity Forms Partial Entries could show as needing a license when it actually needs a newer Gravity Forms first. PressRoom now says **Update Gravity Forms first**, and the Licenses page no longer flags it. The same applies to WooCommerce and Elementor add-ons and to plugins that name the plugins they require.

## 1.9.2 — 2026-11-03

- **Database backups work with MAMP 7.** MAMP 7 moved its MySQL tools into a folder for each MySQL version, so PressRoom couldn't find `mysqldump` and update runs stopped before starting with "The database export failed… mysqldump: No such file or directory." PressRoom now uses the tools for the MySQL version MAMP is set to run, and works with older MAMP versions as before. Projects you've already added pick this up on their own; there's nothing to re-add.

## 1.9.1 — 2026-10-31

- **Updates always bring you to the newest version.** If PressRoom had already downloaded an update and stayed open while newer versions came out, it kept offering that first update instead of the latest one. It now notices newer releases, swaps in the newest, and checks once more before installing. If you're a few versions behind, quit and reopen PressRoom (or choose **Check for Updates…** from its menu) to get 1.9.1 directly.

## 1.9.0 — 2026-10-30

- **Composer updates, found.** PressRoom now asks Composer itself whether the plugins and themes it installs have newer versions, so private packages WordPress can't see are covered too. Each one shows its version and the one available (**Composer update**) or **Up to date**. The **Composer** list on a project's Updates tab counts the updates, lists them first, and says which need a newer version constraint in `composer.json`; the project's Overview counts them too. Apply them with Composer, then scan again.
- **Changelogs for Composer updates.** Open a Composer update's details and click **Show Changelog**: PressRoom downloads the new release with Composer, reads the changelog it ships, and deletes the download. Your project's files aren't touched.
- **Changelogs that are easy to scan.** Changelogs are now a timeline of releases: a summary of how many the update brings and how many changes of each kind, each release's date, and every note tagged **Added**, **Improved**, **Fixed**, **Changed**, **Removed**, or **Security** so the notes line up. Long updates show their newest releases first, with the rest, and the versions you already have, a click away.
- **WP Engine's error log in Debug Log.** On WP Engine, when WordPress isn't writing `debug.log` (because `WP_DEBUG` or `WP_DEBUG_LOG` is off), the Debug Log tab shows the PHP error log WP Engine keeps instead: about the last day, including warnings, without WP Engine's security auditor events. It's read the way WP Engine's own **Error Log** link reads it, and its API key never leaves the server.
- **A clearer Projects list.** Each group sits in its own card, edged in its color. **Top** and **Bottom** beside **Groups** place groups above or below the other projects, and the toolbar folds tidily as the window narrows.

## 1.8.0 — 2026-10-30

- **The Debug Log tab.** Every project page has a new **Debug Log** tab showing WordPress's `debug.log` from your local site or any server in the project's `wp-cli.yml`. It's read fresh from that environment every time, and your local site's log updates on its own while the tab is open.
- **Built for reading.** It opens on the most recent stretch of time with messages, with counts of errors, warnings, plugin messages, and notices and a chart of when they happened. Each problem appears once with how many times it was logged, a plain headline (without PHP's prefixes or WordPress's boilerplate), and the plugin, theme, or file it came from; click one for its stack trace, failed query, and each time it happened. Notices and deprecations are hidden until you ask for them. Search, filter by level or source, sort, switch to a **Timeline** of every message, and page back through time.
- **Logging off? PressRoom says so.** When there's no log, PressRoom checks `WP_DEBUG` and `WP_DEBUG_LOG`: it tells you why logging is off and gives you the lines to add to `wp-config.php`, or, when logging is on and nothing's been written, shows that all is clear.
- **Open File and Clear.** **Open File** opens the log in the app your Mac uses for `.log` files. **Clear…** empties the log after you confirm, and the tab shows it empty at once.
- **Clear messages when a server can't be reached,** saying why (no answer, a key it didn't accept, or a server PressRoom hasn't seen before) with the next step: **Try Again**, **Set Up SSH Access…**, or **Trust This Server**.

## 1.7.0 — 2026-10-29

- **Scheduled scans.** PressRoom can scan your projects for updates, and check your servers for leftover files, on its own: every day, on weekdays, or once a week, at the hour you choose. Click **Schedule Scans…** on the Updates page or **Schedule…** on Integrity (or open **Settings › Schedules**), turn a schedule on, and pick when. Each project follows the shared schedule, gets its own, or is left out, and you can set that in the schedule window or in the project's **Settings**. Schedules run while PressRoom is open, even with only its menu bar icon showing; one missed while your Mac slept runs when it wakes. Each run sends one notification summing up what it found. Turn on **Open at login** so they keep running after a restart.
- **All servers at a glance.** Integrity opens on **All servers**, a list of every project's servers with what each was compared with, when it was scanned, and what was found. Click a server to open it, or **Scan All Servers** to check them one after another. Switch to a single project with the project picker, where All servers is the first choice.
- **Choose single files to clean up.** Open a folder's files and tick just the ones to remove; the folder's switch still chooses all of them, and a folder you only partly chose says so.
- **Ignore rules.** Leave files and folders out of a project's integrity scans with rules like `.gitignore` lines, such as `wp-content/backups/` or `*.log`. Right-click a folder or file to ignore it, or open **Ignore Rules** to edit them. They're never listed or removed.
- **Compare with a branch or tag.** For a server GitLab has no deployments for, or when you're not signed in to GitLab, choose the branch or tag it should be running (from the environment's **⋯** menu, or when PressRoom says GitLab had nothing). Servers that were hidden for having no GitLab environment come back once you choose one.
- **Servers that allow SFTP only.** If a host gives SFTP access but no shell, PressRoom notices, switches that server to SFTP, and scans it that way (or choose **SFTP only** in the environment's **⋯** menu). Cleanups still back up to your Mac first and can be restored.
- **Visual profiles.** Set up once what update runs check on a kind of site, then choose it for any number of projects: the pages loaded before and after each update, the widths screenshots are taken at (desktop, the new **tablet** width, and phone), elements to hide, and how much change is flagged (**Strict**, **Balanced** over 1%, or **Relaxed** over 5%). Create them in **Settings › Visual Profiles**, or turn a project's current settings into one from its **Visual checks** card. A project can add its own pages and hidden elements on top. Projects without a profile work as before.
- **Change a plugin's update method with a right-click.** Right-click a plugin or theme on the Updates page or a project's Updates tab to choose **Update Normally**, **Never Update**, or **Require Manual Package** for that project.
- **Sections open and close smoothly** in the new settings, folding like project groups.

## 1.6.0 — 2026-10-29

- **Read a plugin's changelog before updating it.** A plugin with an update now has a **Changelog** section in its details. Click **Show Changelog** to see what the versions the update brings change, marked **New**, with earlier versions a click away. PressRoom gets it the way WordPress's **View details** link does, so premium plugins answer too: Gravity Forms and its add-ons, ACF PRO, Rank Math PRO, SearchWP, WP All Import Pro, and more. If a vendor has released a newer version since your last scan, it says so. When a plugin doesn't provide a changelog, **Open in WordPress** opens its details page on your local site.
- **See updates your local site can't.** Premium plugins such as Rank Math PRO report updates only where their license is active, which is often production alone. Turn on **Updates from another environment** in a project's **Settings** and choose a server from its `wp-cli.yml` (production is suggested). Each scan then also reads that server's plugins and themes over SSH and lists the updates your local site doesn't see, as **Needs update ZIP**, saying which server reported them. Nothing on the server changes: PressRoom reads what the server's own update check found without refreshing it. The update run pauses for the vendor's ZIP (or prepare it ahead in the plugin's details). If the server can't be reached, your local scan still finishes as usual, and the project's Overview says why.
- **A simpler hidden license key.** The Licenses page shows a saved key as a row of dots and its last four characters.

## 1.5.0 — 2026-10-28

- **Project groups.** Keep related projects together, such as a client's sites. Click **New Group** on the Projects page, name it, and drag projects in (or right-click one and choose **Move to Group**); you can also choose a group when adding projects, or in a project's Settings. Click a group to fold it (it slides closed), drag projects and groups into any order (Sort by **Your order**), click its color square to pick a preset or any hex color, and rename, scan, or delete it from its menu. PressRoom remembers it all after you quit.
- **Saved licenses.** A new **Licenses** page keeps premium plugin licenses locked with Touch ID (sealed by your Mac's Secure Enclave, so updating PressRoom never asks for your Keychain password). Choose which projects may use each one; when a project's plugin needs its license, PressRoom offers yours (on the project, the plugin, the update plan, and a paused update run) and, with one click, adds it to the plugin on your local site and confirms it with the vendor. A paused run then tries the download again. Showing or copying a key asks for Touch ID or your password. Tags (reusable, colored as you choose, deletable, and a filter on the Licenses page), the vendor account and website, renewal dates, and site limits help keep track; each license's list of projects stays folded until you open it.
- **The tour shows both:** grouping the sites it adds, and saving ACF PRO's license, then an update on a client site pausing for that license and PressRoom offering the saved one, which unlocks the update in a click. It has a new part, **Save your licenses**.
- **A steadier tour.** **Restart** when it ends, and Back plays a step again. Going back over a step plays it as it first did, and going back past an update run, a license being added, or a server cleanup quietly starts over on fresh made-up sites. The guide no longer clicks where a button isn't, its highlight stays on the control it's about, it appears as soon as the tour loads, and with Autoplay each step's text types itself out to read along. Pausing stops everything, not just the guide, and says so.
- **A tour that's easy to follow:** bigger caption text that types itself out at reading pace, friendlier step titles, a guide that rests on each control before clicking it, and a caption that keeps clear of what each step is showing: it picks its spot as a step begins, and when it has to move it fades across instead of sliding around the window.
- **Groups first or last.** Choose whether groups come before or after the projects outside them, and dragging says where things can go.
- **Sections open and close smoothly,** sliding shut rather than fading, everywhere something expands.
- **Buttons never squash.** In a narrow window, text gives way instead of buttons; Add Several's options have a row of their own.
- **A new PressRoom Tour: watch it done.** Instead of a series of spotlights, a guide's cursor now sets PressRoom up in front of you, at a pace you can follow: adding your sites, choosing how a customized plugin updates, picking the pages to check, running an update, reviewing its screenshots, cleaning up a server, and comparing local with production. Each click lights up, and each step has a short caption. Steps play on their own at the pace you choose (Relaxed, Normal, or Brisk), or turn Autoplay off and press Next; Space pauses. Jump to any milestone from the bar at the bottom. To see just one feature (adding sites, how plugins update, pages and screenshots, updating, reviewing screenshots, cleaning up a server, or comparing), choose it from **Tour a Feature** in **Settings › General › Feature tour** or the Help menu; it plays that feature alone and ends there.
- **A nicer "up to date" message.** The brief message at the bottom of the window is now a compact pill with a colored badge whose check draws itself, a ring that counts down its few seconds, a short title, and a line of detail.

## 1.4.2 — 2026-10-28

- **Integrity no longer quits PressRoom** on sites where a folder is a symbolic link in your local copy (a linked plugin, for example). Files on the server inside such a folder now count as ignored.
- **Updates go ahead over uncommitted Git changes,** as `wp plugin update` does, instead of being skipped. The report says which files had changes (they're kept in the update's recovery point, so **Restore Previous Files** brings them back).
- **Skipped updates stand out.** A run that skipped something says so at the top of its report, with each update and why; skipped updates are amber and show their reason without opening them; and the notification names them.
- **Check Again** (for a project's wp-cli.yml) is shorter, and says "up to date" or "no wp-cli.yml found" in a brief message at the bottom of the window instead of on the page.

## 1.4.1 — 2026-10-28

- **Check wp-cli.yml again.** After adding, changing, or removing servers in a project's `wp-cli.yml`, click **Check wp-cli.yml Again** on its Overview, in its **⋯** menu, or on the Compare and Integrity pages. PressRoom says what was added, changed, or removed, and new servers are ready to compare and scan.

## 1.4.0 — 2026-10-28

- **A much bigger PressRoom Tour.** Ten chapters walk you through everything PressRoom does, live in the real app on made-up sites: adding projects (one or a whole folder), scans, how each plugin updates and its notes and license, the pages every run checks, the update plan, a full update run (database export, backups, screenshots, a pause for a premium plugin's license, a broken page caught and restored in one click), screenshot review (slider, side by side, highlighted changes, script errors traced to their plugin, phone width, ignored areas, and a celebration when you're done), updating several projects, comparing two sites (sections and ignored selectors included), an Integrity scan and cleanup with its backup, Activity, the menu bar, and Settings. A spotlight dims everything but what each step is about, the card sits right beside it, and you can jump to any chapter. It's still entirely simulated: your projects, sites, servers, and settings aren't touched.

## 1.3.0 — 2026-10-28

- **The PressRoom Tour.** PressRoom shows you around itself: the real app, running on three made-up sites, scans them, updates one (backups, checks, and report included), compares two of their pages, and visits Integrity and Settings, pointing out each feature as it goes. It's offered after the welcome (skip it, or leave at any point) and any time from Settings › General or Help › PressRoom Tour. It's entirely simulated: your projects, sites, servers, and settings aren't touched, and the made-up sites are deleted when the tour ends.
- **Diagnostics.** PressRoom keeps a log of what it does and saves a report on its own when a scan, update run, integrity scan or cleanup, or comparison fails or is stopped, or when PressRoom quits unexpectedly. Find them in **Settings › Diagnostics**, where **Export…** saves everything as one file to share when you ask for help. If PressRoom quit unexpectedly, it tells you the next time it opens.

## 1.2.0 — 2026-10-28

- **Add several projects at once.** Add Several… finds every WordPress site in a folder (such as ~/Sites or MAMP's htdocs) or in Local, detects each one's environment, and adds the ones you choose, then scans them.
- **Update several projects at once.** Update Projects… on the Updates page applies updates to the projects you choose, one at a time, each with its usual backups, checks, and report. Updates that need a ZIP or a license are left out unless you include them, so it can run unattended.

## 1.1.2 — 2026-10-28

- The sidebar can't be squeezed narrower than its header: the PressRoom name and "WordPress Update Center" always fit on one line each.

## 1.1.1 — 2026-10-28

- In Compare's Custom mode, the first site is now blue and the second red.

## 1.1.0 — 2026-10-28

- Compare has no page limit: add as many pages as you like. The 10-page limit applies only to the pages checked after updates.
- Compare opens on **Custom**: compare any two addresses, no project needed. Pick it again from the project menu any time.
- A project's Compare list now starts empty. **Import Project Pages** adds its homepage and pages to check in one click.
- The sidebar button no longer looks squeezed on macOS 26 and later.
- Simpler sorting on the Projects page: one **Sort by** menu lists every order by name ("Name, A to Z", "Name, Z to A", "Recently scanned first", and so on), replacing the separate reverse button that changed the menu's options.
- The Projects list fits a narrow window: "Sort by" stays on one line, and project names keep their room (the Environment and Last Scan columns step aside until the window is wider).

## 1.0.0 — 2026-10-28

The first public release.

- **Easy install.** PressRoom comes as a DMG: open it and drag PressRoom into Applications.
- **A welcome tour** the first time you open PressRoom: what it does, how updates work, notifications and other choices to make up front, and a way to add your first project. See it again from Help › Welcome Tour.
- **WP-CLI installs itself.** If your Mac doesn't have WP-CLI, PressRoom downloads the official copy for its own use when you add a project or edit its environment, and checks it before using it. No password, and nothing else on your Mac changes.
- **A new README** with screenshots and plain-language walkthroughs of every feature.
- The Welcome screen now explains that updates run only when you choose them, each with a backup and checks afterward.
- **Updates itself.** PressRoom checks for new versions, shows an orange dot on its menu bar icon when one is ready, and installs it in a few seconds from the icon's right-click menu (**Update to PressRoom…**) or **PressRoom › Check for Updates…**. Updates are checked to be genuine PressRoom builds before they're installed. Turn on automatic downloads in Settings › Updates.
- Compare: tell it CSS selectors to ignore, such as sliders or chat widgets, and they're hidden on both environments so they don't count as differences.
- **Menu bar icon.** See what PressRoom is working on, with progress, from the menu bar; turn notifications on or off, open Settings, or quit. Right-click it for a quick menu, including Quit. Hide it from its own menu, and bring it back in Settings.
- Choose Light, Dark, or System appearance, and have PressRoom open at login (off by default), in Settings › General.
- **Notifications.** PressRoom tells you when a scan, update run, integrity scan or cleanup, or comparison finishes, or when a run needs you. Choose which in Settings, and override them per project (or turn them off) in each project's settings.
- Compare: choose sections per page, alongside or instead of the whole page; clear the preset pages in one click; compare against any address with Custom; Cancel discards a comparison in progress; and Review is now the main button once results are in.
- Screenshots and comparisons are deleted automatically after 14 days (adjustable in Settings), and can be deleted all at once.
- A friendlier project switcher, with each project's theme screenshot.
- **Compare environments.** A new Compare section shows your pages on two environments side by side, such as your local site and staging: how they look on desktop and phone, how different each one is, and which JavaScript errors only one of them throws. Add any page just for comparing, or focus on parts of pages, like the header or a form, by their CSS selector. Server addresses are filled in from wp-cli.yml, GitLab, or WP Engine when possible, and you can type one in. It only loads pages, like a visitor would.
- **Browser checks with your screenshots.** Pages are now captured at phone width as well as desktop (you can turn this off per project), and PressRoom flags JavaScript errors that appear after a run, naming the plugin or theme whose script threw them. In the review, drag over things that change on their own, like sliders or dates, to leave them out of comparisons, or list CSS selectors in project settings to hide them before every screenshot.
- **Safer update runs.** Plugins that depend on another plugin now update after it, and are skipped if it didn't update. If your local site stops mid-run, PressRoom pauses with Retry instead of failing. A run you stopped, or one interrupted by quitting, can be resumed with one click. When a run pauses while you're in another app, a notification tells you why.
- Scanning and cleanup animations start smoothly instead of stuttering as they appear.
- When a server doesn't answer SSH, PressRoom explains the likely reason: for example, that the server is up but only accepts SSH from approved addresses, and that your VPN isn't connected.
- **Integrity checks and cleanup.** The Integrity section finds files left on your staging and production servers after they were removed from the repository, such as old plugin files and deleted themes, and shows the commit that removed each one. Scans only read. When you choose to clean up, PressRoom backs the files up to your Mac first, removes them, checks the site still loads, and lets you restore them with one click. PressRoom confirms on the server that everything is gone (and tells you exactly what isn't), shows fun animations while scanning and cleaning up, and deletes cleanup backups after 30 days (adjustable in Settings).
- **SSH setup built in.** If a server doesn't recognize your Mac yet, PressRoom creates an SSH key, copies it for you, opens your host's SSH Keys page, and tests the connection until it works.
- **Sign in with GitLab** in Settings (no setup needed), so PressRoom knows which version of your code each server runs. It's read-only: nothing on GitLab is ever changed.
- **Apply updates safely.** Review Updates lets you choose updates and confirm what will change and how it's protected. PressRoom then applies them one at a time: it checks Git for uncommitted work, copies each update's files first, exports the database, and verifies the site afterward (WordPress loads, the right version is installed, pages respond as before, no new PHP errors).
- Runs pause for a ZIP or a license when needed, with Set License, Retry Update, Use a ZIP Instead, Skip, and Stop.
- Clear results for every update, with the evidence behind any problem and one-click Restore Previous Files or Restore Database.
- Update history in each project, with recovery points kept for the last 10 runs (configurable in Settings).
- Choose extra pages to check after updates in each project's settings.
- A live progress bar shows how far an update run has come.
- Optional before-and-after screenshots of your key pages, compared in the app when the run ends (side by side, with a slider, or with changes highlighted), then deleted with one click. A playful camera animation shows progress while screenshots are taken. Screenshots wait until each page has fully loaded and finished styling, so nothing is caught half-styled.
- Bigger, easier switches for every on/off option. Only the switch itself toggles, and it animates between on and off.
- A scanning animation shows each step of a project scan as it happens, and Scan All on the Updates page shows every project's progress.
- On the Updates page, click anywhere on a project's header to open it; project headers stand out more from their updates.
- Update run folders are named by date, time, and project, so you can find a run in Finder.
- Reviewing screenshots is more fun: animated checkmarks, a "Looks good" sticker, and confetti when you finish.
- A cleaner Settings page.
- Adding pages to check is easier: paste full URLs (PressRoom keeps just the path), or choose pages from your site's published content by type (Pages, Posts, and so on), sorted A–Z or newest first. Content without pages of its own, such as testimonials, is left out automatically, and you can hide any other type. Archive pages and category, tag, and other term pages are listed too, and posts can be narrowed to one category or term. Clear All starts the list over. The homepage appears as the first page and can't be removed, and a counter shows how many of the 10 pages you've used, in the list and while choosing pages. In Choose Pages, pages already on your list can be turned off to make room, and the checked pages are shown at the top, where one click unchecks one (or checks it again).
- Fixed page checks for sites served over plain HTTP (most local sites), which were blocked and left updates only partly verified.
- The finalized PressRoom app icon, made in Icon Composer, so macOS renders it natively with its glass and lighting in Finder, the Dock, Launchpad, and the About panel. The sidebar, Welcome screen, and Settings › About use it too.
- Plugins show their own icons, and themes show their screenshots.
- License checks for premium plugins, with a link to each plugin's license settings in your local site's admin when a license is missing, expired, or invalid.
- A Licenses list in each project's Updates tab, with a Set License button for each plugin. For an inactive plugin, whose license page doesn't exist yet, the button opens the Plugins page and explains what to activate first.
- Update plans show what will run unattended, where the run will pause for a ZIP or a license, and what's held back.
- License-Managed is no longer an update method: PressRoom now handles licenses automatically for every plugin. Plugins that used it switch to Update Normally and keep their notes and prepared ZIPs.
- Plugins and themes with a note show a "See note" tag, and their settings window links straight to the note.
- Reverse the Projects list's sort order with the button beside the Sort menu.
- A Composer tab lists the plugins and themes Composer installs.
- Simpler Updates tabs: Special Handling lists plugins and themes set to Never Update or Require Manual Package, or symlinked (Composer ones have their own tab), and updates blocked by the site's PHP or WordPress version appear under Needs Review.
- Symlinked plugins and themes are labeled "Symlinked" and left out of updates.
- Neater plugin lists: versions, statuses, and buttons line up in columns.
- Updated brand colors and a clearer selection indicator in update settings.
- Fixed the sidebar so choosing a section while a project is open shows that section.
- Fixed a rare hang when several WP-CLI commands finished at the same time.

## 0.2.0 — Update policies

- Choose how each plugin and theme may be updated: Update Normally, Never Update (with a reason), Require Manual Package, or License-Managed.
- Never Update is enforced everywhere: those components are listed as held back and never included in an update.
- Supply a vendor ZIP for premium plugins. PressRoom checks the archive's structure, plugin identity, and version before accepting it, without extracting it.
- Clearer statuses: "Up to date" only when the update source confirms it, plus Manual update required, Blocked by PHP or WordPress requirements, Managed by Composer, and No update source.
- Detects Composer-installed and Git-committed plugins and themes.
- Preview the update plan for a project, including what's held back and why.
- Scan history shows what changed between scans.

## 0.1.0 — First preview

- Add WordPress projects with a guided four-step setup.
- Automatic detection of LocalWP, MAMP / MAMP PRO, and custom PHP environments, with manual overrides.
- Read-only connection test with clear explanations and next steps.
- Scan core, plugins, and themes for updates, including updates that need a manual package.
- Projects dashboard with an attention summary, search, filters, and sorting.
- Project overview, updates, and settings; a combined Updates view; activity history.
- Light and dark appearance.
