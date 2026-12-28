# Project standard

Pico's reference for every project. Claude reads it before doing any project work.

**Version:** 2.0, 2026-12-28

**License:** MIT, https://opensource.org/license/mit. Copyright (c) 2026 Pico.

## 0. Do not overthink

- Choose the simplest option that works.
- Extras wait for Pico's approval.

## 1. How to use this file

- It applies to every new project, whatever its type or size. Small projects use the short version in section 4.
- A project's own `CLAUDE.md` may add rules, but not remove these.
- If this standard and the global `CLAUDE.md` conflict, this standard wins. For any other conflict, Claude stops and asks Pico.
- `PROJECT_STANDARD.md` is the master. `PROJECT_STANDARD.txt` is a plain-text copy, updated at the same time.
- Each version is a commit in https://github.com/Picodrilo/project-standard, where older versions can be read.
- Only Pico approves changes to this standard.
- A project names its starting version in its `CLAUDE.md`, and keeps it unless Pico approves updating.
- Only Pico grants exceptions. Record them in `DECISIONS.md`.

## 2. The main rule

**NOT A SINGLE LINE OF CODE IS WRITTEN UNTIL PICO APPROVES THE INITIAL DOCUMENTATION AND GIVES PERMISSION TO CODE.**

- This includes installing packages and generating project templates.
- These are two separate permissions. Approving the documents does not authorize code.
- Both must be explicit. Silence, or approval of one part, is not permission.
- After approval, a change to the purpose, scope, data or limits needs Pico's approval again before it is built. Any other change is only recorded.

## 3. Order of work

1. **Idea:** what it is, who it is for and what problem it solves, in 2 or 3 sentences.
2. **Context and research:** start from the `CONTEXT.md` of an existing project, or create the context from research. In both cases, research what already exists, with sources. No plan is written without context.
3. **Plan:** objectives, goals, anti-goals, limits and phases.
4. **Questions:** Claude reviews the documents and asks what is missing.
5. **Independent evaluation:** someone who did not write the documents reviews them.
6. **Approval:** Pico approves the initial documentation.
7. **Permission to code:** Pico gives it separately.
8. **Beta 1:** the smallest working prototype.
9. **Code review:** the code of Beta 1 is reviewed, and serious findings are fixed before adding features.
10. **Improvement:** one feature at a time, each one tested and approved.
11. **Visual style:** defined after Beta 1 works.

### Side B: Pico provides a document

If Pico provides a detailed document with the project's information, it replaces the research in step 2. The other steps do not change.

- Claude writes `CONTEXT.md` from that document, and names it as the origin.
- Claude does not fill gaps with guesses. What is missing or unclear is asked in step 4.
- If the document does not say what sets the project apart, research only that point.
- `RESEARCH.md` is added only if there is research.

### In every task

1. **Context:** name the project, the files that matter and what must not change.
2. **Verify first:** read the files before acting. If something is unclear or the files do not support it, ask Pico instead of guessing.
3. **Small steps:** give a brief plan, then make one focused change at a time.
4. **Stopping point:** state the expected result, and stop there. No unrelated improvements.
5. **Validate:** run the tests, or review the result against the requirements.

When investigating, cite the file and line behind each finding. If the cause cannot be confirmed, say so.

### After every advance

1. Save: update `LOG.md`, `START_HERE.md` if it exists, and only the documents that changed.
2. Record everything pending, including open questions.
3. Commit. Push only with Pico's approval.
4. Only when everything is saved, suggest `/clear` and say how to resume.

### Phases and closing

- After each phase, show Pico the result and await approval.
- Pico decides when to pause, archive or stop a project.
- Before that, record the reason, status and lessons.

### Independent evaluation

- It is done in a new session or by a person, never by whoever wrote or corrected the documents.
- The evaluator is as strict as in hiring a senior engineer.
- Before Beta 1, it evaluates only the documents: whether they are clear, complete, consistent and possible to build. Missing code, test results, user feedback or proof on real devices is never a finding. It may check that the plan says how and when each one will be obtained.
- A gap counts only if it affects building, testing or deciding.
- A finding is **serious** only if it prevents building, testing or meeting the purpose. All others are medium or minor, and do not block approval.
- It passes with the verdict **approved** and no serious finding open.
- There are two rounds at most. The second checks only the corrections and what they affect. If a serious finding is still open, Pico decides: correct it, accept it as a risk or stop.
- Record the verdict and the status of each finding in `REVIEW.md`.

## 4. Documentation

### Location

- Every project has a `docs/` folder. All documentation is stored there, except `README.md`, which stays in the project's main folder.
- `CLAUDE.md` and, if there is one, `LICENSE` also stay in the main folder.
- `CLAUDE.md` points to `docs/START_HERE.md`, or to `docs/LOG.md` in the short version.

### Required before approval

- `README.md`: what the project is and who it is for. It is the first thing people see on GitHub. Link its status to `docs/START_HERE.md`; never copy it.
- `START_HERE.md`: the bookmark. Where we stopped and what comes next, with the list of documents. Update it after every advance.
- `CONTEXT.md`: the crucial information of this project, for the project itself and for new ones. See "Context file".
- `PLAN.md`: purpose, users, scope, objectives, goals, anti-goals, limits, behavior and data, style and design choices, libraries, phases, risks and time.
- `CLAUDE.md`: short project rules, and where key information lives.
- `RESEARCH.md`: findings, and a list of all research sources with links.
- `DECISIONS.md`: decisions made and open.
- `LOG.md`: the whole book. What happened and what will happen.
- `REVIEW.md`: evaluations and the status of each finding.

### Context file

Every project has a `CONTEXT.md`. It is understood alone, without opening other files, and has 600 words or fewer. It has two uses:

- **In this project:** quick access to the crucial information. Claude reads it after `START_HERE.md`, and opens `PLAN.md` or `LOG.md` only when it needs more detail.
- **In a new project:** it is ready to be sent as the starting context.

It contains:

1. **Origin:** the existing project, the research or Pico's document it comes from, with its date.
2. **Summary:** what the project is and who it is for.
3. **Key facts:** each with its source, and what was not verified.
4. **Decisions:** the ones that guide the work or matter to others, with their reason.
5. **Lessons:** what worked, what failed and what to avoid.
6. **Open:** pending questions and risks.

- It never contains passwords, keys or private data.
- The new project writes its own `CONTEXT.md` and keeps only what applies to it. Received decisions are proposals until Pico confirms them.

### Short version for small projects

- A project is small if it has one main function, is not published and stores no personal data. Claude proposes it at the idea step, and Pico decides.
- It requires only `CLAUDE.md`, `CONTEXT.md`, `PLAN.md`, `DECISIONS.md` and `LOG.md`. `RESEARCH.md` is added only if there is research.
- `PLAN.md` keeps every part of section 5, in one or two lines each. The status and next step go at the top of `LOG.md`.
- Tests and the code review are recorded in `LOG.md`, without `TESTS.md` or `CODE_REVIEW.md`.
- The independent evaluation is optional. Both permissions in section 2 still apply.
- If the project stops being small, the missing documents are added before continuing.

### Added when needed

`PLAN.md` names the phase in which each one is created.

- Instructions in `README.md`, when there is something to run: how to install, configure and use it.
- `TESTS.md`, from the first test: how to run the tests, what they cover and a record of the tests done. Each record has its date, what was tested, how (automatic or by hand, and on which device) and the result, including failures.
- `CODE_REVIEW.md`, after Beta 1 works: date, code reviewed, and each finding with its file and line, severity and status. The review is done in a new session or by a person, never by whoever wrote the code.
- Operations, when it is published: deployment, monitoring and troubleshooting.
- `LICENSE`, only for acquired licenses. If a free license is used, state its name and source in `README.md`, or in `PLAN.md` in the short version.
- Third-party notices, when it uses other people's work.
- `CHANGELOG.md`, from the first version: notable changes.

Keep documents current. Correct what changed instead of piling up notes.

### Format of `LOG.md`

- One line per task, in 10 words or fewer, starting with a past-tense verb: Added, Fixed, Created. Pending tasks start with the action to do.
- Pending tasks go at the top. Completed tasks go below, by date, newest first.
- Marks: `[x]` done, `[~]` provisional or waiting for Pico, `[!]` blocked or failed, `[ ]` to do.

## 5. Plan

- `PLAN.md` has 1,500 words or fewer.
- Each point's statement has 10 words or fewer.
- Add details below a point only when needed.

It contains:

- **Purpose:** one sentence that says what the project is for and what sets it apart from what already exists, with a way to measure it.
- **Objectives:** tangible and measurable. Each one states a result, a number or a yes/no check, and how it is checked.
- **Goals:** tasks to complete in order to reach the objectives.
- **Anti-goals:** results to avoid.
- **Limits:** what must not be touched, used, spent or published.
- **Behavior and data:** what the user sees, also when something changes or fails. Every data field used, and what identifies each item.
- **Phases:** steps in order. Each one ends in a **reach**: a working state that can be checked. Name the devices, accounts or people each check needs.
- **Risks:** what can go wrong, each with its response or marked as accepted by Pico. If the response can fail, say what happens then.
- **Time:** an estimate per phase, a deadline for Beta 1, and what is cut first if there is a delay. Phases after Beta 1 are estimated when they are specified. A cut also changes the reach that depends on it. Never cut the purpose.

Example of an objective:

- Bad: "The calculator works well."
- Good: "Total correct in 10 tests; updates under 5 seconds."

## 6. Research

Each entry in `RESEARCH.md` has: date and question, short findings, a linked source for each fact, what could not be verified, and conclusion.

Never present a guess as a fact.

## 7. Decisions and questions

- Present options as a list, with a recommendation and its reason.
- Group questions at the end, numbered, with lettered options.
- Claude decides small, reversible matters and reports them.
- Pico decides scope, design, installations and publication.
- Record each decision in `DECISIONS.md`: date, question, options with pros and cons, choice and reason, sources, execution.
- Mark unanswered questions **Open**.

## 8. Format and style

- Documentation, code, comments and commits in English. Chat with Pico in Spanish.
- Simple, short and surgically direct. One idea per sentence.
- Use clear names. Comment only what the code does not explain by itself.
- Dates as YYYY-MM-DD.

### Style and design choices

Record every style and design choice in `PLAN.md`, with a **Why** subtitle of 15 words or fewer. Always include the programming language.

Example:

**Language used:** TypeScript

**Why:** More standardized, better error reporting, wider compatibility with add-ons.

If the choice had several options, record the full comparison in `DECISIONS.md`.

### Visual style

This comes much later: after Beta 1 works. Until then, use a simple and neutral look.

- Take inspiration from existing projects without copying, and list them in `RESEARCH.md`.
- Suggest 2 or 3 visual options that Pico can see and compare, with a recommendation.
- Pico chooses. Then record the aesthetic rules in `PLAN.md`, each with its **Why**.

### Graphics

Use an empty labeled box for every graphic element. If an image is needed, use only one whose license allows sharing. Show its label, source and license below it.

Example:

Image placeholder

Source: website, with its link

License: name of the license

### Libraries used

List every library in `PLAN.md`, and update the list when one is added or removed:

- Name and version
- License
- What it is used for
- **Why:** 15 words or fewer
- Source: link to its official page

## 9. Beta 1

- Beta 1 must work as a prototype, even without all its functions.
- It contains only what is needed to test the purpose. Everything else waits for a later phase.
- Its main function works from start to finish.
- Missing functions are listed, and never appear as if they worked.
- It is done when it has been tested and Pico has seen it working.

## 10. Tests

- Every feature has automatic tests, written before its code: the test fails first, then the code makes it pass.
- Tests use temporary or invented data, never real files or accounts.
- Every behavior rule has at least one test, and the test data includes its case.
- Never weaken a test just to make it pass.
- Done means the tests pass and the feature has been seen working.
- Record the tests done in `TESTS.md`.

## 11. Git

- One commit per change, with a clear message.
- New GitHub repositories are public from the start. They are created and pushed only with Pico's approval.
- The first push is made when Pico approves the initial documentation, never before.
- Work on `main` until Beta 1 is done. After that, use one branch per feature or fix.
- Ask Pico before merging into `main` or creating a version tag.

## 12. Fixing errors

- Trivial errors, such as typos: fix, check and record.
- If behavior changes, follow the full process.

In the full process, before changing code, four points must be written down:

1. **Location:** file, function or screen where the error is.
2. **Explanation:** what happens, and how to reproduce it.
3. **Expected result:** what should happen instead.
4. **Expected method:** how it should be fixed, and what must not be touched.

If a point is missing, Claude asks for it. If Pico does not know it, Claude investigates without changing code and proposes it for approval.

Then:

1. Commit the current state.
2. Isolate the segment with the error.
3. Prove the cause before fixing it, with an automatic test that reproduces the error and fails.
4. Change only that segment.
5. Test the fix with the test from step 3, and check that everything else still works.
6. Record it in `LOG.md`.

## 13. Limits

- Nothing is installed without asking.
- Passwords, keys and private data are never committed. Create `.gitignore` before the first commit.
- Check the libraries for known vulnerabilities before publishing.
- If personal data is stored, `PLAN.md` says what, where and how it is deleted.
- Original files that Pico provides are never modified. Work on copies.
- No AI-generated art. Follow "Graphics" in section 8.
- Report results as they are, including failures and skipped steps.

## 14. Approval checklist

- [ ] `CONTEXT.md` exists, names its origin and is understood alone.
- [ ] The purpose can be measured, and the users and scope are clear.
- [ ] Every objective can be measured.
- [ ] Goals, anti-goals and limits are written.
- [ ] Behavior and data are defined, including changes and failures.
- [ ] Every phase has a reach that can be checked.
- [ ] Risks have a response, and there is an estimate, a deadline and an order of cuts.
- [ ] Beta 1 has only what tests the purpose, and lists what it leaves out.
- [ ] The language, libraries and every style or design choice have a Why of 15 words or fewer.
- [ ] Research has sources, and states what was not verified. In side B, only if there is research.
- [ ] No open question blocks the start.
- [ ] Free licenses used are stated. `LICENSE` exists only if a license was acquired.
- [ ] The independent evaluation passed, Pico accepted its open serious findings, or it was skipped in a small project.
- [ ] Pico has approved the documentation. Date: ____
- [ ] Pico has given permission to code. Date: ____
