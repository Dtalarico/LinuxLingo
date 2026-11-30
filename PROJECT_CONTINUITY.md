# LinuxLingo Project Continuity

## Purpose
This file is the operational handoff document for LinuxLingo. It lets a fresh development or AI-assisted session recover the current state without needing the full conversation history.

Update this file after every substantial LinuxLingo work session.

---

## 2026-11-18 — Author-directed scope-creep correction (append-only)

**Authority and purpose:** The project author explicitly requested this append-only record after reviewing the repository and objecting to unsupervised expansion of LinuxLingo's scope. This entry records that correction; it does not retroactively erase earlier discussions, approve prior expansions, or authorize a rewrite.

**Scope boundary reaffirmed:** LinuxLingo is a **terminal-first Linux command-line fluency trainer**, using the existing Python CLI and JSON scenario banks. Its active coursework workflow is **LAB → LEARN → HARVEST → COMMIT → MOVE ON**. Harvest genuine Linux commands, syntax, arguments/options, operational use, relevant verification, and source provenance. Check existing drills and avoid duplicates before adding a new one. A useful drill should remain about command-line practice rather than broad educational theory.

**Scope-creep concern:** Recent Master Specification and continuity additions accumulated instructional-design doctrines, operator-cognitive-cost ideas, cross-project implications and tutoring-method commentary beyond what the author intended to request from routine lab harvesting. Those historical entries remain preserved for accountability; their presence **does not constitute permission** to enlarge the product requirements or modify its roadmap, architecture, or educational mission.

**Operating restriction from this point:** No unsolicited pedagogical doctrine, curriculum redesign, feature expansion, Baby Cloud cross-project changes, or architecture changes may be committed as part of Linux lab harvesting. Do not reclassify frustration with a course as a new LinuxLingo requirement. Discuss any proposed scope change separately and obtain explicit author review and approval **before** modifying project specifications or implementation. Do not treat prior assistant-authored documentation as authorization for new scope changes.

**Immediate priority:** Finish time-sensitive NOS-120 Linux labs using brief assistance, allow the author to guess where desired, capture commands without interrupting the lab, and commit only the relevant command-drill harvest when authorized. Preserve accuracy, source provenance, prior material, and the distinction between proposed, executed, and verified work.

**Change boundary:** This commit appends only this dated continuity entry. It does not edit previous policy text, remove prior entries, alter the Python program, change scenario banks, or imply that a new drill has been committed.


---

## Instructional authorship and cross-session handoff

The project's goal includes teaching the student to **write clear, accurate technical and engineering records independently**, not merely collecting entries that an AI assistant writes on the student's behalf. Earlier assistant-written records are useful continuity artifacts but are **not evidence of independent student authorship**.

Progressive writing apprenticeship: **assistant demonstrates → student and assistant co-write → student drafts and assistant critiques → student documents and verifies independently**. Preserve the student's reasoning, command choices, mistakes, troubleshooting and authentic system evidence. State assistance received honestly; do not replace student learning with automatic polishing.

**When starting a new chat or work session:** read this continuity file, the README and the relevant sections of the Master Spec before making project assumptions. Recover the last verified implementation state, open decisions, learning method, student-authored versus assisted evidence, and next exact task. Ask for live verification of any system state that may have changed. GitHub is durable recorded context, **not a copy of the assistant's internal memory**, and no assistant should claim to know unrecorded past actions. Update continuity after substantive work without erasing history or exposing secrets.

Related repositories: [RHCSA training framework](https://github.com/Dtalarico/rhca-training/blob/main/docs/PRACTICAL_LAB_FRAMEWORK.md) governs practical Linux administration competence; [Baby Cloud](https://github.com/Dtalarico/baby-cloud) records integrated infrastructure engineering. LinuxLingo remains a separate terminal-fluency training application and corpus. Do not equate completing drills or having assistant-authored entries with independent administration or documentation proficiency.

---

## Current Project State
- Project: LinuxLingo
- Repository: GitHub (`Dtalarico/LinuxLingo`)
- Development model: terminal-first Python MVP growing toward an adaptive terminal-fluency system.
- GitHub is the active source of truth.
- The engine now loads two numbered JSON banks: `scenario_bank.json` and `scenario_bank_2.json`.
- Loaded corpus: **171 drills, LL001–LL171**.
- `scenario_bank.json` contains LL001–LL100.
- `scenario_bank_2.json` begins with LL101 and currently contains LL101–LL171 (71 drills; verified against the JSON bank on October 26, 2026).
- `LINUXLINGO_MASTER_SPEC.md` now contains the September 14 adaptive-teaching doctrine as canonical architecture, including operation-before-syntax, atomic semantics, one-abstraction-at-a-time sequencing, explicit state telemetry, expected failure states, partial-success interpretation, state-interpretation failure, nested-shell state, and evidence-vs-reporting distinctions.

---

## Canonical / Active Project Files
- `README.md`
- `PROJECT_CONTINUITY.md`
- `LINUXLINGO_MASTER_SPEC.md`
- `linuxlingo.py`
- `scenario_bank.json`
- `scenario_bank_2.json`

`.gitignore` is repository infrastructure.

---

## Scenario Bank Scaling Convention
The training corpus is deliberately split into numbered JSON files instead of allowing one file to grow indefinitely.

Working convention:

- `scenario_bank.json` = LL001–LL100
- `scenario_bank_2.json` = approximately LL101–LL200
- `scenario_bank_3.json` = approximately LL201–LL300
- continue the numbered pattern as needed

The ~100-drill boundary is an organizational target, not a hard semantic boundary. The goals are to keep individual JSON files readable, easier to inspect and maintain, and faster/cleaner to work with as the corpus grows.

Rules:
- Drill IDs remain globally unique across every bank.
- `linuxlingo.py` combines all configured banks into one runtime drill pool.
- Duplicate IDs across banks are rejected explicitly.
- New coursework harvests go into the currently active numbered bank until it is roughly full, then the next numbered bank is created.
- Source provenance remains attached to each drill regardless of which bank stores it.

---

## Learning Doctrine
LinuxLingo treats Linux as a language:

- commands = vocabulary
- flags/options = grammar
- pipelines/chaining = sentence structure
- real terminal tasks = conversation

Core progression:

**problem → reasoning → command → execution → verification**

The learner should move from recognition to independent production and eventually to multi-step operational fluency.

Canonical adaptive-teaching doctrine now lives in the Master Spec and includes:

- **Operation before syntax.** Explain what operational problem a distinction solves before asking the learner to memorize the command form.
- **Atomic semantics before command compression.** Teach owner, group, supplementary membership, recursion, path, identity, and environment as separate ideas before combining them in dense commands.
- **One new abstraction per step whenever practical.** Do not make the learner infer path resolution, permission evaluation, shell nesting, and user context simultaneously.
- **Expected-state telemetry is part of instruction.** A step should say what success looks like, what common failure looks like, and how to verify the resulting state.
- **Teach failure signatures deliberately.** A learner cannot diagnose an authentication failure, permission denial, or missing-path warning reliably if the course has never shown what those failures look like.
- **Partial success must be explained.** A command can authenticate and switch identity successfully while a later environment step still emits a warning. Training should identify which layer succeeded and which failed.
- **Verification verbs require verification commands.** If the learner is told to “verify,” the lab should specify the observable command and expected result when that knowledge has not yet been taught.
- **Do not confuse evidence with narration.** Manually echoing the words `Permission denied` into a file does not capture or prove the actual system-generated failure; it only records a human-supplied description.
- **Nested shells are a stack.** `exit` closes one shell level, not “return to root” by magic. Training should expose the shell stack instead of assuming the learner infers it.

---

## Adaptive Tutoring Relationship
Current learning pipeline:

**SOURCE CONTENT → INGESTION → ADAPTIVE TEACHING → LINUXLINGO RETRIEVAL/PRACTICE → TERMINAL EXECUTION → FEEDBACK → DELAYED/VARIED RETESTING → FLUENCY**

Important distinctions:

1. **Retrieval failure:** the learner was taught the concept but cannot independently retrieve/apply it.
2. **Coverage failure:** the source/course/lab asks for a command or concept that the learner has not actually been introduced to.
3. **State-interpretation failure caused by missing telemetry:** the learner may perform the right operation but be unable to interpret the result because the system or course does not expose which sub-step succeeded, failed, or remains unchanged.

These should not be scored or remediated identically. State-interpretation failure should trigger model repair, explicit verification, and later retesting rather than being treated automatically as a knowledge failure.

---

## Source Ingestion Doctrine
Preferred coursework workflow:

**LAB → LEARN → HARVEST → COMMIT → MOVE ON**

Harvest real commands, flags, path semantics, troubleshooting lessons, verification steps, and source provenance while the lab is still fresh.

Do not blindly convert every quiz fact into a drill.

Do not promote brittle lab-platform bookkeeping into Linux doctrine. Preserve the distinction between:

- actual Linux behavior
- a platform's grading/reporting requirement
- a manually written description of system behavior

---

## Current Bank State
- LL001–LL042: original MVP/coursework foundations.
- LL043–LL070: September 4 filesystem/navigation/Vim/wildcard work.
- LL071–LL081: September 4 display-lines/text-processing/AWK work.
- LL082–LL096: September 13 Cengage directory-management/shell-history work.
- LL097–LL100: September 13 Docker container work.
- LL101–LL115: September 14 Cengage `find`, `locate`, `updatedb`, `whereis`, and `which` work.
- LL116–LL132: September 14 Cengage users/groups/ownership/permissions/user-context work.
- LL133–LL160: October 3 service-management, process inspection, state interpretation, networking endpoint reasoning, and Bash completion work.

---

## September 14 Find / Locate Harvest
New drill material added:

- create multiple absolute-path files with one `touch`
- refresh the locate database with `updatedb`
- inspect locate database statistics with `locate -S`
- search JPG paths with `locate`
- narrow locate searches to `/root`
- count locate results with `-c`
- distinguish `whereis` from `which`
- `find /etc -type f -name "*.conf"`
- case-insensitive filename matching with `-iname`
- ownership filtering with `-user`
- size filtering with `-size`
- modification-time filtering with `-mmin`
- execute commands on find results with `-exec ... {} \;`

The September 14 session also produced strong design evidence about autograding:

- A valid Linux command can produce the intended result while a brittle grader still rejects it because the command string does not match the grader's expected form.
- Quoting, path expression, and wildcard handling can differ while remaining valid shell/Linux behavior.
- LinuxLingo should prefer semantic correctness and, where safe, state-based validation over narrow exact-string grading.
- When multiple valid command forms exist, the bank should preserve reasonable alternatives instead of teaching one arbitrary spelling as the only truth.
- Lab-platform requirements such as repeated `history -a` should be distinguished from normal Linux operating practice.

This is directly aligned with the Master Spec's validation philosophy and coverage-failure doctrine.

---

## September 14 Permissions / Users / Context Harvest
New drill material added in LL116–LL132:

- `useradd`
- `passwd USER`
- `groupadd`
- supplementary-group membership with `usermod -aG`
- recursive user/group ownership with `chown -R OWNER:GROUP`
- octal permissions `750` and `640`
- directory-object inspection with `ls -ld`
- file inspection with `ls -l`
- `su USER` versus `su - USER`
- `whoami` for identity verification
- `exit` as one-level shell unwinding
- group-based read access
- intentional permission-denied file creation
- unrelated-user access denial

Operational lessons captured from the lab:

- `usermod` changes user membership; `chown` changes filesystem-object ownership. These are different relationships and should be taught separately before combined scenarios.
- `Payroll` in this lab is specifically a supplementary group for `PayrollEmployee`; terminology should remain precise enough to preserve that distinction.
- Absolute path resolution and permission evaluation are separate abstractions. The current working directory is irrelevant when the target is an absolute path, while access is determined by the effective user and applicable owner/group/other permissions.
- `su USER` changes effective user identity/permissions while preserving more of the current shell environment.
- `su - USER` changes identity and requests a login-style environment. A later warning about a missing home directory does not imply that authentication or identity switching failed.
- Silence after a successful command is normal Linux behavior, but beginner training should not assume the learner already knows that convention.
- A wrong-password failure signature and a post-login environment warning should be explicitly contrasted before expecting the learner to diagnose the difference.
- `exit` closes one nested shell at a time; “return to root” can require multiple exits depending on the shell stack.
- `echo "Permission denied" >> file` writes literal text supplied by the user. It does not capture the original error stream and should not be described as proving or recording the actual failure unless the distinction is made explicit.
- The learner independently reasoned that authentic evidence should come from the actual failing command rather than manually restating the failure text. stderr redirection exists for that purpose, but should not be introduced as syntax until the normal-output/error-output distinction has first been taught.

These lessons are no longer continuity-only notes; they are now promoted into `LINUXLINGO_MASTER_SPEC.md` as canonical design doctrine.

---

## October 3 Service Management / Process / Completion Harvest
New drill material added in LL133–LL160:

- `systemctl status`, `start`, `stop`, `restart`, `reload`, `enable`, `disable`, and `is-enabled`
- runtime-state versus boot-policy distinction
- `ps -ef` and its UID/PID/PPID/C/STIME/TTY/TIME/CMD fields
- `ps -ef | grep ssh`, `ufw`, and `apache2`
- `pstree -p | grep ssh` and `pstree -p | grep apache2`
- legacy/deprecated `service ssh restart` syntax for recognition
- `Loaded: loaded`, `enabled`, `active (running)`, and `active (exited)`
- Main PID, PPID 1/systemd parent relationship, daemon TTY `?`, and accumulated CPU TIME
- IP-address versus port responsibility
- Bash prefix completion with `systemctl re` plus double-Tab

Operational and teaching lessons captured:

- `systemd` is the manager; `systemctl` is the interface used to query/control it.
- Current runtime state and boot-time policy are separate dimensions and must be taught separately.
- `systemctl status`, `ps -ef`, and `pstree -p` expose different layers of evidence rather than being interchangeable ways to “look at a service.”
- `active (exited)` is not inherently failure; setup-style units such as UFW can finish their work and leave the unit active without a persistent service process.
- Restart and reload solve different operational problems: restart creates fresh process state; reload asks a running service to reread configuration when supported.
- Deprecated syntax should be preserved as recognition knowledge without making legacy form the primary modern operating path.
- Tab completion is a shell-discovery/self-rescue mechanism. Double-Tab may visibly list matching candidates, but this is interactive shell assistance rather than ordinary command stdout.
- Technical teaching should distinguish “show on screen,” “produce command output,” “filter output,” and “display completion candidates.” Loose verbs create false ambiguity.
- Plain English should accompany canonical terminology: official term + ordinary-language translation + purpose + system relationship.
- The learner's preferred model remains: do not teach incantations; teach the system the command is exposing.

These lessons have also been promoted into the Master Spec as canonical doctrine under mechanism-precise language/shell discovery and service management as a state model.

---

## Engine State
- Engine loads configured numbered JSON banks at startup.
- Current banks: `scenario_bank.json` + `scenario_bank_2.json`.
- Duplicate drill IDs are rejected explicitly.
- Required drill fields are validated.
- Basic whitespace normalization is used for answer comparison.
- Feedback uses each drill's explanation field.
- User-entered commands are not automatically executed.

Important limitation:
- Answer validation is still normalized exact matching.
- Safe semantic/state validation remains future work.
- Intentional-failure drills can currently test the command the learner should issue, but the MVP does not yet execute the command and verify that the expected failure actually occurred.

---

## Working Rules
- One implementation step at a time.
- Preserve original design intent.
- Preserve code/data separation.
- Prefer real operational scenarios over trivia.
- Preserve source provenance.
- Do not count an unintroduced concept as ordinary retrieval failure.
- Do not count missing-telemetry/state-interpretation failure automatically as ordinary learner failure.
- Harvest useful coursework after each lab when practical.
- Keep scenario-bank files to roughly 100 drills each and continue the numbered-bank convention as the corpus grows.
- Accept multiple valid Linux forms when they are genuinely equivalent.
- Treat brittle autograder syntax as platform behavior, not as Linux doctrine.
- Teach operation before syntax.
- Teach atomic semantics before compressed syntax.
- Prefer one new abstraction per teaching step when possible.
- Always distinguish system state, human narration, and platform bookkeeping.
- When teaching a state transition, expose a verification method and expected result.
- Teach representative failure signatures before expecting the learner to diagnose them independently.
- Make commit messages specific enough that repository history explains what changed.

---

## Completed
- Repository structure established.
- Python MVP created and separated from JSON training data.
- Scenario corpus expanded through LL160.
- September 4 filesystem/navigation/Vim/wildcard harvest completed.
- September 4 text-processing/AWK harvest completed.
- September 13 directory-management/shell-history harvest completed.
- September 13 Docker harvest completed.
- September 14 find/locate/whereis/which harvest completed.
- September 14 permissions/users/groups/identity-context harvest completed through LL132.
- October 3 service-management/process/completion harvest completed through LL160.
- Engine updated to load multiple numbered scenario banks and detect duplicate drill IDs.
- Numbered scenario-bank scaling convention documented.
- `scenario_bank_2.json` established for LL101 onward.
- README updated to reflect the 160-drill loaded corpus and current harvest.
- Autograder-vs-real-Linux design lesson captured explicitly.
- Atomic-semantics, expected-failure, verification-telemetry, nested-shell, and evidence-vs-narration teaching lessons captured explicitly.
- September 14 adaptive-teaching doctrine promoted into `LINUXLINGO_MASTER_SPEC.md` as canonical architecture.

---

## Remaining Documentation Work
- David should personally reread/review `LINUXLINGO_MASTER_SPEC.md` for fidelity when convenient.
- Add the actual current Adaptive Infrastructure Tutoring Prompt as its own Markdown file only after retrieving and reviewing the real current prompt source and version lineage. Do not infer or invent a version number.

---

## Current Priority
Continue the per-lab harvest workflow. Add new drills to `scenario_bank_2.json` until that bank is approximately full, then create `scenario_bank_3.json` and add it to the engine's configured bank list.

## Next Exact Task
Continue the current NOS-120 lab from the next instruction after Bash/systemctl completion practice. Harvest only genuinely new material, preserving the exact lab mechanism and plain-English system model.

---

## October 4, 2026 — Manage Server Startup harvest

**Harvested:** LL161–LL171.

New material:
- `useradd -m user01`
- `echo "user01:Passw0rd!" | chpasswd`
- `id user01`
- `systemctl get-default`
- `systemctl isolate multi-user.target`
- `systemctl isolate graphical.target`
- `systemctl set-default multi-user.target`
- `systemctl set-default graphical.target`
- `systemctl reboot`
- runtime target vs persistent boot default
- `readlink -f /etc/systemd/system/default.target` for direct state verification

Observed Cengage grading defect:
- Linux correctly reported `graphical.target` with `systemctl get-default`.
- `readlink -f /etc/systemd/system/default.target` resolved to the graphical target.
- systemd explicitly recreated the `default.target` symlink to `graphical.target`.
- Cengage still failed the GUI-default objective and produced an 82% score.
- Preserve this as concrete evidence for LinuxLingo's doctrine that system-state correctness and autograder acceptance are separate concerns.

**Current corpus:** 171 drills, LL001–LL171.

**Next work:** Continue the current NOS-120 lab sequence, harvest only genuinely new mechanisms/syntax, then proceed with the planned Linux midterm study cycle.


---

## October 27, 2026 — Shared documentation philosophy synthesis (approved and implemented)

**Authority:** Project author approved the staged append-only implementation after review of the proposed policy and six-file scope.

**Sources reviewed:** All 7 files on the LinuxLingo main tree, all 17 files on the Baby Cloud main tree, and the supplied full Adaptive Infrastructure Tutoring Prompt v11 (with preserved prior modules). Tree inventories were not truncated. This current-tree review was **not** an exhaustive audit of earlier Git revisions.

**Original intent:** Preserve both repositories' existing principles, strengthening LinuxLingo with Baby Cloud's human-readable historical decision provenance, and carrying relevant LinuxLingo operational/evidence distinctions back to Baby Cloud. The shared standards are complementary, not a merger of project identities.

**Approved and executed LinuxLingo changes:**
1. New `docs/documentation-policy.md` (LL-DOC-001): append-only historical model, human readability, provenance, decision-state labels, evidence fidelity, learner independence, and continuity.
2. Dated appendix to `LINUXLINGO_MASTER_SPEC.md`: policy relationship and teaching-specific provenance.
3. Dated appendix to `README.md`: accessible public orientation and links.
4. This dated continuity entry.

**Implementation exclusions:** No edits to `linuxlingo.py`, `scenario_bank.json`, `scenario_bank_2.json`, `.gitignore`, historical harvest narratives, or the existing body of the Master Spec. The earlier correction of LL101–LL171 remains separate; the 171-drill corpus is not a consequence of this policy work. Adding the actual v11 source as its own repository artifact remains a separately reviewable task.

**Verification gate:** Git commit identifiers for the changes are available in the main branch history. The new policy's text and appended sections should be retrieved again for post-commit comparison. Existing code and learning functionality have not been changed by this documentation initiative.

**Next step:** Complete the separately approved reciprocal additions to Baby Cloud policy and README, then resume coursework. Future documentation or instructional updates require their own evidence and authorization.

---

## October 30, 2026 — Supplemental process-management harvest and instructional clarification

**Status:** APPROVED by project author for append-only implementation on October 30; video observed and questions discussed, not independent terminal demonstrations.

**Source:** A 16-minute NOS-120 supplemental process-management video (the video presenter is distinct from course instructor Darvish), followed by an extended guided discussion. Source observations are separated from explanations, examples, and proposed exercises; no claim is made that the author executed every command.

**Corpus addition:** LL172–LL185 (14 drills), appended to `scenario_bank_2.json`. Existing LL001–LL171 remain in their original order. Corpus total: **185**. The engine and bank configuration remain unchanged.

**New learning areas:** interactive `top` monitoring and sorting; `ps -o` field selection versus `ps -p` process selection; `pidof`; `pkill`; `kill` signals; explicit `nice -n` relative adjustments; `renice` changes to existing processes; inspecting NI; and observe–change–verify reasoning. Previously covered `ps -ef` and `systemctl start` mechanisms were not duplicated. Video examples including `systemctl start auditd`, `ps -edf`, and signal-display variants are retained here as source context for later review, not as claims of a successful machine operation. Distribution/service policy may restrict `auditd` manual startup.

**Instructional incident — hidden initial state:** The video described `nice -n 10` as producing niceness 10 without explicitly establishing the launching process's niceness. The author asked what the initial value was. The precise model is **inherited niceness + requested relative adjustment = resulting niceness**, within system permissions and limits; zero is common but is not a verified universal starting state. A beginner cannot be expected to know which premises an instructor considers typical. State the premise and show a way to observe it.

**Instructional incident — unnecessary command compression:** During tutoring, the assistant introduced `ps -o pid,ni,comm -p 1234` before explaining why both options were present. The author questioned the complexity. Repair: `-o` answers *which fields?*; `-p` answers *which process?*; only combine them when the task requires both. The example PID 1234 was invented for teaching and must not be represented as a real observed PID.

**Instructional incident — ambiguous marks and values:** The discussion distinguished `nice -4` (legacy shorthand for a positive adjustment on the GNU utility) from `nice -n -4` (a negative numeric adjustment), and relative `nice` from GNU/Linux `renice` absolute target values. Prefer explicit `-n` teaching syntax; a dash used as an option marker is not automatically a numeric negative sign. Permissions for raising scheduling priority must be addressed.

**Teaching conclusion:** Simplification that hides necessary preconditions can increase learning complexity. For beginners, explain the operation, initial conditions, each new option, observable output, failure modes, and verification **before** condensing syntax. This extends, rather than replaces, existing operation-before-syntax and atomic-semantics rules. Distinguish **observed video content**, **guided reasoning**, **validated drill content**, and **independently executed terminal evidence**.

**Historical/assistance attribution:** The author supplied the questions, challenged assumptions and unnecessary complexity, approved scope, and contributed the learning insight; the assistant drafted the new drill/data and documentation text. This does not establish independent student authorship or measured mastery.

**Next work:** Resume per-lab harvests. Revisit process scheduling with an actual terminal session for independent retrieval, output inspection, and evidence of results; treat the first video harvest as exposure and guided understanding rather than demonstrated mastery.


---

## October 31, 2026 — at/cron scheduling video harvest

**Status:** APPROVED by author for repository update. Video viewed and discussed; no independent terminal execution or lab completion claimed.

**Source:** Supplemental RHCSA RHEL 8 video, “Schedule tasks using at and cron,” with author-provided screenshots and guided discussion. Some screenshots were blurry and were not treated as verified command evidence. The presenter’s demonstrations were on RHEL 8, not the author’s lab machine.

**Corpus change:** Added LL186–LL200 (15 drills) to `scenario_bank_2.json`, following LL185. Corpus total **200** (LL001–LL200); existing entries and engine unchanged. Commit `3050b8b112121c1af1908428fd91c2bb1b5b8b14`. Source is observed video/guided reasoning, not demonstrated student mastery.

**Observed video mechanisms:** `at now + 1 minute`, interactive `at>` commands followed by Ctrl+D/end-of-input, `atq`, `atrm`, `at 3pm + 3 days -f script.sh`, `crontab -e`, `crontab -l`, `crontab -u cengland -e`, and the system cron locations under `/etc`. A failed `atrm 1` returned “Cannot find jobid 1”; the job was no longer pending, but execution was not independently established by that message. The video showed `atrm 3` without an error, but no subsequent queue verification. The video demonstrated `man at` and discussed manual/reference documentation. The author also requested `info cron` and `info at` as useful reference commands; their Info-node availability is installation-dependent.

**Scheduling model:** `at` submits one-time work, whereas cron runs recurring jobs whenever its schedule matches. Cron's five standard time fields were explored, including comma-separated hours and weekdays: `30 9,15 * * 1,4` means Monday/Thursday at 09:30 and 15:30. For the first Friday of a month, the discussion explained why `0 9 1-7 * 5` is unsuitable under common Cronie/Vixie OR semantics for restricted day-of-month/day-of-week fields, and illustrated a shell weekday condition with an escaped percent sign. More complex fallback examples were hypothetical requirements analysis, not code executed or approved for deployment.

**Paths and execution context:** The instructor's root-owned crontab included `echo "test" > crontest.txt` without an absolute output path. A later listing located `/root/crontest.txt`. The author recognized that relative redirection and the cron working directory caused the unexpected location. Distinguish root the account, `/root` the home directory, and `/` the filesystem root. Do not generalize that every cron implementation or every root job always starts in `/root`. The instructor's separate script invocation used `/home/cengland/Documents/script.sh`.

**Other learning:** `ls -lhtra` was decomposed; `-t` (modification-time ordering) was newly identified by the author, and `-r` reverses that ordering. `ls -lhS` sorts by size (uppercase S), while `ls -lsh` displays allocated disk usage alongside logical size (lowercase s). `du -sh` and `df -h` were discussed as related capacity-inspection tools; not demonstrated by the video in this session. Author emphasized that storage capacity planning focuses on actual allocated usage, and that correct requirements matter before correct scripts.

**Assistance and authorship:** The author supplied video screenshots, discovered and reasoned about the relative-path issue, asked scheduling and storage questions, and authorized updating the repository. The assistant explained mechanisms and drafted scenario content and this historical entry. No claims of independently completed exercises or tests.

**Next step:** Resume NOS-120 cron/scripting lab using the existing screenshot-first, command-review-before-execution workflow. Verify actual commands and results in the lab before upgrading any learning claim from exposure to demonstrated proficiency.


---

## October 31, 2026 — Cengage LA-006 automation lab harvest

**Authorization:** Author approved an additive harvest. **Execution:** Added LL201–LL215 to new scenario_bank_3.json; updated linuxlingo.py to load the third bank; added dated Master Spec discussion. Earlier 200 drills remain intact. Target corpus is 215 drills across three banks, pending smoke test.

**Observed work:** Created and inspected an at job; configured /etc/crontab for weekday backups; created an executable Bash reporting script and redirected its output; configured a oneshot systemd service and weekday timer; ran daemon-reload, enable --now, and list-timers --all. The terminal displayed the new timer with its associated service and next activation on November 2 at 08:00. The lab verifier passed. This does not establish that a future scheduled run has occurred.

**Attribution:** Student reasoned independently about the timer/service architecture, cron weekday placement, and output redirection; assistant supplied or reviewed several commands. A mistyped enable command was rejected and corrected. This is assisted lab execution with observed verification, not unaided delayed recall. The earlier video-only LL186–LL200 harvest remains separately documented.

**Next:** Verify bank loading, ID uniqueness, total count and interactive execution. Add a systemctl quick-reference and delayed recall exercises in a separately reviewed learning session.


---

## November 3, 2026 — TechWorld with Nana Linux video: command harvest checkpoint

**Status:** APPROVED for this additive continuity checkpoint by the author. Video discussion only; no new scenario drills, code changes, terminal execution, tests, or demonstrated mastery claimed. This records candidates and teaching priorities for a later reviewed harvest.

**Source/provenance:** Author's spoken notes while watching a Linux commands/troubleshooting video identified as TechWorld with Nana. Exact video title, URL, cheat sheet, and exact presenter examples have not yet been independently captured or verified. Reminder scheduled to find/save the cheat sheet later on November 3.

**Corpus inventory at checkpoint:** Three scenario banks contain 215 drills total (LL001–LL215: 100 + 100 + 15). Checked command-related drill fields in all three banks before classifying the following items; do not interpret absence of a command-specific drill as proof the command never appears in any documentation.

**NEW DRILL CANDIDATES (not yet added):** `uname` (kernel/system identification, including `-r` and `-m`); `wc` (line/word/byte counts); `diff` (compare configuration files); `curl` (test URLs/HTTP endpoints). No command-specific drills found for these in the existing scenario banks at this checkpoint. Proposed scenarios need independent review, unique IDs, provenance, and author approval before adding.

**EXISTING COVERAGE / PRACTICE PRIORITY:** `find` is already covered by LL096 and LL109–LL115: modified dates, filename patterns, case-insensitive matching, ownership, size, recent modification, and `-exec`. Author explicitly wants stronger independent `find` proficiency. Video example as reported by author: `find / -name "*.conf"` (author's spoken transcription had spacing around `-name`; canonical syntax shown here). A narrower `find /etc -type f -name "*.conf"` matches existing LL109 closely. Do not add a duplicate drill merely to repeat this syntax; prioritize retrieval, variation, and verification practice.

**AUTHOR-REPORTED FAMILIARITY:** `pwd`, `cd`, `ls`, `cat`, `grep`, pipes, redirection, and `cp`. These were not individually audited for coverage in this checkpoint and familiarity is not a mastery claim.

**TROUBLESHOOTING CURRICULUM CANDIDATE:** Author values the video's application-not-running example, but identified a prerequisite gap: an instructor may assume the learner already knows what PostgreSQL is or which port it uses. PostgreSQL's conventional default TCP port is 5432, but actual application and database configuration must be discovered, not guessed. Suggested guided workflow: identify application/dependencies → inspect relevant configuration → discover listening ports/processes (e.g. `ss -lntp`) → check service state → test connectivity with a suitable tool → compare configuration versions → verify the result. These are proposed teaching steps, not observed lab execution or a confirmed video transcript. Explicitly distinguish defaults from actual observed service state, and coverage failure from retrieval failure.

**Next:** Obtain the video/cheat-sheet source; compare proposed exercises with current banks to prevent duplicate scenarios; co-design useful variations, especially `find` and troubleshooting; add new drills only with author review and separate approval. Maintain append-only historical documentation and honest evidence labels.


---

## November 3, 2026 — command candidates promoted to scenario bank

**Authorization:** Author explicitly directed: “Put the commands in the bank baby.” **Execution:** Appended eight drills, LL216–LL223, to existing `scenario_bank_3.json` (no prior drills removed or changed); the bank now has 23 drills. Total corpus: **223** across three banks (100 + 100 + 23). Bank change commit: `69080e6b0d0e196bb033bb0a92b6d778daf90820`.

**New exercises:** LL216–LL217 `uname -r` / `uname -m`; LL218–LL219 `wc -l` / `wc -w`; LL220–LL221 `diff` / `diff -u`; LL222–LL223 `curl -I` / `curl`. The examples are assistant-authored practice applications of the commands identified in the video discussion, **not verbatim confirmed presenter examples**. Provenance in each drill explicitly labels the author-reported TechWorld with Nana video harvest and guided discussion. `find` remains covered by LL096 and LL109–LL115; no duplicate `find` drill was added.

**Verification:** Re-fetched all three banks after the commit and parsed them as JSON; observed 223 total drill entries, 223 unique IDs, and complete contiguous LL001–LL223 IDs. This is structural data verification, **not** a Python engine runtime smoke test or student performance assessment. No terminal exercises were executed and no mastery is claimed.

**Next:** Run a local engine smoke test when a working copy is available; practice `find` and the new drills with varied tasks and observed terminal output. Capture the original video/cheat sheet URL for precise source attribution when available.


---

## November 8, 2026 — Snap package management, PowerShell on Linux, and assessment semantics

**Authorization:** The author requested a LinuxLingo repository update after the NOS-120 LabConnection Simulation 11.1 walkthrough. **Source:** Author-supplied screenshots and discussion from the guided Configure Snap Packages simulation, November 8, 2026. **Evidence level:** Guided lab interaction with observed terminal output; not independently assessed delayed recall, unrestricted host verification, or proof that the entire simulation was submitted or graded.

**Observed operations and results:** On the Ubuntu training VM, `snap search powershell` displayed PowerShell and preview entries with Microsoft as publisher; `snap install powershell --classic` reported PowerShell 7.3.2 installed; `snap list` showed core20, lxd, powershell, and snapd; `snap info powershell` showed package metadata, channels, and the installed version; `powershell` started a PowerShell session on Linux; and `Get-Host` identified the ConsoleHost version 7.3.2. The student correctly interpreted the installed Snap inventory, recognized Ubuntu also uses APT, and formulated an administrative sequence: discover, inspect, check existing state, change, verify. The mentor refined the order by moving package inspection ahead of installation. Snap and APT package inventories are separate; Snap's `--classic` option changes confinement and deserves a security explanation. The command `powershell` was observed in this training environment; modern PowerShell may use `pwsh`, so do not generalize the executable name across all installations.

**Assessment language problem, preserved as the author's critique:** A multiple-choice item asked how to launch PowerShell on a Linux terminal. Options mixed `Get-Host`, `Enter powershell`, `snap get -powershell`, and `None of these`. The author argued that `Enter powershell` is an English imperative, not the literal command `powershell`, while neighboring items used plain command strings such as `snap list` and `Get-Host`. The mentor judged `Enter powershell` the likely intended response, but a verified answer key was not obtained and the actual graded result of this question was not established. Record this as an **observed inconsistency of option format and interpretation**, not as proven grader error or demonstrated learner failure. Better question design either displays only literal commands consistently or frames each option as a consistent English instruction. Do not make the learner infer which format is intended.

**Drill harvest:** Added LL224–LL230 to `scenario_bank_3.json` without changing prior IDs; now 30 entries in bank 3 and 230 drills across all three banks (100 + 100 + 30). Drills target search, info, installed inventory, classic installation, APT/Snap separation, shell launch, and PowerShell host introspection. Multi-step discover → inspect → inventory → change → verify remains an instructional workflow candidate, not a newly implemented adaptive multi-step engine. The assessment ambiguity belongs in documentation, not as a misleading quiz item.

**Verification boundary:** Repository change and structural drill integrity can be checked from GitHub; no local Python runtime smoke test, independent command reproduction, external simulation grade, or student mastery test is asserted. Next: finish the current NOS-120 lab, capture any further evidence, and test the Python loader when a runnable working copy is available.


---

## November 8, 2026 — LD-004 RPM/APT guided lab harvest, verifier path diagnosis, and retrieval gaps

**Authorization:** Author explicitly requested an additive LinuxLingo harvest update after today's NOS-120 Cengage LD-004 Manage Software with RPM and APT exercises. **Source/evidence:** Multiple author-supplied screenshots and live guided discussion. This entry documents observed commands, reported platform feedback, and learning-design findings; it does not certify independent RHCSA readiness, complete course mastery or a final LD-004 grade.

**Observed operations:** On Linux01, `apt-cache pkgnames >> software-inventory.txt` generated a package-name inventory; the file initially landed in `/home/labuser/Desktop`. On Linux02, the same command landed in `/home/labuser`. The Linux01 verifier initially rejected the inventory while accepting Linux02 and the observed `zsh` / FileZilla installation checks. `ls -l` explicitly showed no Linux01 inventory at `/home/labuser/software-inventory.txt` and a file on Desktop. After `cd /home/labuser` and regenerating the output there, Linux01's inventory verifier passed. The specific hidden verifier rule was not inspected, but the directory is a strongly supported cause. Repeating `>>` appends data, potentially duplicating contents, not correcting the destination. `sudo su` preserves the current working directory in this case; `sudo su -` would normally put root in /root, which was not the intended path. A successful shell command and a grader's expected state are separate layers.

**Additional visible commands/concepts:** `less software-inventory.txt` viewed the inventory (the student's `less -p` and `less.txt` attempts revealed confusion about program names versus file extensions/options); `apt-cache show zsh` displayed package metadata; `sudo apt-get install zsh` and `sudo apt-get install filezilla` were used in the guided lab; `apt-cache depends zsh` and later `apt-cache depends filezilla` displayed required package relationships and recommendations; `dpkg -L filezilla` listed installed package files, contrasting uppercase `-L` with lowercase `-l`; `zgrep` and `grep` were introduced for filtered package-installation logs. The course's log location and literal `install` record marker were not introduced adequately before recall was expected. The screenshot showed `apt-get remove zsh` as a proposed command; the mentor explained the full-purge requirement; the expanded hint supplied `sudo apt-get remove --purge zsh` and `sudo apt-get autoremove --purge`. The author later switched to Linux02 and was working on FileZilla removal. **No final uninstall verifier result was shown**; do not claim full completion from the visible evidence.

**Independent versus assisted recall:** Student required repeated assistance with `apt-cache pkgnames`, `show`, `depends`, and the `install` subcommand, then independently recalled `apt-cache depends filezilla` and correctly interpreted its dependency listing. Student correctly identified that `sudo su` and `sudo su -` differ, interpreted the relative-path/file-placement mismatch after inspection, recognized `remove` as a valid Linux operation, and questioned the undocumented `/home/labuser` expectation. Most commands were guided and/or Cengage-hint validated. Independent delayed mastery is **not established**.

**Pedagogical/Product findings:** The author described excessive hint clicking and inadequate taught prerequisites in a supposedly hands-on course. LinuxLingo must teach command structure **program → subcommand/option → target → output** before expecting independent recall. Differentiate `apt-cache` subcommands from `dpkg` case-sensitive options, APT's `remove` versus `purge`, `depends` versus `recommends`, and commands versus instruction prose. Teach filesystem log conventions, expected log format, date filtering and safe command discovery (man/help) rather than demanding that the student infer these. Build guided terminal exercises with stable initial states, explicit cwd and paths, observable verification, short repeated attempts and delayed recall. Label coverage failures separately from retrieval failures. Avoid claiming the current Python answer-checking MVP already offers guided VM state validation.

**Changes:** Additive scenarios LL231–LL245 appended to scenario_bank_3.json (45 drills in bank 3, 245 overall across three banks), retaining LL001–LL230. These are educational practice artifacts, not proof of student proficiency. The separate `GUIDED_LINUX_PRACTICE_RESOURCES.md` already bookmarks LabEx, Linux Foundation LFS101, LinuxSim, The Linux Camp and RHCSA directions.

**Next:** Verify all banks parse and IDs remain contiguous and unique. Future tutoring should use teach → guided attempt → hint comparison → execute → inspect → spaced retest, and track both mastery and coverage. Verify the actual Linux02 removal/checker results before documenting lab completion.

---

## November 8, 2026 — LD-005 follow-on: Debian/APT package workflow and discoverability

**Evidence:** User worked the next Cengage LD-005 Manage Software lab, including photographed portions and oral reports of other steps when image uploads were unavailable. Most command sequences were confirmed against platform hints during the live tutoring conversation; do not infer a verified final grader score or independent delayed mastery. The author described the lab as quick and planned a break before attempting another.

**Sequence and command meaning:** `dpkg -l` consults the package-status database (not the entire root filesystem); lowercase `-l` lists statuses and uppercase `dpkg -L PACKAGE` lists package files. `apt-cache depends cython3` transferred the earlier dependency-inspection pattern to a new package, followed by `apt-get install cython3 -y`. Cengage's instruction to “check for updates” expected `apt-get --only-upgrade install cython3 -y`; clarify that `apt-get update` refreshes package indexes, while `--only-upgrade install` attempts an upgrade if the package is installed. `apt list cython3` is metadata/inventory, not historical transaction logging.

**APT logs and interpreting output:** `/var/log` is a conventional Linux log directory, and APT's log area is `/var/log/apt`. Explicitly teach how to discover it with `ls /var/log` and `ls /var/log/apt` before assigning `grep cython3 /var/log/apt/history.log`. The user saw a long matching `Install:` log line that also contained dependent packages; `grep` prints entire matching lines, not only the highlighted substring. `grep -o` prints matching text only. `cython3:amd64` denotes architecture-qualified package naming, not an error. These are distinct reading skills, not evidence of failed package installation.

**Local package staging, direct alternatives, and verification:** Cengage's `cd /tmp` → `apt-get download zsh` → `mkdir -p /localrepo` → `cp zsh_*.deb /localrepo/` sequence downloads a package archive in a staging directory, then copies it. The author correctly observed that `mkdir -p /localrepo; cd /localrepo; apt-get download zsh` more directly meets an uncomplicated “download into the local directory” objective; staged copying has legitimate uses but was not justified in the stated task. `apt-get install /localrepo/zsh_*.deb -y` requests local package installation with APT dependency resolution. `zsh --version` tests the executable; `dpkg -l zsh` checks database status. `apt-get remove --purge zsh`, `apt-get autoremove`, and the parallel cython3 removal distinguish package purge from orphaned automatic dependency removal; review removal plans before approving.

**Training design:** Teach discovery paths and output interpretation before demanding production of exact log paths, flags, and long command sequences. Reinforce the previous lab's command patterns using a changed package, with one operational concept at a time. Distinguish “check” versus “perform,” package archives versus installed binaries, download directory versus target repository, and Linux-valid direct workflows versus exact external grading scripts. The learner's correct procedural challenge does not show the grader would accept an alternate command order.

**Repo additions:** LL246–LL264 (19 drills) appended to third bank; now 264 total (100 + 100 + 64). Preserve old drills and dated notes; no claims of new runtime behavior or independent performance verification. Next: run loader tests in a working copy when possible, and continue another lab only when the author resumes.


---

## November 8, 2026 — Skate Shell tutoring continuity: persistent method correction

**Authorization:** Author explicitly requested a durable repository update rather than another chat-only promise. **Action scope:** append-only Master Spec and continuity guidance; no scenario-bank or runtime changes in this instructional-method update.

**Source:** David M. Talarico's August 23, 2026 `SKATEBOARD DEVELOPMENT-LINUX LINGO` / Skate Shell concept, independently conceived before this lab. It describes `ollie -k | 50-50 -bs; ollie 180 -bs` as base maneuver + modifier + direction/context + composition, mapping to Linux commands, flags, arguments, pipes, sequences, working environments and reusable functions. Source is user-authored conceptual work, not a native Linux command or deployed software.

**Current problem exposed by NOS-120 Cengage tar/gzip lab:** The learner clearly grasped create, append, inspect, compression, source and output as operations, but was repeatedly forced to memorize unexplained letter flags and program-specific operand order. Cengage used `tar -cvf` for creating, `tar -rf` for appending, and `tar -tvf` for inspecting; `-v` was alternately present/absent without explicit clarification of its optional representation role. The course directed students to `touch` documentation in a step whose novel learning objective concerned `tar`. The learner demands active terminal practice, mnemonic hooks and stable compositional patterns, not repeated textbook referrals. Do not attribute unverified intent or motives to the lab author.

**MANDATORY HANDOFF TO NEXT TUTOR SESSION:** Read the new `LINUXLINGO_MASTER_SPEC.md` section “November 8, 2026 — Skate Shell compositional tutoring protocol and mnemonic-first terminal practice” **before the next Linux lab**. Apply it operationally: concept/system → atomic operation → typed operand roles → mnemonic with correct actual semantics → one learner-written command → inspect live output → spaced retrieval. Use one step at a time. Preserve consistent optional flags in adjacent teaching examples, explain changes, do not repeat completed steps, and give targeted reference lookups rather than “it's in the book.” Revisit old commands across changing contexts. Mark guided versus independent versus delayed success separately.

**Last verified lab evidence:** The terminal listing showed `backup.tar` at 10,240 bytes with members `file1`, `file2`, and `file3`. The following task was to produce `backup2.tar.gz`; screenshot showed `tar -z backup2.tar.gz backup.tar` entered/being constructed before clarification to `tar -czf backup2.tar.gz backup.tar`. **Successful compression and overall lab grade not verified.** Current repo corpus remains LL001–LL264 (264 drills) unless separately updated and verified.

**Provenance/limits:** This is a **documented and approved tutoring-method change**, not proof an assistant will automatically retrieve it or that the Python engine was changed. At the start of future work, fetch the repository handoff instead of relying on chat memory. Continue LAB → LEARN → HARVEST → COMMIT → MOVE ON for actual lab harvest after observing the rest of the exercise.


---

## 2026-11-09 — Selective diagrams and portfolio-evidence discussion

**Author request / approval:** Author explicitly requested that LinuxLingo retain **version-controlled diagrams as part of project documentation**, but use fewer than Baby Cloud and only when they clarify the actual learning engine. The author asked a related engineering-career question about what additional demonstrable outcomes would help the projects support Red Hat/Kyndryl hiring decisions. The discussion is career guidance, not verification of employer standards or completed qualifications.

**Repository inspection:** Current `main` tree at `570f52450729d096101af9180dd956d4b4c081e3` was inventoried (10 tracked files). The README, LL-DOC-001, continuity, and master specification were reviewed for the documentation policy change. No runtime, drill bank, or test execution was conducted; do not imply all 10 files were read in full or that code behavior was newly validated.

**Change EXECUTED:** Appended the dated section 'Purposeful, version-controlled technical diagrams' to `docs/documentation-policy.md` (commit `93753f02cd8d153fe3e059edb34824b9b4476e8d`). Policy favors editable, versioned Mermaid or SVG diagrams of architecture, scenario loading, learning feedback, validation or adaptive flows only when useful; clearly label PROPOSED/IMPLEMENTED/VERIFIED, link to relevant specifications, and keep diagrams aligned with actual code and tests. It does not assert a new diagram exists.

**Portfolio rationale (discussion, not implementation):** Working demonstrations, independent explanation, repeatable tests, reliable failure recovery and authentic evidence strengthen hiring claims more than increased document volume alone. LinuxLingo's next evidence milestone remains a demonstrated, tested learning workflow with clear provenance and limitations; do not mistake authored plans for implemented features.

**Next project step remains author-directed:** Resume the prior code/drill verification and instructional roadmap when the author chooses. Review diagrams at the next substantial architecture change, but do not force an unnecessary visualization.


---

## 2026-11-09 — Hiring-readiness evidence roadmap created

**Author instruction:** Turn LinuxLingo into a reviewable, hiring-relevant portfolio artifact by recording what remains to be built and verified, without confusing the substantial spec and drill corpus with implemented application functionality.

**Review:** The nontruncated `main` tree at `d3bba12623dbc709aa62eb286b1ea1179ce12643` listed 10 files; all were fetched and inspected, including `linuxlingo.py` and the three scenario banks. No Python tests were executed and no new software runtime claims are made.

**EXECUTED documentation changes:** Created `docs/portfolio-readiness.md` (commit `b534fda08124ffeec83063b314b69de2fe4233fe`) and linked it from `README.md` (commit `c57e55618d45a7dceb74d87b46e19ff663cf2a86`). Priorities: reproducible actual CLI demonstration, automated loader/validation tests, documented limits and safer accepted-answer behavior, a usable guided-to-independent learning workflow, validated corpus, failure and CI evidence, and a concise portfolio demonstration with selective versioned diagrams.

**VERIFICATION BOUNDARY:** Documentation only. The existing CLI loads three banks and uses normalized string matching and session scoring; adaptive selection, execution of learner commands, saved mastery and live system-state evaluation are not implemented by this change. No employer-specific hiring outcome is implied.

**Next exact task:** Author selects next code/test milestone, preferably LL-P1 runnable demo and LL-P2 automated tests; verify actual behavior and record authentic pass/fail output before updating milestone status.


---

## 2026-11-09 — Current-first LinuxLingo README reorganization

**Author instruction:** Reorganize LinuxLingo for the same professional, newest-first reader experience as Baby Cloud before the README becomes an unwieldy chronology; preserve original history and make the future documentation practice durable in GitHub.

**Source inventory and review:** The complete nontruncated \`main\` Git tree at \`002f123d56422390ba352011103f49205ae960ce\` contained 11 tracked files. All 11 were successfully fetched for inspection, including \`linuxlingo.py\`, all three JSON scenario banks, the governing Master Spec, prior continuity and policy. No test suite or app execution was performed; source inspection is not runtime verification.

**EXECUTED changes:**
1. Created \`README-HISTORY.md\` from the entire prior README, unchanged at 15,046 characters (commit \`67396b31cffc6a61c028c327d8674692f6135411\`). Verified by fetching the file again and checking the original start/end and length. The archive remains at repo root to preserve relative link context; Git history also preserves the original.
2. Replaced the sprawling main README with an approximately 7,621-character current-first landing page (commit \`3d8a5909e10e6f6b5aec9bb1a7dba27bf816f0d0\`). It identifies the real Python CLI MVP and its limits, documented 264-drill corpus, quickstart, next reproducible/tested portfolio milestones, canonical Master Spec, current continuity, documentation policy and original archive.
3. Added the mandatory 'Current-first repository navigation and durable documentation layout' rule to \`docs/documentation-policy.md\` (commit \`3019cd8fe7a36424a7440a3c89e2c651cda80194\`). The rule requires future assistants/engineers to keep current evidence near the top, write dated decisions/history in their proper files, preserve prior intent, avoid appending chronological history to the README, verify links and claims, and only use selective, version-controlled diagrams where useful.

**Verification boundary:** GitHub confirmed both new README and archive exist, and the policy addition was read back. No scenario bank, Python code, application behavior, automated tests, learner mastery or actual code execution changed. The documented drill total remains a previously recorded source claim until fresh automated validation.

**Next exact portfolio task:** At author direction, follow \`docs/portfolio-readiness.md\` to demonstrate the existing MVP running reproducibly (LL-P1), then implement and execute automated loader/corpus and answer-validation tests (LL-P2). Update evidence and compact README state only after observed results. Preserve explicit author approval for software changes.

**Provenance:** Author directed reader-first presentation and durable practice; assistant performed this documentation-only Git reorganization.


---

## 2026-11-09 — NOS-120 Virtual Lab 9.3 backup scripting and cron scheduling (partial, observed)

**Context and evidence:** Author's contemporaneous screenshots of Cengage instructions, Linux terminal, first-stage verifier and subsequent cron setup. A guided lab, not an independently passed skill test. Author instructed the assistant to update LinuxLingo while waiting for cron's next run.

**Requirements as presented:** Create `/home/user1/scripts/backup.sh`; capture system date in `YYYY-MM-DD` format; gzip-compress `/home/user1/data` and descendants to dated `/home/user1/backups/data_backup-$DATE.tar.gz`; append a completion message to a file called `backuplog` and print it; make script executable by all. Next page asks to remove existing `.tar` archive/log output, schedule a daily run five minutes after the then-current VM time in user1's crontab, and check cron service status. The screenshot instructions did not give `backuplog` an explicit location; author chose `/home/user1/backups/backuplog`.

**Actually entered / inspected:** Bash script with `#!/bin/bash`, `DATE=$(date +%Y-%m-%d)`, `tar -czvf /home/user1/backups/data_backup-$DATE.tar.gz /home/user1/data`, and `echo "Backup completed on $DATE" | tee -a /home/user1/backups/backuplog`. Source inspection `ls -R /home/user1/data` found `test1` and `test2`; these were preexisting, not student-created. Script was initially `chmod 755`, which satisfies the stated 'executable by all' objective but failed a Cengage check that recommended `chmod 777`; grader passed after `777`. Do not teach world-writable scripts as normal practice.

**Permission failure and recovery:** On first run as user1, tar could list source files but could not create the archive; `tee` reported `Permission denied` and tar's `Broken pipe` was downstream of its failed archive output. `ls -ld /home/user1/backups` showed mode `755` owned by `root:root`. Root changed ownership with `chown user1:user1 /home/user1/backups`; subsequent `ls -ld` verified `user1 user1`, mode `755`. Returning to user1 and running the script produced an archive listing with `test1`, `test2` and a completion message without visible errors. A subsequent `ls -l` showed archive (1040 bytes) and backuplog (31 bytes), owned by user1. Cengage first-stage verifier displayed all four checks passed, including archived `test1` and `test2`. This is not proof of independent syntax recall or future scheduled execution. The completion message as written runs even on tar failure: an important possible future improvement, but do not silently rewrite the lab's simple script.

**Shell discovery:** An incorrect preview omitted a leading slash from `home/user1/backups/backuplog` and produced `No such file or directory`, while the correctly absolute path confirmed the log. User explored wildcard matching and quotes, learning that `*.tar*` expands only unquoted and that `|` pipes output rather than serving as a file-pattern OR operator. After previewing the targets, the author issued an `rm` command to clear archive/log files before the scheduled backup; subsequent output regeneration remains under observation.

**Cron teaching and pending run:** Explicitly taught the semantics of `date '+%H:%M'`: `+` means formatted output, `%H` 24-hour hour, `%M` minutes, colon literal; `%m` lowercase is month. The VM first showed 17:40; author used crontab.guru to inspect `45 17 * * *` and accurately explained all five fields. `crontab -e` for user1 selected nano and the author entered `45 17 * * * /home/user1/scripts/backup.sh`; after the original five-minute window became stale, VM time was 17:49 and author was instructed to revise to `54 17 * * * /home/user1/scripts/backup.sh`. The conversation does not yet contain conclusive readback of the revised crontab, a scheduled run at 17:54, or second-stage verifier success. Screenshot of `service cron status` confirmed cron active (running); no service restart needed. Do not claim a verified cron run or final lab grade.

**Learning and assessment issues:** The user criticized an earlier scripting lab that expected tar mastery before the student had studied tar in a later lab, a destination owned by root although the exercise was framed as script writing, verifier's unnecessarily permissive `777` interpretation of executable-by-all, invisible expectations about preexisting `test1`/`test2`, and a five-minute real-time grader wait that entangles configuration correctness with scheduled-execution evidence. The intention behind the image's permissions cannot be proven. Correct teaching sequence: inspect source/destination/user state; operation then syntax; build; execute; verify concrete outputs and permissions; diagnose errors; separate service active / crontab installed / cron executed / output created / grader accepted. Mark assisted execution versus independent competence. The student requested simple, ordinary, deterministic Linux commands, no decorative or complex generated-looking code; Skate Shell remains an optional way the student thinks, not an authoritative Linux grammar.

**2026-11-09 corpus harvest:** LL265–LL272 appended to `scenario_bank_3.json` (commit `140145b2eb0a04f77a4b6763a019c39c131f3901`), leaving prior drills intact. Updated documented corpus: 272 drills across three banks (100 + 100 + 72). Entries are guided lab-derived text-answer drills; not demonstrations that the CLI validates shell state, handles semantic equivalents, or that author independently mastered them. JSON parsed and count validated during repository write preparation; running `linuxlingo.py` and automated test execution were not performed.

**Next lab handoff:** Await observed cron execution and second-stage Cengage result; if a check remains red, inspect user1 crontab via `crontab -l`, VM clock, cron daemon and backup directory; verify fresh archive and log with their timestamps. Do not report an unobserved success or require needless redundant commands once adequate evidence exists. After this lab, instructor's reopened work remains Virtual Lab 10-2 (optional) and Virtual Lab 10-3 (PuTTY requirement).


---

## 2026-11-09 — Virtual Lab 9.3 final cron verifier result (observed after prior pending handoff)

**Evidence:** User's final screenshot showed both second-stage Cengage checks blue/checked: the backup archive and backuplog were created by the cron job; the Linux system log showed the job ran. Together with the previously observed four checks on the script stage, **all six displayed lab verification checks passed**. No separate final grade/Blackboard gradebook entry has been inspected; do not assume a specific numerical score.

**Independent learning milestone:** After the initial schedule became stale, the author independently identified that the elapsed five-minute window required reading the VM clock again and rescheduling; the author used the VM's date output and entered the corrected daily target of 17:54. Prior screenshots showed `service cron status` active (running); the final verifier now supports actual scheduled execution rather than merely installed crontab syntax. The author's self-identified successful troubleshooting should be distinguished from the extensive guidance used to write and repair the backup script.

**Status:** NOS-120 Virtual Lab 9.3 Cengage verifier COMPLETE (all six visible checks). Script/cron run evidence verified by graded interface, not independent hands-on shell reinspection after execution. Prior chronology is retained without overwriting the pending state recorded before this result.

**Next author-directed workflow:** 1. Complete this continuity update, 2. produce a full new-chat handoff (user says the thread is lengthy), 3. prioritize **this week's current NOS-120 lab**, 4. return to remaining reopened makeup work afterward: Virtual Lab 10-3 with PuTTY and optional Virtual Lab 10-2. Preserve Lab -> Learn -> Harvest -> Commit -> Move On; simple deterministic commands, source screenshots, one-step verification, clear assisted vs independent milestones, and strict actual Linux versus Cengage verifier distinctions.


---

## 2026-11-09 — Lab 9.3 Blackboard gradebook confirmation and new-chat handoff

**Observed user screenshot:** Wake Tech Blackboard NOS-120 gradebook now displays Virtual Lab 9.3 graded **100/100** and current course grade approximately **81.72%**. User reports no new-grade purple notification; a notification is not required for an already recorded grade. **No follow-up email about Lab 9.3 needed at present.** This supersedes the earlier record of only Cengage verifier completion.

**Next-task ordering explicitly chosen by author:** Open a NEW CHAT after a thorough continuity handoff; first identify and do **the current week's NOS-120 lab** from the Blackboard Content/current assignments screen. The screenshot of gradebook does not identify this week's current lab title: do not infer it from historical graded rows. After that, return to reopened **Virtual Lab 10-3 (PuTTY on user's Windows PC)**, then **Virtual Lab 10-2 (optional)**. Chapter 4 MindTap quiz previously completed; Chapter 7 Blackboard quiz completed 87.5% (7 of 8), one error involving a Bash while loop with a missing counter increment; Chapter 4 Blackboard/module quiz not found/open as requested. No other course work should be assumed complete based on this handoff.

**Observed engineering lessons:** Cron service active; time reset to 17:54 daily in user1 crontab; scheduled script successfully recreated dated archive and backuplog, with Cengage system-log confirmation. Bash script had real ownership obstacle on /home/user1/backups (initially root:root 755), corrected by root chown user1:user1; written script 'executable by all' permitted 755 but Cengage verifier demanded 777. Source test1/test2 preexisted. Use independent vs assisted labels precisely.

**Repository changes already committed:** LL265–LL272 to third bank on 2026-11-09, documented 272 total drills, commit 140145b2eb0a04f77a4b6763a019c39c131f3901. Lab walkthrough documentation appended, subsequent Cengage verifier success appended at f38953f6e0d2285d47fef0fbd07fd9d4a47b6f42. This note records later Blackboard evidence.

**New-thread protocol:** Review the current LinuxLingo main README, README-HISTORY, PROJECT_CONTINUITY, docs/documentation-policy, docs/portfolio-readiness, and exact relevant script/bank files BEFORE making GitHub changes; don't assume prior read of repository in fresh thread. Distinguish VERIFIED, EXECUTED, PROPOSED. Retain history and current-first README. User specifically values simple deterministic commands that look like ordinary student Linux work, one operation and verification at a time, exact interpretation of task/verifier; avoid accidental excessive scripting or unwarranted extra commands. Skate Shell is thinking style, not strict required protocol. User's Tituli Ridiculi document includes 'Lodestone of UX Failures', 'Breaker of Ambiguous Documentation', and 'Natural Predator of Unhandled Exceptions'—relevant to curriculum complaints but not a substitute for evidence.


---

## 2026-11-09 — Explicit final priority correction before new-chat migration

**User instruction, superseding previous order:** Following the now completed NOS-120 Virtual Lab 9.3 (Blackboard 100/100; course grade shown 81.72%), the author wants to complete **the final/current lab assigned this week in NOS-120 first**. Once that lab is done, **switch immediately to CTI-141 Cloud and Storage Concepts coursework**. Only AFTER both priorities are handled should we resume the reopened NOS-120 makeups (Virtual Lab 10-3, requiring PuTTY, and optionally Virtual Lab 10-2). Keep this order in the next conversation; do not move directly from current Linux lab to Linux makeups.

**Next-chat operational handoff:** Determine the title, due date and instructions for the current week's NOS-120 lab from the Wake Tech Blackboard Content/current assignments page or user screenshot. It is NOT identified by the previous Gradebook image; do not invent a lab number or falsely mark it complete. Assist stepwise with deterministic Linux commands and verification. Harvest/commit useful learning evidence after successful completion. Then ask for the CTI-141 Cloud and Storage Concepts current assignment details; proceed with that class before remaining Linux makeups. Any course-specific change must follow the author's actual displayed assignment instructions. No new drills or software changes were required by this handoff-order correction.

**Context:** The user requested a revised comprehensive, copyable continuity code block for a fresh conversation after this GitHub update, expressly highlighting the intervening CTI-141 priority. Preserve prior chronological notes as historical records; this later instruction is the current authoritative ordering.

---

## 2026-11-09 — 11/9 Campfire and Labs: lab-first pedagogy correction during cpio exercise

**Session identity:** The author calls today's work **11/9 Campfire and Labs**, not “Operation Red Hat.” Honor the author's current session title. Existing coursework priority remains current NOS-120 lab → CTI-141 Cloud and Storage → NOS-120 reopened makeups (10-3, optionally 10-2).

**User-directed work:** Revisit the author's original *DEFINE DICK TUBE vs CONFIGURE SEX — A Technical-College Pedagogy Parody* from Google Drive and reinforce its **DO → SEE → NAME → REMEMBER** doctrine. The practical lab is the initial learning venue for unfamiliar operations; reading chapters/manuals serves reference, reinforcement, deeper explanation, and targeted repair. Avoid the pattern of overexplaining already mastered commands while requiring blind syntax guessing for newly introduced ones.

**Observed NOS-120 lab state from screenshots:** Lab title “Back up files using cpio.” Root session switched via `su user01` and then `sudo su` back to root, with no explained operational requirement for the interim user switch in the displayed instructions. Root created `/SalesData` and empty files `file1`–`file5`; `ls -l` showed root-owned files. A later screenshot requested creation of `/Backups` and then a `cpio` backup task; creation/verification of `/Backups` was not conclusively observed in the available screenshot sequence. Running bare `cpio` yielded “You must specify one of -o/-i/-p options”; an incomplete `cpio /Backups` line was shown, not executed. No expanded `cpio` hint, successful archive/copy, grading result, or lab completion has yet been observed.

**Instructional finding:** New `cpio` mode syntax was introduced without first teaching how to select and use the modes in the observed steps, despite repeated guidance for familiar `ls -l`, `mkdir`, and `touch`. The user's criticism is about a coverage failure and unjustified privilege/state transitions, not inability to run previously known commands. The actual intent of later instructions remains unknown.

**Documentation-only update:** Added a dated doctrine clarification to the Master Specification; this is not an implemented software feature, executed regression test, new drill, independently demonstrated proficiency, or finished lab. Preserve all earlier chronology. Do not change scenario banks until the lab's actual `cpio` exercise and verified results are known.

**Next:** Expand and examine the `cpio` hint, identify whether the intended action is archive creation or pass-through copy, execute one appropriate operation and verify the result. After the complete lab, harvest authentic drills, then transition to CTI-141.

---

## 2026-11-13 — NOS-120 Virtual Lab 10.3, Azure Linux users and groups (graded 100/100)

**Evidence/status:** The author's screenshots showed Linux1 in the temporary Cengage Azure tenant (Ubuntu 24.04), PuTTY remote SSH terminal operations, independent `pwd` / `ls -l` / `cat` checks, and a Wake Tech Blackboard Gradebook entry for **Virtual Lab 10-3: Guided: Create and Manage Linux Users and Groups — 100/100**. This confirms the course-reported score; it does not establish independent, unaided command recall, or prove every hidden verifier subcheck passed. Assistance included command explanation, syntax correction, hint comparison and troubleshooting. Temporary lab account names/IPs below are operational evidence, not production endpoints; no TAPs or passwords are recorded.

**Connection and environment:** Windows 11 laptop with PuTTY, SSH to temporary Azure Linux1 VM. Azure's Primary NIC public IP was `48.194.123.41`; the learner had initially entered `48.194.123.141` from the displayed lab answer/instruction and PuTTY timed out. The learner noticed the extra `1` and retried with Azure's actual address, reaching SSH host-key prompt and a successful `uone@Linux1` shell. The observed IP discrepancy should be recorded as a plausible transient/stale lab instruction/verifier problem, *not* proof of root cause for every checker delay. Remote terminal occasionally disconnected after work was done.

**Observed operations and output:**
- As `uone`: `sudo passwd root`, then `su -`, `whoami` displayed `root`. Security discussion: setting a root password is lab-directed mechanics and not a blanket recommendation for Ubuntu production administration.
- `groupadd east1`, `groupadd west1`, `groupadd south1`; author learned `groupadd` takes one group per call.
- Renamed `west1` to `west_region` using `groupmod west1 -n west_region`; an earlier incorrect invocation produced usage/error output, corrected before continuing. Deleted the renamed group with `groupdel west_region`; later `tail /etc/group` showed surviving `east1` and `south1`.
- `echo "sample text" > /etc/skel/"sample template"` created a skeleton file **with a literal space** in the name; the learner argued for correct filename quoting and pointed out an assistant's mistaken claim that the hint used an underscore.
- `useradd utwo -g east1 -m` and `useradd uthree -g east1 -m`. The `-g` option selected the primary group; `-m` created a home populated from `/etc/skel`. Author preferred the lab's natural “user first, group, options” order.
- `sudo passwd utwo` returned `passwd: password updated successfully`; `chage utwo -m 5 -M 60` set minimum 5 days and maximum 60 days. Explain `chage`'s lowercase `-m` and uppercase `-M`; their meaning is command-specific. Avoid confusing `useradd -m` with `chage -m`.
- `usermod utwo -G south1` assigned `south1` as a supplementary group, with `east1` retained as primary. Cengage *did not specify* `-a` append, and the assistant initially tried to impose `-aG` unnecessarily. For real administration, `-G` without `-a` **replaces** prior supplementary memberships; this exact scenario had no known earlier supplementary groups to preserve.
- `userdel uthree -r` warned that the `/var/mail/uthree` mail spool was absent, but `id uthree` returned `no such user`, proving the deletion. Do not confuse benign missing-mail warnings with account-removal failure.
- `tail /etc/shadow` and `tail /etc/group` were run per lab. Be cautious with sensitive password-hash data from shadow: do not put output into repo. Group output displayed `south1:x:1003:utwo`.
- Cengage hint used `su utwo` rather than `su - utwo`. Plain `su` switched user while leaving working directory at `/root` (verified with `pwd`); author correctly challenged unnecessary navigation and later ran `su - utwo`, reauthenticated, saw `pwd` report `/home/utwo`, `ls -l` list `sample template` owned by `utwo:east1`, and `cat "sample template"` produce `sample text`.

**Pedagogy/process lessons:** User demands **instruction → self-proposed command → compare exact Cengage hint → execute → inspect output**, with no assistant-invented extras, no unsolicited reordering, and an exact boundary between what instructions require versus optional production practices. `su` versus `su -` is an identity/environment distinction, not a security bypass; `cd` changes location, not user authorization. A verifier's slow response causes stress; do not suggest repeating working commands while awaiting verification. Distinguish real terminal state from grader feedback. The assistant made multiple corrections in-session (incorrect IP, wrong filename claim, premature `su -` recommendation, unnecessary `-aG`); preserve these as reliability lessons. The user explicitly connected success with prior **Baby Cloud/Raspberry Pi SSH experience**, including confidence in remote access and network troubleshooting.

**Repository harvest (2026-11-13):** Added guided practice items **LL273–LL287** to `scenario_bank_3.json` with explanatory source/provenance. These are typed-answer prompts and do not demonstrate delayed mastery or automated state validation. Earlier exercises and all previous repo history remain preserved. This lab's screenshot shows **100/100** in Blackboard.

**Current next course task:** Virtual Lab **10.2** (reopened/makeup), then up to three CTI-120 Packet Tracer networking labs Friday; Saturday remainder of networking labs, this week's Linux work and McGraw-Hill work. Two CTI-120 networking labs and checkpoint exam have Sunday due date; McGraw-Hill is due November 20. Course priorities may change at user's direction. Do not mark 10.2 or networking labs complete unless verified separately.



## 2026-11-20 — Command-harvest priority correction (author-directed, append-only)

**Author's explicit correction:** LinuxLingo harvesting exists to collect Linux **commands** from real NOS-120 labs and learning sessions and turn them into usable command-practice drills. Do not let instructional-design discussions, policy work, or an excessively restrictive definition of “new” displace that primary work.

**Required behavior during every Linux lab:** Maintain a lightweight running list of command-harvest candidates as commands arise, without interrupting lab completion or demanding a separate harvest request. Include (1) a command not yet represented, (2) a new flag, syntax form, or command combination, and (3) a materially useful new application or troubleshooting/verification use of a familiar command. Do **not** require an entirely novel command name for an item to qualify. Check existing banks and skip genuinely redundant drills, but do not skip worthwhile variations merely because the underlying command already exists.

**After the lab:** Turn relevant candidates into accurate, source-attributed command drills in the current numbered JSON bank, preserving sequential IDs, existing drills, valid answers, and the distinction between guided execution and independent mastery. Validate JSON, unique IDs, and bank loading, then commit and verify only the approved harvest. If a lab ends before harvesting can be committed, report the uncommitted candidates clearly rather than silently losing them. Continue **LAB → LEARN → HARVEST → COMMIT → MOVE ON**.

**Strict scope boundary:** This correction is an execution reminder, **not** authorization to change the Python engine, Master Specification, pedagogy, architecture, other projects, or historical records. Prioritize the student's graded lab. No unrelated documentation or feature work.


## 2026-11-30 — Apache expert lab: 100/100 verified and harvested

**Course task completed:** NOS-120 Cengage **Virtual Lab 13-2 Expert: Can You Deploy an Apache Web Server in Linux?** Blackboard recorded **100/100**. The course average shown immediately afterward was **83.75%**, approximately one percentage point higher. This was guided execution with screenshots and live output inspection; it is strong operational evidence, not proof of delayed independent command recall.

**Verified workflow and outcomes:**
- Identified Linux01's lab-network IPv4 address as `192.168.10.26`; distinguished it from other interfaces and container networks.
- Installed/confirmed `apache2`, started it, enabled it at boot, and verified the default page remotely from Linux02.
- Added UFW rules for `80/tcp` and `443/tcp`, then enabled UFW. A mistaken `ufw allow status` invocation produced a missing-profile error; `ufw status` was the correct inspection command.
- Created three document roots and distinct `index.html` files for Site A, Site B, and Site C.
- Created name-based virtual-host definitions in `/etc/apache2/sites-available/` with `ServerName`, `ServerAlias`, and `DocumentRoot`; applied `www-data:www-data` ownership and recursive mode `755` per the lab; enabled all three sites with `a2ensite`; restarted Apache.
- On Linux02, added `/etc/hosts` entries mapping each primary hostname and alias to `192.168.10.26`. Firefox displayed three distinct pages, proving Apache selected the correct virtual host.
- Created executable Perl CGI program `/usr/lib/cgi-bin/test.pl`; `a2enmod cgi` correctly selected `cgid` under the threaded MPM. After Apache restart, `http://www.siteb.com/cgi-bin/test.pl` returned **Hello, World.**
- Created empty `/var/www/sitec/InstallationManual.txt`; Linux02's `wget` resolved Site C, connected on port 80, received **200 OK**, and saved the expected zero-byte file.

**Pedagogy/process lessons:** Continue beginner-paced, one-command-at-a-time guidance. Read the displayed instruction before introducing a later step. Explicitly distinguish owner/group changes from mode changes; sites-available from enabled sites; service start from boot enablement; static HTML from CGI execution; and a valid zero-byte download from a failed download. Example screenshots are not mandatory literal page text when the instruction says the page should match the learner's configured `index.html`.

**Repository harvest (2026-11-30):** Added **LL288–LL312** to `scenario_bank_3.json`. The 25 drills cover IP inspection, Apache installation/service state, UFW HTTP/HTTPS rules and activation, document roots and HTML redirection, virtual-host directives, recursive ownership/modes, `a2ensite`, Apache restart, `/etc/hosts`, CGI creation/permission/module activation, `touch`, and `wget`. Provenance records guided execution, screenshots, Cengage verifier success, and Blackboard **100/100**. No Python engine, master-specification, or architecture changes were made.

**Immediate NOS-120 work remaining:** Simulation 13-1 **Configure Time Services** and Guided Virtual Lab 13-1 **Configure an FTP Server with Linux**. Do not mark either complete until separately verified.


---

## 2026-11-30 — Guided FTP server/client lab harvested and structurally verified

**Course task completed:** NOS-120 Cengage **Virtual Lab 13-1 Guided: Configure an FTP Server with Linux**. The author completed the displayed verifier checkpoints, submitted the lab, and reported that Blackboard recorded the grade; the course grade displayed afterward was **83.75%**. The exact individual numeric lab score was not visible in the evidence retained for this update, so this record does not invent one. Work was guided with Cengage hints, proposed-command review, terminal output inspection, and live troubleshooting; it does not establish delayed independent recall.

**Server workflow on Linux01:** Refreshed APT metadata and installed `vsftpd`; confirmed its configuration files under `/etc`; edited `/etc/vsftpd.conf`; configured `/etc/ftp.banner`; created `user01`; created and inspected `/home/user01/FromUbuntu-A`; enabled local login/write support and passive FTP ports 40000–40010; opened that TCP range in UFW; restarted, started, enabled, and inspected `vsftpd`; and secured `/etc/vsftpd.conf` with mode `600`. The mode change applied only to the configuration file, not to files displayed later in `user01`'s home directory.

**Firewall evidence and interpretation:** `ufw allow 40000:40010/tcp` and `ufw allow ftp` updated stored IPv4/IPv6 rules. `ufw reload` reported **Firewall not enabled (skipping reload)**, and `ufw status verbose` remained inactive. This was interpreted correctly as an inactive firewall with saved rules, not as a failure to record the rules and not as evidence that the lab instructed UFW activation at that point.

**Client workflow on Linux02:** Installed Vim and the FTP client, created local `FTPTest-A`, connected with `ftp 172.20.6.178`, observed the configured banner, authenticated as `user01`, listed the remote home directory, uploaded `FTPTest-A` with `put`, downloaded `FromUbuntu-A` with `get`, and disconnected with `quit`. `put` copied the client file from Linux02 into the authenticated user's remote home on Linux01; `get` copied the remote file from Linux01 back to Linux02.

**Repository harvest:** Added **LL313–LL344** in new `scenario_bank_4.json`. The 32 drills cover package installation, configuration discovery, Vim navigation/search, banner and passive-mode directives, interactive account creation, server/client test files, passive and named FTP firewall rules, UFW inactive-state interpretation, `vsftpd` runtime/boot state, configuration-file permissions, interface-address inspection, FTP connection/authentication, remote listing, upload, download, and disconnect. Added bank 4 to the Python loader and updated the current-first README to 344 drills across four banks. No Master Specification, pedagogical doctrine, or unrelated architecture was changed; the fourth bank follows the established numbered-bank scaling convention.

**Verification performed:** Parsed all four JSON banks; verified 344 total entries, 344 unique IDs, continuous LL001–LL344 numbering, required `id`/`prompt`/nonempty `answers` fields, and successful `linuxlingo.load_drills()` loading of all 344 drills. This validates repository structure and loader integration, not semantic correctness of every historical drill or learner mastery.

**Immediate NOS-120 work remaining:** Simulation 13-1 **Configure Time Services**. Do not mark it complete until separately verified.
