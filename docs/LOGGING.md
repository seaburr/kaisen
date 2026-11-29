# Log format

Every Kaisen component logs in the shared PicoPaaS format. The standard and the reasons are documented once, in the PicoPaaS
repo: `docs/OPERATIONS.md`, section "Log format" (canonical code: PicoPaaS `app/logging_setup.py`).

```
2026-10-29T14:03:12.345Z INFO    kaisen.builder [Thread-1] builder.py:213 run_step() message
```

UTC ISO time with milliseconds, level, logger, thread, file:line, function(), message. Where it lives in this repo:

- `service/kaisen/logging_setup.py`: the service (also reformats uvicorn, access lines redacted). `service/tests/test_logging_setup.py`.
- `runtime/boot.py`: the retired standalone runtime image. It ships alone in its image, so it carries a copy of `FORMAT` and
  `ACCESS_FORMAT`; `service/tests/test_runtime_boot.py` fails if the copy drifts from `logging_setup.py`.

Bundle URLs and tokens are never logged (`scrub`). New code uses `logging.getLogger("kaisen.<module>")`, not `print`.
