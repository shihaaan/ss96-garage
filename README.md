# SS96 Garage

The portfolio of SS96 builds, live at https://garage.ss96.co.nz

## Files

- `index.html` is the landing page, with one job card per build
- `photos` holds the card photos
- `style.css` is shared by every page
- `CNAME` tells GitHub Pages which domain to serve

## Going live

1. Create a new GitHub repo (for example `ss96-garage`) and upload all of these files, keeping the `photos` folder.
2. In the repo, go to Settings, then Pages. Set the source to the `main` branch, root folder.
3. In Rocketspark DNS for ss96.co.nz, add a record:
   - Type: CNAME
   - Name: `garage`
   - Value: `shihaaan.github.io`
4. Back in Pages settings, confirm the custom domain reads `garage.ss96.co.nz`, wait for the DNS check, then tick Enforce HTTPS.

## Adding a new build

1. Add the card photo to `photos`.
2. On `index.html`, copy a job card, update the job number, links and status, and keep the open bay card last.
3. Update the Delivered and In the workshop counts in the hero.

## Status stamps

- `stamp done` shows Delivered
- `stamp wip` shows In the workshop
- `stamp open` shows Taking bookings, for the open bay

On a build sheet, the progress tracker uses `class="done"` for finished steps and `class="now"` for the current one.
