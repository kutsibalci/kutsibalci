<div align="center">
  <img src="./assets/hero.svg" alt="Hüseyin Kutsi Balcı — Full Stack Developer, Backend Development Student at Anadolu University, Eskişehir" width="100%" />
</div>

<br>

**I'm a full stack developer studying backend development. I build with Claude Code: it writes the code; I own the requirements, the tests and the release. Every number on this page comes from a test run or a public record.**

- **Top 10 of 1,348 teams** at the GSMA MENA Ignite Hackathon 2026 with
  [HeatShield](https://github.com/kutsibalci/heatshield), which I built as a one-person team, with Claude Code, on six Nokia Network as Code
  APIs and presented live to the jury. [Live demo](https://heatshield-demo.onrender.com/demo) ·
  [3-minute video](https://youtu.be/z1N6U4yv6xA)
- **19 merged contributions upstream** (7 code, 12 docs) into **NASA** F´, CERN **ROOT**, **LLVM**, **Apache Kafka**, **NVIDIA**
  CUTLASS, the **.NET runtime**, **systemd**, **Apache Airflow**, the **Rust** compiler's GCC backend and the
  **VS Code** docs, in code I had never worked on before. [Details below](#open-source).
- **Internship at Anadolu University's computer center (BAUM), summer 2026.** I built seven Redmine 7
  plugins that turn it into a Jira-style tracker, and the bundle now has thirteen.
- **Testing and security on a paid team job, August 2026.** [EKT Akademi](https://ektakademi.com) is a live training
  platform and the first paid job two friends and I took on. They wrote the code; I audited the code, the site and
  the server with Claude Code against OWASP WSTG, confirmed the findings on the live site and gave the team my
  recommendations for fixing them.
- **An accounting and logistics program used** at my family's trucking business, and an
  **exam-prep app in closed testing on Google Play**: 12 testers, 16 releases, 1,500+ sourced questions.
- **Measured, not claimed.** Twenty simultaneous requests for one seat sell it exactly once. A second
  instance cut the watch-party engine's p95 from 258 ms to 14 ms.

**I am looking for an internship, a part-time role now, or a junior developer position after I graduate in June 2027.** Based in Eskişehir.

<br>

## Open source

I go looking for one class of defect at a time, in code I have never worked on before. Almost
everything a sweep returns is a false positive and gets thrown away; what survives, I prove
before I open anything, and then defend it to maintainers who have no idea who I am.

### Behaviour and design

| Merged | What it was |
|---|---|
| [fprime-gds#333](https://github.com/nasa/fprime-gds/pull/333) | NASA's F´ ground system. A bare `except:` around opening the sequence file caught `KeyboardInterrupt` along with the file error and threw the real cause away, so a bad output path reached the user as one unhelpful line. Narrowed to `OSError`, chained the cause. It sat a week with no CI at all; I worked out that was the first-contributor approval gate, said so, and it merged the next day. |
| [root#23065](https://github.com/root-project/root/pull/23065) | CERN's ROOT. RDataFrame's progress bar divided the event count by an elapsed time that had already been truncated to whole seconds, so any loop finishing in under a second divided by zero and printed `inf evt/s`, and longer ones over-reported. Measured on three runs: 0.447 s printed `inf` against a true 894 evt/s, 2.408 s over-reported by 20%, 5.607 s by 12%. The fix divides by a full-precision duration and keeps the truncated value for the elapsed-time text, so that line stays byte-for-byte identical. I showed the test failing on master before it passed with the patch. |
| [root#23019](https://github.com/root-project/root/pull/23019) | Four CMake variables in the tutorials build that nothing reads. I derived the names CMake actually looks up from the files on disk and diffed the two sets. The subtlest one I proved by rebuilding the derivation in a throwaway CMake project and reading the property back — the reasoning on its own was not proof. Merged with its CI still red, because I showed the failures came from a four-day-old build tree the runner had restored. |
| [eclipse-score/logging#253](https://github.com/eclipse-score/logging/pull/253) | Eclipse S-CORE, the BMW/Bosch/Mercedes automotive platform. A safety-qualification record named the symbol its test verifies — except two components of that name were a directory and the test file's own basename, neither of which is a namespace anywhere in the repository. Under ISO 26262 that record is the audit trail tying a test to the requirement it discharges, so a name resolving nowhere is a broken trace, not a typo. |
| [kafka#23098](https://github.com/apache/kafka/pull/23098) | Apache Kafka. `TokenInformation.equals` compares six fields; `hashCode` hashed those six **plus** `expiryTimestamp`. Two tokens that compare equal therefore hashed differently, which breaks the `Object.hashCode` contract and silently corrupts any `HashMap` keyed on them — and `expiryTimestamp` is the one field with a setter, so it is precisely the field a hash key must not contain. Removing it from `hashCode` preserves what `equals` already means; adding it to `equals` would have changed behaviour for existing callers. Merged with 89 lines of new tests. |
| [baselibs#517](https://github.com/eclipse-score/baselibs/pull/517) | The BMW/Bosch/Mercedes automotive platform. A maintainer proposed replacing a placement-new with `value_.emplace(...)`; by compiling each case I showed that this would silently narrow the API, because `score::Result<T>::emplace()` is constrained on `std::is_nothrow_constructible` while constructing the `Result` places no such requirement on `T`. 292 lines of characterization tests now pin both edges of the accepted set. They pass on unmodified `main` — I ran them against the baseline as well, so they describe existing behaviour rather than my own patch — and I mutated the guard to confirm every assertion actually discriminates. |
| [baselibs#444](https://github.com/eclipse-score/baselibs/pull/444) | The same platform, the change those tests were written to guard. Six places overwrote a live `score::Result` with placement `new`, which ends the old object's lifetime without ever running its destructor. Having the tests, I then measured whether anything actually leaks — and **reported on the PR that it does not**: the object each placement-new overwrites always holds the error alternative, and `score::result::Error` is trivially destructible. So this is lifetime correctness, not a bug fix. I said so, offered to close it, and the maintainer accepted it on those terms. |
| [baselibs#720](https://github.com/eclipse-score/baselibs/pull/720) | The same platform. A sanitizer job on my own pull request timed out in a clock test my change could not reach. Rather than call it flaky, I found the race: the waiting thread took its deadline only once it was running, while the main thread waited 50 ms and then advanced the test clock, so a thread that started late waited for a time that never came. I reproduced the hang on unmodified `main` by delaying the thread's start by 100 ms, and showed it gone with the fix, which takes the deadline before the thread starts. |

<details>
<summary><b>Defect sweeps</b>: eleven more merges from scanning whole repositories for one class of bug</summary>
<br>

Each of these started as a scanner run over a whole repository, and the number that matters is how
much came back wrong. A link that looks broken usually is not: a redirect, a case-insensitive
filesystem, an anchor the renderer generates, a path that only resolves in the built docs. Sorting
those out is the work — the patch is what is left when it is done.

| Merged | What it was |
|---|---|
| [cutlass#3436](https://github.com/NVIDIA/cutlass/pull/3436) | **16 links across 6 files.** NVIDIA's CUTLASS moved its documentation into `media/docs/cpp/` and renamed three example directories; every link still pointing at the old paths was left behind. |
| [llvm#213994](https://github.com/llvm/llvm-project/pull/213994) | **Two stale paths in the LLVM documentation.** `creduce-clang-crash.py` was renamed in 59cee030f, and the CVDebugRecord header moved to `llvm/include/llvm/Object/` in 211c67cdb; both documents still pointed at the old locations. Git records each of those commits as a rename of exactly that file, so neither replacement path was a guess. The branch also had to be rebuilt mid-review when `llvm/docs/PDB/` was converted from reStructuredText to Markdown underneath it. |
| [airflow#71179](https://github.com/apache/airflow/pull/71179) | **372 candidates in, 20 real.** Links that 404 for every reader but open fine for every author: the directory is a git symlink blob, and GitHub will not traverse one. |
| [vscode-docs#10119](https://github.com/microsoft/vscode-docs/pull/10119) · [#10120](https://github.com/microsoft/vscode-docs/pull/10120) | **771 setting IDs behind 1,760 macros, 3 wrong** — the casing does not match what VS Code registers, so they resolve to settings that do not exist. Then two links that 404 on code.visualstudio.com: an absolute path that only resolves on learn.microsoft.com, and one written `debugging.md/#launch-configurations`, carrying both a stray slash and the wrong filename. |
| [dotnet/runtime#131865](https://github.com/dotnet/runtime/pull/131865) | **39 candidates in, 8 real.** Documentation links whose targets exist but whose relative paths resolve nowhere. |
| [systemd#43300](https://github.com/systemd/systemd/pull/43300) | **7 man page cross-references** pointing at the wrong section. CI went red; I pulled the 5.4 MB log, showed the failure was an unrelated ppc64le timeout, and it merged with the job still red. |
| [root#23002](https://github.com/root-project/root/pull/23002) · [root#23004](https://github.com/root-project/root/pull/23004) | A TMVA header unreachable since 2015, and two aggregate LinkDef headers that lost their only caller when the build went back to two dictionaries per package. Each traced to the commit that orphaned it. |
| [rustc_codegen_gcc#945](https://github.com/rust-lang/rustc_codegen_gcc/pull/945) · [communication#853](https://github.com/eclipse-score/communication/pull/853) | Two links in the Rust compiler's GCC backend — the useful part was working out that it is a subtree, so a fix landed upstream would be overwritten on the next sync. Four more in the BMW/Bosch/Mercedes design docs, one of them written `hhttp://`, so a diagram had never rendered. |

One more worth mentioning: [root#23036](https://github.com/root-project/root/issues/23036) was a
report, not a patch. Three settings shipped in `system.rootrc` that nothing in ROOT reads. Whether
to delete them or wire them up was a maintainer's call, so I filed both options. The engineer who
wrote that subsystem replied *"Yes, some parameters were not cleaned up"*, opened the fix half an
hour later, and it merged. No commit under my name, which for that kind of finding is the honest
outcome.

</details>

<br>

## Projects

<table>
  <tr>
    <td width="50%"><a href="https://github.com/kutsibalci/heatshield"><img src="./assets/card-heatshield.svg" alt="HeatShield" width="100%" /></a></td>
    <td width="50%"><img src="./assets/card-onyuz.svg" alt="Ön Muhasebe ve Lojistik Takibi" width="100%" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/card-evrota.svg" alt="EV Rota" width="100%" /></td>
    <td width="50%"><img src="./assets/card-sinav.svg" alt="SRC Exam Prep" width="100%" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/card-redmine.svg" alt="Redmine 7 Plugins" width="100%" /></td>
    <td width="50%"><a href="https://github.com/kutsibalci/arrivalguard"><img src="./assets/card-arrivalguard.svg" alt="ArrivalGuard" width="100%" /></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/kutsibalci/concurrent-ticketing"><img src="./assets/card-ticketing.svg" alt="Concurrent Ticketing" width="100%" /></a></td>
    <td width="50%"><a href="https://github.com/kutsibalci/watch-party-sync-engine"><img src="./assets/card-watchparty.svg" alt="Watch Party Sync Engine" width="100%" /></a></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/card-ownscreen.svg" alt="Ownscreen" width="100%" /></td>
    <td width="50%"><img src="./assets/card-lifegate.svg" alt="Life Gate" width="100%" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/card-analysis.svg" alt="File Analysis Service" width="100%" /></td>
    <td width="50%"><img src="./assets/card-kurye.svg" alt="Kurye Rota" width="100%" /></td>
  </tr>
</table>

<sub>Cards marked <b>PRIVATE</b> are closed-source work. Happy to walk through any of them in an interview.</sub>

### Also built

| | |
|---|---|
| Şebeke Hafızası <sub>PRIVATE</sub> | In development. Will turn water outage notices into a failure-risk report for every neighbourhood. A local language model reads the notices at 95% accuracy on 45 unseen ones; in a backtest the riskiest 10% of neighbourhoods held 26% of the next quarter's failures. Started at Water AI Hackathon 2026, where I led a team of three. Python, Ollama, pandas. |
| Mutfak Asistanı <sub>PRIVATE</sub> | Will catch hygiene and recipe mistakes in a kitchen through a camera and warn out loud. The voice recipe guide works; I am collecting data for the image recognition. Python, OpenCV, MediaPipe, Ollama. |
| Charging cable carrier | TÜBİTAK 2209-A research proposal, November 2026, result pending. A modular carrier that lets wheelchair users move and plug in heavy fast-charging cables. I am the principal investigator and simulated the forces in Python. |
| Haydi Zeytine <sub>PRIVATE</sub> | Mobile management game about the Aegean olive harvest. Prototype. Godot 4, GDScript. |
| [Course Registration System](https://github.com/kutsibalci/Course-Registration-System) | ASP.NET Core MVC app for course applications. Writing tests for it found five real defects, among them an admin area with no `[Authorize]` and plaintext passwords. |
| Sefer Defteri <sub>PRIVATE</sub> | The driver's side of the accounting program. An early Expo skeleton with on-device SQLite; not in use yet. |
| Minik Masal <sub>PRIVATE</sub> | Audio story player for small children, with a parent gate. Written twice: Flutter and Expo. |
| Business Directory API <sub>PRIVATE</sub> | FastAPI service collecting business listings by province. Paginated endpoints, Alembic migrations, spreadsheet export. |
| Pansuman Simulator <sub>PRIVATE</sub> | Unity training simulator for wound dressing. In progress. |

<br>

## Stack

<div align="center">
  <img src="./assets/stack.svg" alt="Stack: languages, backend, data and messaging, web and mobile, infrastructure" width="100%" />
</div>

<br>

---

<div align="center">

**[Portfolio](https://kutsibalci.github.io)** · **[balcihkutsi@gmail.com](mailto:balcihkutsi@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/h%C3%BCseyinkutsibalci/)**

<sub>Eskişehir, Türkiye · open to on-site, hybrid and remote</sub>

</div>
