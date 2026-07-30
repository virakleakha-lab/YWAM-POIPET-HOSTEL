# YWAM Poipet Hostel — Room Management

The whole app is the single file `index.html`. No build step, no dependencies.

## Put it online — the fast way (no GitHub)

1. Go to **[app.netlify.com/drop](https://app.netlify.com/drop)**
2. Drag this **folder** onto the page
3. Netlify gives you a link straight away

That's it. To update later, drag the new folder onto the same site under
**Deploys → Deploy manually**.

## Put it online through GitHub

1. Upload `index.html` to the repository — it must keep that exact name, at the top level of
   the repo, not inside a folder.
2. In Netlify: **Add new site → Import an existing project** → pick the repository.
3. Leave **Build command** empty and set **Publish directory** to `.` (a single dot).
4. Deploy.

If a deployment fails, it is almost always one of these three:
- the file is not named `index.html`
- it sits in a subfolder instead of the repo root
- a build command is set when there is nothing to build — clear it

## Using the app

Open the link and sign in with your reception account. The base's current records are already
in the file: rooms, guests, teams, staff residents and the activity log.

**Each device keeps its own copy.** If you check someone in on your phone, the office computer
will not see it. Everyone opening the link starts from the same records and then goes their own
way. To have one shared board that every device reads and writes, the app needs a database —
see `supabase-setup.sql` in the main project.
