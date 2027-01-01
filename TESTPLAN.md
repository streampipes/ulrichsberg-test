# End-to-end test plan

For the Claude agent on the tournament laptop. It tests the whole chain: laptop, result entry, Git, GitHub, website, phones and printing. The tournament is on 2 January 2027.

Work through the parts in order. Steps marked **[User]** need the person at the laptop: say exactly what to do, wait, then check the outcome yourself. Messages of the program are German and are quoted as they appear.

## Rules

1. **Only ever write to `streampipes/ulrichsberg-test`.** Never push to, clone over or edit `streampipes/ulrichsberg`; reading it is fine. If a check in part 0 fails, stop.
2. When the user asks you to follow this file, that covers the commits and pushes described here, made by `tool/input.py`. No other pushes, no force push, no history changes.
3. Don't change anything in `tool/`, and don't fix problems you find. Write them down and tell the user.
4. Never handle passwords or tokens. The user signs in.
5. Only one `input.py` at a time. Ask the user to close theirs before you start yours.
6. Report what really happened. A skipped step is "skipped", not "passed".
7. If a result differs from the expected one, save the output, repeat the step once, and record both outcomes. Stop if results get lost or wrong results are published.

If time is short, parts 0, 1, 3, 5, 6, 9 and 10 matter most.

## Commands

Run everything in the tournament folder `ulrichsberg-test`, in bash (Windows: Git Bash). `PY` below means `python3` on a Mac and `py -3` on Windows (`python` if `py` is missing). Temporary files go into `../e2e-tmp`, outside the repository.

`PY tool/input.py < FILE` enters results without the menu: one answer per line, `q` at the end.

Save this as `../e2e-tmp/helper.py`:

```python
import json, os, re, subprocess, sys, time

sys.path.insert(0, os.path.join(os.getcwd(), "tool"))
from build import ROOT, use_utf8
from tournament import load

SITE = "https://streampipes.github.io/ulrichsberg-test/"


def entries(phase):
    """Input lines for all open matches of 'group' or 'final', then q."""
    matches = [m for key in ("men", "women") for m in load(ROOT, key).view
               if not m["played"] and (m["phase"] == "group") == (phase == "group")]
    for m in sorted(matches, key=lambda m: (m["slot"], m["court"])):
        if phase == "group":  # the lower team number wins
            a, b = (int(m[t]["id"][1]) for t in ("team1", "team2"))
            lose = 20 - 2 * abs(a - b)
            sets = [f"20:{lose}" if a < b else f"{lose}:20"]
        else:  # the team named first wins
            sets = ["20:12"] if m["best_of"] == 1 else ["15:10", "10:15", "15:12"]
        print("\n".join(["o", m["id"], *sets, "j"]))
    print("q")


def data(html):
    page = json.loads(re.search(r'<script id="data" type="application/json">(.*?)</script>', html, re.S)[1])
    return page.pop("updated"), page


def local():
    with open(os.path.join(ROOT, "dist", "index.html"), encoding="utf-8") as file:
        return data(file.read())


def state():
    """Summary of the local pages."""
    for c in local()[1]["competitions"]:
        played = [m["id"] for m in c["matches"] if m["played"]]
        tables = load(ROOT, c["key"]).tables
        print(c["key"], "| stage:", c["stage"], "| played:", len(played), "of", len(c["matches"]))
        print("  tables:", {g: [row["id"] for row in t["rows"]] for g, t in tables.items()})
        print("  ranking:", [r["id"] for r in load(ROOT, c["key"]).ranking])


def live(seconds=240):
    """Wait until the website shows the same data as the local pages."""
    wanted, begin = local()[1], time.time()
    while time.time() - begin < seconds:
        html = subprocess.run(["curl", "-fsS", f"{SITE}?{time.time()}"], capture_output=True).stdout.decode("utf-8")
        if html and data(html)[1] == wanted:
            print(f"OK: website is up to date after {time.time() - begin:.0f} s")
            return
        time.sleep(5)
    sys.exit(f"FAIL: website still differs after {seconds} s")


use_utf8()
{"entries": entries, "state": state, "live": live}[sys.argv[1]](*sys.argv[2:])
```

- `PY ../e2e-tmp/helper.py entries group` prints the answers for all open group matches, `entries final` those for the final round.
- `PY ../e2e-tmp/helper.py state` shows what the local pages contain.
- `PY ../e2e-tmp/helper.py live` waits until the website shows the same as the local pages, 4 minutes at most. Called **live check** below.

## Part 0: Safety

| # | Do | Expect |
|---|---|---|
| 0.1 | `git remote get-url --push origin` | ends with `streampipes/ulrichsberg-test.git` |
| 0.2 | look at `title` in `data/site.json` | starts with `TEST` |
| 0.3 | `git fetch`, `git status -sb` | branch `main`, not ahead or behind, no changed files |
| 0.4 | look at the six files in `results/` | all contain only `{}`. Otherwise ask the user whether the results may be removed |
| 0.5 | `git rev-parse HEAD` | write it down as **START** |
| 0.6 | `git ls-remote https://github.com/streampipes/ulrichsberg.git main` | write it down as **REAL** |

## Part 1: Laptop

| # | Do | Expect |
|---|---|---|
| 1.1 | `PY --version`, `git --version` | Python 3.10 or newer, Git found |
| 1.2 | `git config user.name`, `git config user.email` | both set. They are public, so check with the user that the address may be seen |
| 1.3 | `git submodule status` | a line for `tool` without `-` or `+` in front |
| 1.4 | in `tool/tests`, at the same time: `PY -m unittest test_tournament`, `PY -m unittest test_plan`, `PY -m unittest test_input` | `OK` three times. They work in temporary copies and push nothing |
| 1.5 | `PY tool/build.py` | `Seiten gebaut: …` with four pages, no `Warnung` |
| 1.6 | **[User]** sign in to GitHub if not done yet (`tool/README.md`, "Einrichten", step 4) | |
| 1.7 | `git push --dry-run` | `Everything up-to-date`, no question for a password |
| 1.8 | **[User]** double-click `start-windows.bat` or `start-mac.command` | a window with `Veröffentlicht.` and a menu with courts 1 to 4. Enter `q`, then close it |

On a Mac the first start may have to be allowed under *Systemeinstellungen → Datenschutz & Sicherheit*. Windows may show a similar warning.

## Part 2: Pages before the first match

| # | Do | Expect |
|---|---|---|
| 2.1 | live check | `OK` |
| 2.2 | `helper.py state` | both `stage: group`; men `0 of 26`, women `0 of 31` |
| 2.3 | **[User]** open `dist/monitor.html` in the browser, full screen (F11, Mac: Ctrl+Cmd+F) | title with TEST, four courts, no names cut off |
| 2.4 | **[User]** look at the heart in "Rohrbach im ❤️" in the match list | a heart, not a box. In the 12:30 match against Heinzimännchen it may be cut off: known, note it |

"Aktuell" appears only on the day of the tournament. Before that it is correct that it is missing.

## Part 3: Entering and publishing

Save these answers as `../e2e-tmp/entry.txt`, one per line (an empty line is an answer too):

```
3
abc
20:19
20:15
vielleicht
j
o
M17
o
X1
o
M01
9
1

1
20:10
n
q
```

Run `PY tool/input.py < ../e2e-tmp/entry.txt`.

| # | Expect |
|---|---|
| 3.1 | `abc` is refused with `Bitte so eingeben`, `20:19` with a message about `mindestens 2 Punkte` |
| 3.2 | M01 (VC Passau against Rohrbach im Herzen) is saved as 20:15, then `Veröffentlicht.` |
| 3.3 | `M17 kann noch nicht eingetragen werden`, `X1 gibt es nicht`, `M01 hat schon ein Ergebnis` |
| 3.4 | `9` is refused; both attempts on court 1 end with `Abgebrochen, nichts gespeichert.` |
| 3.5 | `results/men/group.json` contains only M01, `results/women/group.json` is still `{}` |
| 3.6 | live check is `OK`. Write down the seconds |
| 3.7 | **[User]** the monitor shows 20:15 by itself within 15 seconds after saving |
| 3.8 | **[User]** the phone, on mobile data and with https://streampipes.github.io/ulrichsberg-test/ already open, shows 20:15 by itself within 30 seconds after 3.6 |

## Part 4: Corrections, forfeit, delay

After every edit run the script with the single answer `q`: starting it publishes changes made by hand.

| # | Do | Expect |
|---|---|---|
| 4.1 | in `results/men/group.json`, change M01 to `[[20, 17]]` | `Veröffentlicht.`, live check `OK` |
| 4.2 | add `"M02": {"forfeit": true, "winner": 1}` | M02 counts as 20:0 for Die Heinzimännchen. The script adds `teams`, `best_of` and `points` |
| 4.3 | delete the comma between M01 and M02 | `Fehler in den Dateien` with file and line, and `Es wurde nichts veröffentlicht.` The website keeps the old state |
| 4.4 | put the comma back | `Veröffentlicht.` |
| 4.5 | delete the M02 line (and the comma) | M02 is open again |
| 4.6 | answers `v`, `2`, `15`, `q` | `Feld 2 ist jetzt 15 Minuten hinter dem Plan`. `court2` is 15 in `delays.json` of men **and** women |
| 4.7 | live check, **[User]** look at court 2 on the phone | "15 Min. später" on its next matches |
| 4.8 | answers `v`, `2`, `0`, `q` | `im Plan`, both files back to 0 (the spacing in the files may differ from START) |

Then do the **reset** described in part 8, but go on here instead of ending the test.

## Part 5: No internet

First a real outage. You cannot work without internet yourself, so explain all steps to the user before they begin.

| # | Do | Expect |
|---|---|---|
| 5.1 | **[User]** start the script, turn off Wi-Fi (and any cable), enter court 1, `20:15`, `j` | `Lokal gespeichert, aber noch nicht hochgeladen`. The monitor still shows the result. Saving may take up to 20 seconds |
| 5.2 | **[User]** open the page again on the phone | the old state, no error |
| 5.3 | **[User]** turn Wi-Fi on, enter `p`, then `q` | `Veröffentlicht.` |
| 5.4 | live check; look at `results/women/group.json` | `OK`, W01 is 20:15 |
| 5.5 | **[User]** start the script, enter `1` and `20:1`, and close the window before confirming. Start it again | nothing lost, W03 is still open, W01 still there. `q` |

Then do the **reset** again.

Now a whole group phase during an outage. The setting in front blocks the connection for this one command only:

```
PY ../e2e-tmp/helper.py entries group > ../e2e-tmp/group.txt
HTTPS_PROXY=http://127.0.0.1:9 PY tool/input.py < ../e2e-tmp/group.txt > ../e2e-tmp/group.log
```

| # | Expect |
|---|---|
| 5.6 | the log contains `noch nicht hochgeladen` and never `Veröffentlicht.`; `git status -sb` says 36 commits ahead |
| 5.7 | `PY tool/input.py` with the single answer `q`: `Veröffentlicht.`, no longer ahead |
| 5.8 | live check `OK` |

Lines beginning with `Hinweis:` suggest a delay, because the clock doesn't fit matches entered this quickly. Ignore them.

## Part 6: Groups and final round

The made-up results are chosen so that the lower team number always wins. `helper.py state` must show:

| # | Expect |
|---|---|
| 6.1 | men: `stage: knockout`, `16 of 26`, tables A1 A2 A3 A4 and B1 B2 B3 B4 B5 |
| 6.2 | women: `stage: knockout`, `20 of 31`, tables A1 A2 A3 A4 A5 and B1 B2 B3 B4 B5 |
| 6.3 | quarter-finals: M17 is StreamPipes 1 against StreamPipes 2, M18 is UVOS against Planlos geht der Plan los, W21 is Neustift against 1. LVV, W22 is Geh Leck against BunnyG - wir hoppeln zum Sieg |
| 6.4 | **[User]** the monitor shows the final round by itself. Court 4 has no more matches |

**Shorter sets.** In `data/women/settings.json` set `points` of `lower` to 15. Answers `o`, `W23`, `20:12`, `15:10`, `n`, `q`.

| # | Expect |
|---|---|
| 6.5 | `Satz bis 15`; `20:12` is refused (`endet der Satz bei genau 2 Punkten Vorsprung`), `15:10` accepted; after `n` nothing is saved |
| 6.6 | set `points` back to 20 and run the script with `q`. `git diff START -- data` shows nothing |

**Final round**, this time with internet:

```
PY ../e2e-tmp/helper.py entries final > ../e2e-tmp/final.txt
PY tool/input.py < ../e2e-tmp/final.txt > ../e2e-tmp/final.log
```

| # | Expect |
|---|---|
| 6.7 | no `Warnung` and no `Fehler` in the log |
| 6.8 | `helper.py state`: both `stage: finished`, `26 of 26` and `31 of 31` |
| 6.9 | ranking men: Special Teams, Die Heinzimännchen, StreamPipes 1, UVOS, StreamPipes 2, Planlos geht der Plan los, SV Simsalabim, VC Passau, Rohrbach im Herzen |
| 6.10 | ranking women: TSV Waldkirchen, Union Oberneukirchen, Neustift, Geh Leck, 1. LVV, BunnyG - wir hoppeln zum Sieg, Celebration Girls, Probiern mas nu amoi, Zomgmischt, Freitagsrunde |
| 6.11 | live check `OK` |
| 6.12 | https://api.github.com/repos/streampipes/ulrichsberg-test/actions/runs?per_page=30 : the newest run is `success`. `cancelled` runs are normal when results follow each other quickly. Write down any `failure` |

## Part 7: Late correction

| # | Do | Expect |
|---|---|---|
| 7.1 | in `results/men/knockout.json`, change the set of M17 to `[[12, 20]]`, run with `q` | three warnings with `ACHTUNG`: M19, M23 and M25 |
| 7.2 | change it back to `[[20, 12]]`, run with `q` | no warning, ranking as in 6.9 |

**Failed deployment.** Once, GitHub failed to publish although the script said `Veröffentlicht.`; `p` without a change doesn't start a new attempt.

| # | Do | Expect |
|---|---|---|
| 7.3 | **[User]** on the phone, signed in to GitHub, open https://github.com/streampipes/ulrichsberg-test/actions/workflows/pages.yml and choose *Run workflow* | the button is there, and a new run ends with a green tick |

## Part 8: Reset

Puts back the empty tournament. Replace START by the commit from 0.5, and run this only while 0.1 is still true:

```
git checkout START -- data results
echo q | PY tool/input.py
```

| # | Expect |
|---|---|
| 8.1 | `Veröffentlicht.`; `git diff START -- data results` and `git status --short` show nothing |
| 8.2 | live check `OK`, `helper.py state` as in 2.2 |

## Part 9: Printing and equipment **[User]**

| # | Do | Expect |
|---|---|---|
| 9.1 | open `dist/druck.html` and the print preview | 36 pages, A4, nothing cut off, no empty pages |
| 9.2 | print one schedule page, one page of slips and one QR page | readable, full page, heart printed |
| 9.3 | scan the printed QR code with an iPhone and an Android phone | opens the **test** website |
| 9.4 | choose a team on the phone, close and reopen the page | the team is still chosen, its matches and referee duties are shown |
| 9.5 | open `dist/hilfe.html` | cheat sheet, help for delays, plan with arrows |
| 9.6 | connect the real monitor or projector | readable from a distance, full screen stays on |
| 9.7 | laptop settings | no sleep or screen lock while plugged in, no automatic restart for updates, charger packed |
| 9.8 | phone as hotspot for the laptop, then `git push --dry-run` | works, in case the hall has no Wi-Fi |

Throw the test printouts away: their QR code leads to the test website.

## Part 10: Finish

1. Run 0.6 again. It must still be **REAL**; otherwise tell the user at once.
2. Write `../e2e-tmp/report.md`: date, operating system, versions, one line per step (passed, failed, skipped), the seconds from 3.6, and for every failure the output and what it means for the tournament. Don't put it in the repository, which is public.
3. Tell the user: ready or not ready, the failures in order of importance, and what was skipped.
4. Remind the user to do the following:
   - Clone the real repository into its own folder: `git clone --recurse-submodules https://github.com/streampipes/ulrichsberg.git`
   - Start its start script once and leave it with `q`. The title must **not** contain TEST. Don't enter anything there.
   - Print from the real folder, not from this one.
   - Remove the folder `ulrichsberg-test` from the laptop, so nobody enters real results in it. Delete it only if the user says so.
