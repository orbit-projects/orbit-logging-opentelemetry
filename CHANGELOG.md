# Changelog

## [Unreleased]

### Security

- Reject nonprintable Unicode in OpenTelemetry service and logger names.

### Documentation

- Replace workspace checkout commands and current publication-status text in public guides.
- Serialize manual log flush with shutdown and offload provider cleanup from the event loop.

## 0.1.0a1

- Add opt-in OTel Logs export with a bounded batch processor, isolated provider ownership, and
  allowlisted Orbit request and trace context.
- Exclude exception messages and stacks, cap message bodies, and document exporter and collector
  responsibilities.
- Document the supported Python 3.11–3.14 range.
