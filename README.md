# Kafka Monitoring App — Cursor Rules & Skills

Cursor IDE rules (`.mdc`) and development skills (`SKILL.md`) for the **Kafka Monitoring App** repository (`com.navis.consumerlagmonitoring`).

## Usage

Clone this repo alongside your kafka-monitoring-app workspace, or add it as a Cursor rules source:

```
.cursor/
├── rules/
│   └── kafka-monitoring-rules.mdc  # Coding conventions, API, configuration
└── skills/
    └── SKILL.md                    # Step-by-step recipes for common tasks
```

## What's Included

**Rules** — Project identity, package structure (11 classes), architecture (scheduled polling + REST), REST API, configuration, key dependencies, build/Docker, entity/domain classes, frontend (static jQuery+Bootstrap), testing, naming conventions.

**Skills** — Add consumer groups, change Kafka broker, add REST endpoints, add static UI pages, modify polling interval, Docker builds, diagnose lag issues, add VOs/DTOs, fix known UI bug.

## Target Repository

- **Repo:** Kafka Monitoring App (standalone consumer lag monitoring web app)
- **Stack:** Java 17, Spring Boot 3.3.3, Gradle 7.5.1, jQuery+Bootstrap
- **Note:** This is standalone — does NOT depend on bimonitor-framework.
