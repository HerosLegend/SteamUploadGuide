# Publishing a Build to Steam

Put files in `content\`, run `steamcmd` against an app VDF, then publish in Steamworks.
Uploading alone does not make a build live.

## Apps

| Game | AppID | Windows depot | Linux depot | Script |
|---|---|---|---|---|
| Koitsugi | 2752150 | 2752151 | 2752152 | `app_Koitsugi.vdf` |
| Koitsugi Playtest | 3704780 | 3704781 | 3704782 | `app_KoitsugiPlaytest.vdf` |
| Hero Coloring Book | 4079640 | 4079641 | 4079642 | `app_build_HeroColoringBook.vdf` |
| HCB Playtest | 4098610 | 4098611 | 4098612 | `app_build_HeroColoringBookPlaytest.vdf` |

Ignore `simple_app_build.vdf` and `run_build.bat` — Valve's stock examples, not yours.

---

## 1. Clear the content folder

Delete the contents of `content\Windows\` and `content\Linux\`.

```
tools\ContentBuilder\
├── builder\              steamcmd.exe lives here
├── builder_linux\
├── builder_osx\
├── content\
│   ├── Windows\          <- empty this in step 1
│   └── Linux\            <- empty this in step 1
├── output\
├── scripts\              app and depot .vdf files
└── run_build.bat
```

`Windows\` and `Linux\` are folders you make yourself — they are not part of the SDK download.

All four apps share these folders. Leftover files from a previous build will ship.

## 2. Add the new builds

- Windows output → `content\Windows\`
- Linux output → `content\Linux\`

Delete `TheKoiProject_BurstDebugInformation_DoNotShip\` from both.

Check the executable names match the Launch Options set in Steamworks
(*Installation → General*). These are set per-platform — currently Windows is
`TheKoiProject.exe`, Linux is `Koitsugi.x86_64`.

## 3. Edit the app VDF

Open the script for your app and update `"Desc"`. Everything else can usually stay.

```
"AppBuild"
{
    "AppID"       "2752150"
    "Desc"        "Date + what changed"
    "Preview"     "0"
    "SetLive"     ""
    "ContentRoot" "..\content\"
    "BuildOutput" "D:\build_output\"
    "verbose"     "0"

    "Depots"
    {
        "2752151" "depot_Koitsugi_Windows.vdf"
        "2752152" "depot_Koitsugi_Linux.vdf"
    }
}
```

| Option | What it does |
|---|---|
| `Desc` | Internal build label, visible only in the Steamworks build list. Always update. |
| `Preview` | `1` = dry run. Builds the file list, uploads nothing. Use it to verify contents first. |
| `SetLive` | Branch to auto-publish to. Leave empty and publish manually. Cannot target `default`. |
| `BuildOutput` | Cache and logs. Build fails if this path doesn't exist — change to `..\output\` if needed. |
| `verbose` | `1` for per-file detail when something breaks. |

The depot VDFs map one folder to one depot and rarely need changes.

## 4. Upload

From the `ContentBuilder` folder:

```
builder\steamcmd.exe +login your_steam_username +run_app_build ..\scripts\app_Koitsugi.vdf +quit
```

Replace `your_steam_username` with your own Steamworks account name.

Omit the password — steamcmd prompts for it and for a Steam Guard code. Being asked for
Steam Guard after a gap is normal; the cached token expires.

On failure, check `builder\logs\stderr.txt` and the log in `BuildOutput`.

## 5. Publish

1. Steamworks → your app → **Builds**
2. Find the build by its `Desc`
3. Select a branch → **Preview Change** → **Publish**

Publishing to `default` requires a second confirmation. For a playtest, publish to the
playtest app's `default` — access is controlled by the invite list.

---

## Notes

- `run_app_build` is a steamcmd console command, not a file — don't go looking for it. The
  `+` prefix means "run this on startup." `run_build.bat` is only a wrapper around that
  same line; the one shipped with the SDK contains Valve's placeholders.
- The command is the same shape for every app — only the `.vdf` path changes, since the
  AppID and depot IDs live inside it. Main and playtest share a build, so they can be
  chained in one login: `... +run_app_build ..\scripts\app_Koitsugi.vdf +run_app_build ..\scripts\app_KoitsugiPlaytest.vdf +quit`
- Drop `+quit` while troubleshooting, or the window closes before you can read the error.
- Playtests are separate apps. Uploading to Koitsugi (2752150) does nothing for the
  playtest (3704780).
- If a build is unexpectedly large, run with `Preview "1"` to see the file list without
  uploading.
- `builder\config\config.vdf` holds your account name and a machine token. Don't copy it
  to another machine. Deleting it is safe — it regenerates on next login.
