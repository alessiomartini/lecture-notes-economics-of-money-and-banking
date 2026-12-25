# Roadmap

<!-- Single file for todo, ideas, decisions and log, read by Projects Overview (https://alessiomartini.github.io/projects-overview/). Protocol: templates/ROADMAP.md in projects-overview. -->

## To do
- [x] Chapters 1-22 written and built
- [x] Mehrling's readings and notes integrated
- [x] Pace: RECALL box (ch16); exercises checked, all short

## Ideas
- [ ] HTML version of the notes with collapsible examples/proofs (not possible in a PDF)

- [ ] Appendix A: map lecture -> segments -> videos -> readings (generate from `materials/videos.csv`).
- [ ] Mehrling's own lecture notes exist for every lecture (Coursera module 1, "Lecture Notes (for
  download)"); only Lec 1-2 are here. With the others, each chapter could be checked against them.
- [ ] Coursera midterm-review module (10 videos: Q&A on standard/subordinate coin, war finance,
  forward parity, CHIPS/Fedwire, Fed balance sheet) is not in the YouTube playlist.

## Decisions and things tried

### Initial status (6 Oct 2026, historical)

- Chapter 1 (lecture 1) written and checked; chapters 2-22 were still to do at that date (all written since, see the status of Oct 2026 below).
- Transcripts: auto-captions downloaded per segment with yt-dlp (some segments may have failed:
  `python tools/transcripts.py` lists the missing ones; rerun yt-dlp with `--playlist-items`).
- `main.tex`: Part II (`\part{Advanced...}`) is commented out until chapter 13 exists.

### Tried and changed

- Floating `figure` inside paracol: left a page almost empty (right-column item pushed to the next
  page). Replaced by the non-floating `nfigure` environment.
- T-account columns as justified `p` columns: ugly hyphenation; now ragged-right with `\amt`.
- The template in `~/.claude/templates/lecture-notes` is older than the 18.642 preamble (no paracol,
  answers, requests, history temple): this project started from the 18.642 preamble instead.

### Status (Oct 2026)

- Chapters 1-22 written, built, committed (one chapter per lecture).
- L19.2, L20.1, L21.4 had no YouTube captions: transcribed locally (tools/whisper_segments.py, audio in materials/audio, gitignored) and written up (L21.4 is section 21.4 "Global dimension" of ch21). The earlier plan for L21.4 (download audio with yt-dlp, transcribe with faster-whisper) is therefore done; the Oct 2026 yt-dlp "Sign in to confirm you're not a bot" block (IP flagged; `--cookies-from-browser` only with Alessio's OK) no longer matters for it.
- Playlist errors: ColumbiaLearn video L19.4 duplicates L19.5; the right segment is the re-upload eZk9A6Pw10g (OVERRIDE in tools/transcripts.py, transcribed with whisper). L8.9 and L8.10 are the same recording; the continuous 7-12 recording shows no segment is missing (note in ch08).
- Readings linked from sites.bu.edu/perry lecture pages: downloaded (materials/readings/) and integrated as `reading`/`coursenote` boxes in ch3, 7, 9, 10, 12-22. L07 deal.pdf is the 2015 release of the weekly NY Fed dealer report (only copy recovered): noted in ch07 with its Treasury repo figures. Corrections found: AIG collateral $30-35bn was to all counterparties (Goldman $8.4bn, SIGTARP Table 2); UBS report names monolines, not AIG, as NegBasis protection sellers. Bagehot, Minsky, Dunbar, Kindleberger, Gurley-Shaw, Treynor still summarised from the lectures only.
- Possible next: appendix A (materials map; same item as in Ideas).

- Mehrling's written notes (sites.bu.edu/perry), one PDF per lecture, in materials/mehrling-notes/ (+ .txt with page markers). Cite with `\mn{L}{page}`. Integrated into all 22 chapters (Oct 2026); page links with \mn{L}{page}.

- Keep the pace (2026-10-15): `recall` box added to the preamble; applied to ch16 (recap of the gold-standard diagrams). Checked all 22 chapters: exercises are short (no pseudo-exam appendix needed) and the text rarely restates earlier lectures. Add RECALL boxes when new chapters recap old ones.

## Log
- 2026-12-25: content review of chapters 1-7, 10, 16, 18-20 (T-accounts, parity conditions, swaps, CDS, numbers); every finding checked before correcting. Still to review: 8, 9, 11-15, 17, 21, 22.
- 2026-12-22: layout back to A4, one column: no right column, examples/proofs inline, course notes (grey) and history (brown) as real PDF comments (margin icon, text in popup); scroll build dropped; abstract says how the notes were made.
- 2026-11-29: tools/whisper*.py imports decode/transcribe from yt-transcripts/whisper_core.py; checked on a 30 s clip (distil-large-v3): output identical to the old script.
- 2026-11-29: tools/transcripts.py imports the shared core from the private repo yt-transcripts (clone it next to this repo); regenerated outputs byte-identical.
- 2026-11-21: 🤖 Docs cleanup: ROADMAP translated to English, stale status and duplicate items merged, README page size fixed to 31.5x18 cm (matches preamble.tex), CLAUDE.md condensed.
- 2026-11-05: tight margins and 12pt: geometry 31.5x18 cm with 0.9 left, 0.4+header top, 1.5 bottom, columns 18.8 + 10 cm, page number in the one-line header (no footer). Rebuilt; content that ran below the page edge fixed (history boxes moved or `\Needspace`, `\clearpage`, `\allowdisplaybreaks`).
- 2026-11-05: layout 16:9 (32x18 cm, PC screen), VS Code setup archived in `lecture-notes/archive/vscode/`, single build `python build.py`. Annotations read with `pdf-annotations.py` before the rebuild: none open in the current PDFs. Checked the full build: no content running off the page; four tall history boxes (right column) fixed with `\Needspace`/page break.
- 2026-10-18: FUTURE-ARCHITECTURE.md merged into ROADMAP.md (single protocol)
- 2026-10-16: RECALL box in the preamble and ch16; exercises checked (all short, no appendix)
- 2026-10-15: created the roadmap for Projects Overview
