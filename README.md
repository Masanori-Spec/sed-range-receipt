# SedRangeReceipt 1.0

[配布ZIPをダウンロード](./SedRangeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python + GNU sed

Review a bounded migration of GNU sed print-only ranges. Changing 0,/END/ to 1,/END/, relative end addresses, or combined/separate input handling can silently change extracted rows. Identical text might even come from the wrong original line. Supply a menu of permitted address choices and synthetic multifile fixtures; select the fewest changes preserving the locked output, origin or selecting-clause records.

Real GNU sed runs only on newly created temporary files and uses --sandbox. The generated script contains only addresses and p for the requested output. Instrumentation uses fixed metadata commands; no arbitrary script, shell command, in-place edit, file read/write script action or real search path is accepted.

## Quick example

The fixture begins with END, then BEGIN END. The old 0,/END/p range ends on the first input line. The migrated 1,/END/p range starts on the first line but defers testing its regex end until the next line, printing two. The declared repair restores the original range.

    python3 sed_range.py plan examples/zero-versus-one.json --output-dir repair
    python3 sed_range.py check examples/zero-versus-one.json repair/proposal.json --recipe repair/recipe.json

Score [1,1] means one edited settings/clause site and one full fixture trace differing from baseline. The selected output is END from file a, line 1, clause q. The user contract is unchanged, and the output directory must be new.

The output includes selected.sed (print-only script), proposal, recipe, observations, synthetic input/output text files, and sed_probe.py for standalone GNU sed verification. A verified copy is in walkthrough/replay.

    cd walkthrough/replay
    python3 sed_probe.py recipe.json > actual.json
    cmp actual.json observations.json

To directly run the exported script on that walkthrough's synthetic fixture (combined mode), use:

    sed --sandbox -n -f selected.sed -- records/data/input-a.txt

For other fixtures, pass the recorded input files in declared order; add --separate only if recipe.settings.separate is true. The -n flag is required: without it sed prints additional default output. Use new redirection names. On Windows with GNU sed/Python, fc /b can compare byte outputs; only Linux was tested. Requires Python 3.10+ and GNU sed on PATH. Tested CPython 3.12.16 and GNU sed 4.9. No package installation or network needed.

## Contract

34 fixtures and expected results are in examples/. The root object contains settings, clauses and fixtures.

- settings has old/current/allow (distinct choices including current). A setting is {"separate":false} or true: ordinary sed treats the file sequence as one stream, --separate resets line numbers, last-address and range state per file. One settings change counts as one site.
- clauses is an ordered list of id/old/current/allow. null omits a clause. Otherwise a selection has first, last and negate. first=null, last=null and negate=false prints all lines. For single addresses set last=null. Number: {"kind":"line","n":1}. Last line: {"kind":"last"}. Step: {"kind":"step","first":0,"step":2} (even lines). Literal: {"kind":"literal","text":"END","mode":"contains"} (also prefix, suffix, exact). Literal patterns allow bounded ASCII letters/digits, underscores, dots, colons, spaces, hyphens, with dots escaped. No arbitrary regex. A range can start with positive line number or literal and end with a positive line, literal, last, {"kind":"plus","n":2}, or {"kind":"multiple","n":4}. Start 0 is valid only with literal end. Negate applies after the address/range state is updated. Each matching clause emits one record; clauses run in declared order.
- fixtures has id, files (ordered id/rows arrays, synthetic ASCII/tab strings without LF), locks. Empty files and empty lines are supported. A lock contains target (old/baseline), mode, file, line, clause. trace locks ordered file/line/clause/text records, origins locks ordered file/local-line pairs including repeated prints, output locks text sequence, count locks number of printed records. origin_count locks occurrences from a given file and positive source line; clause_count locks total records from one clause. Unused file/clause fields must be "" and unused line is 0.

Try same-line-begin-end, separate-cross-file, multiple-already-aligned, numeric-end-before-start, repeated-regex-ranges, negation-maintains-state, origin-versus-text-lock, same-output-origin-free, clause-provenance and last-lookahead-empty-file.

## Model and instrumentation

The supported GNU address ranges include both endpoints. An ordinary regex end is not tested on the starting line, even when both match. 0,/literal/ starts already active; after the first matching ending line it cannot start again. Numeric ranges with an ending number at/before the start include the starting line only. +N includes N following lines, and ~N extends through the next strictly later multiple. Literal-start ranges can restart; inversion affects the selection, not the range state.

The real probe inserts a fixed clause tag, F (filename), = (line number) and p in a matched block. In combined mode, **GNU sed 4.9 can change the filename reported by F during last-line lookahead** when it opens subsequent empty files. Therefore the probe recovers original file/local line from the cumulative = number and the declared file boundaries. In separate mode it uses F plus the relative = number. The probe checks the original input text and separately executes the uninstrumented p script, confirming exact printed bytes. The extra matrix includes this lookahead case.

Search starts with current choices, then evaluates each increasing edit count; every candidate at the first feasible cost layer is checked. Tie-break by number of changed full fixture traces, then candidate indexes (settings first, clauses in order). Old, baseline and selected traces must agree with real sed. check recomputes the optimum and verifies proposal/optional recipe. Standalone replay reads recipe, not edits made later to exported source or record files.

Exit 0 match/repair; 2 hold (no permitted solution) or hold_cap (stopped before proof; no proposal); 1 invalid contract, native discrepancy, mismatch or I/O failure. Bounds: 48 clause sites plus settings; 1–8 candidates/site; 24 fixtures with up to 8 files, 256 rows/file, 512 rows/fixture, 256 ASCII/tab chars/row; addresses ≤1024, literals ≤64 characters; 512 total locks; 20,000 candidates, 180,000 fixture evaluations, 12 million estimated row/clause work units, 5 MB JSON. All lines are LF-terminated. No substitutions, branches, hold space, arbitrary regex, multiline pattern-space commands, other sed actions, missing-final-LF cases, Unicode matching or arbitrary live data are supported.

## Sources and differentiation

[GNU sed official manual](https://www.gnu.org/software/sed/manual/sed.pdf), chapter 4 (Range Addresses) and invocation options (--separate, --sandbox). [GNU sed live editor](https://sed.js.org/help.html) is a tool to run and inspect sed programs. Here the task is minimum permitted change under simultaneous old/new multifile origin and clause locks with a replayable record, rather than free-form script editing. Comparison based on documentation; competitors not executed, demand or market exclusivity not established.

## Verification

    python3 tests/oracle.py
    python3 tests/matrix.py
    python3 tests/release.py

Independent complete-assignment oracle: 214 contracts, 2,894 candidate combinations (397 feasible), 2,900 native evaluations, 26,935 input rows and 32,396 emitted origin/clause records. Separate 48-site example: 2^48 nominal choices, optimum proven by 48 candidate evaluations. Dense matrix: 1,432 native evaluations, 10,740 input rows, 10,233 emitted records. CLI 34 fixtures: 29 repair, 3 match, 2 hold; all 32 feasible outputs checked and replayed standalone. Direct selected.sed execution on 34 synthetic fixture sequences and 50 exported input files agrees. Nineteen negative CLI cases and one real cap refusal passed. See verification/ for machine-readable results.
