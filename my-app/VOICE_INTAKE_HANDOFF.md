# Voice intake (public /intake page) - handoff for a new Claude session

File: `my-app/src/pages/VoiceIntake.tsx` (branch `feature/voice-intake-qa-polish`). Local stack setup: backend repo branch `local-stack-bootstrap`, folder `aws-local-bootstrap/NEW-MACHINE-SETUP.md`.

## Standing rules from the user
- Local-only changes: do NOT modify dev/qa/prod behaviour or backend `ue-auth/http/cors.mjs`. The user pushes to dev/qa/main themselves; only push new feature branches when asked.
- Want robust root-cause fixes, not workarounds. Verify with logs/tests before claiming a fix. They were frustrated when "improvements" degraded working behaviour - change one thing at a time.
- Working version they approved: Q&A answers are spoken correctly. Latest (untested live) additions: 10s idle nudge, no "answer finished" decision while candidate is speaking.

## Design
- OpenAI Realtime API over WebRTC (`gpt-realtime-mini`, voice marin). Ephemeral key from `/public/ai/intake/realtime-session`. Client sends `session.update` on data-channel open: server VAD with `create_response:false, interrupt_response:false` (GA schema `session.audio.input.turn_detection`).
- Phases (`phaseRef`): intro -> commitment_narration -> commitment_qa -> interview -> company_qa -> closing. Each has its own tools: `answer_commitment_question`/`conclude_commitment_qa`, `answer_candidate_question`/`conclude_qa`, interview `advance_interview`/`flag_off_topic`/`ask_follow_up_question`.
- Half-duplex: mic track is replaced with null while the AI speaks (`micBlockedForAiRef`, `applyMicEnabledState`). `postScriptedActionRef` chains actions on `response.done`.
- Q&A flow: silent decision turn (tool call) -> spoken answer turn generated from grounding (tool `answer` is only a short draft) -> follow-up prompt. Round caps count ANSWERED questions only (`MAX_QA_ROUNDS` 8, `MAX_COMMITMENT_QA_ROUNDS` 6). `looksLikeQuestion` guard overrides a wrong "conclude".
- End-of-answer debounce: COMPLETE 3000ms / INCOMPLETE 5000ms / QA 1500ms; `candidateIsSpeaking()` blocks evaluation mid-speech.
- Idle nudge: `QA_IDLE_NUDGE_MS=10000`, `MAX_QA_NUDGES=2`; after 2 unanswered nudges the Q&A ends.
- Debug logs prefixed `[intake]` in the browser console (tool call, AI said, response.done, audio check).

## Known gaps
- The arcade page (`arcade/.../RealtimeIntakePage.tsx`) does not have these Q&A fixes yet.
- Not live-tested after the idle-nudge / speaking-guard change. If it still cuts the user off, tune the pause constants.
- Occasional improvised line ("Great! That's the key difference...") seen once.
