# Orbit Logging OpenTelemetry: development

This package exports one explicitly selected `orbit-logging` logger through an isolated
OpenTelemetry Logs SDK provider. Core and the provider-neutral logging contract remain separate
from OTLP transport and collector configuration.

## Local setup and checks

From a workspace checkout containing `orbit-core`, `orbit-logging`, and this repository:

```bash
python -m pip install -e ../orbit-core -e ../orbit-logging
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0,<85'
pip-audit --skip-editable --progress-spinner off
python -m build
```

Hosted CI runs these checks on CPython 3.11–3.14 and builds both wheel and source distribution.
Tests use the OpenTelemetry in-memory exporter and do not require an OTLP collector, credentials,
or external telemetry service.

## Change guidance

- Keep the SDK provider, batch processor, exporter, and handler owned by the plugin; do not install
  or mutate a process-global logger provider or attach to the root logger unless a caller explicitly
  selects it.
- Preserve bounded export timeouts and message bodies. Keep exception messages and stack traces
  out of exported records, and retain the caller's responsibility to redact sensitive log text.
- Keep service/request/correlation/trace/span context allowlisted and preserve task-bound trace
  context behavior.
- Test startup, shutdown, cancellation, flush timeout, handler removal, and exporter failure with
  deterministic SDK fakes or the in-memory exporter.
- Keep OTLP HTTP and gRPC exporters as optional extras. The application owns endpoint, TLS,
  credentials, and exporter configuration; the adapter does not configure instrumentation,
  sampling, collector pipelines, or retry policy.
- Update the README, architecture, operations, security, and changelog when exported fields,
  redaction, timeout, queue, or lifecycle behavior changes.

## Release readiness

Before publication, align the alpha version and supported Python 3.11–3.14 range across
`pyproject.toml`, `CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for
the logger adapter, plugin, license, typing marker, and dependency metadata. Confirm that HTTP and
gRPC OTLP exporters remain optional extras and that the capability dependencies remain the declared
Orbit Core and logging contracts.

Review ownership and output semantics against the README. Confirm one isolated provider and one
selected logger, no global provider mutation or implicit root logger handler, bounded batch and
message handling, and off-loop flush/shutdown. The CLI flush action reports exporter acceptance,
not collector ingestion. Check allowlisted Orbit context, active OTel trace context, omission of
exception text/stacks, and application-owned redaction of log messages. Preserve explicit
application ownership of endpoint, TLS, credentials, instrumentation, sampling, collector
pipelines, and exporter retry policy.

Record in-memory exporter results and hosted CI separately from OTLP validation. A provider-backed
release check should identify OTel SDK/exporter versions, HTTP or gRPC transport, collector version
and configuration, TLS/auth setup, queue/flush timeout behavior, and startup/shutdown or cancellation
cases exercised. In-memory tests do not establish collector acceptance or ingestion; state
unverified integrations in release notes.
