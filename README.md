# CSIH · Cyber Shark In Home

**From chatbot to inhabitant.**

CSIH is an open-source project building toward a local-first AI home operating system. The goal is to give agents a shared 3D model of the home so they can reason about rooms, understand routines and act within boundaries set by the people who live there.

Imagine a resident asking an agent to cool a sunny room while someone sleeps nearby. The agent could use the floor plan and sensor readings to suggest closing the shades first, explain which rooms would change, then check whether the temperature actually fell. That is the kind of decision we want CSIH to support.

**Available today:** a native macOS simulator. All controls in this release affect virtual devices only. You can explore the home offline without a hub, an API key or access to a real household.

## Roadmap

| Phase | Scope | Status |
| --- | --- | --- |
| 1 · Simulate | Explore a synthetic home in 2D and 3D. Use the Model Context Protocol (MCP) to read device state, propose changes and check the outcome after local review. | Prototype available. Cross-process verification is still open. |
| 2 · Connect | Test Home Assistant integrations, then bridge to HomeKit and support explicitly authorized physical devices. | An isolated Home Assistant lab uses virtual entities. HomeKit and physical control are planned. |
| 3 · Learn | Combine sensor history with resident-controlled memory to suggest actions and explain why they might help. | Planned |
| 4 · Coordinate | Let multiple agents reason about shared spaces, resolve competing requests and adapt routines under household rules. | Long-term vision |

## Try the approval boundary

After connecting an MCP client, enable change requests and ask it to dim the living room light to 35%. Leave the proposal pending and ask for the actual brightness. Reject the proposal and read the light again. Then repeat the experiment and approve it.

The first two reads should show the original brightness. Only the approved change should produce a reading of 35%. This gives agent developers a reproducible way to catch a common error — reporting a requested action as complete before it happens.

## Source distribution

[Download the complete MIT-licensed Swift source](CSIH.zip) and unzip it. Open the extracted CSIH folder in Terminal before running the commands below. The archive includes the Xcode project, build scripts, tests and synthetic layout.

SHA-256 `cc3610445ee76b43e794ef9e38f44ffae76fa43fd1ecbfdce94c368416ce2d0e`

## Quick start

Use macOS 15 or newer with a recent Swift 6 toolchain and Apple Command Line Tools or Xcode. The app builds locally with an ad hoc signature.

```sh
./script/build_and_run.sh --build-only
open dist/CSIH.app
```

Select **Local** for offline commands. The optional ChatGPT mode uses a signed-in Codex client and can send prompts and simulated context online. The optional Home Assistant lab is separate and requires additional dependencies. Neither is needed for the simulator.

The example home is a synthetic grid of six 4 × 4 metre rooms. The 2D and 3D views locate 13 fixtures from the wider catalog of 40 virtual devices. The simulator also includes seven scenes, automation rules, energy estimates and a bilingual interface. Values are illustrative.

## Connect an MCP client

1. Open the MCP panel in CSIH settings. Enable simulated queries for this session. Keep change requests disabled for a read-only trial.
2. Register the built executable as a stdio server. Replace the example path with the absolute path on your Mac.
3. Restart the client session. Ask for a household summary and the brightness of `living.light`.

```toml
[mcp_servers.csih]
command = "/absolute/path/to/CSIH/dist/CSIH.app/Contents/MacOS/CSIH"
args = ["--mcp-stdio"]
```

| Tool | Example arguments | What to check |
| --- | --- | --- |
| `csih_home_summary` | `{}` | Total devices and simulated power |
| `csih_get_device` | `{"device_id":"living.light"}` | Current brightness |
| `csih_request_device` | `{"device_id":"living.light","operation":"brightness","value":35}` | Pending proposal and request ID |
| `csih_request_scene` | `{"scene_id":"movie"}` | Review all proposed changes locally |
| `csih_request_status` | `{"request_id":"<returned UUID>"}` | Actual outcome for that request |

Enable change requests separately to propose a device or scene change. Status queries cannot approve a request. Only the local UI can approve. One proposal can wait at a time, for up to 120 seconds. After approval, compare the recorded outcome with a fresh device read. Repeat with rejection, timeout or a device that goes offline. Never infer execution from a pending response.

## Tests

```sh
./script/test.sh
./script/check_mcp.sh
```

The first command tests the simulator, protocol and review policy. Policy tests inject an in-memory listener so they can run without interprocess messaging. The second starts the packaged stdio server and exercises the actual local message port against a temporary simulated home. Run it in a macOS login session that permits CFMessagePort registration. A restricted host can deny registration even if unit tests pass. The optional `--online` flag uses Codex quota.

### Verification for this snapshot

On Apple silicon with Swift 6.4, the command-line build and local signature check passed. All 81 unit tests passed. The end-to-end MCP check verified the disabled state, then stopped because its test session could not register a CFMessagePort. Live cross-process control remains unverified for this build.

## Privacy and contributions

The MCP bridge shares allowlisted simulation data with local clients in the same login session while enabled. Those clients may send data to a model. Enable access only for trusted sessions. The simulator stores its state in `~/Library/Application Support/CSIH-Demo/`. Keep personal layouts, state, credentials and local build products out of contributions.

For a bug report, include the macOS and Swift versions, a minimal sequence of simulated actions, and the observed and expected states. Changes to tools should include both a successful case and a denied or expired request.

[MIT License](LICENSE)
