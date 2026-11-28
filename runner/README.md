# Project runner

A generic, project-neutral page that walks a project through a list of items. The first walk is
**records and access gathering** (`walks/records_walk.json`). The same shell is reused for every
project; nothing about any one project lives in this folder.

## The rules this folder obeys

- **This repository is public.** Everything in `runner/` is readable by anyone with the URL. So the
  folder holds only the empty shell and the generic item list. **No project name, person, figure,
  answer or status is ever committed here.**
- **Not linked from the site index, ever.** It is reached only by the direct link. The page carries
  `noindex,nofollow`, and `robots.txt` at the repository root carries `Disallow: /runner/`. Neither
  of those is access control; they only keep it out of search.
- **Project data lives in that project's own Google Drive folder**, in one JSON file, read and
  written by the page after Google sign-in. Drive's own sharing is the access control.
- **Secrets never enter this repository.** Anything secret is in a `.env` file on the laptop,
  outside this repository, read only by local sync scripts. The repository `.gitignore` already
  blocks `.env` and `*.env`. The Google OAuth **client ID** is not a secret (every page that uses
  Google sign-in publishes it), so it sits in `runner_config.json`, never in code.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: shell, styles and script. No content, no project data. |
| `runner_config.json` | Settings: page title, footer, Google client ID, Drive scope, default folder name, file name prefix, the "who gathers it" options, and the list of walks. |
| `walks/records_walk.json` | The generic records and access walk: stages, status options and 37 items. Edit items here, never in code. |
| `README.md` | This file. |

To add another walk: drop a new JSON file of the same shape in `walks/`, add it to `walks` in
`runner_config.json`, and open the page with `?walk=<its id>`. The first walk listed is the default.

## How the page stores answers

- **Not signed in** (or no client ID configured): the walk shows in full and every answer saves to
  this browser's localStorage only, keyed by the project label. The page says so in a line at the top:
  "Answers save in this browser only. Nothing is saved to Drive."
- **Signed in with Google**: type the project label, type a Drive folder name (or paste a folder
  link), press **Open or create the project file**. The page finds or creates the folder, then finds
  or creates `runner_<label>.json` in it (the label lower-cased, letters and digits only). From then
  on every change saves to Drive about a second and a half after the last edit, and to the browser.
- Before every save the page re-reads the Drive file and merges item by item; for each item the
  answer with the newer `updatedAt` wins. Two people working the same file do not erase each other.
- **Export project file (JSON)** saves the current project file to the computer at any time.
- **Import a project file (JSON)** loads a project file from the computer (for example a seed
  prepared on the laptop). It switches to the project the file names, merges with the
  same rules as a Drive save (newer `updatedAt` wins, nothing is dropped), saves to this browser,
  and, when signed in, saves to the Drive project file (opening or creating it first). This is
  the way to bring in a file made outside the page: under `drive.file` the page cannot see a file
  uploaded to Drive by hand.

## The Drive data file shape

One file per project. Field names are plain camelCase.

```json
{
  "schemaVersion": 1,
  "projectLabel": "Short project label",
  "updatedAt": "2026-11-27T15:04:05.000Z",
  "walks": {
    "recordsWalk": {
      "extraItems": [
        {
          "id": "extraAbc123",
          "stage": "dayOne",
          "area": "Operations",
          "ask": "What is needed, in neutral words",
          "why": "Why it matters, in money",
          "period": "", "bestForm": "", "alsoFine": [], "whoUsuallyHasIt": "", "verifyBy": "",
          "oftenLate": false,
          "addedAt": "2026-11-27T15:04:05.000Z"
        }
      ],
      "hiddenItemIds": ["stockList"],
      "answers": {
        "licenseProof": {
          "whoGathers": "Dale",
          "available": "haveIt",
          "note": "Short note",
          "updatedAt": "2026-11-27T15:04:05.000Z"
        }
      }
    }
  }
}
```

- `whoGathers`: one of `gathererOptions` in `runner_config.json`, or empty.
- `available`: `haveIt`, `requested`, `doesNotExist`, `notApplicable`, or empty (not settled yet).
- `extraItems`: project-specific additions. The page's "Add a project-specific item" box writes
  here; a sync script can too. Same shape as an item in the walk file.
- `hiddenItemIds`: generic items this project leaves out entirely. Edited in the file, not the page
  (in the page, mark an item "Not applicable" instead, which keeps the record).

## The UDE list and the sales first switch

Below the walk sits the **UDE list** step. A UDE is something that keeps happening and costs money;
time counts, because time is paid for.

- Each UDE has `area` (one of `udeAreas` in `runner_config.json`), `problem`, `moneyPath` (how it
  costs money), `dollarsPerYear`, `owner` and `note`. Add one in the "Add a UDE" box; each card has
  **Edit** and **Archive**. Archive only sets `archived: true`; nothing is ever deleted. **Show
  archived** brings archived cards back into view, with a **Restore** button.
- A UDE with an empty `moneyPath` shows as **"UDA (no money path yet)"**. It is listed but gets no
  rank and is left out of every dollar total until a money path is typed.
- **Sales first is ON by default** for every project. While it is on, every Sales UDE ranks first,
  then the other areas in `udeAreas` order, and `dollarsPerYear` high to low inside each area. Each
  ranked card shows its rank number. A meter shows each area's share of the ranked dollars; when
  sales is under half, a note says so, and says the page will not flip the switch.
- **"Sales is not the constraint"** flips it off. It refuses without a one-line reason in the box
  above it ("Type the one-line reason first. The switch did not move."). With a reason, it opens the
  area order picker, prefilled from `areaOrderWhenSalesOff`; move areas with Up and Down, then
  confirm. Every UDE is then ranked by that order. The banner reads "Sales first is OFF since
  <date>. Reason: <reason>". While off, **Edit the area order** changes the order again.
- **Turn sales first back on** restores the sales first ranking. Every flip, either direction, adds
  an entry to `salesFirstHistory` (shown under "Switch history").
- The area list (`udeAreas`), which area is sales (`salesArea`) and the off order
  (`areaOrderWhenSalesOff`) live in `runner_config.json`, never in code. The walk's "Area"
  placeholder comes from `udeAreas` too.

These fields live in the same project file as the walk answers (browser and Drive), at the top level:

```json
{
  "udes": [
    {
      "id": "udeAbc123", "area": "Operations", "problem": "What keeps happening",
      "moneyPath": "How it costs money", "dollarsPerYear": 0, "owner": "", "note": "",
      "archived": false, "archivedAt": "",
      "createdAt": "2026-11-28T15:04:05.000Z", "updatedAt": "2026-11-28T15:04:05.000Z"
    }
  ],
  "salesFirst": { "on": true, "offDate": "", "reason": "", "areaOrder": ["Operations", "Collections", "Sales", "Finance", "Management"], "updatedAt": "" },
  "salesFirstHistory": [
    { "id": "flipAbc", "at": "2026-11-28T15:04:05.000Z", "date": "2026-11-28", "action": "off", "reason": "One line", "areaOrder": ["Operations", "Collections", "Sales", "Finance", "Management"] }
  ]
}
```

Merge rules on every Drive save: UDEs merge by `id` and the later `updatedAt` wins; the switch takes
whichever `salesFirst` has the later `updatedAt`; history keeps every entry from both sides. A
project file saved before this step existed loads with an empty list and sales first ON.

## Google sign-in setup (one time per OAuth client)

1. In the Google Cloud console: APIs and Services, Library, enable **Google Drive API**.
2. Credentials, Create credentials, OAuth client ID, type **Web application**. Under **Authorized
   JavaScript origins** add the exact origin the page is served from (scheme plus host, no path, no
   trailing slash). Leave Authorized redirect URIs empty; the token client returns to the page.
3. OAuth consent screen: add the Drive scope set in `runner_config.json`. While the app is in
   Testing, add each Google account that will sign in as a test user.
4. Paste the client ID into `googleClientId` in `runner_config.json`.

Sign-in cannot be tested from a `file://` page or a different origin; only from the served origin.

**Scope.** The default is `drive.file`: the page can see only the folders and files it created
itself (or that were opened with it). That is the narrowest scope and needs no Google review, and it
is enough when the page creates the project folder and file. It cannot open a folder or file someone
else created by pasting a link, including a file another person's sign-in created and shared. If the
project file must be opened by several people from several accounts, the scope has to change to
`https://www.googleapis.com/auth/drive` (broad; fine in Testing with listed test users, needs Google
verification to publish), or the page needs the Google Picker added. That is a decision, not a
default.

## The laptop `.env` (names only, values never committed)

The page itself reads no `.env`. These are the keys the local sync scripts expect. The scripts are
not built yet; the names are fixed here so they get built to match.

| Key | What it holds |
|---|---|
| `RUNNER_GOOGLE_CLIENT_ID` | The OAuth client ID for the installed-app (laptop) flow |
| `RUNNER_GOOGLE_CLIENT_SECRET` | The secret for that installed-app client |
| `RUNNER_GOOGLE_REFRESH_TOKEN` | The refresh token the laptop flow stores after the first sign-in |
| `RUNNER_DRIVE_FOLDER_ID` | The project's Drive folder |
| `RUNNER_PROJECT_FILE_ID` | The project's data file in that folder |
| `RUNNER_GITHUB_TOKEN` | Token for pushing the shell to a client-owned repository at handoff |
| `RUNNER_CLIENT_REPO` | The client-owned repository the shell is copied to |

The `.env` lives in the house credentials area on the laptop, one per project, outside every
repository. The credentials register for the project points at it; no value is ever copied into a
note, brief, memory file or deliverable.

## Handoff to the client

The aim is to move each project's runner to the client as soon as practical, and keep a working
connection through GitHub and Drive.

1. **Repository.** The client creates a GitHub account (Google sign-in where offered) and a
   repository. Copy this `runner/` folder into it unchanged, plus a `robots.txt` with the same
   Disallow. Turn on GitHub Pages. Give Dale collaborator access.
2. **OAuth client.** The client creates their own Google Cloud project and OAuth client with their
   Pages origin as the Authorized JavaScript origin, and puts that client ID in their copy of
   `runner_config.json`. One OAuth client per client; never reuse another project's.
3. **Drive.** The client owns the Drive folder holding the project file (create it under the
   client's account, or transfer ownership of the existing one). Share it with Dale as editor.
   Check the scope note above: under `drive.file` the client should open the file once through
   their own copy of the page so it is the client's app that created or opened it.
4. **Laptop.** Point `RUNNER_DRIVE_FOLDER_ID`, `RUNNER_PROJECT_FILE_ID` and `RUNNER_CLIENT_REPO` in
   that project's `.env` at the client-owned copies.
5. **Close-out.** When the engagement ends, the client keeps everything. Dale's collaborator and
   Drive access come off unless the client asks to keep them, and the project's `.env` and
   credentials rows are removed. This shell stays on the site because it holds no project data.

## Checking it yourself

- Open the page by its direct link. The line at the top says where answers are being saved.
- Count: the walk shows 37 items across 5 stages (gate 3, day one 19, first week 5, after the plan
  is signed 3, weekly 7).
- In Drive, the project file's modified time changes within seconds of an edit when signed in.
