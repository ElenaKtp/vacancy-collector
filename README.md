# Daily cloud vacancy collector (LinkedIn + hh.ru)

A prompt template for a **daily scheduled task in Claude** that searches public job pages for remote HR roles, opens every new posting, checks work format, geography and language requirements, scores each vacancy 1-5 and writes a report plus a list of already-seen links to a Git repository.

No servers and no accounts are needed: the task runs in the cloud and uses only public pages. It never logs in to LinkedIn or hh.ru.

## What it does
- Searches LinkedIn (public guest endpoint) and hh.ru (public site pages) for a list of job titles, in several regions, for the last 48 hours.
- Splits oversized searches, so results are not cut off at 60 cards.
- Opens the full page of each new vacancy, and filters by remote format, availability from your country and required English level.
- Scores the rest 1-5 against your profile and writes `reports/YYYY-MM-DD.md`.
- Appends processed links to `seen.md` so nothing is shown twice, then commits and pushes.

## Setup
1. Create a **private** repository for your own results (`seen.md` and reports are personal data about your search).
2. Copy `ROUTINE.md`, fill in the `PROFILE` block, adjust job titles and regions.
3. Create a daily scheduled task in Claude that runs the prompt in that repository.

## Known limitation (December 2026)
LinkedIn's public guest API now often returns **HTTP 429** from cloud IP addresses, so the LinkedIn part may run in a reduced mode or return nothing. The prompt checks this first, records the response code in the report and does not try to get around the protection. The hh.ru part is independent.

## Terms of use
Automated collection can conflict with the terms of the sites you query. Check them before use, keep request volume low, and use the collected data only for your own job search.

Author: [Elena Shchelchkova](https://www.linkedin.com/in/elenabg)

---

## По-русски (кратко)
Шаблон промпта для ежедневной облачной задачи в Claude: сам ищет удаленные HR-вакансии на LinkedIn и hh.ru по открытым страницам, открывает каждую новую вакансию, проверяет формат работы, географию и английский, ставит оценку от 1 до 5 и пишет отчет в репозиторий. Войти в аккаунты он не пытается.

Как использовать: создайте **закрытый** репозиторий для своих результатов, скопируйте `ROUTINE.md`, заполните блок `PROFILE`, настройте ежедневную задачу в Claude.

Ограничение: с декабря 2026 открытый API LinkedIn часто отвечает ошибкой 429 из облака, поэтому часть LinkedIn может не работать. Промпт фиксирует код ответа в отчете и не обходит защиту.
