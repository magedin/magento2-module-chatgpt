# Changelog

All notable changes to the `MagedIn_ChatGpt` module are documented in this file.

## [Unreleased]

## [1.0.0] - 2026-12-30

### Added
- Current OpenAI models, with GPT-6 Luna as the default, and a field for any other model ID.
- Settings for reasoning effort, maximum tokens, temperature and timeout.
- Clear messages for a wrong key, a retired model, an account without credit, too many requests and timeouts.
- Up to three attempts when OpenAI is busy or limits the requests. An account without credit or a wait longer than 10
  seconds is reported at once.
- The response says the model, the input and output tokens, whether the text was cut and whether another provider may
  answer.
- ChatGPT is told the maximum length and plans the text to fit, instead of being cut in the middle of a sentence. A short
  limit also leaves room for the model to reason.
- Messages of their own for an account without credit and for each limit of the account. They are not confused with too many
  requests, and the request is not repeated.
- Unit tests, README and translation file.

### Changed
- Requests use `max_completion_tokens`, which current models require.
- A refusal, an answer blocked by the content filter and an empty answer are now failures. They were a success without text.
- Nothing is sent to OpenAI while ChatGPT is disabled, even when the provider is called directly.
- `ConfigInterface::getConfiguration()` returns `has_api_key` instead of the key.

### Removed
- The `conversation` feature from the list of the provider: it sends one message, without the previous ones.
- Models that OpenAI shut down or will shut down on January 14, 2027.

### Fixed
- The package could not be installed with Composer: invalid requirement and wrong namespace.
- A temperature of 0 was replaced by 0.7.
- An unreadable answer from OpenAI stopped the process with a PHP error.
- Behind an HTTP proxy, a wrong key, an account without credit and other errors were all reported as an empty answer.
- A text that is not valid UTF-8 was reported as a connection problem.

### Security
- Requests ask OpenAI not to store the texts in the logs of the account, whatever the setting of the project is.
- The API key stayed in the HTTP client that Magento shares with other extensions.
- `app:config:dump` wrote the encrypted API key to `config.php`, which usually goes to Git.
- Raw answers from OpenAI are no longer written to the log or shown in error messages.
