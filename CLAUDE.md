# CLAUDE.md — glofox-setup

## 🚫 Nie ma gałęzi testowych (decyzja Ariela, 2026-12-11)
Każda zmiana idzie od razu na gałąź główną (main/master) i od razu na produkcję. Nie twórz gałęzi `feat/*`, `staging`, „testowych” ani worktree na dłużej niż jedna sesja — skończoną pracę scal i wypchnij w tej samej sesji. W repo wtyczek push na gałąź główną to nie koniec: od razu `glofox-license-api/tools/release.sh <slug>`, żeby klienci dostali tę samą wersję, którą testuje Ariel.
Powód: wygląd „Klub” (Task Manager 1.36, Bulk 5.6) przez tygodnie leżał na `feat/klub-ui` — Ariel miał go u siebie, klienci nie, a poprawka limitu API trafiła tylko na gałąź główną.

