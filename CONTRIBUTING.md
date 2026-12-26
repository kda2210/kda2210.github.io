<p align="right"><a href="#ru-top"><b>🇷🇺 Русский</b></a> · <a href="#en-top">🇬🇧 English</a></p>

<a name="ru-top"></a>
# Участие в разработке

Спасибо за желание помочь проекту. Пожалуйста, соблюдайте [Кодекс поведения](CODE_OF_CONDUCT.md).

## Перед созданием issue

1. Проверьте [README](README.md#ru-faq): ответ может быть в разделе «Вопросы и ответы».
2. Убедитесь, что похожий issue ещё не открыт.

## Как сообщать о проблемах

Используйте шаблон issue. По возможности укажите:

- браузер и его версию,
- устройство и операционную систему,
- шаги воспроизведения,
- ожидаемое и фактическое поведение,
- скриншот.

О проблемах безопасности не создавайте публичный issue, а следуйте инструкции из [SECURITY.md](SECURITY.md).

## Локальный запуск

Страница — один статический HTML-файл: откройте `index.html` в браузере. Чтобы проверить её так же, как её отдаёт GitHub Pages, запустите в папке проекта локальный сервер, например `python3 -m http.server`, и откройте <http://localhost:8000>.

Фоновое изображение создаётся скриптом: `python3 tools/make_background.py` (нужны `numpy` и `pillow`).

## Принципы изменений

Сохраняйте принципы проекта: без внешних запросов (единственное исключение — аватар с GitHub), без аналитики и отслеживания, без фреймворков и библиотек, работа без интернета, бесплатно для всех, без рекламы и подписок. Изменения, нарушающие эти принципы, приняты не будут.

## Pull request

Перед открытием pull request:

1. Убедитесь, что изменение решает конкретную проблему.
2. Проверьте страницу на обоих языках (RU и EN) и на узком, телефонном экране.
3. Обновите README, если меняется поведение или настройки.

Небольшие и сфокусированные pull request проверяются и принимаются быстрее. Я могу отказаться принять, переписать или удалить любой вклад.

<a name="ru-terms"></a>
## Условия участия

Открывая pull request или отправляя в проект код, текст или другие материалы («Вклад»), вы подтверждаете и соглашаетесь, что:

1. **Право на вклад.** Вклад — ваша собственная работа, либо вы вправе его передавать (в том числе с разрешения работодателя, если оно нужно), и вы указали в нём все материалы третьих лиц вместе с их лицензиями.
2. **Авторские права остаются у вас.** Мне ничего не передаётся.
3. **Лицензия для всех.** Вы лицензируете Вклад всем на условиях лицензии проекта — GPL-3.0-or-later.
4. **Дополнительные права для меня.** Вы также предоставляете мне (kda2210) безвозмездную, неисключительную, безотзывную лицензию, действующую по всему миру на весь срок действия исключительного права, на использование, воспроизведение, перевод, переработку и иное изменение, доведение до всеобщего сведения (в том числе в сети Интернет), распространение Вклада и созданных на его основе произведений и предоставление сублицензий на них на любых условиях по моему выбору, включая другие лицензии и мои другие проекты. Благодаря этому я могу использовать вашу работу как свою, например предлагать организациям другие условия.
5. **Патенты.** Вы предоставляете такую же лицензию на свои патенты, которые неизбежно нарушаются Вкладом.
6. **Личные неимущественные права.** В пределах, допускаемых законом, вы не будете ссылаться на них так, чтобы это мешало использованию Вклада по этим условиям, и даёте согласие на внесение в Вклад изменений, сокращений и дополнений.
7. **Никаких обязательств.** С моей стороны нет обязательств перед вами, кроме написанного здесь: ни оплаты, ни поддержки, ни обещания принять, сохранить, выпустить или сопровождать Вклад. Ваше авторство фиксируется в истории Git; список контрибьюторов на GitHub и в README строится по ней автоматически.
8. **«Как есть».** Вклад предоставляется без каких-либо гарантий.
9. **Название и логотип.** Участие не даёт вам прав на название, логотип и значок проекта; см. [TRADEMARKS.md](TRADEMARKS.md).

Согласие вы даёте, отметив пункт в шаблоне pull request (или написав в нём «Я согласен с условиями участия»). Условия действуют для всех ваших вкладов в проект, пока вы не сообщите иное в отношении будущих. Если вы не согласны, откройте issue вместо pull request.

---

<p align="right"><a href="#ru-top">🇷🇺 Русский ↑</a> · <a href="#en-top"><b>🇬🇧 English</b></a></p>

<a name="en-top"></a>
# Contributing

Thank you for wanting to help the project. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md#en-top).

## Before you open an issue

1. Check the [README](README.md#en-faq): the answer may already be in the FAQ.
2. Make sure a similar issue is not already open.

## How to report a problem

Use the issue template. If you can, include:

- the browser and its version,
- the device and operating system,
- the steps to reproduce,
- the expected and the actual behaviour,
- a screenshot.

For security issues, do not open a public issue: follow [SECURITY.md](SECURITY.md#en-top).

## Running the page locally

The page is a single static HTML file: open `index.html` in a browser. To test it the way GitHub Pages serves it, start a local server in the project folder, for example `python3 -m http.server`, and open <http://localhost:8000>.

The background image is generated by a script: `python3 tools/make_background.py` (needs `numpy` and `pillow`).

## Principles for changes

Please keep the project's principles: no external requests (the avatar from GitHub is the only exception), no analytics or tracking, no frameworks or libraries, works offline, free for everyone, no ads or subscriptions. Changes that break these principles will not be accepted.

## Pull requests

Before opening a pull request:

1. Make sure the change solves a concrete problem.
2. Check the page in both languages (RU and EN) and on a narrow, phone-sized screen.
3. Update the README if behaviour or settings change.

Small, focused pull requests are reviewed and merged faster. I may decline, rewrite or remove any contribution.

<a name="en-terms"></a>
## Contribution terms

By opening a pull request or sending code, text or other material to the project (a "Contribution"), you confirm and agree that:

1. **Your right to contribute.** The Contribution is your own work, or you have the right to submit it (including your employer's permission, if needed), and you have named any third-party material in it together with its license.
2. **You keep your copyright.** Nothing is transferred to me.
3. **License for everyone.** You license the Contribution to everyone under the project's license, GPL-3.0-or-later.
4. **Additional rights for me.** You also grant me (kda2210) a perpetual, worldwide, non-exclusive, free and irrevocable license to use, copy, translate, adapt and otherwise modify, make available to the public (including online), distribute and sublicense the Contribution and works based on it, under any terms I choose, including other licenses and my other projects. This is what lets me use your work as my own, for example to offer different terms to organizations.
5. **Patents.** You grant the same kind of license under any patents of yours that the Contribution necessarily infringes.
6. **Moral rights.** To the extent the law permits, you will not assert moral rights in a way that prevents use under these terms, and you consent to modifications, abridgements and additions to the Contribution.
7. **No obligations.** I have no obligations to you beyond what is written here: no payment, no support, and no promise to accept, keep, release or maintain the Contribution. Your authorship is recorded in the git history; the contributor lists on GitHub and in the README are built from it automatically.
8. **"As is".** The Contribution is provided without warranties of any kind.
9. **No rights to the name.** Contributing gives you no rights to the project's name, logo or icon; see [TRADEMARKS.md](TRADEMARKS.md#en-top).

You give your agreement by ticking the box in the pull request template (or by writing "I agree to the contribution terms" in the pull request). The terms apply to all your contributions to the project until you tell me otherwise for future ones. If you do not agree, please open an issue instead of a pull request.
