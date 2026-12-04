---
name: ea-uml-modeling
description: UML/EA modeling knowledge for working with the enterprise-architect MCP server's tools (create_element, create_connector, create_diagram, add_element_to_diagram, create_diagram_link, set_tagged_value, update_element, get_package_tree, search_elements, etc.) against a Sparx Enterprise Architect model. Covers which UML relationship to model with which connector type, how to structure packages/elements/diagrams, when to use a stereotype vs. a tagged value vs. a plain attribute, and step-by-step tool sequences for common modeling tasks. Use this skill whenever creating, editing, or discussing packages, elements, connectors, or diagrams through the enterprise-architect tools — even if the user just says "add a class", "model the relationship between X and Y", "create a diagram for this package", or describes a modeling task without naming UML terms explicitly. Also use it when the user wants to start a brand-new, empty EA model rather than open an existing one (see "Starting a new EA model from the bundled template"). Does not cover EA COM/API quirks (sequential write calls, the Aggregation/Composition marker workaround, known API limitations) — that's in the server's own ServerInstructions, delivered automatically at connection time; don't duplicate it here.
---

# EA/UML modeling with enterprise-architect

This skill supplies the modeling judgment the enterprise-architect tools themselves can't express — the tools let you create any
connector between any two elements, but only some of those combinations are semantically correct UML. Use this
skill to decide *what* to model, not *how* to call a given tool (tool parameter shapes are in each tool's own
description).

## Prerequisite: the EaServer process must be running

The `enterprise-architect` MCP server (`MDD4All.MCP4EA.Server.exe`, launched by the MCP client per `.mcp.json`) is only a thin
HTTP client — it holds no EA COM session itself. All actual EA automation happens in a **separate** process,
`MDD4All.MCP4EA.EaServer.exe`, which the MCP server talks to over HTTP (`--ea-server-url`, default
`http://localhost:5295`). If that process isn't running (or is running but bound to the wrong port/without a
project directory), every tool call that touches the model — including `open_project` — fails with a message
that looks like a COM/DCOM error (e.g. "Der RPC-Server ist nicht verfügbar" / "RPC server unavailable", or a
connection-refused error), which is easy to misdiagnose as an EA installation or COM registration problem when
the real cause is simply that EaServer isn't up.

Before any modeling work, confirm EaServer is listening (e.g. check for a `MDD4All.MCP4EA.EaServer` process, or
that its port has a listener) and start it if not. Launching the raw `.exe` with no arguments is **not**
equivalent to running it — it silently binds to Kestrel's default port (5000) with no project directory
configured, which the MCP client (expecting port 5295) can't reach either. Use the same arguments as
`Properties/launchSettings.json`'s `commandLineArgs`, e.g.:

```
MDD4All.MCP4EA.EaServer.exe --project-directory "<path to the folder containing the .eap/.eapx file>" --urls http://localhost:5295
```

If EaServer needs to be rebuilt (e.g. after a source change), stop the running process first — the build fails
with a file-lock error otherwise, since the `.exe` it's trying to overwrite is in use — then rebuild and restart
it the same way. After restarting, an `open_project` call (or equivalent) is a good first check that the new
process is actually reachable before proceeding with modeling.

## Starting a new EA model from the bundled template

If the user wants to start modeling in a brand-new, empty EA project rather than open an existing
`.eap`/`.eapx` file, don't try to have `open_project` create one from nothing — there is no
"create a new project" tool. Instead copy the blank template this plugin bundles at
`${CLAUDE_PLUGIN_ROOT}/templates/Empty.eapx`:

```powershell
Copy-Item "${CLAUDE_PLUGIN_ROOT}\templates\Empty.eapx" "<target folder>\<ModelName>.eapx"
```

Then:
1. Point `MCP4EA_PROJECT_DIRECTORY` at `<target folder>` and (re)start EaServer against it — or, if
   EaServer is already running against a different project directory, restart it pointed at the new
   folder (see "Prerequisite" above) — then call `open_project` with `<ModelName>.eapx`.
2. The template is a genuinely empty EA repository: it has root/"Model" packages but nothing under
   them. Root packages cannot directly hold elements or diagrams (only child packages can), so create
   at least one child package (`create_package`) before attempting to create any element or diagram —
   an `AddNew`/`Update` against a root package for anything other than a package will fail.

## Relationship semantics

EA connectors map onto standard UML relationship types. Picking the right one matters because it's what the
diagram communicates to a human reader — get it wrong and the model is technically valid but says the wrong
thing. For every relationship type below, the `Client` end (as EA's API calls it) is the connector's *source*,
`Supplier` is the *target* — pass those as source/target when calling `create_connector`.

| Relationship | Connector `Type` | Client (source) | Supplier (target) | Models | Example |
|---|---|---|---|---|---|
| Association | `Association` | either end | either end | A general structural link — one classifier references or knows about another. No ownership implied. | `Order` references `Customer` |
| Aggregation | `Aggregation` | the part | the whole | "Has-a", but the part can outlive the whole and be shared by several wholes. Weak ownership. | `Department` has `Employee`s |
| Composition | `Aggregation` + end marker | the part | the whole | Strong "has-a": the whole exclusively owns the part, and the part's lifecycle ends with the whole's. EA has no separate Composition type — see ServerInstructions for the marker mechanics. | `Order` has `OrderLine`s |
| Generalization | `Generalization` | the subclass | the superclass | "Is-a" / inheritance. Arrow (hollow triangle) points at the more general classifier. | `Car` generalizes to `Vehicle` |
| Realization | `Realization` (confirmed against EA's own connector-type help topic — American spelling, not `Realisation`) | the implementing class | the interface | A classifier implements the contract defined by an interface. | `FileLogger` realizes `ILogger` |
| Dependency | `Dependency` | the dependent element | the element depended on | A weaker, often transient "uses" relationship that isn't structural — e.g. one class's method signature mentions another class's type. | `OrderController` depends on `OrderDto` |

Rules of thumb for picking between the close ones:
- **Association vs. Dependency**: if the relationship is a persistent structural reference (a field, a stored
  pointer), it's an Association. If it's a fleeting usage (a parameter type, a local variable, a return type),
  it's a Dependency.
- **Aggregation vs. Composition**: ask "if the whole is deleted, does the part still make sense on its own, or
  could it belong to something else?" If yes → Aggregation. If the part is meaningless outside the whole and
  nothing else references it → Composition.
- **Generalization vs. Realization**: Generalization is for concrete inheritance between classes (or between
  interfaces). Realization is specifically "class implements interface."

## Setting an Aggregation/Composition connector's Direction

The connector-level `Direction` shown in the EA GUI (`Source -> Destination`, `Destination -> Source`,
`Bi-Directional`, `Unspecified`) is freely settable via `update_connector`'s `direction` field for most connector
types, **but not for Aggregation/Composition**: EA computes the displayed Direction for those from each end's
`Navigable` property (`"Unspecified"`, `"Navigable"`, `"Non-Navigable"`) rather than persisting a directly-set
`Connector.Direction`. Calling `update_connector(direction: "Unspecified")` on a Composition connector *appears*
to work — a read immediately afterward echoes back `"Unspecified"` — but the change only lives in the current
in-memory cache; a genuine reload (reopening the project, or the GUI refreshing from disk) reverts it to whatever
Direction the Type + end-Aggregation-marker combination naturally computes to (typically `Destination -> Source`
for a part→whole Composition). This is easy to misdiagnose as a caching bug rather than the wrong property.

To make a Composition/Aggregation connector's Direction actually stick, set `navigable` via
`update_connector_end` instead — typically on the `Source` end (the part/Client end):

```
update_connector_end(connectorGuid, end: "Source", navigable: "Unspecified")
```

Verify with a real reopen (`open_project` again, or an equivalent full reload), not just an immediate re-read —
an immediate re-read of a `direction`-only change would falsely look correct too.

## Structuring packages, elements, and diagrams

A model is a tree of packages; diagrams and elements live inside packages, and diagrams only hold *references* to
elements/connectors (an element can be on zero, one, or many diagrams, or none at all). Keep this in mind when
deciding where things go:

- **Package structure**: group by architectural layer or business domain, whichever the rest of the model
  already uses — check `get_package_tree` before inventing a new top-level grouping. A package with more than
  roughly 15-20 elements on a single diagram usually reads better split into sub-packages with one diagram each,
  rather than one dense diagram.
- **Nested elements (`ParentID`) vs. separate elements plus a connector**: nesting one element under another
  (via `create_element`'s `parentGuid`, `add_embedded_element`, or re-parenting through `update_element`) means
  "this only exists as part of its parent's internal structure" — appropriate for Ports, ActionPins, or a
  genuinely inseparable internal part. For anything a reader would want to find, reuse, or reference on its own
  (most classes, most domain objects), keep it as a sibling element under the package and connect it with an
  Association/Aggregation/Composition connector instead. Over-nesting makes elements hard to locate later.
- **One diagram isn't the whole model**: it's fine, and normal, for a package to have several diagrams each
  showing a different slice (e.g. one for the static structure, one for a specific scenario). Don't force
  everything onto a single diagram just because it's the first one created.

## Stereotypes vs. tagged values vs. attributes

These are three different ways to attach information to a model element, and choosing the wrong one is a common
modeling mistake:

- **Stereotype** — classifies *what kind of thing* this element or connector fundamentally is, within a
  profile (e.g. `«entity»`, `«boundary»`, `«interface»`, `«trace»`). It changes how the element is labeled and
  often how it renders. Use a stereotype when the classification is something every instance of "this kind of
  element" would share and should be visually obvious.
- **Tagged value** — a single named property attached to *this specific* element/connector instance, for
  metadata that isn't part of the classifier's own data (e.g. `author`, `reviewStatus`, a requirement-traceability
  ID, a version number). Use `set_tagged_value` / `set_connector_tagged_value` for cross-cutting bookkeeping that
  isn't really part of the domain model itself.
- **Attribute** — an actual structural feature of the classifier — something an instance would really hold at
  runtime (`Customer.Name`, `Order.Total`). Use `add_attribute` when the property genuinely belongs to the
  domain model, not the modeling process around it.

If you're unsure, check how similar elements elsewhere in the model already do it (`search_elements`,
`find_element_usages`) rather than introducing a new convention.

**`SubType` is a fourth, narrower mechanism**, distinct from all three above: a numeric field that qualifies
`Type` itself for element kinds where one `Type` string covers several visually/behaviorally different variants -
not a way to attach arbitrary information, and not something most elements need at all (0/unset is correct for
the overwhelming majority). Set it via `create_element`'s or `update_element`'s `subType` parameter; read it back
as `SubType` on the returned `ElementInfo`. Its meaning is entirely dependent on `Type` and comes from EA's own
documentation, not something to infer - the ones seen so far: `StateNode` (`100` = ActivityInitial, `101` =
ActivityFinal), `Class` (`1` = Parameterised, `2` = Instantiated, `3` = Both, `17` = Association Class - the
latter can't actually be created this way per EA's own docs, only through the GUI), `Activity`/composite elements
(`8` = composite, applies to Use Cases too), `Event` (`0` = Receiver, `1` = Sender), `Note` (`1` = linked to
connector, `2` = Constraint linked to connector), `Synchronization` (`0` = Horizontal, `1` = Vertical). Don't
guess a value for a `Type`/scenario not covered above - ask or look it up rather than assuming a pattern holds.

## Instance-level modeling: Object elements and RunState

Everything above is *classifier*-level modeling (classes, interfaces, their attributes and relationships). UML
also has an *instance* level — object diagrams showing concrete data — and it uses different mechanics:

- **Element type is `"Object"`**, not `"Class"`. Create it with `create_element(type: "Object", ...)`, in
  whatever package holds the instance data (doesn't have to be the same package as the classifier).
- **Set `classifierId`** (via `update_element`) to the classifier's `ElementId` (the integer from
  `create_element`'s own response, not the GUID) to type the object as an instance of that class - e.g. an
  Object instantiating `Person` gets `classifierId` set to `Person`'s element ID. EA then renders the object's
  header as `<name>: <ClassifierName>` automatically; this is display-only and doesn't require the name itself
  to encode the type.
- **Instance data goes on RunState, not Attributes.** A classifier's `Attribute` describes a property every
  instance has; an actual instance's *value* for that property is stored as a RunState variable on the Object
  element instead - the field is genuinely different from `Attribute`, not a specialization of it. Set it with
  `set_run_state_value(elementGuid, variable, value, operatorSymbol)` (creates the variable if missing, overwrites
  if present) and remove one with `delete_run_state_value(elementGuid, variable)`. `get_element` includes the
  current RunState variables under `RunStates` on the returned `ElementInfo`. Variable names conventionally match
  the classifier's own attribute names one-to-one (e.g. a `Person` object gets `FirstName`/`LastName`/`BirthDate`
  RunState variables, mirroring `Person`'s own `Attribute`s), though EA does not enforce this - RunState is a
  free-form name/value store, not schema-validated against the classifier's attributes.
- **Object diagram type is `"Object"`** (unlike the class-diagram quirk where `"Logical"` is the real value) -
  `create_diagram(diagramType: "Object", ...)`.
- **Links between objects use `Association`**, not `Aggregation`/`Composition` - the diamond notation is a
  classifier-level concept about the relationship's general kind, not something instance links repeat. Still
  follow the same source/target convention as the underlying classifier relationship (part as source, whole as
  target for a link mirroring a Composition), and still set a `role` via `update_connector_end` matching the
  owning property's name, for the same reason it's done at the classifier level: readability of the rendered
  diagram.
- **Layout**: an object's box grows with however many RunState variables it has (roughly one line each, plus the
  header) - a `Person` object with 3 populated variables needs noticeably more `height` than the same object with
  none, and more than an `Address` object with 4. Size boxes individually rather than reusing one fixed height for
  every object type on the diagram, and re-check with `ea://diagram/{guid}/image` since a too-short box just
  clips the last variable rather than erroring. Whole-object layout otherwise follows the same top-down
  convention as a Composition-based Structure diagram (see "Diagram layout coordinates" below): the whole above,
  the parts below it, not the Generalization/Realization "target above" rule (which doesn't apply here - there's
  no Generalization/Realization between objects).

## Common workflows

Tool names below are the enterprise-architect tool identifiers as exposed to the client (drop the `mcp__plugin_ea-modeling_enterprise-architect__` prefix your
client may add).

**Build a class diagram from scratch:**
1. `create_package` (skip if the target package already exists — check `get_package_tree` first)
2. `create_diagram` (`type: "Logical"` — EA's Automation API uses this name for what the UI calls a Class diagram) inside that package
3. `create_element` for each class/interface, with `parentGuid` set to the *package*, not the diagram — elements
   belong to packages, diagrams only reference them
4. `add_element_to_diagram` for each element you want visible — this step is easy to forget, since creating an
   element never makes it appear anywhere
5. `create_connector` for each relationship (see the semantics table above for `type`/direction), then
   `update_connector_end` if it's a Composition — no extra step needed to show it: a connector appears
   automatically on any diagram where both its elements are already placed. Only use `create_diagram_link` if it
   needs custom routing/styling that differs from the default.

**Add an interface realization between two existing elements:**
1. Find both elements (`search_elements` or `get_package_tree`) rather than guessing GUIDs
2. `create_connector` with the implementing class as source, the interface as target, `type: "Realization"` — it
   shows up automatically on any diagram both elements are already on; `create_diagram_link` is only for custom
   routing/styling

**Re-parent an element (move it under a different element, or un-nest it):**
- `update_element` with `parentGuid` set to the new parent, or `0`/empty to un-nest back to top-level. This only
  changes the structural parent, not which package the element belongs to.

**Add an attribute or operation to an existing class:**
- `add_attribute` / `add_operation` on the element directly. No separate diagram step is needed — any diagram the
  element is already placed on renders its current attributes/operations live, because the diagram only holds a
  reference to the element, not a snapshot of its contents.

## Diagram layout coordinates

`add_element_to_diagram`'s `left`/`top` and `update_diagram_object`'s `left`/`top`/`width`/`height` use EA's own
diagram coordinate system, not screen coordinates: the origin (0,0) is the top-left corner of the page, and Y
grows **negative going down** (a Cartesian axis, not a screen axis — confirmed against actual EA behavior, not
assumption). Concretely:

- `top: 0` is at the very top of the page. An element further down the page needs a **more negative** `top`, not
  a larger positive one — a positive `top` pushes the element *above* the page origin, which can land it outside
  the exportable/visible area entirely (this produced a badly garbled `RenderDiagramImage` export in practice,
  not just a cosmetic offset).
- `height` still subtracts downward from `top` as expected (`bottom = top - height`), so a box's on-page vertical
  extent is `[top - height, top]` — e.g. `top: 0, height: 70` occupies Y 0 down to Y -70.
- To stack elements top-to-bottom by hierarchy depth (shallowest/root elements highest on the page), give the
  shallowest element the **largest** (closest-to-zero, or the only positive) `top`, and give each deeper level a
  **smaller (more negative) `top`** than the level above it — the opposite of what "larger top = lower" would
  suggest if you assumed screen coordinates.
- **Generalization and Realization targets go above, never below.** The element being pointed *at* — a base
  class (Generalization) or an implemented interface (Realization) — always gets a larger (less negative) `top`
  than the element pointing at it, i.e. it renders higher on the page. This isn't just a convention for a single
  base class: it applies exactly the same way when one element has several such targets at once (e.g. a class
  that both extends a base class and realizes multiple interfaces) — put *all* of them in a row above the
  referencing element, never split with some above and some below and never below. Below is a natural-looking but
  wrong choice for interfaces in particular, since a Realization's dashed arrow still points "up" in meaning the
  same way Generalization's solid arrow does, even though there's no natural depth order between several
  unrelated interfaces the way there is between generations of a class hierarchy.
- **Always leave a top margin and a left margin, on every diagram, from the first layout pass** — not just as a
  fix applied after the fact. This is two independent checks, not one: whichever element(s) end up in the
  *topmost row* need `top` less than `0` (e.g. `-50`, not `0`), and whichever element(s) end up in the *leftmost
  column* need `left` greater than `0` (e.g. `50-100`, not `0`) — regardless of what any other element on the
  same diagram is doing. A diagram with several rows/columns (a grid of objects, siblings at the same depth,
  etc.) can easily satisfy one axis while missing the other — e.g. every row already starts at a safe negative
  `top`, but the leftmost *column* still sits at `left: 0` because only the single top-left corner was checked
  instead of the whole edge. Check the actual minimum `left` and minimum `top` across every element being placed,
  not just whichever one happens to be placed first. Starting flush against either edge pins the diagram flush
  against the page border, which crops tight in the exported image and looks visually cramped even when it
  renders correctly. Offset every element on the diagram by the same amount so the whole layout keeps a
  consistent border, rather than margin on one side and none on the other.
- After writing new positions, prefer re-fetching the diagram (`ea://diagram/{guid}/image`) to visually confirm
  before assuming the layout is right — the sign direction is easy to get backwards once, and a wrong sign can
  look like a rendering/caching bug rather than a coordinate bug (it isn't obvious from the numeric values alone
  that they're off-page).

## Before/after checklist for a batch of changes

- Does every newly created element that should be visible actually have an `add_element_to_diagram` call behind
  it? Elements are invisible by default.
- For a connector that needs non-default routing/styling on a diagram, was `create_diagram_link` called? (Plain
  visibility doesn't need it — a connector shows up automatically once both its elements are on the diagram.)
- Do relationship directions match the semantics table — did the *part* end up as source in a Composition, the
  *subclass* as source in a Generalization?
- Is naming consistent with what's already in the model (case, language, prefixes)? Check with `search_elements`
  before inventing a new style.
- For Aggregation/Composition, was the diamond marker actually set via `update_connector_end` — `type:
  "Aggregation"` alone does not produce one (see ServerInstructions for why)?
- If an Aggregation/Composition connector needs a specific Direction (e.g. `Unspecified`), was it set via
  `update_connector_end`'s `navigable` field, not `update_connector`'s `direction` field — see "Setting an
  Aggregation/Composition connector's Direction" above?
- Are stereotypes/tagged values reused from existing usage in the model rather than newly invented ad hoc?
- Does the layout leave both a top margin and a left margin — checked as two separate minimums (lowest `top`
  across every placed element must be negative, lowest `left` must be positive), not just "is the first element
  at `left: 0, top: 0`"? A multi-row/multi-column diagram can pass one axis and still fail the other.
