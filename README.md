# AIChallenge-2
Here’s a more “GitHub-ready” version with a simple **Table of Contents**, but your actual challenge content is kept exactly the same (wording + structure). I only added the ToC and some separators.

You can paste this directly into `README.md`:

````markdown
# Langflow AI Engineer Basic Challenge 2 — Image Generation Node

Design and implement a new **Image Generation** node in Langflow that lets users pick between multiple image models. The exercise assesses your ability to set up Langflow locally, extend the component system (backend and UI), and ship production-ready code. All models are consumed via hosted APIs—no self-hosted inference required.

---

## Table of Contents

- [What You Will Build](#what-you-will-build)
- [Environment Setup (Quick Start)](#environment-setup-quick-start)
- [Feature Requirements](#feature-requirements)
  - [Backend Component](#backend-component)
  - [Frontend / UX](#frontend--ux)
  - [Tests](#tests)
  - [Docs & Deliverables](#docs--deliverables)
- [Provider Registry Guidance](#provider-registry-guidance-you-can-adjust-but-keep-it-simple)
- [Common Pitfalls to Avoid](#common-pitfalls-to-avoid)
- [Submission Checklist](#submission-checklist)
- [Evaluation Rubric](#evaluation-rubric)
- [Tips](#tips)

---

## What You Will Build

- A new Image Generation node/component exposed in the Langflow canvas with a **model selector** supporting:
  - **OpenAI `gpt-image-1`** (sizes: `1024x1024`, `1792x1024`, `1024x1792`)
  - **FLUX** (e.g., Replicate `black-forest-labs/flux-schnell` or fal.ai equivalent) models.
- Provider-aware inputs (API keys, model options) and sensible defaults:
  - prompt, size/ratio, number of images
  - optional negative prompt / seed / guidance
- Outputs that return image data (URLs or base64) wrapped in Langflow’s `Data` type and render cleanly in the UI.
- Tests plus a short usage note so we can run and verify your work.
- Suggested effort: **4–6 hours** end-to-end, including tests and docs.

---

## Environment Setup (Quick Start)

1. **Prereqs:**  
   - Python **3.10–3.13**  
   - `uv` ≥ **0.4**  
   - **Node 22 + npm**  
   - `make`

2. **Install dependencies:**
   ```bash
   make init
````

3. **Run in dev mode (hot reload):**

   ```bash
   # Terminal 1: backend (limit component loading while iterating)
   LFX_DEV=openai,image_generation,flux make backend

   # Terminal 2: frontend
   make frontend
   ```

4. **Env secrets:**
   Add secrets to `.env` or your shell:

   * `OPENAI_API_KEY`
   * `FLUX_API_KEY`
   * (optionally) `FLUX_BASE_URL` if the SDK needs it

   For FLUX, target a hosted API such as:

   * **Replicate**

     * Base URL: `https://api.replicate.com/v1/predictions`
     * Header: `Authorization: Token <FLUX_API_KEY>`

   * **fal.ai**

     * Base URL: `https://fal.run/...`
     * Header: `Authorization: Key <FLUX_API_KEY>`

   Document which one you chose inside your component/README.

---

## Feature Requirements

### Backend Component

* Add a component module under:

  ```text
  src/lfx/src/lfx/components/image_generation/
  ```

  and register it so it appears in the component index/palette.

* **Registration checklist:**

  * Create `src/lfx/src/lfx/components/image_generation/__init__.py` exporting your component and registry (if needed).
  * Ensure your component module is discoverable by the component index (match patterns used in other components).
  * Add the model keys to the dropdown options and to the registry map.
  * Run:

    ```bash
    LFX_DEV=openai,image_generation,flux make backend
    ```

    and confirm the node shows in the palette.

* **Inputs:**

  * `model` dropdown with the two options above (default to OpenAI `gpt-image-1`).
  * Required `prompt`.
  * Provider-specific auth (API key/endpoint).
  * Optional params:

    * size/resolution or width/height
    * number of images
    * negative prompt
    * seed / guidance

* **Behavior:**

  * Route calls to the correct provider client/endpoint:

    * OpenAI Images API for `gpt-image-1`
    * FLUX via a hosted API—state model id like `black-forest-labs/flux-schnell` on Replicate or the fal.ai equivalent.
  * Handle validation and surface useful error messages in the node output.
  * Return a `Data` object that includes generated image URLs/base64 plus raw metadata.

* **Extensibility:**

  * Implement a small provider registry/interface so adding a third provider is drop-in (e.g., Stability SD3 or Nanobanana).

  * Keep provider-specific code isolated; the core component should just dispatch via the registry.

  * Expose a single normalized response schema, e.g.:

    ```json
    {
      "images": ["..."],
      "provider": "openai:gpt-image-1",
      "raw": { "..." : "..." },
      "content_type": "url"
    }
    ```

    so the UI doesn’t change per provider.

  * Place the registry in a clear module, for example:

    ```text
    src/lfx/src/lfx/components/image_generation/provider_registry.py
    ```

  * Ensure the component and registry are exported so the component index picks them up.

  * Add new model keys both to the registry map and the dropdown options.

---

### Frontend / UX

* The node should be discoverable in the palette (choose a category that makes sense, e.g., **Models** or **Tools**) with a readable display name and icon.
* Model dropdown and optional fields should render appropriately; defaults should work without extra clicks.
* Output should render in the chat/output pane in a user-friendly way (show images when available).

---

### Tests

Add at least **two automated tests** (fast/unit with mocked HTTP clients):

1. One for **OpenAI routing/normalization**.
2. One for **FLUX routing/normalization** (mock Replicate or fal.ai).

And **one validation test**, for example:

* prompt length
* or size whitelist

to show client-side error handling.

**Important:**

* No live API calls in tests.
* Include a minimal manual check in your notes: how to run the node locally with a sample prompt.

---

### Docs & Deliverables

* Add a short `README` section or a new doc snippet describing:

  * How to run Langflow with the new node.
  * Required env vars/secrets and sample requests.
  * Any limitations or follow-up ideas.

* Provide a sample flow JSON (optional but appreciated) under:

  ```text
  docs/static/files/
  ```

  demonstrating the node wired in a simple flow.

* Include a brief **“how to add another provider (e.g., Stability SD3 or Nanobanana)”** note:

  * list needed env vars/params
  * how to register in the provider registry
  * expected response normalization

* Add a short **error-handling note**:

  * what is validated client-side (e.g., prompt length, size whitelist)
  * how provider errors are surfaced in the node output.

---

## Provider Registry Guidance (You Can Adjust, But Keep It Simple)

* Implement a tiny interface:

  ```python
  from typing import Protocol

  class ImageProvider(Protocol):
      name: str

      def generate(self, prompt: str, **kwargs) -> dict:
          ...
  ```

* Register providers in a dict:

  ```python
  PROVIDERS = {
      "openai:gpt-image-1": OpenAIProvider(),
      "flux:flux-schnell": FluxProvider(),  # Replicate model id: black-forest-labs/flux-schnell
  }
  ```

* Component uses:

  ```python
  PROVIDERS[self.model].generate(...)
  ```

  and normalizes the return shape to:

  ```python
  {
      "images": [...],
      "provider": ...,
      "raw": ...,
      "content_type": "url" or "base64",
  }
  ```

* Providers should raise meaningful exceptions; the component surfaces them in the node output.

* Minimal component example (adapt as needed):

  ```python
  from lfx.components.base import Component
  from lfx.types import Data, Output
  from .provider_registry import PROVIDERS

  class ImageGenerationComponent(Component):
      inputs = [...]
      outputs = [
          Output(display_name="Images", name="images", method="generate"),
      ]

      def generate(self) -> Data:
          provider = PROVIDERS[self.model]
          result = provider.generate(
              prompt=self.prompt,
              num_images=self.num_images or 1,
              negative_prompt=self.negative_prompt,
              seed=self.seed,
          )
          return Data(data=result)
  ```

* In docs, show how to add `stability:sd3` or `nanobanana:gen`:

  1. Add a provider class implementing `generate`.
  2. Add env vars (e.g., `STABILITY_API_KEY`) and optional `BASE_URL`.
  3. Register in `PROVIDERS` and add to the model dropdown options.

---

## Common Pitfalls to Avoid

* Component not appearing:

  * Forgot to export in `__init__.py` or add to dropdown/registry.
* Env vars missing/unnamed:

  * `OPENAI_API_KEY`, `FLUX_API_KEY` (and `FLUX_BASE_URL` if needed).
* Output not normalized:

  * UI cannot render mixed shapes; always return `{images, provider, raw, content_type}`.
* Live API calls in tests:

  * Must mock OpenAI/FLUX clients.
* Weak validation:

  * Enforce prompt length/size whitelist; surface provider errors.

---

## Submission Checklist

* [ ] Component appears in the Langflow palette.
* [ ] OpenAI and FLUX branches work; routing/normalization covered by mocked unit tests.
* [ ] Validation errors surface in node output; no silent failures.
* [ ] Docs updated (env vars, provider choice, add-a-provider note, manual run steps).
* [ ] Sample flow JSON added (optional but preferred).
* [ ] No live API calls in tests; tests pass locally.

---

## Evaluation Rubric

* **Correctness:**
  Node appears in the palette, calls the selected model, and returns images.

* **Developer experience:**
  Clear setup steps, env var naming, and error messages.

* **Code quality:**
  Idiomatic use of Langflow’s component base classes; clean API handling; minimal duplication.

* **Testing:**
  Meaningful unit/mocked coverage for model selection and validation.

* **Polish:**
  Sensible defaults, tidy UI labels, concise docs.

---

## Tips

* Use `LFX_DEV` to avoid rebuilding the component index while iterating on your component.
* Browse existing components for patterns (e.g., `src/lfx/src/lfx/components/jigsawstack/image_generation.py`).
* Keep API keys out of commits; rely on env vars.

```

If you want, next step I can help you add a tiny “Getting Started” section *above* all of this (like badges, repo links, etc.) without touching the challenge text itself.
```
