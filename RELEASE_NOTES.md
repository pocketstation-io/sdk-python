# PocketStation for Python release notes

## 0.1.9 — 2026-12-11

### Fixed

On macOS, `discover_sources(SourceQuery.kind(SourceKind.APPLICATION))` lists
applications without enumerating microphone devices. The native module uses
Core 1.1.18, and passes each discovery query to Core's source provider before
converting its results for Python. Exact process-set admission and revalidation
also avoid microphone enumeration.

Existing Python APIs and broad source discovery are unchanged. Application
capture still requires the operating system's recording permission; microphone
capture remains an explicit request. This update adds no physical-device,
audio-quality or new platform qualification.

Upgrade without changing your Session declarations:

```console
python -m pip install --upgrade pocketstation==0.1.9
```

## 0.1.8

The native module uses Core 1.1.17. On Windows, application discovery checks
all accessible active playback devices, including non-default virtual outputs.
A failure on one device preserves results from the others. When a process
appears on several devices, playing activity takes precedence over silence.
Exited processes are rejected even when another program retains their handle.

The existing Python APIs are unchanged. Physical Wave Link validation remains
unavailable; this release does not claim compatibility with every audio driver.

## 0.1.7

The native module uses published Core 1.1.16 and Relay Connector 0.1.6.
Synchronous and asyncio APIs add immutable observed process instances,
discovery, and `Session.capture_process_set()`. Select 1–32 original processes
and route their existing `SourceOutput` to the same Session destinations.
Process start times preserve the full unsigned 64-bit range as Python integers.

Exact process-set acquisition requires macOS 26 or newer. Other platforms and
unsupported builds return `capture.unsupported`. Remaining original members
may continue after another exits, but replacement processes are never followed.
Losing all originals fails explicitly; renewed membership requires a new Session.
No microphone, wider application selection or system-audio fallback is added.

Ordinary wheels continue to omit the portable AEC engine and retain ABI3
compatibility with CPython 3.11 and newer. Distribution qualification remains
separate from earlier same-host capture and generated-PCM evidence; this entry
does not establish a new hardware, platform or acoustic result.

## 0.1.6 — 2026-10-06

This version adds Core-owned live audio history and finalized
recording clips. Declare `Session.audio_history()`, route selected sources with
`retain_audio()`, and use `pocketstation.recording` to read owned WAV bytes and
exact source, stem, clock and sample provenance. Default retention is 30 seconds,
16 MiB of PCM and 4096 buffers shared across the selected stems. Missing,
expired and not-yet-captured context are explicit errors. Asyncio reads run on
worker threads; the application controls concurrent read requests. See the
[recording guide](docs/guides/recording-clips.md).

This version targets Core 1.1.13. It exposes the optional portable
echo processor through `Session.echo_cancel()` and exact output-device native
processing through `Session.native_aec()`. Native processing is a separate
request, does not require the portable engine, and fails at Session start when
the opened route cannot attest active processing. Both declarations reject a
second AEC stage on the same microphone. Default wheels omit the portable
engine; enabled builds include it explicitly.

Installed macOS artifacts passed the controlled-PCM Lab workflow; this result
establishes no physical acoustic or automatic native-AEC claim.
Native macOS/Linux AEC routes remain unavailable,
and Windows acoustic qualification remains in progress.

## 0.1.5

Control-plane clients now expose the complete readable invitation lifecycle in
both synchronous and asyncio code: create a public or private exact-bus
invitation, inspect it without consuming access, and redeem it once through an
explicit POST. Private URL fragments redact themselves unless the application
calls `expose_url()` or `expose_secret()`. Relay helpers prefer the readable
share alias and preserve the same visibility, expiry, and redaction behavior.

The installed `pocketstation-demo` command now discovers Relay endpoints from
one control-plane URL, creates separate application and microphone invitation
links, waits for both receiver subscriptions, and stops after a finite selected
duration. Its optional JSON Lines output is intended for ephemeral automation
and explicitly exposes private invitation URLs. Its final line contains no
capability and reports exact recording Source identities, Session termination,
per-stem recording outcomes, Relay publication outcomes, and available
drop/discontinuity observations.

This version uses released PocketStation Core 1.1.11 and Relay Connector 0.1.5.
The package includes complete typing, license/notice metadata, and standalone
source-distribution inputs. Native qualification covers six targets and 22
CPython runtime combinations, with separate source rebuild and uninstall
checks. Wheels retain dependency notices and describe their own bundled
component licenses. Publication selects the exact qualified artifact hashes;
registry availability is recorded on PyPI and GitHub Releases.

## 0.1.4 — 2026-09-04

Capture the complete desktop output mix with the same Python Session used for
selected applications and microphones:

```python
session = pocketstation.Session()
system_audio = session.capture(pocketstation.Source.system_audio())
system_audio.send(session.polled_audio())
```

Use `Source.application(...)` when the user selected one application. Use
`Source.system_audio()` when the workflow intentionally needs every sound
playing through the computer. Both preserve source and stem identity for
iteration, Connectors, Relay, and recording.

This release uses PocketStation Core 1.1.9 and Relay Connector 0.1.5.

```console
python -m pip install --upgrade pocketstation==0.1.4
```

## 0.1.3 — 2026-09-03

Configure route delivery with one consistent set of names across Python and
the native runtime.

### Added

Advanced integrations can now configure `RouteSettings` as accepted media plus
a separate `DeliveryPolicy`. Connector, Endpoint, and signal-subscription APIs
accept the clearer `route_settings=` keyword. Runtime metrics expose
`RouteObservability`, `RouteLatencyMeasurement`, `RouteDeliveryMetrics`, and
`SignalQueueMetrics`.

Session operator metrics expose aggregate input delivery through
`input_delivery`, with per-port detail in `input_ports`.

This release uses PocketStation Core 1.1.7, which keeps concurrent queue-depth
observations within the configured route capacity, and Relay Connector 0.1.5.

### Changed

Connector, Endpoint, Operator, subscription, and observation APIs now use the
same route-settings vocabulary.

```console
python -m pip install --upgrade pocketstation==0.1.3
```

## 0.1.2 — 2026-09-01

Capture code can now send source-aware audio to an external system through one
function or one focused Python class.

This is the first PocketStation release published to PyPI.

### Create a Connector

Use `Connector(send=...)` when the destination is already open:

```python
async def send_audio(frame):
    await socket.send(frame.samples)


destination = pocketstation.aio.Connector(send=send_audio)
application.send_to(destination)
```

Subclass `pocketstation.Connector` for a synchronous destination or
`pocketstation.aio.Connector` for an asynchronous provider. The class owns its
provider connection. PocketStation owns route delivery, source and stem
identity, delivery observations, drain, abort, and joined shutdown.

```python
class WebSocketConnector(pocketstation.aio.Connector):
    def __init__(self, url, token):
        self.url, self.token = url, token

    async def start(self):
        self.socket = await connect(
            self.url,
            additional_headers={"Authorization": f"Bearer {self.token}"},
        )

    async def send(self, frame):
        await self.socket.send(frame.samples)

    async def stop(self):
        await self.socket.close()
```

One Connector object can receive several stems through one provider lifecycle.
Create another object when a backup or second destination needs its own queue,
failure, and shutdown outcome.

### Operate capture safely

The guides now show how to inspect microphone permission without prompting,
persist a discovered source only for its reported scope, recover after a
process or device disappears, reject ambiguous application matches, and make
fallback and provider retry policy explicit.

### Upgrade

```console
python -m pip install --upgrade pocketstation==0.1.2
```

Python Connectors run outside native realtime partitions, but each frame still
enters the Python interpreter. Use a native Connector when that cost
is not appropriate for the destination.

## 0.1.1 — 2026-09-01

This version was tagged on GitHub but was not published to PyPI. Its changes are
included in 0.1.2.

## 0.1.0 — 2026-08-31

Capture, inspect, and route live desktop audio.

PocketStation for Python captures one desktop application and an optional
microphone as independent live stems. A single native Session can send those
stems to Python model code, PocketStation Relay, and a multistem recording
without mixing their source identities.

### Added

The first release includes:

- synchronous and asyncio Session APIs;
- exact application selection and default-microphone capture;
- 10 ms and 20 ms audio profiles;
- audio and typed-signal streams with explicit queue capacities;
- Python-authored Sources, Operators, Connectors, and Endpoints;
- application-owned PCM input and generated-audio output cancellation;
- provider-neutral voice composition with revisable transcripts;
- Relay publication and short-lived browser invitations; and
- source-aware multistem recording with structured outcomes.

The package uses PocketStation Core for capture, routing, timing, recording,
and lifecycle. Python provider work runs on off-realtime workers and
does not execute on native capture callbacks.

### Voice interruption example

`examples/debug_voice_ai.py` connects a physical microphone directly to OpenAI
Realtime, routes generated speech through the normal Session audio stream, and
records microphone input, generated output, and browser playback separately.
The resulting timeline distinguishes provider cancellation from Core output
cancellation and receiver delivery.

The current receiver does not acknowledge the exact sample played through a
loudspeaker. PocketStation therefore reports acoustic hearing and exact
provider-history truncation as unavailable instead of inferring them.

### Supported and qualified environments

- macOS Apple silicon has installed-wheel evidence for application capture,
  physical microphone input, the 10 ms voice configuration, Relay, Chromium, and
  multistem recording.
- Linux and Windows have Core application-selection and 10 ms capture evidence.
  Installed Python distributions are qualified separately by the release
  workflow.
- Python reports Windows microphone permission as `NOT_OBSERVABLE` before
  capture. Opening the microphone remains authoritative and returns its real
  startup outcome. This avoids an unsafe repeated WinRT query in Core 1.1.4.
- WAN and TURN behavior are not yet qualified.

### Distribution

This version was tagged on GitHub but was not published to PyPI. Its package
features are included in 0.1.2.
