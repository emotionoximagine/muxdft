> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <a href="https://tueen.github.io/telegram/">
    <img src="art/logo.png" alt="Tueen Telegram Logo" width="260">
  </a>
</p>

<h1 align="center">Tueen Telegram 👑</h1>

<p align="center">
  <strong>A Royal-Grade Telegram Bot SDK for Modern PHP</strong><br>
  <em>Part of the Tueen ecosystem — "The Queen of Telegram"</em>
</p>

<p align="center">
  <a href="https://php.net"><img src="https://img.shields.io/badge/php-%3E%3D%208.4-8892BF.svg?style=flat-square" alt="PHP Version"></a>
  <a href="https://core.telegram.org/bots/api"><img src="https://img.shields.io/badge/Telegram%20Bot%20API-10.5-2CA5E0.svg?style=flat-square&logo=telegram" alt="Telegram Bot API"></a>
  <a href="https://github.com/tueen/telegram/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tueen/telegram/ci.yml?branch=main&label=CI&style=flat-square" alt="CI Status"></a>
  <a href="https://tueen.github.io/telegram/"><img src="https://img.shields.io/badge/docs-online-success.svg?style=flat-square" alt="Documentation"></a>
  <a href="https://tueen.github.io/telegram/llms.html"><img src="https://img.shields.io/badge/AI%20%2F%20LLMs-llms.txt-orange.svg?style=flat-square" alt="LLM Hub"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License: MIT"></a>
</p>

---

## ⚡ Highlights

- 👑 **Full Bot API Coverage** — Strongly typed methods, models, and enums covering every Telegram feature.
- 💎 **Built for PHP 8.4+** — Uses property hooks and asymmetric visibility, with no legacy baggage.
- 🧭 **Natural Routing** — Handle commands, callback queries, and regex matches, or wire up controllers with PHP 8 attributes.
- ⌨️ **Fluent Keyboards & Safe Formatting** — Inline/Reply builders that read well, plus entity-safe HTML and MarkdownV2 styling.
- 💬 **Conversations & Navigation** — Multi-step state machines, nested screen stacks, and UI transitions with no flicker.
- 🔄 **Webhooks & Polling, Ready for Production** — Secret token validation and long-running workers (FrankenPHP, Swoole, RoadRunner).
- 🚀 **Zero-Config App & Web Dashboard** — Launch a bot right away with a CLI toolkit and a built-in management dashboard.
- 🔌 **Dependable HTTP Pipeline** — Persistent connection pooling, automatic rate-limit backoff, and PSR-3 logging.
- 🛡️ **Two Error Modes** — Go with classic exceptions, or use typed error objects with universal status checks.
- 🧪 **In-Memory Testing** — Purpose-built test fakes, expressive assertions, and no HTTP overhead.

---

## 📦 Requirements & Installation

- **PHP 8.4** or newer (fully compatible with PHP 8.5+)
- **Composer 2.x**
- Extensions: `json`, `curl` or stream wrappers, `mbstring`

```bash
composer require tueen/telegram
```

---

## 🚀 Quickstart

Wire up an interactive bot with command routing, inline buttons, and safe HTML formatting:

```php
<?php

declare(strict_types=1);

use Tueen\Telegram\Telegram;
use Tueen\Telegram\Types\User;
use Tueen\Telegram\Types\Update;
use Tueen\Telegram\Keyboards\InlineKeyboard;
use Tueen\Telegram\Formatting\Text;

require __DIR__ . '/vendor/autoload.php';

$bot = new Telegram('YOUR_BOT_TOKEN');

// Handle /start command with auto-wired User parameter
$bot->onCommand('start', function (User $user, Telegram $bot) {
    $keyboard = InlineKeyboard::make()
        ->row()
            ->callback('✨ Explore', 'action:explore')
            ->url('📚 Documentation', 'https://tueen.github.io/telegram/')
        ->build();
    $bot->reply(
        Text::html()
            ->bold("Welcome, {$user->firstName}! 👋")->line()
            ->plain("Ready to build modern Telegram bots with PHP 8.4+?"),
        replyMarkup: $keyboard
    );
});

// Handle callback query button tap
$bot->onCallbackQuery('action:explore', function (Update $update, Telegram $bot) {
    $bot->answerCallbackQuery($update->callbackQuery->id);
    $bot->reply('Explore full guides and examples at https://tueen.github.io/telegram/');
});

// Start long-polling (or configure WebhookMode for production)
$bot->usePollingMode();
$bot->run();
```

> 💡 **Looking for zero-config single-file bootstrapping and the embedded Web Dashboard?** Check out the [Zero-Config App & Web Dashboard Guide](https://tueen.github.io/telegram/guide/app.html).

---

## 📖 Documentation

Complete guides, real-world examples, configuration options, and API catalogs are available in our official documentation:

👉 **[https://tueen.github.io/telegram/](https://tueen.github.io/telegram/)**

For AI coding assistants (Cursor, Claude, ChatGPT), machine-readable context and offline skill packages are available at the **[AI & LLM Context Hub](https://tueen.github.io/telegram/llms.html)**.

---

## 📜 License

`tueen/telegram` is open-sourced software licensed under the [MIT License](LICENSE.md).


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
