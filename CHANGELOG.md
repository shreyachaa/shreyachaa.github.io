# Change Log

Per-session record of work on this site. Newest entries at the bottom.

## 2026-08-10

**Activity:** Diagnosed and fixed a broken deploy, then rebuilt the homepage for the job market. GitHub Pages was on legacy deploy-from-branch, so the live site was GitHub's Jekyll render of `README.md` ("How to Edit Each Section"); the Hugo workflow had also been failing silently since Aug 3. Switched Pages to Actions and fixed the build. Restructured the layout to match jie-song.github.io: left sidebar (headshot, name, affiliation, email, CV) and top nav (Research / Teaching / CV). Added the renamed JMP with new title and abstract, three work-in-progress papers, a policy writing section, and an SC monogram favicon in Berkeley blue/gold. Drafted a LaTeX CV from the Word version and published it to the site. Cropped a headshot for applications.

**Decisions:**
- Overrode `layouts/partials/foot.html` instead of patching the theme, which is a submodule of someone else's repo. This is what unblocked the build: the theme called `_internal/google_analytics_async.html`, removed in Hugo 0.123, while the workflow pins 0.128.
- Built Teaching into `layouts/index.html` because the theme's `_default/list.html` and `single.html` are zero-byte files, so section pages render nothing.
- Filed the JMP under its own `data/job_market_paper/` section rather than reusing Working Papers.
- Removed the Working Papers section from the CV; this also dropped "Worker Preferences for Flexibility and the Persistence of Small Firms" entirely.
- Kept `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` at its exact path and the repo public throughout, since a conference submission links to that GitHub blob URL.

**Files changed:** `layouts/index.html`, `layouts/partials/header.html`, `static/css/custom.css`, `static/favicon.svg`, `static/favicon.ico`, `static/apple-touch-icon.png` (all new); `config.toml`; `content/sections/aboutme.md`; deleted `content/sections/personal.md` and `.github/workflows/hugo.yaml`; `data/job_market_paper/list.yaml`, `data/work_in_progress/list.yaml`, `data/policy_writing/list.yaml`, `data/teaching/classes.yaml`; CV swapped to `static/pdf/Shreya_Chandra_CV_Aug26.pdf` and Sep25 removed. Outside the repo: `Dropbox/SC_Applications/2_CV/latex/Shreya_Chandra_CV.tex` and `.pdf`, `Dropbox/SC_Applications/Shreya_Chandra_headshot.jpg`, and a new `/update-paper` command.

**Next:**
1. Add back a Personal/Other section — `content/cookie.jpg` is still in the repo for it.
2. Decide whether "Worker Preferences for Flexibility and the Persistence of Small Firms" should return to the CV under Work in Progress.
3. Optional CV polish: trim to 2 pages, confirm Aprajit Mahajan's rank (the ARE directory lists Associate Professor), and consider moving References below the research sections.

## 2026-08-11

**Activity:** Looked into changing the site URL. No changes made — site stays at `shreyachaa.github.io` for now.

**Findings (as of 2026-08-11, re-verify before acting):**
- `shreyachandra.com` is unregistered (whois returns "No match"). Roughly $10–15/yr.
- GitHub username `shreyachandra` returns 404 from the API, so it is probably available; GitHub reserves some names, so only the rename page confirms. `shreya-chandra` is taken.
- A custom domain needs no Hugo config change: `config.toml` sets `relativeURLs = true` and `.github/workflows/hugo.yml:58` passes `--baseURL` from the Pages action.
- Getting `shreyachandra.github.io` would require renaming the GitHub *account* from `shreyachaa` plus the repo, since user sites must match the username. Risk: the conference submission that links to a `github.com/shreyachaa/...` blob URL relies on GitHub's rename redirect, which breaks permanently if anyone else claims `shreyachaa`.

**Decision:** Deferred. Custom domain is the recommended path (no renames, permanent, keeps existing links working), but the user wants to think about whether to buy it.

**Files changed:** none (this entry only).

**Steps if the domain is purchased later:**
1. Register `shreyachandra.com` at a registrar.
2. Add `static/CNAME` containing `shreyachandra.com`; commit and push to `source`.
3. Set the custom domain in repo Settings → Pages.
4. At the registrar: four apex `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `CNAME` for `www` → `shreyachaa.github.io`.
5. Wait for the certificate, then enable "Enforce HTTPS".
6. Check that CV and paper links still resolve.

## 2026-08-12

**Activity:** Took every PDF link off the site until the materials are final. The job market paper is now an unlinked title with "Draft coming soon." under it, keeping the "previously circulated as" note and the IGC blog post link; the abstract is gone. Both CV links (top nav and sidebar) are gone too.

**Decisions:**
- Added `layouts/partials/publication.html` as an override of the theme partial, adding a `status` field that renders directly below the title. Overriding rather than patching, since the theme is a submodule of someone else's repo. The field is generic, so any entry in any section can use it.
- Commented out `cvlink` in `config.toml` rather than deleting it. Both CV links are guarded by `{{ with .Site.Params.cvlink }}`, so one commented line removes both and uncommenting restores them.
- Left both PDFs in place. `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` and `static/pdf/Shreya_Chandra_CV_Aug26.pdf` are still in the public repo and still reachable by direct URL — only the links are gone. The paper PDF must stay at that exact path for the conference submission that links to its GitHub blob URL (see 2026-08-10).

**Files changed:** `data/job_market_paper/list.yaml` (removed `pdflink` and `abstract`, added `status`), `layouts/partials/publication.html` (new), `config.toml`.

**Verified:** Local Hugo build (v0.152.2) renders the JMP title as plain text with no anchor, no abstract toggle, the status and note lines, and the IGC link. No CV link anywhere on the page. Policy Writing's external PDF link is untouched.

**Deployed:** Pushed to `source` as `1dc37fd`; the Pages workflow succeeded. Confirmed against the live page at `shreyachaa.github.io` — no paper or CV link in the HTML, "Draft coming soon." renders, note and IGC link intact.

**Gotcha:** this repo has an `upstream` remote pointing at `gautamrao/gautamrao.github.io`, the site this one was forked from, and no `gh` default repo is set. Plain `gh run list` therefore reports *Gautam Rao's* deploy history, which looks like this site has not deployed since July. Use `gh run list -R shreyachaa/shreyachaa.github.io`, or run `gh repo set-default` once.

**Known cosmetic side effect:** the sidebar email line carries `p.contactinfo` (10px bottom margin) and was previously followed by the CV line with `p.lastcontactinfo` (20px). The sidebar now ends 10px tighter. Not worth a second override to fix.

**Next:**
1. Restore both links when the draft and CV are final — uncomment `cvlink`, re-add `pdflink` to the JMP entry, drop `status`, and put the abstract back (the removed text is in this file's git history at `449059d..`).
2. Carried over from 2026-08-10: add back a Personal/Other section (`content/cookie.jpg` is still in the repo); decide whether "Worker Preferences for Flexibility and the Persistence of Small Firms" returns to the CV under Work in Progress; optional CV polish (trim to 2 pages, confirm Aprajit Mahajan's rank, consider moving References below the research sections).
3. Carried over from 2026-08-11: the six-step custom-domain setup, if `shreyachandra.com` gets bought.

## 2026-09-30

**Activity:** Published the current academic CV and restored the CV links, which had been hidden since 10 August. Edited the LaTeX source: added a `* Scheduled.` legend to the foot of Conferences & Workshops (five entries carried an unexplained asterisk), fixed `CEGA R\^2` to `CEGA R$^2$` (`\^` is a circumflex accent, not a superscript), and moved Conferences above Teaching so the order is now Conferences > Teaching > Research & Professional Experience.

**Decisions:**
- **Dropped the date suffix from the filename.** The PDF is now `static/pdf/Shreya_Chandra_CV.pdf`, not `_Sep26`, so future updates overwrite in place and no link ever goes stale.
- **Left `Shreya_Chandra_CV_Aug26.pdf` in the repo.** It is no longer linked but is still reachable by direct URL, so deleting it could break a link someone already holds. Remove it deliberately, not as cleanup.
- **The live CV source is `Dropbox/SC_Applications/Jobs/materials/cv/Academic/Shreya_Chandra_CV.tex`.** The path recorded in the 2026-08-10 entry above, `Dropbox/SC_Applications/2_CV/latex/`, was archived to `2_CV/z_archives/latex/` on 18 September and is 10 lines behind — it lacks the Working Papers section, the Pay Contracts entry and the current conference list. That entry is stale; do not edit the archived copy.

**Note on what this publish ships.** The live PDF dated from 10 August, so activating the link also exposes seven weeks of accumulated CV changes: a new Working Papers section, the Pay Contracts entry (*Piloting in progress*), Organizational Economics commented out of Fields, the author name added to the JMP title line, and Research & Professional Experience relocated to near the end. Three pages, unchanged.

**Files changed:** `config.toml` (`cvlink` uncommented and repointed), `static/pdf/Shreya_Chandra_CV.pdf` (new). Outside the repo: `Jobs/materials/cv/Academic/Shreya_Chandra_CV.tex` (backup at `.tex.bak-20260930`).

**Next:** Decide whether to move the domain to shreyachandra.com.

## 2026-09-30 (later)

**Activity:** Registered `shreyachandra.com` at Cloudflare Registrar and pointed it at the site. Updated the CV header to the new domain and rebuilt it.

**Decisions:**
- **Custom domain rather than a repo or username rename.** A user site's URL is derived from the GitHub username, so `shreyachandra.github.io` would have required changing the username — and both `shreyachandra` and `shreya-chandra` are already taken on GitHub. A rename would also have put the conference submission's blob URL at risk (see 2026-08-10) and released `shreyachaa` for someone else to claim.
- **No repo changes were needed for the domain.** `config.toml` sets `relativeURLs = true` and the workflow passes `--baseURL "${{ steps.pages.outputs.base_url }}/"`, so the base URL follows whatever GitHub reports once the custom domain is set. No hardcoded `shreyachaa.github.io` exists outside `public/` and this changelog.
- **No `CNAME` file.** Publishing via a custom Actions workflow means GitHub ignores one; the domain is set in Settings → Pages instead.

**DNS (Cloudflare, all records DNS-only / grey cloud):** four A records on `@` to 185.199.108–111.153; four AAAA on `@` to 2606:50c0:8000–8003::153; CNAME `www` → `shreyachaa.github.io`. Proxying must stay off or GitHub cannot provision the TLS certificate.

**Files changed:** `static/pdf/Shreya_Chandra_CV.pdf` (rebuilt with the new domain in the header). Outside the repo: `Jobs/materials/cv/Academic/Shreya_Chandra_CV.tex`.

**Next:** Enable "Enforce HTTPS" in Settings → Pages — `http://shreyachandra.com` currently returns 200 without redirecting to https.

## 2026-09-30 (later still)

**Activity:** Removed `static/pdf/Shreya_Chandra_CV_Aug26.pdf` from the repo at the user's request. It was unlinked since the 30 Sep publish but still served a 200 at its direct URL; that URL now 404s. The file remains in git history and is recoverable from an earlier commit — removing it from the working tree does not erase it from a public repo's history. No copy existed outside the repo.

`static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` is untouched and must stay at that exact path (see 2026-08-10).

**Files changed:** deleted `static/pdf/Shreya_Chandra_CV_Aug26.pdf`.

## 2026-10-13

**Activity:** Replaced the JMP PDF with the Oct 13 draft (new title "Irregular Labor Supply and Coordination in Firms: Experimental Evidence from India"; 57 pages), built locally from the Overleaf Dropbox copy.

**Decisions:** Kept the exact path `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` so the existing GitHub blob link resolves to the new version. Push needed `-c http.postBuffer=524288000` (HTTP 400 otherwise).

**Files changed:** `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf`.

**Next:** `data/job_market_paper/list.yaml` still shows the old title ("…Coordination in the Workplace…") and "Draft coming soon"; update title/abstract and CV via `/update-paper` if wanted.
- Reverted the same night: user does not want the new paper on the site until ready to make it public. `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` is back to the Aug 10 version; the Oct 13 PDF remains in git history (commit d604da6).

## 2026-10-18

**Activity:** Re-published the Oct 13 JMP draft (title page dated October 14, 2026) at `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf`, restoring blob `a39ef09` from commit `d604da6`.

**Decisions:**
- Link-only release: the file is reachable at the conference GitHub blob URL and the `/pdf/` URL, but no page on the site links to it. Paper links stay hidden until the user makes the paper public.
- Abstract and CV not updated (no `/update-paper` run), since the paper is not being announced.

**Files changed:** `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf`

## 2026-10-19

**Activity:** Replaced the paper-link PDF with `Chandra_Shreya_JMP.pdf` from the FSPW Dropbox `paper/paper/` folder at the user's request (compiled 2026-10-13 23:40, title page dated October 13, 2026; 57 pages). Same path, so the conference blob URL and `/pdf/` URL keep working; still unlinked on the site.

**Files changed:** `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf`

## 2026-10-21

**Activity:** Replaced the paper-link PDF with the Oct 21 build of `Chandra_Shreya_JMP.pdf` (title page dated October 21, 2026; 61 pages). Same path; still unlinked on the site.

**Files changed:** `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf`

## 2026-10-23

**Activity:** Added local git hooks (`.git/hooks/post-commit`, `post-merge`, shared `sync-jmp`) that copy `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` to `Dropbox/SC_Applications/Jobs/materials/jmp/Chandra_Shreya_JMP.pdf` plus a dated copy in `z_archives/` whenever a commit or pull changes it. Seeded with the Oct 21 draft.

**Decisions:**
- Hooks live in `.git/hooks`, so they are local to this Mac and not versioned; a GitHub web-UI upload reaches Dropbox on the next local pull.
- Dated copy uses the commit date; a second change the same day adds `_<shorthash>`.

## 2026-10-26

**Activity:** Added a Committee line below "I am on the 2026-27 job market" in `content/sections/aboutme.md`: Jeremy Magruder, Aprajit Mahajan and Edward Miguel, each linked to their email from the CV.

## 2026-10-28

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Oct 28 build of `Chandra_Shreya_JMP.pdf` (71 pages). Still reachable only by direct link.
- Replaced again with the 18:06 build (71 pages).
- Updated `static/pdf/Shreya_Chandra_CV.pdf` from the LaTeX CV (Jobs/materials/cv/Academic): added "Politics and Public Sector Productivity" with Utkarsh Kumar under Work in Progress; fixed a closing quote.

## 2026-10-29

**Activity:** Removed Introductory Applied Econometrics (Spring 2021) from Teaching and from the CV; the user was a grader, not a section instructor.

**Files changed:** `data/teaching/classes.yaml`, `static/pdf/Shreya_Chandra_CV.pdf` (rebuilt from `Jobs/materials/cv/Academic/Shreya_Chandra_CV.tex`).
- Renamed the JMP to "Irregular Labor Supply and Coordination in Firms: Experimental Evidence from India" (`data/job_market_paper/list.yaml`) to match the paper.
- Updated `static/pdf/Shreya_Chandra_CV.pdf`: new JMP title, and the CV abstract now matches the paper's (92 firms).

## 2026-10-30

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Oct 30 23:45 build of `Chandra_Shreya_JMP.pdf`. Still reachable only by direct link.

## 2026-11-01

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Nov 1 20:43 build of `Chandra_Shreya_JMP.pdf` (73 pages). Still reachable only by direct link.
- Replaced it again with the Nov 1 22:22 build (73 pages).

## 2026-11-03

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Nov 3 21:02 build of `Chandra_Shreya_JMP.pdf` (75 pages). Still reachable only by direct link.
- Added the JMP abstract (collapsible) to the homepage; status now "Paper draft coming soon." Replaced `static/pdf/Shreya_Chandra_CV.pdf` with the Nov 1 CV, which carries the same abstract.
- Renamed the JMP link "IGC blog post" to "IGC policy brief".
- Moved the "Previously circulated as" note below the abstract. Teaching: removed Fall 2022 (Data and Decisions) and Fall 2020 (Development Economics); added Spring 2027 (Ethics and Responsibility in Business).
- Rebuilt the CV with the same teaching-term changes and replaced `static/pdf/Shreya_Chandra_CV.pdf`.

## 2026-11-05

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Nov 5 18:35 build of `Chandra_Shreya_JMP.pdf` (75 pages). Still reachable only by direct link.

## 2026-11-07

**Activity:** Made the JMP public on the homepage at the user's request: removed "Paper draft coming soon.", linked the title to `/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf`, and added a "Paper (PDF)" link above the IGC policy brief.
- Removed the "Paper (PDF)" link (user reported it did not work); the title still links to the PDF.

## 2026-11-09

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Nov 9 17:21 build of `Chandra_Shreya_JMP.pdf` (77 pages). Linked from the homepage title.

## 2026-11-11

**Activity:** Replaced `static/pdf/Chandra_Shreya_UCB_FSPW_Paper.pdf` with the Nov 11 18:44 build of `Chandra_Shreya_JMP.pdf` (80 pages).

## 2026-11-12

**Activity:** Added a "WB Blog" link (World Bank Development Impact post, "Stalling the production line") under the JMP, above the IGC policy brief.
- Removed the unused "Install Dart Sass" step from `.github/workflows/hugo.yml`: the site has no Sass, and snap-store timeouts (HTTP 408) were failing every deploy.
- Combined the JMP links into one line: "Coverage: WB Blog, IGC Policy Brief" (new `coverage` field in the publication partial).

## 2026-11-18

**Activity:** CV: moved "Can Flexible Microcredit Substitute For Informal Finance?" (with Rigol and Roth) from Working Papers to Work in Progress ("Draft in progress"), dropped its abstract and the now-empty Working Papers section; replaced `static/pdf/Shreya_Chandra_CV.pdf`.

## 2026-11-19

**Activity:** CV: added a Service & Refereeing section (referee, Journal of Development Economics; grant reviewer, SurveyCTO Primary Data Collection Grant); replaced `static/pdf/Shreya_Chandra_CV.pdf`.
- CV: 2026 conferences no longer marked scheduled (only STEG 2027 is); "*Scheduled" note moved onto the Conferences & Workshops heading line.

## 2026-12-01

**Activity:** Bio edit in `content/sections/aboutme.md`: "research assistant" → "Research Assistant".

**Decisions:** "digitization and microfinance" → "digital finance and microfinance" (avoids the digitization/digitalization ambiguity).

**Files changed:** `content/sections/aboutme.md`. Not committed or pushed.
