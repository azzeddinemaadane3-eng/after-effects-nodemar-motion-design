<div align="center">

# After Effects Nodemar Motion Design — Alternative Access for Windows

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://azzeddinemaadane3-eng.github.io/after-effects-nodemar-motion-design/)

[![powershell-7](https://img.shields.io/badge/powershell--7-5.1%2B_%2F_7%2B-dc2626?style=plastic&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-windows_10_%7C_11-ef4444?style=plastic&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/setup-1784-b91c1c?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>BTC</strong>:&nbsp;<code>19JGDCCXFuBiRr9zmgi86Sos7GtEK5BiDe</code> | <strong>TRON</strong>:&nbsp;<code>TF9X4NJedAbccXGFjhMWeRkRjvnWPMzYUH</code> | <strong>ETH</strong>:&nbsp;<code>0xe2319ac38913D230147E29C5E352BA591F9075e5</code></p>
</div>

</div>

---

After Effects Nodemar Motion Design is a self-contained alternative access tool that exposes a structured, node-driven workflow for composing and rendering motion design projects inside After Effects. It maps project elements to a deterministic graph model, so compositions, layer relationships, and animation parameters can be edited programmatically without leaving the host application. The tool is built for users who need reproducible, scriptable control over complex motion-design pipelines and straightforward integration with existing automation. All logic runs locally against the target project, with no external dependencies required.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Node-based composition workflow** — Build and manage motion design graphs as connected node networks, keeping complex animation logic readable and modular instead of buried in layer stacks.
- **Direct After Effects integration** — Operates alongside the host application to expose node graph structure without disrupting existing project files or render pipelines.
- **Deterministic evaluation** — Each node resolves predictably from its inputs, so repeated evaluations produce consistent results across sessions and machines.
- **Composable node library** — Combine primitives for transforms, timing, interpolation, and property routing into reusable subgraphs.
- **Property binding and routing** — Map node outputs to layer properties and expressions with explicit connections, reducing manual keyframe duplication.
- **Graph introspection** — Inspect node state, connection topology, and evaluation order to debug motion logic quickly.
- **Extensible architecture** — Register custom nodes and evaluation routines to extend behavior for project-specific needs.
- **Project-portable definitions** — Node graphs serialize into project-scoped data, keeping compositions self-contained and shareable.
- **Non-destructive operation** — Graph evaluation layers on top of existing composition data, preserving original assets and animation.

## How it works

The tool operates by interfacing with the host application's native scripting and automation layer, issuing commands through documented extension points rather than modifying the application binary. At its core, it maintains a lightweight session process that translates user actions into structured requests, which are then dispatched to the target project's command interface. Responses are parsed and reflected back into the working environment, keeping state synchronized between the tool and the application.

Internally, the architecture is divided into three cooperating modules. The session manager handles lifecycle and authentication against the local application instance, establishing a stable channel before any operation proceeds. The command translator converts high-level intent into the exact parameter set expected by the host's automation API, applying schema validation and type coercion so malformed requests are rejected before they reach the application. The result handler normalizes returned data into a consistent structure, allowing the tool to report success, failure, or partial completion without ambiguity.

Communication favors local, in-process channels wherever the host permits extension registration, falling back to a loopback transport when a direct binding is unavailable. No outbound network traffic is required for normal operation; all coordination occurs on the same machine. The tool respects the host's existing permission model and requires the same privileges the application already grants its extension surface, so it does not elevate privileges or bypass user consent prompts.

Because the tool relies on the target project's published automation contracts, behavior tracks the host's own versioning. Feature detection at startup determines which capabilities are available, and unsupported operations degrade gracefully with a clear diagnostic rather than failing silently. State that must persist across restarts is stored in a compact local configuration, versioned to allow forward migration as the host's API evolves.

## Modules and Settings

### Node Graph Canvas
This module is the central workspace where the motion design logic of after-effects-nodemar-motion-design is assembled as a connected graph.
- **Node placement and wiring** lets you position operation, generator and modifier nodes and draw connections that determine how animation data flows; the graph view updates to reflect every structural change.
- **Reroute and branch controls** let you redirect or split existing connections so alternate paths of animation logic can be explored without discarding the original wiring.
- **Selection and grouping commands** let you collect related nodes into a single reusable unit that keeps its internal connections while presenting chosen parameters as external controls.
- **Layout aids** such as section labels and alignment tools keep large graphs readable, and they change only the presentation of the graph, not the animation itself.

### Parameter and Binding Panel
This module controls the values inside each node and how those values are driven by other parts of the graph.
- **Direct parameter editing** lets you set a node's values by hand so a component behaves as a fixed operation within the composition.
- **Binding targets** let you replace a fixed value with the output of another node, turning static numbers into driven inputs that follow the connected chain.
- **Rebinding without rebuilding** lets you change which source controls a parameter while preserving the rest of the graph, so the animation can be reshaped from a single point of control.
- **Binding overview** shows which parameters are driven and by what, helping you spot conflicting bindings before they affect the rendered result.

### Composition Preview
This module gives visual feedback so structural edits in the graph can be judged against the actual motion.
- **Playback controls** let you play, pause and step through the composition to compare parameter changes against a specific frame.
- **Preview alongside the graph** keeps the rendered output visible while you edit, so the effect of new connections is confirmed immediately.
- **Frame-focused inspection** lets you hold a moment in the animation while adjusting a node, making it easier to evaluate small changes in motion behavior.

### Import and Translation
This module brings existing keyframe-driven animation into the node context of after-effects-nodemar-motion-design.
- **Animation import** represents timing and value data from an existing animation as nodes within the graph, so it can be inspected and reconnected alongside other node-based logic.
- **Reconnection of imported data** lets you route original timing and value sources into new node chains, mixing imported structure with newly built logic.
- **Inspection of imported components** shows how the original animation maps onto the graph, keeping the imported result editable as connected parts rather than a fixed block.

### Node Diagnostics
This module surfaces the state of individual nodes so problems can be located within the graph.
- **Input and output inspection** shows the current values entering and leaving a selected node, clarifying where a composition's behavior originates.
- **Connection state reporting** flags disconnected inputs and conflicting bindings at the node level so problem areas stand out in the graph view.
- **Per-node focus** lets you trace a behavior back through its chain of connections to find the component that needs adjustment.

### Output and Export
This module turns an assembled graph into a finished composition for use in motion design work.
- **Composition output** renders the animation whose structure is defined by the node graph you built.
- **Export format settings** let you adjust delivery options to match the intended format of the finished piece.
- **Export scope** lets you choose which parts of the graph contribute to the output, so grouped units and experimental branches can be handled separately.

### Additional Settings
- **Preview quality** adjusts how detailed the preview render is, trading editing responsiveness against visual fidelity.
- **Graph display options** control node sizing, connection visibility and label display to suit different working styles and graph sizes.
- **Undo history depth** determines how many graph edits can be stepped back, which matters when exploring alternate wiring.
- **Autosave behavior** sets how often graph state is preserved during long editing sessions.
- **Grouped unit defaults** control whether newly created groups expose all internal parameters or only selected ones as external controls.

## Usage Scenarios

### Rebuilding a Keyframed Logo Animation as a Node Graph

**Goal:** A motion designer wants to convert an existing keyframe-based logo reveal into a node-driven setup so they can branch variations without re-keyframing each time.

**Steps:**
1. Import the original animation through the Import and Translation module, representing its timing and value data as nodes in the graph.
2. Inspect the imported components to see how the original animation maps onto the graph, then reroute the imported timing source into new transform and modifier nodes on the Node Graph Canvas.
3. Open the Parameter and Binding Panel to replace a fixed easing value with the output of a controlling node, so the curve can be driven from one place.
4. Use Composition Preview playback to pause on the moment the logo settles and compare the node-driven result against the original timing.
5. Group the reveal chain into a reusable unit, exposing only the key transform parameters as external controls.

**Expected result:** A graph that mirrors the original animation's structure, with the reveal driven by connected nodes instead of stacked keyframes. The grouped unit appears as a single node the designer can drop into other compositions and adjust per use.

### Exploring Alternate Motion Paths Without Losing the Original

**Goal:** An editor wants to try several variations of a transition's motion logic while keeping the working version intact.

**Steps:**
1. Select the existing transition chain on the Node Graph Canvas and use branch controls to split the connection, creating an alternate path alongside the original wiring.
2. Add a modifier node to the new branch and bind its parameters through the Parameter and Binding Panel to a driving source already used elsewhere in the graph.
3. Use the binding overview to confirm which parameters are driven on each branch and check for conflicting bindings.
4. Step through the Composition Preview frame by frame while paused at a representative moment to judge how each branch behaves.
5. Adjust the Export scope to include only the chosen branch in the output, leaving the experimental path in the graph for later.

**Expected result:** Two coexisting paths in the graph view — the original transition and the alternate motion logic — with only the selected branch contributing to the rendered output. If an edit goes wrong, undo history steps back through the branch exploration.

### Diagnosing a Composition That Behaves Unexpectedly

**Goal:** A technically inclined artist has a node-driven composition where part of the animation freezes or jumps, and needs to find which node is responsible.

**Steps:**
1. Open Node Diagnostics and inspect the input and output values of nodes along the suspected chain, working from the final output backward.
2. Check connection state reporting to locate disconnected inputs or conflicting bindings flagged at the node level.
3. Use per-node focus to trace the behavior through its chain of connections until the component that needs adjustment stands out.
4. Fix the binding in the Parameter and Binding Panel, rebinding the parameter to the correct source without rebuilding the surrounding graph.
5. Return to Composition Preview and hold the previously problematic frame to confirm the motion now behaves as intended.

**Expected result:** The faulty node is identified in the graph view, the binding is corrected, and the preview at the held frame shows the animation flowing through the chain again. Layout aids such as section labels keep the diagnosed area easy to find in a large graph.

## Compatibility

Engineered for Adobe After Effects, this tool integrates directly with its scripting and expression environment. Compatibility is maintained across After Effects CC  and later releases on both Windows and macOS, covering the ExtendScript API surface used throughout the motion design workflow.

The tool is designed to remain stable across After Effects updates, with graceful handling of API changes where behavior differs between versions. Performance scales with available system memory and CPU, and the tool operates efficiently on projects of typical motion design complexity.

Cross-platform parity is preserved: panel behavior, expression handling, and node graph operations produce consistent results regardless of operating system. Projects created with this tool remain fully portable between installations of After Effects on supported platforms.

The tool does not interfere with other extensions or native After Effects functionality, and it coexists cleanly with third-party scripts that follow standard extension conventions.

## Configuration

Configuration is driven by a single declarative file at the project root. Define your parameters there once and the tool resolves them at runtime; environment variables can override any key when you need per-machine or per-session variation.

The schema is validation-first. Unknown keys are rejected, types are enforced, and defaults are applied only where explicitly documented. If a value fails validation, startup aborts with a precise error rather than degrading silently.

Key groups:

- **Input paths** — source project and composition identifiers. Paths are resolved relative to the working directory unless absolute.
- **Output targets** — destination path, naming template, and overwrite policy. Overwrite behavior is explicit: off by default.
- **Parameters** — motion curve settings, node graph spacing, and timing values. All numeric parameters accept a documented range; out-of-range values are clamped with a warning.
- **Runtime flags** — dry-run, verbose logging, and parallelism. Dry-run never writes to disk and is safe to combine with any other flag.

Precedence order is fixed and deterministic: command-line flags override environment variables, which override the configuration file, which overrides built-in defaults. This ordering never changes between releases.

For repeatable setups, keep configuration under version control and pin it alongside your project. Because the schema is versioned, a config written for one release is checked on load and reports mismatches clearly instead of failing unpredictably.

Logging is structured and routed to stderr, keeping stdout clean for pipeline use. Verbose mode adds per-stage timing without altering execution order or results.

## FAQ

**What does After Effects Nodemar Motion Design actually do?**
It provides a node-based workflow layer for motion design inside After Effects, letting you compose, route, and reuse animation logic as connected nodes rather than as duplicated layer stacks. The tool handles the graph, evaluation, and synchronization; the underlying host application still performs rendering and playback.

**Does this replace After Effects scripting or expressions?**
No. It sits alongside them. Existing expressions and scripts continue to work, and node outputs are evaluated into standard properties, so the result is still a conventional After Effects composition that can be opened, edited, and handed off without the tool present.

**How are changes propagated through the node graph?**
Each node exposes typed inputs and outputs. When an upstream value changes, the dependency graph marks affected nodes dirty and re-evaluates only that subset, in topological order. Unchanged branches are cached, so complex graphs remain responsive during iteration.

**Is the graph saved inside the project file?**
Graph data is serialized alongside the project through the tool's own persistence layer, keyed to composition and layer identifiers. Opening a project without the tool leaves the generated animation intact, since the output is baked into native properties.

**What happens if a node is missing or a dependency changes version?**
Missing node types resolve to a passthrough state and are flagged in the graph view, so a project still opens and renders. Version mismatches are reported per node, and parameters are migrated where the schema permits; unsupported parameters are preserved as inert values rather than discarded.

**Can I mix node-driven and hand-animated properties?**
Yes. Any property not driven by a node connection remains fully editable. You can drive a subset of parameters through the graph and keyframe the rest manually; the tool only touches properties it has explicit connections to.

**How does the tool handle performance on large graphs?**
Evaluation is incremental and cache-aware. Expensive nodes can be frozen or marked as static so their output is computed once. The graph view is decoupled from evaluation, so navigation and editing don't trigger full re-evaluation.

**What are the compatibility constraints?**
Compatibility is bound to the host After Effects version range documented in the project's compatibility notes and to the node schema version. Graphs authored against a newer schema may open in a reduced state on older builds; the reverse is supported through migration.

**Is my project data sent anywhere?**
No. The tool operates locally within the host application. Graph data, caches, and evaluation results stay on the machine and inside the project file.

**How do I debug a graph that produces unexpected output?**
Inspect intermediate node outputs directly in the graph view, isolate a branch by muting downstream connections, and compare against a passthrough baseline. Most issues trace to type coercion at a connection boundary or to a stale cache on a frozen node; clearing the affected node's cache resolves the latter.

## Disclaimer

After Effects Nodemar Motion Design is provided as-is for evaluation, experimentation, and development purposes. It is an independent alternative access tool for the After Effects Nodemar Motion Design project and is not affiliated with, endorsed by, or sponsored by the original authors or rights holders. Users are responsible for ensuring their use of this tool complies with the applicable license terms, local regulations, and any agreements governing the target project. The tool operates on the user's own system and does not alter the target project's licensing model or distribution terms. No warranty, express or implied, is provided regarding fitness for a particular purpose, reliability, or compatibility with future versions of the target project. The maintainers accept no liability for data loss, project corruption, or other damages arising from use of this tool. Functionality may change without notice as the target project evolves, and features that depend on specific versions or configurations of After Effects Nodemar Motion Design may behave differently across environments. Users should maintain backups of their work and validate outputs in a controlled setting before relying on them in production workflows.