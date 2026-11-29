# Sport Data SET wiki

Working wiki for Berner Cup / WAKO Switzerland event ops.

This is the Sport Data SET OVR kickboxing event workflow, v12.2. Software: Kickboxing Administration Mode. Lucas's build is v12.2.0 build 3. Older knowledge-base screenshots are v10 and often do not match this build.

A page from a live screen goes in only after the click-path has been confirmed on his screen. The event-day pages come from the process document he added on 3 Oct 2026.

Open [index.html](index.html) for the sidebar wiki. GitHub Pages can serve this repo from the root.

## Event day

- [Registration](registration.md)
- [Fixes after registration closes](fixes.md)
- [Preparations](preparations.md)
- [Accreditations](accreditations.md)
- [Client PC on the SET LAN](local-server.md?id=client-pc-on-the-set-lan)
- [H2 on a client PC](local-server.md?id=h2-on-a-client-pc)
- [Go offline](go-offline.md)
- [Entry and payments](entry.md)
- [Weigh-ins](weigh-ins.md)
- [Final fixes](final-fixes.md)
- [Ring](ring.md)
- [Tatamis](tatamis.md)
- [Extra match](extra-match.md)
- [Wrong name monitor (workaround)](wrong-name-monitor.md)
- [Printing and publishing the match list](printing.md)
- [Results](results.md)
- [Upload results to SET Online](upload-online.md)
- [Ranking export](ranking-export.md)

## Other

- [Database backup](backup.md). He opened Backup Database. The save step matches Sport Data's own export demo.
- [Draws](draws.md). Superseded as its own procedure. Ring and tatami draws live on those pages.

## Not confirmed yet

These were tried and the old menu labels were not on his build. Do not document them as instructions until a path is confirmed.

- Athletes alone in a category. The v10 report "Entries in Categories 1 Athlete" is not in v12.2. On SET 12.2.0 build 3 (local test, 6 Oct 2026): Overviews / Statistics has no Entries in Categories and no one-athlete report. The nearest items are Categories and entries and Competitors in categories. Analysis is an item under Panels. There is no Analysis menu in the menu bar. Panels has no Reports item. The list was scrolled to the end. Its last items are Data services, ODF, Forms Category Matcher, Category Matcher, SET Video Review, Message Console, WT OVR and E-Tournament - SET Online Kickboxing (cut off on screen).

  ![Panels list, top, Events to Forms Category Matcher](img/readme/03-panels-list-top.png)

  ![Panels list, end, Category Matcher to E-Tournament](img/readme/04-panels-list-bottom.png)

  ![Overviews / Statistics, nearest items](img/readme/01-overviews-statistics.png)

  ![Panels, Analysis](img/readme/02-panels-analysis.png)

- Email every club from the Berner Cup web event manager. "Email message to participating clubs" was not on that dashboard.

Also still open: the concrete check-in process at entry. QR scanning, and how someone is marked approved, is not defined yet.
