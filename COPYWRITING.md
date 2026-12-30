# MagedIn ChatGPT for Magento 2

Sales text for the product page. It is based on version 1.0.0: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn ChatGPT for Magento 2**
- SKU: None. It is not sold alone. It is included in MagedIn Blog Premium, with MagedIn Blog AI.
- Module name: `MagedIn_ChatGpt`
- Composer package: `magedin/module-chatgpt`
- Promise: **Use ChatGPT in the MagedIn extensions that write text.**

## The problem and who has it

An extension that writes with AI needs an AI company behind it. This one connects the MagedIn extensions to OpenAI, with your own account and your own limits.

- Stores that use MagedIn Blog AI, or another extension based on MagedIn AI, and prefer ChatGPT.

## Features and benefits

- Current OpenAI models in a list, plus a field for any other model ID, including fine-tuned ones.
- Reasoning effort, maximum tokens, temperature and timeout in the admin, by store view.
- Test the connection from the settings, and see the tokens used by each model.
- The API key is saved encrypted and stays out of the logs and error messages.
- Asks OpenAI not to keep the requests in the logs of the account.
- Up to three attempts when the service is busy.
- Tells ChatGPT the maximum length, so that it plans a text that ends well.
- Clear messages for a wrong key, a retired model, an account without credit or at its spend limit, too many requests and timeouts.

## How it works

1. Create an API key in your OpenAI account.
2. Save the key and choose the model in the settings.
3. Choose ChatGPT as the AI provider in MagedIn AI.

## Settings and defaults

Stores > Configuration > MagedIn Technology > AI Configuration > ChatGPT Settings.

| Setting | Default | What it does |
| --- | --- | --- |
| Enable ChatGPT | No | Nothing is sent to OpenAI while it is off |
| API Key | None | The key created in the OpenAI account |
| Model | GPT-6 Luna | The model that writes the texts |
| Custom Model ID | None | The exact ID of another model |
| Reasoning Effort | None | More effort is slower and costs more |
| Maximum Tokens | 1000 | Approximate length asked for an answer when the request does not set its own |
| Temperature | 0.7 | Used when the request does not set its own |
| Timeout (seconds) | 120 | How long to wait for an answer |

## What people see

**Customer:** Nothing. The module has no page in the store.

**Admin:** The settings page above.

## Luma and Hyvä

Works in both. The module changes nothing in the storefront.

## Requirements and tested versions

- Magento 2.4 and PHP 7.4 or newer.
- MagedIn AI, which Composer installs.
- An OpenAI API account with credit. It is separate from a ChatGPT subscription.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3, Adobe Commerce 2.4.9 and Adobe Commerce 2.4.9 with B2B, in Luma and Hyvä, with a simulated service of OpenAI and MagedIn Blog AI writing posts. Also in production mode on 2.4.9. With a real OpenAI account on 2.4.9 and GPT-6 Luna: drafts, title ideas, search texts, a shorter text and translations.

Not tested: the other models with a real account, a store on PHP 7.4, production mode on the other versions.

## Installation and update

```
composer require magedin/module-chatgpt
bin/magento module:enable MagedIn_Core MagedIn_Ai MagedIn_ChatGpt
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:static-content:deploy` before cleaning the cache.

Nothing else to know before an update.

## Limits

- It does nothing alone. It needs an extension that uses MagedIn AI.
- It is not a chat for customers. It writes the texts that other extensions ask for.
- OpenAI charges for the use, in your account.

## Questions and answers

**Is a ChatGPT subscription enough?** No. The API has its own account and its own credit.

**Can I use a model that is not in the list?** Yes. Choose "Other model" and type its ID.

## SEO

- Title: ChatGPT for the MagedIn Extensions for Magento 2
- Description: Connect the MagedIn AI features of your Magento 2 store to ChatGPT, with your own OpenAI account, model and limits.
- Short description: Connects the MagedIn extensions that write text to ChatGPT, with your own OpenAI account.

## What changed in version 1.0.0

- New: current OpenAI models, and a field for any other model.
- New: settings for reasoning effort, tokens, temperature and timeout.
- New: works with the connection test, the monthly token limit and the use of tokens of MagedIn AI.
