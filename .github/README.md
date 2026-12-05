# ScummVM OG — форк ScummVM для русских переводов old-games.ru

*ScummVM fork by old-games.ru used to build and test Russian fan translations before they are accepted upstream. For the official ScummVM see [scummvm/scummvm](https://github.com/scummvm/scummvm) and [scummvm.org](https://www.scummvm.org).*

Это официальный ScummVM с небольшим набором правок для переводов [old-games.ru](https://www.old-games.ru): распознавание русских версий игр, исправления движков под русский текст. Правки по возможности отправляются в официальный ScummVM; после принятия они исчезают из списка отличий форка.

Готовые сборки (Windows, Linux AppImage, macOS, Android) — в [Releases](../../releases); сборки для проверки — в артефактах [OG build](../../actions/workflows/og-build.yml).

> Сборка для macOS не подписана: при первом запуске — правый клик по ScummVM.app → «Открыть» (или «Системные настройки → Конфиденциальность и безопасность → Всё равно открыть»).
>
> macOS — только Apple Silicon, macOS 15 и новее. Android — APK для arm64-v8a, пакет `ru.oldgames.scummvm` («ScummVM OG»): ставится рядом с официальным ScummVM, новые сборки — поверх предыдущих. APK подписан ключом old-games, отпечаток сертификата (SHA-256):
> `D1:BD:E6:51:9E:98:5E:78:EF:9B:C1:1A:9C:F3:A7:46:E3:78:81:21:E9:E2:64:D1:FB:7C:40:5B:EE:55:CD:4C`
> (проверка: `apksigner verify --print-certs <файл>.apk`). Если отпечаток другой — APK собран не нами.

## Ветки

| Ветка | Что в ней |
|---|---|
| `master` | Точная копия `scummvm/scummvm` master. Своих коммитов не делаем — обновляется автоматически. |
| `og` | Основная ветка форка: `master` + наши правки + `.github/workflows/og-*.yml` и этот README. |
| `ru/<игра>` | Работа над конкретным переводом, от `master`. PR в `og`, а когда готово — тот же PR в `scummvm/scummvm`. |
| `ci/*` | Служебные (отладка сборки). |
| `sync/*` | Ручное разрешение конфликтов при синхронизации. |

Список наших отличий от ScummVM: `git diff master...og -- . ':!.github'`.

Правила:

- В `og` и `master` напрямую не пушим (защищено правилами репозитория). Всё — через PR в `og`.
- PR из `ru/*` и `ci/*` — **«Squash and merge»** (одна запись на задачу); после этого ветку не продолжаем — новая работа в новой ветке от `master`.
- PR синхронизации `master → og` и `sync/*` — **только «Create a merge commit»**, иначе git потеряет, до какого места `master` уже влит.
- Мержить после зелёной сборки (обязательные проверки: Linux, Windows, macOS, Android). Ветки `ru/*` и `ci/*` собираются только через PR — чтобы получить сборку для проверки, откройте PR сразу, можно черновой (Draft).
- Ветки `ru/*` — от `master`, не от `og`: так их можно отправить и в официальный ScummVM.
- В коммитах только свои изменения: без копий всего дерева, файлов игр, резервных копий и маркеров конфликтов (`<<<<<<<`).
- Ветки других форков в `og` не сливаем — правки переносим отдельными коммитами в `ru/*`.

## Синхронизация с ScummVM

`og-sync.yml` раз в сутки обновляет `master` и, если в `og` чего-то не хватает, открывает PR `master → og` (один, он обновляется сам) с auto-merge: когда сборка зелёная, PR вливается сам merge-коммитом. Если сливать руками — **только «Create a merge commit»** (не squash, не rebase — иначе следующая синхронизация притащит всё заново). Руками нужно разбираться, только если сборка упала или есть конфликт.

Если в PR конфликт:

```sh
git fetch origin
git switch -c sync/$(date +%Y%m%d) origin/og
git merge origin/master        # разрешить конфликты, git commit
git push origin HEAD           # PR sync/… → og
```

Официальные workflow ScummVM (`ci.yml`, `check-commit-authors.yml` и любые новые) в форке выключены в Actions → workflow → «…» → Disable workflow. Если ScummVM добавит новый workflow, `og-sync` покажет предупреждение.

## Новый перевод

1. Запустить официальный ScummVM на переведённой игре. Если игра не распознаётся, ScummVM сам выводит md5 файлов для записи в таблицу распознавания.
2. Ветка `ru/<игра>` от `master`: запись распознавания (`engines/<движок>/detection_tables.h` или аналог), при необходимости правки движка.
3. PR в `og` → сборка → проверка тестерами.
4. Отправить в ScummVM: для одного лишь распознавания достаточно сообщить md5 на [bugs.scummvm.org](https://bugs.scummvm.org) или форуме; правки движка — PR в `scummvm/scummvm` по их правилам ([CONTRIBUTING.md](../CONTRIBUTING.md), [AI-GUIDELINES.md](../AI-GUIDELINES.md)).

## Релизы

Тег `og-ГГГГММДД` на коммите `og` → `og-build.yml` собирает все платформы и создаёт GitHub Release. Версия внутри программы: `<версия ScummVM>-og-ГГГГММДД`.
