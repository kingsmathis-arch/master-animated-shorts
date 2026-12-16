# AI Brain Implementation Contract

Status: implementation plan grounded in the current repository
Target branch: `feature/gemini-groq-ai-brain`

## 1. Scope and preservation rules

This repository currently contains:
- `SKILL.md`: the production-writing and directing rules.
- `references/`: templates, acting/light/audit references, and a Remotion/Three.js example film.
- `references/source/package.json`: dependencies and commands for the example Remotion project.

It does **not** currently contain a standalone Studio application, a server/API layer, or Gemini/Groq provider adapters. The Remotion project under `references/source/` is a worked example, not a complete Studio app. Do not treat it as the application shell or replace it.

The AI brain must be added to the actual Studio runtime when that runtime is available. Until then, this contract defines the smallest safe integration boundary. Keep all existing story formats, production rules, visual references, Remotion assets, and render checks intact.

## 2. Provider responsibilities

Use two providers, with explicit roles:

### Gemini — writer and director
Gemini creates the first complete production package:
1. Topic classification: real mechanism or clearly framed imagined scenario.
2. Fact/source notes and an honesty note.
3. Three hooks and a justified selection.
4. Story type, beat sheet, timed narration script, and three title options.
5. Directed voiceover text.
6. Character cards and world/set direction.
7. Shot-by-shot directions: narration, visible proof, character action/expression, camera, transition, captions, and sound.
8. Structured production brief compatible with the existing templates.

Gemini must follow `SKILL.md` and the relevant references. It must not invent source URLs, claim research it did not perform, or silently convert invented drama into fact.

### Groq — independent critic
Groq reviews Gemini's package; it does not rewrite the production style or invent a new workflow. It returns:
- pass/fail for each quality category;
- exact scene/line/shot references for every issue;
- severity (blocker, major, minor);
- concrete correction instructions;
- a final recommendation: `revise` or `accept`.

Review categories:
- hook clarity and curiosity;
- story structure, pacing, promised payoff, and ending;
- factual honesty and unsupported claims;
- narration length versus the selected story type and target duration;
- visual specificity and whether every spoken claim has a visible picture;
- continuity of characters, props, sets, and geography;
- camera/action direction and animation opportunities;
- voice performance, captions, music, and sound-effect cues;
- completeness and internal consistency of the production brief.

Groq is a critic, not a second creative director. It must preserve the selected story type and the locked look unless it identifies a direct conflict with the source rules.

## 3. Bounded revision loop

1. Gemini produces a structured draft.
2. Groq critiques that exact draft.
3. Gemini receives the critique and revises only the affected material.
4. Groq checks the revised package.
5. Stop after at most two revision rounds. If blockers remain, return the package with blockers clearly listed rather than looping indefinitely.
6. Run deterministic schema and rule validation after the model review. A model saying “pass” never overrides a failed deterministic check.

Do not send secrets, full environment files, or unrelated user data to either provider.

## 4. Output contract

The brain must return one versioned JSON object. This is a contract, not a claim that a runtime parser already exists.

```json
{
  "schemaVersion": "1.0",
  "job": {
    "topic": "string",
    "storyType": "A | B | C | D | E",
    "targetDurationSeconds": 60,
    "format": { "width": 1080, "height": 1920, "fps": 30 }
  },
  "research": {
    "mode": "real_mechanism | imagined_scenario",
    "verifiedFacts": [],
    "sources": [],
    "inventedForDrama": [],
    "unverified": []
  },
  "hooks": [{ "text": "string", "selected": false, "reason": "string" }],
  "titles": ["string", "string", "string"],
  "script": {
    "beats": [],
    "lines": [{ "id": "line-001", "startSeconds": 0, "endSeconds": 3, "text": "string", "delivery": "string" }]
  },
  "characters": [],
  "world": { "locations": [], "palette": [], "continuityNotes": [] },
  "shots": [{
    "id": "shot-001",
    "startSeconds": 0,
    "endSeconds": 3,
    "lineIds": ["line-001"],
    "visibleProof": "string",
    "characterActions": [],
    "camera": "string",
    "transition": "string",
    "captionCues": [],
    "soundCues": []
  }],
  "productionBrief": {},
  "review": {
    "provider": "groq",
    "rounds": 1,
    "decision": "revise | accept",
    "findings": []
  }
}
```

The runtime must validate required fields, unique IDs, valid time ranges, shot/line references, supported story types, and duration consistency before handing the package to the existing production workflow. Extend the contract only when a real renderer requirement is identified.

## 5. Safety and reliability

- API keys belong only in server-side environment variables or the platform's secret store; never in `brand.json`, prompts, browser bundles, logs, or committed files.
- Provider calls must have timeouts, bounded retries, and clear user-facing failure states.
- Treat model output as untrusted data. Validate and normalize it before it reaches render code.
- Models may propose production directions but must not execute arbitrary shell commands, write arbitrary files, or change credentials.
- Preserve existing render outputs; each revision/render gets a new versioned output.
- Keep the user's existing voice provider and commercial-use confirmation rules. Gemini/Groq are the script/directing brain, not replacements for voice generation.
- No automatic social publishing or Telegram approvals. Telegram is delivery-only for posts and reports, per the owner's current instruction.

## 6. Acceptance checks for the future runtime implementation

The implementation is not complete until all of these are demonstrated in the real Studio app:
1. Gemini can produce a complete package from a topic using the current `SKILL.md` rules.
2. Groq can return structured, actionable critique tied to exact line/shot IDs.
3. Gemini can apply critique without losing story/visual continuity.
4. The revision loop stops within the configured maximum.
5. Invalid model JSON and missing required fields are rejected safely.
6. API keys are not exposed to the browser or committed to Git.
7. A valid package can enter the existing Remotion workflow without replacing its components or reference assets.
8. A rendered test short passes the existing audio, caption, frame, continuity, and visual-audit checks.

## 7. Immediate repository reality / next engineering dependency

Before writing provider adapter code, connect the actual standalone Studio application repository or add its application source to this repository. The current `references/source/` directory is a demonstration film, so implementing a Gemini/Groq API service inside it would couple the AI brain to sample-film code and would be the wrong foundation.

This contract deliberately avoids inventing app paths, API routes, framework choices, or test commands that are not present in the repository.
