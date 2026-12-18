# KIMI KRINIK — Current Status

> This file is read by the AI agent before every task. Update it on every significant change of state.
> It is the PRIMARY handoff between sessions: a new agent session starts with empty context and must be
> able to get productive from this file alone. Write accordingly — concrete, with file paths and commands.
> 🧠 Prime thinking principle — `PHILOSOPHY.md` (SIMPLICITY: KISS + Occam). Read your working framework
> in `AGENT_GUIDE.md`.
>
> ⚠️ **STATUS is a SUMMARY of NOW, not a chronicle.** A status file that only ever grows turns into
> the project's history book, and the agent that came for a quick "where are we" drowns in it
> (field: a 2 300-line STATUS — "an abyss, not a summary"). The rules that keep it a summary:
>
> - **Every line passes two tests:** *"if I remove this line, will the next agent make a mistake?"*
>   and *"does a newcomer still read the whole file in one sitting?"* Soft target: **~200 lines**
>   (one-two screens of substance) — the guard is a warning, not a wall, but crossing it means a
>   trim is overdue.
> - **Closed work is MOVED OUT, not accumulated:** when a phase/session's entry is no longer "now",
>   move it VERBATIM into `PROJECT_HISTORY.md` (the chronicle — that is what it is for).
>   `/end-chat-soft` carries a "bonsai trim" step for exactly this (`/pause` stays ceremony-free by design).
> - **Leave the file the way you'd want to find it:** fresh summary of what works, what's in
>   progress, what's next, the pitfalls, and WHERE TO LOOK for the details (plans, bugs, history) —
>   pointers, not retellings.

---

2026-11-26 release-preparation history moved verbatim to `PROJECT_HISTORY.md`.

2026-11-27 release remediation through GitHub 1.0.0 history moved verbatim to `PROJECT_HISTORY.md`; the current handover remains below.

## ❓ Awaiting human review

- GitHub `v1.0.0` and Visual Studio Marketplace `mikalai-kryvusha.kimi-code-kaif` 1.0.0 are publicly available with build 62. All seven GitHub SHA-256 values match local files; Marketplace returns VSIX SHA-256 `5cf8731783d417d60b4ed611cc29f4d85582d4fd7e3180ba5e25b0711a51ccd8`. The public item page returned HTTP 200 at 17:54 +03:00 and a clean-profile VS Code installed version 1.0.0 by extension ID with the approved icon. At 18:08 +03:00 the owner's own VS Code screenshot confirmed the `kimi krinik` Marketplace search shows KIMI KRINIK with the pink robot and an installed-extension gear. Known issues remain open and visible as future work.
- `GOAL.md` owner confirmation, B9 changelog mechanism and B10 shared `kimi.*` namespace remain open organizational questions, not reasons to start new work during closure.
- Marketplace recon, OIDC implementation and publication are complete in `researches/58_vscode_marketplace_publication.md`. The owner configured publisher `mikalai-kryvusha` and GitHub Trusted Publishing. Build 61 was rejected because its black K icon was too similar to an existing icon; the owner explicitly approved the existing pink robot, and build 62 passed the second upload and public installation. The packaged short description and README still need future-version value/priority polishing; no complete public-text polish is claimed for 1.0.0.

## Where to continue next session

- 2026-12-18 · CI handover · b01352d0b removed daily schedules from .github/workflows/desktop-e2e.yml and .github/workflows/layered-qa.yml. Manual and PR triggers remain, Desktop E2E also runs on main pushes. Repository Ignore was cleared. Check pending push results with gh run list --branch main before investigating further. No change to product issues.
- KNOWLEDGE: GitHub reported macOS ARM64 capacity limits for Layered QA #21 and Desktop E2E #26. Check job annotations for runner allocation failures before debugging tests (STATUS.md). On Windows run extension Vitest with NODE_ENV=test. Inherited production mode disables React.act (143 failures). Test mode passed 685 with 1 skipped.

1. Idea 04 is DONE as `ideas/04_DONE_pointer_cursor_for_chat_controls.md`; issue #35 is closed with its verified commit.
2. GitHub `v1.0.0` and Marketplace 1.0.0 are published and verified with build 62 and the owner-approved pink robot. Future-version work: polish the packaged short description and Marketplace README around major user capabilities, then publish a new version rather than replacing 1.0.0. Keep the major-capability EN/RU/ZH GitHub release notes and `HOUSE_RULES.md` R10 as the public-documentation baseline.
3. Accumulated-main acceptance and open issues continue as future-version work; the 123 legacy remote tags remain untouched.

## Open bugs

Public backlog: all 30 open product bugs and 2 open ideas are linked to KIMI KRINIK GitHub issues #1–32 and #35; the two Act context/queue findings are #33–34. Idea 04 is DONE and issue #35 is closed with its verified commit. Issue creation and post-fix comments follow `HOUSE_RULES.md` R9; framework-only defects stay in the KAIF tracker.

- 🔧 `bugs/37_sticky_shows_visible_message.md` — visible prompts no longer enter the sticky; direct user-bubble-bottom selection verified on isolated build 40; main-profile acceptance pending.
- 🔧 `bugs/38_sticky_container_bottom_padding.md`, `bugs/39_sticky_collapsed_second_line_fade.md` — 8px bottom padding and a softer second-line fade verified on isolated build 40; main-profile acceptance pending.
- 🔧 `bugs/40_control_panel_on_off_case_and_tint.md` — uppercase «ВКЛ»/«ВЫКЛ» with green/red tint verified on isolated build 40 in EN/RU/ZH; main-profile acceptance pending.
- 🔧 `bugs/41_sticky_appearance_and_switch_animation.md`, `bugs/42_subagent_button_label.md`, `bugs/43_sticky_chevron_centering.md` — smooth sticky animations, «Субагенты» label and centered chevron verified on isolated build 42; main-profile acceptance pending.
- 🔧 `bugs/36_assistant_text_action_scope.md` — per-text Copy/Fork placement, adjacent-only copying and custom message tooltips verified on isolated build 36; accumulated main-profile acceptance pending.
- 🔧 `bugs/35_attachment_composer_chat_race.md` — deferred-acknowledgement cleanup fixed; isolated build 37 passed before/after frame traces, failure restoration, completion and replay; accumulated main-profile acceptance pending.
- 🔧 `bugs/30_sticky_prompt_visible_at_chat_start.md`, `bugs/32_steer_working_indicator_jumps.md` — isolated build-25 acceptance passed; `bugs/31_expanded_sticky_scroll_oscillation.md` includes the revised scroll contract and one-line no-fade/no-collapse boundary, verified on isolated build 38; main-profile acceptance pending.
- 🔧 `bugs/11_steer_delivery_and_immediate_display.md` — immediate bubbles, distinct response ownership and exactly-once boundary delivery pass on isolated build 57; accumulated main-profile acceptance pending.
- 🔧 `bugs/19_tool_cards_hide_working_state.md`, `bugs/18_reentrant_prompt_internal_error.md`, `bugs/16_steer_avatar_precedes_user_bubble.md` — isolated paths pass; original main-profile paths pending.
- 🔧 `bugs/25_first_prompt_assistant_message_flicker.md` — build 56 reproduced response B being permanently replaced by response C; build 57 preserves both responses through idle and replay with red-before regressions. Accumulated-main acceptance remains future-version follow-up work under the owner's Known issues decision. `bugs/15_hook_results_visible_in_chat.md` — isolated build-22 fixes passed, accumulated acceptance pending.
- 🔧 `bugs/47_steer_late_ack_keeps_working.md` / issue #36 — late non-steered acknowledgement resurrected a terminal turn and suppressed idle; red-before regression and build-57 idle/replay acceptance pass, accumulated main pending.
- 🔧 `bugs/44_steer_turn_complete_attention.md` / KIMI KRINIK issue #1 — isolated build-49 immediate and accepted-queued acceptance passes with 52/52 runtime and 664/1 full tests, typecheck, lint and VSIX audit green. Accumulated main-profile and audible-output acceptance remain open; not DONE.
- 🔧 `bugs/45_steer_transient_error_flash.md` / KIMI KRINIK issue #31 — isolated build-50 immediate/queued paths show no red error; the preflight/fallback race is fixed with real BridgeHandler regressions, full 666/1, typecheck and lint green. Genuine failures remain visible. Accumulated main-profile acceptance pending.
- 🔬 `bugs/46_attention_audio_start_clipped.md` / KIMI KRINIK issue #32 — packaged EN/RU/ZH previews start at `currentTime=0`; EN first/warmed and RU complete, no readiness defect reproduced. Source/installed hashes match; no code/audio change. Original audible accumulated-profile symptom remains open.
- 🔧 `bugs/27_effort_persistence_and_localization.md`, `bugs/26_sound_off_disables_dropdown.md`, `bugs/22_first_send_stuck_in_steering_queue.md`, `bugs/24_glass_preview_silent.md`, `bugs/20_queue_steer_duplicate_submission.md` — isolated fixes pass; accumulated main-profile acceptance pending.
- 🔧 `bugs/12_steer_composer_restores_previous_text.md`, `bugs/13_steer_attachments_and_thumbnails.md`, `bugs/14_steer_queue_not_added.md` — isolated paths pass; accumulated main-profile acceptance pending.
- 🔧 `bugs/04_frozen_prompt_windows_path.md` — Windows 123/123; Linux CI row unrun because WSL/Docker are unavailable.
- 🔧 `bugs/KAIF/04` / upstream #204 and `bugs/KAIF/05` / upstream #206 — framework-local issues remain open until origin updates absorb them.
- 🔧 `bugs/KAIF/06` / upstream #207 — completed closures now suppress automatic canon refresh locally and in the KAIF source; 20/20 hook checks, real-wire replay, build and full affected `s14` pass. Full origin core is 25/28 and hooks-mutants 33/34 with unrelated baseline `W9`/`s01`/`s22` failures; adversarial judge is pending.
- 🔧 `bugs/KAIF/07` / upstream #208 — review and voice-soft bypassed `contour.voiceFileTool`; the local fix routes the complete signal through Silero + Glass without generic beeps, with 16/16 voice and 193/193 contour checks plus no-sound dry-run evidence. Origin absorption remains open.
- 🔴 `bugs/152` (KAIF origin) — «Starting Kimi Code…» not reproduced; 🟠 `bugs/151` — follow-up steer race, live acceptance left.

KNOWLEDGE: the complete independent release review, all skeptic verdicts, coverage and execution order are in `reports/KAIF_AUDIT/2026-11-26_kimi_krinik_1_0_0_SUMMARY.md` and its family cards; the self-host reload incident and safe route are in `HOUSE_RULES.md` R7 / EXP-0026; the fresh message-disappearance recurrence is in `bugs/25`; Marketplace feasibility and the owner's publication decision are in `researches/58` and `interviews/interview_001`; turn-scoped identity is in `bugs/25` / EXP-0022; assistant action ownership is in `bugs/36`; media/composer timing is in `bugs/35`; the revised sticky contract is in `plans/03` and `bugs/31`; per-skill decisions are in `interviews/interview_002_engine_skills.md` and `HOUSE_RULES.md` R6; nested-webview clipboard testing is in EXP-0023; completed-closure refresh suppression is in `bugs/KAIF/06` / origin `bugs/160`; steering completion-attention expectations are in `bugs/44` / issue #1; the one-active-subagent cap is `HOUSE_RULES.md` R8; dual local+GitHub registration is R9; completion lifecycle is `bugs/44` / EXP-0029; preflight red-flash identity is `bugs/45`; first/warmed audio measurement is `bugs/46`; blocked context retry and accepted queue state are `plans/06_DONE` / `testcases/reports/2026-11-27_phase2_act_findings.md`; Phase 3 frame/steering acceptance is `plans/07`; real isolated process restart and stale-CDP lesson are `HOUSE_RULES.md` tools / EXP-0024; closure and test-environment lessons are EXP-0027/EXP-0028.

Pre-existing untracked paths are `.kaif/kimi-refresh.json`, `Claude_Help_for_Kimi.md`, `KIMI CODE LOGO/GPT ROBOT REFERENCES/` and `interviews/decisions/`; do not sweep them into a commit.
