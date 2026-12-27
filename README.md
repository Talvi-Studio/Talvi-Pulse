# Talvi Pulse

**Performance monitoring. Transparent telemetry.**

Talvi Pulse is a source-available performance monitoring and telemetry worker developed by Talvi Studio for Talvi Launcher.

The project is designed to collect and analyze application performance metrics independently of the monitored application, without requiring Minecraft modifications, Java agents, or code injection.

## Development status

Talvi Pulse is currently in early development. Its architecture, supported metrics, and telemetry protocol are subject to change.

## Purpose

Talvi Pulse is designed to:

- Monitor game and application performance.
- Identify performance bottlenecks and resource usage patterns.
- Assist content creators in identifying performance issues.
- Provide a foundation for adaptive memory allocation.
- Help improve the stability and performance of the Talvi ecosystem.

## Architecture

Talvi Pulse is written in Rust and designed to operate as an independent native worker.

Unlike conventional Minecraft monitoring mods, Pulse is intended to operate independently of Minecraft versions and mod loaders.

The worker is separated from Talvi Launcher and its server infrastructure. This repository does not contain launcher source code, backend implementations, authentication credentials, or private infrastructure configurations.

## Planned metrics

- CPU utilization
- Process memory usage
- JVM heap utilization
- Garbage collection activity
- GPU utilization
- Video memory usage
- Frame rate and frame times
- Disk activity
- Application startup time
- Session duration
- Abnormal application termination

Metric availability may depend on the operating system, hardware, graphics API, and Java runtime.

Unavailable metrics must be reported as unavailable rather than replaced with estimated or fabricated values.

## Privacy and transparency

Talvi Pulse is built around the principle that users should be able to understand and verify what information is collected about them.

The following principles guide its development:

- Users must be able to inspect collected telemetry.
- Telemetry transmission requires explicit user consent.
- Local telemetry collection and remote transmission are independently configurable.
- Local telemetry files are deleted after confirmed server receipt by default, unless the user chooses to retain them.
- Users must be able to access, export, and request deletion of their stored telemetry.
- Only explicitly defined and documented telemetry fields may be transmitted.

Talvi Pulse is not intended to collect:

- Passwords or authentication credentials
- Personal documents
- Chat messages
- Keystrokes
- Screenshots
- World contents
- Hardware serial numbers
- MAC addresses
- Personal file paths
- Unrelated application activity

## Why is the source code public?

The source code is published to enable independent verification of Talvi Pulse's behavior.

Users, developers, and security researchers are encouraged to inspect its implementation, verify its data collection practices, and report potential privacy, security, or performance issues.

Transparency should be verifiable rather than dependent on trust alone.

## Security

Security research and independent audits are welcome.

Potential security vulnerabilities and privacy concerns may be reported to:

**dsclusv@gmail.com**

## Contributions

Bug reports, technical discussions, performance investigations, and proposed improvements are welcome through GitHub Issues and Pull Requests.

Contributions must comply with the applicable project license.

## License

Talvi Pulse is distributed under the **Talvi Pulse Source Review License 1.0 (TPSRL-1.0)**.

This is a source-available project, not an open-source project under the Open Source Definition.

The license permits source code inspection, independent auditing, local verification, and contributions. Integration into third-party products, redistribution, and commercial exploitation require prior written authorization, except where expressly permitted by the license.

See [LICENSE](LICENSE) for the complete terms.

## About

Developed and maintained by **Talvi Studio**.

Copyright © 2026 Talvi Studio. All rights reserved.
