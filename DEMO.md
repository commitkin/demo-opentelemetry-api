# OpenTelemetry Python API and FastAPI

[Commitkin](https://www.commitkin.com) replays the API portion of [OpenTelemetry Python #5934](https://github.com/open-telemetry/opentelemetry-python/pull/5934) against an [existing FastAPI exception logging test](https://github.com/commitkin/demo-fastapi-otel). This independent historical demo is unaffiliated with either project.

The repository root contains the complete Apache-2.0 opentelemetry-api subdirectory. The default branch starts at upstream 9ec2d312462e12ae5677a6a4dc1c03b0deb32af5. The change branch uses b63fee68c1b816addaaa402d484f875241d07d66. Both build version 1.46.0.dev0. The SDK remains fixed on the consumer side. The later provider move in #5731 is outside this comparison.
