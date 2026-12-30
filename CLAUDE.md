# MagedIn_ChatGpt

Follow the directives in the extensions pack's `CLAUDE.md`.

## Module purpose
Provider of `MagedIn_Ai` that talks to the OpenAI Chat Completions API. It has no storefront screen.

## Must know before changing code
- **The API key must not leave `Service/ApiClient`.** Never inject `Magento\Framework\HTTP\ClientInterface`: it is a
  shared instance and the `Authorization` header would stay in it for other extensions. Create a client per request.
- **Never log or return a raw answer of an error.** Messages come from `Service/ApiErrorFactory`, which hides keys.
- **New secret fields go in `TypePool` (`etc/di.xml`)**, or `app:config:dump` writes them to `config.php`.
- **Parameters depend on the model family** (`Service/RequestBuilder`). Reasoning models refuse `max_tokens`, and any
  temperature while they reason. `ApiClient` removes a refused optional parameter and sends the request again.
- **`query()` reports OpenAI failures in the response; it does not throw.** A text cut by the token limit is a success,
  and the callers (Blog AI) read `metadata.choices.0.finish_reason`. Do not change that without checking them.
- **The model does not see `max_completion_tokens`.** `AnswerLength` of `MagedIn_Ai` tells it the length in words and leaves
  room to reason, so that the same setting gives the same result in `ClaudeAi`. GPT-4 and older get the exact limit.
- **An account without credit answers HTTP 429, like a rate limit.** Only the code tells them apart, and OpenAI adds codes:
  compare `ApiErrorFactory` with https://developers.openai.com/api/docs/guides/error-codes before a release.
- **`isProviderFailure()` lets MagedIn AI send the same text to another company.** `ApiErrorFactory` decides it. Never set
  it for a bad request or for refused content.
- **The defaults are in two places**: `etc/config.xml` and the constants of `Model/Config`.
- **Before each release**, compare `Model/Config/Source/Models` with
  https://developers.openai.com/api/docs/deprecations.

## Tests
`vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/MagedIn/ChatGpt/Test/Unit`

Never use a real OpenAI key in tests. PHPUnit 12 ignores `@dataProvider`: keep the attribute beside it.
