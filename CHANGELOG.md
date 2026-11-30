# Changelog

All notable changes to `qentropyd` will be documented in this file.

## [1.0.0] - 2026-11-30

### Added
- **Hardware & Multi-Endpoint Sources:** `HardwareDeviceEntropySource` (`/dev/hwrng`, USB QRNGs) and `extra_http_sources` multi-endpoint support.
- **Observability & Automation:** Grafana dashboard (`deploy/grafana/qentropyd-dashboard.json`), Prometheus alert rules (`deploy/prometheus/qentropyd-alerts.yml`), `--json` CLI output for `test-sources` and `self-check`, and `.github/dependabot.yml`.
- **Multi-Source Quantum Entropy Ingestion:** Async optical QRNG client (`AnuApiEntropySource` supporting ANU/LfD/JSON) and Qiskit Hadamard-gate ($H^{\otimes n}$) quantum circuit QRNG (`QiskitQrngEntropySource`).
- **Cryptographic XOR Mixer:** Concurrent `MultiSourceXorMixer` with per-source health tracking and configurable `min_healthy_sources`.
- **NIST SP 800-90B Continuous Health Tests:** Repetition Count Test (byte + bit level) and Adaptive Proportion Test.
- **NIST SP 800-22 Statistical Suite:** Monobit, Block Frequency, Runs, Longest Run of Ones, and Discrete Fourier Transform (FFT) tests.
- **Linux Kernel RNG Sink:** `paranoid` unprivileged `/dev/urandom` write mode and `credit` `ioctl(RNDADDENTROPY)` mode.
- **Daemon & Hardening:** Fail-closed circuit breaker, `SIGTERM`/`SIGINT`/`SIGHUP` handling, `syslog`/`journald` alerting, Prometheus `/metrics` exporter, CLI (`run`, `self-check`, `test-sources`, `validate-config`), and hardened `systemd` units.

### Changed
- Upgraded minimum dependency bounds to modern 2.x/latest releases (`qiskit>=2.0.0`, `numpy>=2.0.0`, `scipy>=1.14.0`, `pydantic>=2.10.0`, `httpx>=0.28.0`, `PyYAML>=6.0.2`, `pytest>=8.4.0`, `ruff>=0.9.0`, `mypy>=1.15.0`) and expanded CI matrix to Python 3.11, 3.12, and 3.13.
