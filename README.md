# MagedIn ChatGPT

Adds OpenAI's ChatGPT as a provider of the MagedIn AI module.

## Description

The module has no screen of its own for the shopper. It connects the features built on `MagedIn_Ai`, such as Blog AI, to the OpenAI API: it holds the API key and the model, sends the requests and explains the errors.

## Features

- Current OpenAI models, plus a field for any other model ID, including fine-tuned ones
- Reasoning effort, maximum tokens, temperature and timeout in the admin, by store view
- API key saved encrypted, kept out of `config.php`, of the logs and of error messages
- Asks OpenAI not to keep the requests in the logs of the account
- Clear messages for a wrong key, a retired model, an account without credit, too many requests and timeouts
- Up to three attempts when OpenAI is busy or limits the requests
- Requests adapt when a model refuses the temperature or the reasoning effort

## Requirements

- PHP 7.4 or later
- `MagedIn_Ai`, `MagedIn_Core` and the MagedIn Framework
- An API key from [OpenAI](https://platform.openai.com/api-keys), in an account with credit. The API is charged by OpenAI and is separate from a ChatGPT subscription

The store has to reach `api.openai.com` over HTTPS.

## Installation

```bash
composer require magedin/module-chatgpt
bin/magento module:enable MagedIn_Core MagedIn_Ai MagedIn_ChatGpt
bin/magento setup:upgrade
```

## Manual Installation

Copy the module to `app/code/MagedIn/ChatGpt`, with its requirements beside it, and run the last two commands above. In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

## Configuration

Go to **Stores > Configuration > MagedIn > AI Configuration > ChatGPT Settings**.

| Field | Default | Use |
|---|---|---|
| Enable ChatGPT | No | Nothing is sent to OpenAI while it is off |
| API Key | | Created in the OpenAI account |
| Model | GPT-6 Luna | Choose *Other model* to type an ID |
| Custom Model ID | | The exact ID, such as `gpt-6.3-astra` or `ft:...` |
| Reasoning Effort | None | More effort is slower and costs more |
| Maximum Tokens | 1000 | Length asked for the answer when the request does not set its own |
| Temperature | 0.7 | Used when the request does not set its own. Not sent when the model reasons |
| Timeout | 120 | Seconds to wait for an answer |

Then choose **ChatGPT** as the AI provider in **General Settings**, in the same page.

The module works with the maximum length in two ways, the same as MagedIn Claude AI:

- It tells ChatGPT the limit in words, counting two tokens for each word, so that a new text ends within it. ChatGPT
  follows it approximately. A text that it translates or corrects is never shortened to fit.
- It sends the API the limit plus 8,000 tokens, because OpenAI counts the reasoning in the same limit. The API cuts the
  answer there, so an answer with a maximum of 500 never uses more than 8,500. GPT-4 and older models get the exact limit, because some refuse a larger one, so they can cut a text.

OpenAI bills the reasoning as output tokens. They are in the tokens used and in the monthly limit of MagedIn AI.

### Service Installation

1. Create an account at [platform.openai.com](https://platform.openai.com) and add credit.
2. Create a project for the store and set a monthly limit for it.
3. Create an API key in that project and paste it in the field above.

## Usage

```php
$request = $this->aiRequestFactory->create()          // MagedIn\Ai\Api\Data\AiRequestInterfaceFactory
    ->setMessage('Describe a waterproof winter boot')
    ->setMaxTokens(500)
    ->setContext(['system_message' => 'You write for an online store.']);
$response = $this->aiService->query($request);        // MagedIn\Ai\Api\AiServiceInterface

if ($response->isSuccess()) {
    $text = $response->getContent();
}
```

A failure does not throw: `isSuccess()` is false and `getErrorMessage()` has the reason. A refusal, a blocked answer and an empty one are failures. A text cut by the maximum number of tokens is a success with `isTruncated()` true. When OpenAI could not work, whatever the message, `isProviderFailure()` is true and MagedIn AI can use another provider.

## Technical Implementation

| Class | Role |
|---|---|
| `Model\ChatGptAdapter` | Provider registered in `MagedIn\Ai\Model\AiProvidersPool` |
| `Model\Config` | Settings |
| `Service\RequestBuilder` | Body of the request, according to the model |
| `Service\ApiClient` | HTTP request, one new client each time |
| `Service\ApiErrorFactory` | Messages for errors |
| `Service\AnswerReader` | Copies the answer to the AI response |

Unit tests: `vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/MagedIn/ChatGpt/Test/Unit`

## Customization

Replace `MagedIn\ChatGpt\Api\ConfigInterface` in `di.xml` to read the settings from another place. The services can receive plugins.

## Troubleshooting

Errors are in `var/log/system.log`, under `ChatGPT API request failed`.

| Message | What to do |
|---|---|
| OpenAI refused the API key | Paste the key again. A key saved with another Magento encryption key cannot be read |
| The model does not exist, was retired... | Choose another model. OpenAI lists the dates in its [deprecations page](https://developers.openai.com/api/docs/deprecations) |
| The OpenAI account has no credit left | Add credit in the billing settings of OpenAI |
| The OpenAI account or project reached its spend limit | Raise the limit in the settings of OpenAI, or wait until it starts again |
| The OpenAI account reached the usage limit that OpenAI gave it | Ask OpenAI for a higher limit |
| ChatGPT used all the tokens before it wrote the answer | Increase the maximum tokens or lower the reasoning effort |
| The text has characters that are not valid UTF-8 | Fix the text, or convert the imported data to UTF-8 |
| OpenAI could not be reached | Check that the server can open `https://api.openai.com`, or increase the timeout |

## Support

support@magedin.com

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
