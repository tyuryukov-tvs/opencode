# Diagrams for the session recovery article

Mermaid renders on GitHub and in the future KB repository. The OpenCode docs site does not render
Mermaid in MDX (it lists `mermaid` only as an app GUI renderer), so the official PR should carry the
text version, or these diagrams as SVG after review.

## 1. Cause and effect

```mermaid
flowchart TD
  A[Background server restarts repeatedly] --> B[The running turn is interrupted]
  B --> C[OpenCode resumes the same turn]
  C --> D{Resume attempts above 10?}
  D -- No --> B
  D -- Yes --> E[Turn ends with the recovery message]
  E --> F[No further automatic resume]
```

**Caption (EN):** Repeated server restarts interrupt one turn; after the tenth resume the next interruption ends it.
**Подпись (RU):** Повторные перезапуски сервера прерывают один ход; после десятого возобновления очередное прерывание завершает его.

## 2. Recovery mechanism and budget

```mermaid
flowchart LR
  S[Server restarts] --> K[Durable execution claim remains]
  K --> W[Boot sweep counts a resume attempt]
  W --> L{Attempts above the limit?}
  L -- No --> N[Add a restart notice and wake the session]
  N --> R[Turn resumes]
  R --> S
  L -- Yes --> T[Publish a terminal failure and release the claim]
  T --> U[Session becomes idle with the message]
```

**Caption (EN):** The attempt counter is durable; a terminal event releases the claim and resets it.
**Подпись (RU):** Счётчик попыток сохраняется на диске; терминальное событие освобождает claim и сбрасывает его.

## 3. Observed incident timeline

Anonymized, relative to the first observed restart notice. Five of the eleven notices are shown; the
intervals were about 25–123 seconds, mostly about two minutes.

```mermaid
timeline
    title Observed incident (anonymized, relative time)
    section Repeated restarts
        T+0 s : Restart notice 1
        T+106 s : Restart notice 2
        T+229 s : Restart notice 3
        T+254 s : Restart notice 4
        T+326 s : Restart notice 5
    section Outcome
        T+381 s : Recovery budget exhausted
```

**Caption (EN):** Each restart produced a resume notice; the eleventh interruption ended the turn about six minutes later.
**Подпись (RU):** Каждый перезапуск давал уведомление о возобновлении; одиннадцатое прерывание завершило ход примерно через шесть минут.

## 4. User decision tree

```mermaid
flowchart TD
  A[The recovery message appears] --> B{Is the server still restarting?}
  B -- Yes --> C[Stabilize it: stop updating or restarting, check the cause and the log]
  C --> B
  B -- No --> D[Check the last completed step and whether it changed files or sent anything]
  D --> E{Is the last action safe to repeat?}
  E -- Yes --> F[Send: Continue from where you left off]
  E -- No --> G[Verify the effect first]
  G --> H[Decide: continue manually or start a new session]
  F --> I[Verify the new result]
  H --> I
```

**Caption (EN):** Stabilize first, then check side effects, then continue or start a new session.
**Подпись (RU):** Сначала стабилизировать сервер, затем проверить побочные эффекты, затем продолжить или начать новую сессию.
