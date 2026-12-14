# Recovery exhaustion: visual guide / Наглядное руководство

These diagrams describe the recovery mechanism, not the cause of server instability. / Схемы описывают механизм восстановления, а не причину нестабильности сервера.

## 1. Cause and effect

```mermaid
flowchart TD
 A[Server restart interrupts execution] --> B[Recovery attempt counted]
 B --> C{Budget exceeded?}
 C -- No --> D[Attempt to continue]
 D --> E{Execution interrupted again?}
 E -- Yes --> A
 E -- No --> F[Execution can complete normally]
 C -- Yes --> G[Execution ends with recovery error]
 G --> H[User intervention required to continue task]
```

**EN:** Exhaustion is a protective response, not the root cause of the restart.
**RU:** Исчерпание лимита — защитная реакция, а не первопричина перезапуска.

## 2. Durable recovery budget

```mermaid
flowchart TD
 A[Interrupted execution claim] --> B[Boot recovery increments durable counter]
 B --> C{Counter greater than 10?}
 C -- No --> D[Record restart notice and attempt recovery]
 D --> E{Terminal outcome recorded?}
 E -- No, interrupted again --> A
 E -- Yes --> F[Release claim and reset counter]
 C -- Yes --> G[Publish terminal failure]
 G --> F
```

**EN:** The default budget applies to one turn. Counting an attempt does not prove successful execution.
**RU:** Лимит относится к одному циклу выполнения. Учёт попытки не доказывает успешного продолжения.

## 3. Observed incident: selected final events

Relative to the first event shown, not the start of the incident. Five selected restart notices from the diagnostic record are shown; earlier events are omitted.

```mermaid
timeline
 title Selected events from one incident
 T+0 s : Restart notice
 T+106 s : Restart notice
 T+229 s : Restart notice
 T+254 s : Restart notice
 T+326 s : Restart notice
 T+381 s : Execution failed - recovery exhausted
```

**EN:** This excerpt spans 381 seconds. It is not the duration of the entire recovery cycle or a general restart interval.
**RU:** Показанный фрагмент длится 381 секунду. Это не длительность всего цикла восстановления и не универсальный интервал перезапуска.

## 4. Safe continuation

```mermaid
flowchart TD
 A[Recovery exhaustion message] --> B{Server stable?}
 B -- No --> C[Diagnose and resolve instability]
 C --> B
 B -- Yes --> D[Review saved history and external effects]
 D --> E{Interrupted operations verified?}
 E -- No --> F[Inspect results or seek human confirmation]
 F --> D
 E -- Yes --> G[Send a new request with verified checkpoint]
 G --> H[Verify subsequent results]
```

**EN:** Do not assume that an interrupted operation failed or that restarting alone resumes the ended turn.
**RU:** Не считайте прерванную операцию невыполненной и не рассчитывайте на автоматическое продолжение после простого перезапуска.
