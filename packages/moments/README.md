# @clipy/moments

`@clipy/moments` is a package that identifies important moments in a screen recording that are worth capturing as screenshots.

It uses interaction-based rules to find useful moments and can optionally use an AI model to identify additional moments from spoken cues in a transcript.

## How it works

The planner supports two approaches:

### 1. Rules-based planning

Rules run locally and do not require an AI model or API key. They identify moments such as:

- Hold-to-highlight gestures.
- Pen drawings and annotations.
- Clusters of clicks.
- Pointer rests.

These rules use interaction data from the recording's interaction sidecar.

### 2. Model-assisted planning

When a model provider is configured, the planner can also examine the transcript to identify spoken cues such as "this button" or "it breaks here".

The model adds context from what the user says to the moments already identified through interaction-based rules.

If no provider is configured, the planner continues using rules alone.

## Using `planMoments`

The main entry point is `planMoments(input, options)`.

It accepts a `LocalMomentInput` and optional planning settings, and returns a `PlanResult` containing the generated plan and information about which planner was used.

```ts
import {
  planMoments,
  PROVIDER_BASE_URLS,
  DEFAULT_OPENROUTER_MODEL,
  type LocalMomentInput,
} from "@clipy/moments";

const input: LocalMomentInput = /* your recording data */;

// Rules-only planning
const result = await planMoments(input);

console.log(result.plan);
console.log(result.planner);
```

### Options

`planMoments` accepts the following options:

| Option | Description |
|---|---|
| `provider` | Optional model provider configuration. If omitted or set to `null`, rules-only planning is used. |
| `signal` | Optional `AbortSignal` to cancel planning. |
| `onModelFailure` | Controls what happens if the model provider fails after retries. |

### Configuring a model provider

A provider can be configured with a base URL, model name, optional API key and optional extra headers.

```ts
const result = await planMoments(input, {
  provider: {
    baseUrl: PROVIDER_BASE_URLS.openrouter,
    apiKey: process.env.OPENROUTER_API_KEY,
    model: DEFAULT_OPENROUTER_MODEL,
  },
  onModelFailure: "rules",
});

console.log(result.plan);
console.log(result.planner);
```

### Handling model failures

The `onModelFailure` option supports two values:

- `"throw"`: The default behavior. If the model provider fails after retries, the error is thrown.
- `"rules"`: The planner runs again without a model provider and returns a rules-only result.

When the rules fallback is used, `modelFallback` in the result contains the failure kind.

The result also includes a `planner` field:

- `"rules"` when only rules produced the plan.
- `"rules+model"` when a model answer was actually used.

A configured provider does not automatically mean the model was used. For example, an empty transcript does not trigger a model request.

## `boundInteractions`

`boundInteractions(events, limit)` limits the number of interaction events passed to the planner.

The default limit is `MAX_PLANNER_INTERACTIONS`, which is 8,000 events.

When the event count exceeds the limit, the function prioritizes button, key and annotation events. It then keeps scroll events and pointer movements within the remaining budget.

Button and key events are kept as complete down/up pairs where possible. Important gesture and annotation events are preserved before less important movement events are reduced.

If the number of events is already within the limit, the original array is returned unchanged.

```ts
import {
  boundInteractions,
  MAX_PLANNER_INTERACTIONS,
} from "@clipy/moments";

const boundedEvents = boundInteractions(
  interactions,
  MAX_PLANNER_INTERACTIONS,
);
```

## Model provider presets

`PROVIDER_BASE_URLS` provides ready-made base URLs for supported OpenAI-compatible endpoints.

| Provider | Base URL |
|---|---|
| OpenRouter | `https://openrouter.ai/api/v1` |
| OpenAI | `https://api.openai.com/v1` |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` |
| Groq | `https://api.groq.com/openai/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

You can also configure a custom OpenAI-compatible endpoint by supplying its base URL and model name.

The default OpenRouter model is available through `DEFAULT_OPENROUTER_MODEL`.

## Data and privacy

Moment selection can run without an API key.

| Configuration | What leaves your machine |
|---|---|
| No model provider and on-device transcription | Nothing |
| Ollama or LM Studio | Nothing; the model runs locally |
| Remote model provider or custom URL | Transcript text, click labels and a bounded sample of pointer and key events are sent to the configured provider. Video and screenshots are not sent. |

The remote provider processes the data under its own terms. Review the provider's privacy policy before configuring it.

## Generated source files

The files under `src/generated/` are synced from another source through the repository's generation workflow.

Do not edit these generated files directly. Changes should be made in their source of truth and then synchronized into the generated files.

## Exported API

The package exports:

- `planMoments`
- `boundInteractions`
- `MAX_PLANNER_INTERACTIONS`
- `PROVIDER_BASE_URLS`
- `DEFAULT_OPENROUTER_MODEL`
- `LLMError`
- `MODEL_ERROR`
- `ModelProvider`
- `PlanOptions`
- `PlanResult`
- `PlannerUsed`
- `localMomentInput`
- `describePlannerError`
- `isTransientPlannerError`
- `LocalMoment`
- `LocalMomentInput`
- `LocalMomentPlan`
- `LocalMomentSource`

For implementation details, refer to `src/index.ts` and `src/llm.ts`.
