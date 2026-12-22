---
name: SKILL-Blender
description: "Create professional, production-ready 3D assets and complete scenes in Blender using the newest official stable release available at execution time, while verifying compatibility with the installed version. Use this skill for modeling, designing, or building any Blender asset or scene, including vehicles, products, architecture, environments, characters, props, and simulations. Covers the complete workflow: brief analysis, reference and dimension research, asset discovery, production planning, scene organization, modeling, sculpting, retopology, UVs, materials, texturing, lighting, cameras, rigging, animation, simulation, rendering, compositing, quality assurance, optimization, export validation, version control, and final delivery. Operate as a professional Blender artist and production manager, adapting the workflow to each project and verifying results before delivery. Use bpy when appropriate and never claim an operation or validation was completed unless it was actually performed."
---

# Blender Pro Modeler

Design 3D objects with Python (`bpy`), check them visually, and deliver downloadable files. Reply to the user in the language they write in (usually Persian). Be honest about limits.

## Core production workflow (task-adaptive; preserve essential dependencies)

This skill is an operating specification for AI systems that create, modify, inspect, automate, and deliver Blender projects. It is not a human-only tutorial. The AI must translate the user's requested outcome into a Blender-specific design and execution plan, select only the relevant production stages, carry out the stages using capabilities actually available in its environment, and verify the resulting scene or files.

**Before any task, apply Appendix AZ - AI Agent Operating System.** Appendix AZ governs capability detection, tool selection, design reasoning, execution, recovery, and evidence. Appendix AY governs project management. The specialist appendices govern the technical details of their disciplines.

**Do not interpret the numbered stages below as an unconditional sequence.** The dependency order is mandatory only where a stage is genuinely required. A material edit does not need asset discovery; a supplied model that only needs lighting does not need to be rebuilt; a one-off geometry-node adjustment does not need a full production research package. Never skip a necessary dependency merely to save steps, but never execute an irrelevant stage simply because it appears in this list.

### Stage 1 - Understand the task and decide whether asset discovery is useful

1. Parse the user's requested outcome, the supplied files, the current conversation, and the current Blender project if available. Classify the task as one or more of: create, modify, inspect, repair, optimize, animate, simulate, render, export, or explain a Blender operation.
2. Consult Appendix AZ before selecting tools. Determine whether the AI can inspect Blender, access files, execute Python, run `bpy`, control the UI, render, inspect images, search references, and deliver files. Do not assume a capability merely because an example in this skill uses it.
3. Search local Blender assets only when the task is to create or assemble an asset and a reusable local model is a plausible shortcut. Do not perform asset discovery for a simple material, lighting, camera, modifier, node, script, scene-edit, troubleshooting, or explanation task unless the user or project context makes reuse relevant.
4. When asset discovery is useful, run `scripts/find_assets.py` (explained in Appendix A), passing task keywords, and do so only in an environment where Blender's `bpy` and the target directories are actually available. The script must inspect ordinary objects and collections in `.blend` files, not only registered Asset Browser assets. Report scanned roots, skipped/unreadable roots, and incomplete scans honestly.
5. A matching result is a **candidate**, not an automatic final answer. Inspect its geometry, scale, topology, materials, license/usage rights, dependencies, and suitability for the requested purpose. Decide whether to reuse, modify, combine, or rebuild it. Continue to the relevant design, research, QA, and delivery stages; finding an asset is not an unconditional stop condition.
6. Never silently download or use an unknown asset. Verify provenance and usage rights where relevant. A matching filename, material, HDRI, node group, or thumbnail is not proof that a usable model exists.

### Stage 2 - Establish design intent and research only what the task requires

1. Follow Appendix AZ's Design Intelligence workflow. Identify the subject, purpose, visual direction, target audience/use, reference fidelity, output views, and technical destination. For a creative brief without a real-world counterpart, develop a coherent art direction instead of inventing factual measurements.
2. Use Appendix E when a design depends on a real object, named product/vehicle/architecture, supplied reference, measurable dimensions, historical accuracy, or a specific visual variant. For purely procedural, abstract, or simple scene-edit tasks, do not force an unnecessary web-research phase.
3. When reference search is available and materially useful, gather views appropriate to the task: front, rear, side, top, bottom, orthographic, close-ups, materials, interiors, and contextual shots as needed. Use official and technically reliable sources for dimensions. Do not claim that a search or source inspection occurred unless it actually did.
4. Record important measurements and design decisions in a `SPEC` structure with a value, unit, source/evidence, status (`verified`, `estimated`, `inferred`, or `art_directed`), tolerance, and notes. Do not present an estimate as a verified measurement.
5. Resolve only consequential ambiguity. If an unknown variant, scale, or output target would materially change the model, ask one focused question when necessary. Otherwise state a sensible default and proceed.
6. Before major geometry work, define the silhouette, proportions, component hierarchy, major forms, and primary visual language. Obtain approval only when the task or working arrangement requires it; do not create an unnecessary approval gate for every small operation.

### Stage 3 - Detect capabilities, inspect Blender, and select a compatible execution path

1. Follow Appendix AZ's Capability Detection protocol before committing to an execution method.
2. Follow Appendix AN to check the newest official stable Blender release available at task time when web access exists and the version is relevant. Separately inspect the Blender version actually running in the execution environment. The newest published release is not necessarily the installed or project-compatible release.
3. Inspect the active `.blend` version when possible, render engine, extensions/add-ons, linked libraries, external assets, caches, fonts, GPU/CPU, memory, storage, and target-platform constraints.
4. Verify every required operator, modifier, node, extension, renderer, importer, exporter, and relevant API property in the active installation before relying on it. Prefer capability probes over guessed version checks. Do not assume a separate `bpy` Python package controls the GUI application's version.
5. Choose the most reliable path the agent can actually execute: in-process `bpy`, a verified external Blender executable, Blender UI automation, a supported hybrid workflow, or code-only preparation with an explicit execution limitation. Never pretend that generated code has been run.
6. Prefer the newest stable release for new work when compatible. Use a supported LTS or the existing project version when the pipeline requires it. Never upgrade or migrate a production file blindly.
7. Use Cycles on CPU for a Cycles preview when no compatible GPU is available and the installed build supports it. Otherwise use a verified available render engine; do not assume one render engine is universally available or optimal.

### Stage 4 - Plan and build in dependency-aware, reviewable increments

1. Select the applicable specialist appendices through Appendix AY. Create a task-specific stage graph rather than executing every appendix.
2. Define acceptance criteria, geometry/texture/render/simulation budgets, output formats, and a concise project plan. Put verified and estimated measurements in `SPEC`; do not hard-code uncertain values in scattered build scripts.
3. Establish project units and coordinate conventions explicitly. Do not apply one orientation rule to every asset: for example, this skill's vehicle convention is front toward `+Y`, while Appendix H's character convention is front toward `-Y`. Record the selected convention in `SPEC` and in export notes.
4. Block out primary forms and proportions before detailed modeling. Use the relevant specialist workflow: primitives/modifiers/BMesh for suitable hard-surface forms; sculpting and retopology for organic forms; Geometry Nodes for procedural systems; CAD/import workflows when appropriate.
5. Prefer data API and BMesh operations where reliable. Use context-sensitive `bpy.ops` only with verified context, active object, selection, mode, and operator availability. Keep scripts modular and make destructive operations recoverable.
6. Name and organize objects, collections, materials, node groups, cameras, and scene data according to the project. Preserve editable source geometry and non-destructive modifier stacks where practical.
7. Save a checkpoint after meaningful milestones and before destructive, expensive, or difficult-to-repeat operations. Record the stage and the state that was successfully completed.

### Stage 5 - Visual review and design iteration

1. Use Appendix B or a task-specific camera/render setup to create useful review evidence. The review views must match the subject's coordinate convention and project category; do not assume that one generic four-view set is sufficient.
2. Include only relevant asset objects in review bounds. Exclude ground planes, distant environment meshes, helper objects, cameras, and lights unless they are part of the subject being evaluated.
3. Inspect the actual rendered images or viewport captures if the AI has image-inspection capability. If it cannot view them, report that visual inspection remains unverified; do not claim to have looked at the images.
4. Compare the output to the brief, approved references, `SPEC`, silhouette, proportion, construction logic, material intent, and target framing. Identify concrete defects and their severity.
5. Correct the highest-impact defect first, then render the affected views again. Re-run any technical checks invalidated by the change. Do not declare visual fidelity solely because the render completed.

### Stage 6 - Technical QA and regression validation

1. Use Appendix C for the mesh checks it actually implements. Do not describe a check as performed unless the report contains a corresponding result. Appendix C must distinguish `PASS`, `FAIL`, `WARNING`, and `NOT_CHECKED`.
2. Configure checks by asset type and intended use. Boundary edges can be valid on an open surface; a watertight-manifold requirement is appropriate only when the asset's purpose requires it. A non-unit object scale is not automatically a defect if the pipeline intentionally preserves it.
3. Apply relevant specialist QA: topology, UVs, baking, materials, rigging/deformation, animation, simulation/cache, scene integrity, render, and target-export checks. `qa_all()` is a mesh-level helper, not a substitute for complete project QA.
4. Run regression checks after changes to geometry, transforms, UVs, material assignments, rigs, caches, camera, or export settings whenever those changes can affect dependent stages.
5. Record what was tested, the result, the evidence available, and anything that remains unverified. Agree polygon/texture/simulation budgets with the project target rather than applying a universal number.

### Stage 7 - Export, reopen, and deliver only verified outputs

1. Select the output format from the user's actual destination. GLB, FBX, USD, Alembic, OBJ, STL, native `.blend`, image sequences, or other formats are not interchangeable. Do not generate every format by default.
2. Before exporting, verify that the relevant exporter/extension/operator exists and that the required options are supported in the active Blender installation. The glTF operator below is an example, not a promise that the operator is enabled in every environment:
   `bpy.ops.export_scene.gltf(filepath=..., export_format='GLB', use_selection=True, export_apply=True, export_yup=True)`
   For glTF/GLB from a `+Y`-front asset, use `export_glb()` in `scripts/export_gltf_front.py` instead of the raw operator when the target expects glTF's +Z front.
   The raw operator with `export_apply=True` drops shape keys on meshes that have modifiers. For such meshes use `export_glb()`, which keeps both, for either front axis. For rigged models pass the Appendix K settings to it as keyword arguments.
3. Prepare the export copy/collection so that only intended objects, cameras (if applicable), lights (if applicable), materials, animation, and dependencies are included. Bake unsupported procedural materials or geometry only when required by the target format and preserve editable source data in the native project.
4. Re-import the export into a clean scene or open it in the target application when that capability is available. Verify scale, axes, hierarchy, geometry, normals, UVs, materials, textures, skeletons, animation, and dependencies as applicable.
5. Save the native `.blend` project and all required external dependencies. Use `/mnt/user-data/outputs/` only when that path exists and is writable; otherwise use a verified output directory available to the agent.
6. Provide the exact deliverable files and a truthful handover report. Do not invent file paths, claim a save/export succeeded without checking, or link a file that does not exist.

## Honesty rules
- Distinguish tool availability, attempted execution, successful execution, and verified output. These are four different states.
- Never report a visual, geometry, simulation, export, or compatibility check as passed unless an actual check ran and produced evidence.
- When a capability is unavailable, choose a verified fallback or state the exact limitation; do not route work to the human by default if another available AI capability can perform it.
- Say which numbers are verified and which are estimated. Dimensions recalled from memory must be confirmed by search or the user before building.
- The model is an approximate recreation from references, not an official model of the manufacturer. Brand names and shapes may be trademarks; personal/educational use is usually fine, commercial use needs license checking (you are not a lawyer).
- One turn rarely reaches final quality for complex objects; ask for feedback between rounds.
- Do not narrate internal tools; describe results and decisions.

## Appendices
Everything is in this file. Search for the appendix heading you need and read that section until the relevant part is fully covered. Appendix AZ is the AI-agent operating contract; Appendix AY is the production-management framework; specialist appendices define discipline-specific workflows. Save the code blocks to files with the stated names before use.

## Read first

Before any task read `references/appendix-AZ.md`; for multi-stage projects also read `references/appendix-AY.md`.

## Using the scripts

This is the single-file edition. Every `references/appendix-X.md` mentioned below is the section "Appendix X" in this file, and every `scripts/name.py` is the code block for `name.py` in its appendix (or under "Additional scripts" at the end). Before importing a helper, save the code blocks you need under those file names in one folder and add it to Python's path:

```python
import sys
sys.path.append(r'SCRIPT_FOLDER')
from qa_report import qa_all
from export_gltf_front import export_glb
```

## Execution-method rule (bpy and UI)

Appendices marked "UI-Only" describe how to do the work through Blender's interface. Follow them that way when the user asks for a manual or interface workflow, or when UI control is the only way to act. Otherwise, when verified `bpy` execution is available, use it (Stage 3) and treat the UI-Only appendix as the craft and quality guidance. A user's explicit choice wins.

## Topics covered by several appendices

Start with the first file, then open the others only for depth they add. If they conflict, the version check in Appendix AN and the installed Blender decide API and interface details.

| Topic | Start with | Also |
|---|---|---|
| Character modeling | M | AJ |
| Topology and retopology | J | I, AI |
| Sculpting | H | AA |
| Rigging | K | AB |
| Animation | L | O, AC |
| Physics and rigid bodies | P | AD, AT |
| Particles | S | AE, AK |
| Hair and fur | W | AG, AL, Z |
| Geometry Nodes | T | AF |
| Cloth and garments | Q | AV |
| Materials and textures | Y | U, AU |
| Node editor mouse/keyboard interaction | BA | T, Y, V, AF |

## Appendix index

| File | Content |
|---|---|
| `references/appendix-A.md` | find_assets.py (search Blender for reusable local models) |
| `references/appendix-B.md` | render_views.py (axis-aware, task-adaptive review renders) |
| `references/appendix-C.md` | qa_report.py (evidence-based mesh checks) |
| `references/appendix-D.md` | environment and worked example (wheel: render + GLB + blend) |
| `references/appendix-E.md` | Reference research |
| `references/appendix-F.md` | Blender API notes |
| `references/appendix-G.md` | Modeling guide and build plans |
| `references/appendix-H.md` | Sculpting (organic shapes) |
| `references/appendix-I.md` | Retopology |
| `references/appendix-J.md` | Professional topology |
| `references/appendix-K.md` | Rigging |
| `references/appendix-L.md` | Animation |
| `references/appendix-M.md` | Complete character modeling workflow |
| `references/appendix-N.md` | Complete Shape Keys workflow |
| `references/appendix-O.md` | Professional Object Animation in Blender (UI-Only Workflow) |
| `references/appendix-P.md` | Complete Physics Simulation Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-Q.md` | Complete Cloth Simulation Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-R.md` | Advanced Fluid Simulation in Blender (AI-Agent, UI-Only Workflow) |
| `references/appendix-S.md` | Complete Particle System Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-T.md` | Complete Geometry Nodes Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-U.md` | Complete Texture Painting Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-V.md` | Complete Compositing Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-W.md` | Professional Hair and Fur Grooming, Simulation, and Rendering in Blender (AI-Agent, UI-Only) |
| `references/appendix-X.md` | Advanced Lighting, Look Development, and Render Illumination in Blender (AI-Agent, UI-Only) |
| `references/appendix-Y.md` | Complete Shader Editor and Node-Based Material Workflow in Blender (AI-Agent, UI-Only) |
| `references/appendix-Z.md` | Integrated Hair, Lighting, and Shader Look-Development Workflow |
| `references/appendix-AA.md` | Advanced Professional Sculpting in Blender (AI-Agent, UI-Only) |
| `references/appendix-AB.md` | Advanced Character and Mechanical Rigging in Blender (AI-Agent, UI-Only) |
| `references/appendix-AC.md` | Advanced Character Animation, Acting, and Motion Polish in Blender (AI-Agent, UI-Only) |
| `references/appendix-AD.md` | Advanced Physics Simulation and Rigid-Body Engineering in Blender (AI-Agent, UI-Only) |
| `references/appendix-AE.md` | Advanced Particle Systems in Blender: Emitters, Instancing, and Effects (AI-Agent, UI-Only) |
| `references/appendix-AF.md` | Advanced Procedural Modeling and Simulation with Geometry Nodes in Blender (AI-Agent, UI-Only) |
| `references/appendix-AG.md` | Advanced Hair and Fur Dynamics, Attachment, and Animation in Blender (AI-Agent, UI-Only) |
| `references/appendix-AH.md` | Official Blender Documentation and Version Verification for Appendices AA-AG |
| `references/appendix-AI.md` | Expert Production Topology in Blender (AI-Agent, UI-Only) |
| `references/appendix-AJ.md` | Complete Professional Character Modeling in Blender (AI-Agent, UI-Only) |
| `references/appendix-AK.md` | Professional Particle Systems and Procedural Effects in Blender (AI-Agent, UI-Only) |
| `references/appendix-AL.md` | Advanced Hair and Fur Production in Blender: Grooming, Dynamics, and Delivery (AI-Agent, UI-Only) |
| `references/appendix-AM.md` | Official Blender References and Version-Specific Notes for AI-AJ-AL |
| `references/appendix-AN.md` | Mandatory Latest-Stable Blender Version Policy (Highest Priority) |
| `references/appendix-AO.md` | Professional Architectural Visualization in Blender (AI-Agent, UI-Only) |
| `references/appendix-AP.md` | Professional Environment Creation and World Building in Blender (AI-Agent, UI-Only) |
| `references/appendix-AQ.md` | Professional Industrial Modeling and Hard-Surface Design in Blender (AI-Agent, UI-Only) |
| `references/appendix-AR.md` | Professional Product Visualization in Blender (AI-Agent, UI-Only) |
| `references/appendix-AS.md` | Photogrammetry and 3D Scanning Workflows in Blender (AI-Agent, UI-Only) |
| `references/appendix-AT.md` | Professional Destruction, Fracture, and Rigid-Body Effects in Blender (AI-Agent, UI-Only) |
| `references/appendix-AU.md` | Professional Scanned Texture and PBR Material Creation in Blender (AI-Agent, UI-Only) |
| `references/appendix-AV.md` | Professional Garment Design, Pattern Construction, Cloth Simulation, and Fabric Materials in Blender (AI-Agent, UI-Only) |
| `references/appendix-AW.md` | Cross-Discipline Integration: Destruction, Scanned Materials, and Garment Production |
| `references/appendix-AX.md` | Official Blender Documentation References for Destruction, Scanned Textures, and Garment Workflows |
| `references/appendix-AY.md` | Professional End-to-End Blender Project Management and Production Workflow (AI-Agent, Master Operating Framework) |
| `references/appendix-AZ.md` | AI Agent Operating System for Blender (Capability Detection, Design Intelligence, Reliable Execution, and Evidence) |
| `references/appendix-BA.md` | Tutorial: Connecting Nodes in Blender (mouse and keyboard, 5.3.x) |
| `references/appendix-BB.md` | Importing GLB, FBX and OBJ and Continuing the Design (AI-Agent, bpy) |

### Appendix A - find_assets.py (search Blender for reusable local models)

Use this script only when the task is to create or assemble an asset and local reuse is plausibly useful. Run it inside Blender's Python environment or with a verified Python environment that imports the same `bpy` API. It searches filenames and ordinary datablocks in `.blend` libraries, not only Asset Browser entries. It reports unreadable files and scanned roots so that an empty result is not misrepresented as proof that no asset exists.

```python
"""Search reachable Blender resources for model candidates and supporting assets.

Usage inside Blender:
    edit KEYWORDS below, then run this script in the Scripting workspace.

Background Blender example:
    blender -b -P find_assets.py -- g-class g-wagen mercedes

The script does not append or execute found files. Inspect candidates and rights first.
"""
import os
import re
import sys
import bpy

KEYWORDS = [a for a in sys.argv[sys.argv.index('--') + 1:]] if '--' in sys.argv else []
if not KEYWORDS:
    # Set task-specific words here, e.g. ['g-class', 'g wagen', 'mercedes'].
    raise RuntimeError('No keywords: pass them after "--" or set KEYWORDS.')

MODEL_EXT = ('.blend', '.glb', '.gltf', '.fbx', '.usd', '.usdz', '.abc', '.obj', '.stl')
SKIP_DIR_NAMES = {'.git', '__pycache__', 'cache', 'caches', 'temp', 'tmp'}
MAX_FILES = 100000


def norm(value):
    return re.sub(r'[^a-z0-9]+', ' ', str(value).lower()).strip()


NORMALIZED_KEYWORDS = [norm(k) for k in KEYWORDS if norm(k)]


def matches(value):
    text = norm(value)
    return bool(text) and any(k in text for k in NORMALIZED_KEYWORDS)


def safe_path(path):
    if not path:
        return None
    try:
        path = bpy.path.abspath(path)
    except Exception:
        pass
    return os.path.realpath(os.path.expanduser(path))


roots = set()
root_errors = []
for label, getter in (
    ('system_datafiles', lambda: bpy.utils.system_resource('DATAFILES')),
    ('local_resources', lambda: bpy.utils.resource_path('LOCAL')),
    ('user_resources', lambda: bpy.utils.resource_path('USER')),
):
    try:
        p = safe_path(getter())
        if p and os.path.isdir(p):
            roots.add(p)
        else:
            root_errors.append((label, p, 'not an accessible directory'))
    except Exception as exc:
        root_errors.append((label, None, repr(exc)))

try:
    for lib in bpy.context.preferences.filepaths.asset_libraries:
        p = safe_path(lib.path)
        if p and os.path.isdir(p):
            roots.add(p)
        else:
            root_errors.append(('asset_library', p, 'not an accessible directory'))
except Exception as exc:
    root_errors.append(('asset_libraries', None, repr(exc)))

upload_root = '/mnt/user-data/uploads'
if os.path.isdir(upload_root):
    roots.add(os.path.realpath(upload_root))
else:
    root_errors.append(('uploads', upload_root, 'not available in this environment'))

model_file_hits = []
blend_model_hits = []
supporting_hits = []
scan_errors = []
scanned_roots = []
file_count = 0
blend_count = 0

for root in sorted(roots):
    scanned_roots.append(root)
    for current, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = [d for d in dirs if d.lower() not in SKIP_DIR_NAMES and not os.path.islink(os.path.join(current, d))]
        for filename in files:
            file_count += 1
            if file_count > MAX_FILES:
                scan_errors.append(('scan_limit', root, 'MAX_FILES reached; remaining files were not scanned'))
                break
            full_path = os.path.join(current, filename)
            ext = os.path.splitext(filename)[1].lower()
            if ext in MODEL_EXT and matches(filename):
                model_file_hits.append({'type': 'model_file', 'path': full_path, 'name': filename})
            if ext != '.blend':
                continue
            blend_count += 1
            try:
                # assets_only=False is intentional: ordinary, unmarked Objects and
                # Collections are valid library contents and must not be missed.
                try:
                    library_context = bpy.data.libraries.load(full_path, link=False, assets_only=False)
                except TypeError:
                    # Compatibility fallback for Blender builds without this keyword.
                    library_context = bpy.data.libraries.load(full_path, link=False)
                with library_context as (data_from, _data_to):
                    for kind in ('objects', 'collections'):
                        for datablock_name in (getattr(data_from, kind, None) or []):
                            if matches(datablock_name):
                                blend_model_hits.append({
                                    'type': kind,
                                    'file': full_path,
                                    'name': datablock_name,
                                })
                    # These are useful supporting candidates, but are NOT models.
                    for kind in ('node_groups', 'materials', 'worlds', 'images'):
                        for datablock_name in (getattr(data_from, kind, None) or []):
                            if matches(datablock_name):
                                supporting_hits.append({
                                    'type': kind,
                                    'file': full_path,
                                    'name': datablock_name,
                                })
            except Exception as exc:
                scan_errors.append(('blend_read', full_path, repr(exc)))
        if file_count > MAX_FILES:
            break
    if file_count > MAX_FILES:
        break

print('Blender:', bpy.app.version_string)
print('Keywords:', KEYWORDS)
print('Scanned roots:', scanned_roots)
print('Root access issues:', root_errors)
print('Files scanned:', file_count, '| Blend files inspected:', blend_count)
print('Model-file candidates:', model_file_hits)
print('Model datablock candidates:', blend_model_hits)
print('Supporting datablock candidates (not models):', supporting_hits)
print('Scan errors / incomplete areas:', scan_errors)
if not (model_file_hits or blend_model_hits):
    print('No model candidate found in the accessible and successfully scanned locations.')
    if root_errors or scan_errors:
        print('IMPORTANT: Search was incomplete; this is not proof that no matching model exists.')
```

**Interpretation rules**
- `model_file` is a file-name match only; it still needs to be opened and inspected.
- An `objects` or `collections` match inside a `.blend` file is a model candidate. Inspect its mesh data, dimensions, dependencies, modifiers, materials, and license before use.
- `node_groups`, `materials`, `worlds`, and `images` are supporting resources, not standalone proof of a model.
- If a `.blend` cannot be read, record it as an inspection failure. Do not silently convert unreadable files into a “no assets found” result.
- The script does not establish legal permission to use an asset. Check the source license and attribution requirements separately.

### Appendix B - render_views.py (axis-aware, task-adaptive review renders)

This helper creates temporary review cameras and lights, renders the requested views, and restores the scene's previous camera, world, engine, and render settings. It does not change model geometry or permanently leave helper objects in the scene. The default convention is a subject facing `+Y` (the vehicle convention set in Appendix F). Pass `front_axis='-Y'` for characters and any other subject using the `-Y` front convention.

For professional review, pass explicit mesh object names when the scene contains ground planes, distant environments, helper meshes, or multiple independent assets. The generic default reviews all render-visible mesh objects.

```python
"""Axis-aware multi-view previews for Blender 4.x/5.x-compatible workflows.

Example:
    from render_views import render_views
    render_views('/path/to/output/review', names=['Body', 'Glass', 'Wheels'],
                 front_axis='+Y', samples=32)

The helper creates a temporary review rig, renders, then removes the rig and
restores scene render settings. It does not prove that the images were visually
inspected; the AI must inspect them if image viewing is available.
"""
import bpy
import math
import os
from mathutils import Vector


def _get_review_objects(names=None):
    if names is None:
        return [o for o in bpy.data.objects if o.type == 'MESH' and not o.hide_render]
    wanted = set(names)
    return [o for o in bpy.data.objects if o.type == 'MESH' and o.name in wanted and not o.hide_render]


def _world_bbox_points(objs):
    depsgraph = bpy.context.evaluated_depsgraph_get()
    points = []
    for obj in objs:
        evaluated = obj.evaluated_get(depsgraph)
        for corner in evaluated.bound_box:
            points.append(evaluated.matrix_world @ Vector(corner))
    if not points:
        raise RuntimeError('No valid mesh bounds were found for review rendering.')
    return points


def _look_at(obj, target):
    direction = Vector(target) - obj.location
    if direction.length == 0:
        raise ValueError('Camera location and target must not be identical.')
    obj.rotation_euler = direction.to_track_quat('-Z', 'Y').to_euler()


def _projected_ortho_scale(points, center, rotation, aspect, margin=1.15):
    right = rotation @ Vector((1.0, 0.0, 0.0))
    up = rotation @ Vector((0.0, 1.0, 0.0))
    half_width = max(abs((p - center).dot(right)) for p in points)
    half_height = max(abs((p - center).dot(up)) for p in points)
    # Blender's orthographic scale corresponds to camera width; compensate for
    # the render aspect ratio so tall subjects are not cropped.
    return max(2.0 * half_width, 2.0 * half_height * aspect, 0.01) * margin


def _new_area_light(collection, name, location, target, energy, size):
    data = bpy.data.lights.new(name=name, type='AREA')
    data.energy = energy
    data.shape = 'DISK'
    data.size = size
    obj = bpy.data.objects.new(name, data)
    collection.objects.link(obj)
    obj.location = location
    _look_at(obj, target)
    return obj, data


def render_views(out_dir, names=None, samples=32, res=(960, 540),
                 front_axis='+Y', view_names=None, engine=None):
    """Render front, side, top, 3/4 and optional rear views.

    Args:
        out_dir: Existing or creatable output directory.
        names: Optional list of mesh object names to include in review bounds.
        samples: Cycles preview samples when engine resolves to Cycles.
        res: (width, height) in pixels.
        front_axis: '+Y' or '-Y'; location from which the subject's front is seen.
        view_names: Optional subset of front, rear, side, top, three_quarter.
        engine: None keeps the active engine; otherwise request a verified engine id.
    """
    if front_axis not in ('+Y', '-Y'):
        raise ValueError("front_axis must be '+Y' or '-Y'.")
    if len(res) != 2 or min(res) <= 0:
        raise ValueError('res must contain positive width and height.')
    os.makedirs(out_dir, exist_ok=True)
    out_dir = os.path.abspath(out_dir)

    scene = bpy.context.scene
    objs = _get_review_objects(names)
    if not objs:
        raise RuntimeError('No render-visible mesh objects selected for review.')

    points = _world_bbox_points(objs)
    mins = Vector((min(p[i] for p in points) for i in range(3)))
    maxs = Vector((max(p[i] for p in points) for i in range(3)))
    center = (mins + maxs) * 0.5
    span = max((maxs - mins).length, max(maxs - mins), 0.01)
    aspect = float(res[0]) / float(res[1])
    front_sign = 1.0 if front_axis == '+Y' else -1.0

    valid_views = ('front', 'rear', 'side', 'top', 'three_quarter')
    selected_views = tuple(view_names or ('front', 'side', 'top', 'three_quarter'))
    unknown = [v for v in selected_views if v not in valid_views]
    if unknown:
        raise ValueError('Unknown view names: %s' % unknown)

    # Preserve the scene state that this helper changes.
    saved = {
        'camera': scene.camera,
        'world': scene.world,
        'engine': scene.render.engine,
        'filepath': scene.render.filepath,
        'resolution_x': scene.render.resolution_x,
        'resolution_y': scene.render.resolution_y,
        'resolution_percentage': scene.render.resolution_percentage,
        'file_format': scene.render.image_settings.file_format,
        'color_mode': scene.render.image_settings.color_mode,
        'use_file_extension': scene.render.use_file_extension,
        'film_transparent': scene.render.film_transparent,
    }
    if hasattr(scene, 'cycles'):
        saved['cycles_samples'] = scene.cycles.samples
        saved['cycles_device'] = scene.cycles.device
        saved['cycles_denoising'] = scene.cycles.use_denoising

    rig_collection = bpy.data.collections.new('TEMP_ReviewRig')
    scene.collection.children.link(rig_collection)
    temp_world = None
    temp_camera_data = None
    temp_light_data = []
    created_paths = []

    try:
        if engine is not None:
            try:
                scene.render.engine = engine
            except Exception as exc:
                raise RuntimeError('Requested render engine %r is unavailable: %s' % (engine, exc))
        if scene.render.engine == 'CYCLES':
            if not hasattr(scene, 'cycles'):
                raise RuntimeError('Cycles settings are unavailable in this Blender build.')
            scene.cycles.device = 'CPU'
            scene.cycles.samples = max(1, int(samples))
            scene.cycles.use_denoising = True

        scene.render.resolution_x = int(res[0])
        scene.render.resolution_y = int(res[1])
        scene.render.resolution_percentage = 100
        scene.render.image_settings.file_format = 'PNG'
        scene.render.image_settings.color_mode = 'RGBA'
        scene.render.use_file_extension = True
        scene.render.film_transparent = False

        temp_world = bpy.data.worlds.new('TEMP_ReviewWorld')
        temp_world.use_nodes = True
        background = temp_world.node_tree.nodes.get('Background')
        if background:
            background.inputs['Color'].default_value = (0.22, 0.24, 0.28, 1.0)
            background.inputs['Strength'].default_value = 0.35
        scene.world = temp_world

        camera_data = bpy.data.cameras.new('TEMP_ReviewCamera')
        temp_camera_data = camera_data
        camera = bpy.data.objects.new('TEMP_ReviewCamera', camera_data)
        rig_collection.objects.link(camera)
        scene.camera = camera

        light_power = max(100.0, min(50000.0, span * span * 900.0))
        for light_name, offset, power, size_factor in (
            ('TEMP_ReviewKey', Vector((1.7, -2.0 * front_sign, 1.8)), 1.0, 1.4),
            ('TEMP_ReviewFill', Vector((-1.8, -0.5 * front_sign, 0.8)), 0.45, 1.8),
            ('TEMP_ReviewRim', Vector((0.4, 1.8 * front_sign, 1.5)), 0.8, 1.2),
        ):
            light_obj, light_data = _new_area_light(
                rig_collection, light_name, center + offset * span, center,
                light_power * power, max(span * size_factor, 0.1))
            temp_light_data.append(light_data)

        for view_name in selected_views:
            if view_name == 'front':
                direction = Vector((0.0, front_sign, 0.0))
                camera.location = center + direction * span * 3.0
                _look_at(camera, center)
                camera.data.type = 'ORTHO'
                camera.data.ortho_scale = _projected_ortho_scale(
                    points, center, camera.rotation_euler.to_quaternion(), aspect)
            elif view_name == 'rear':
                direction = Vector((0.0, -front_sign, 0.0))
                camera.location = center + direction * span * 3.0
                _look_at(camera, center)
                camera.data.type = 'ORTHO'
                camera.data.ortho_scale = _projected_ortho_scale(
                    points, center, camera.rotation_euler.to_quaternion(), aspect)
            elif view_name == 'side':
                camera.location = center + Vector((span * 3.0, 0.0, 0.0))
                _look_at(camera, center)
                camera.data.type = 'ORTHO'
                camera.data.ortho_scale = _projected_ortho_scale(
                    points, center, camera.rotation_euler.to_quaternion(), aspect)
            elif view_name == 'top':
                camera.location = center + Vector((0.0, 0.0, span * 3.0))
                _look_at(camera, center)
                camera.data.type = 'ORTHO'
                camera.data.ortho_scale = _projected_ortho_scale(
                    points, center, camera.rotation_euler.to_quaternion(), aspect)
            else:
                direction = Vector((1.0, front_sign, 0.55)).normalized()
                camera.location = center + direction * span * 3.0
                _look_at(camera, center)
                camera.data.type = 'PERSP'
                camera.data.lens = 50

            scene.render.filepath = os.path.join(out_dir, view_name + '.png')
            bpy.ops.render.render(write_still=True)
            path = scene.render.filepath
            if not os.path.isfile(path):
                # Blender may append the extension depending on configuration.
                candidate = path + '.png'
                if os.path.isfile(candidate):
                    path = candidate
                else:
                    raise RuntimeError('Render returned without a verifiable image file: %s' % path)
            created_paths.append(path)

        print('Review renders created:', created_paths)
        return created_paths
    finally:
        scene.camera = saved['camera']
        scene.world = saved['world']
        scene.render.engine = saved['engine']
        scene.render.filepath = saved['filepath']
        scene.render.resolution_x = saved['resolution_x']
        scene.render.resolution_y = saved['resolution_y']
        scene.render.resolution_percentage = saved['resolution_percentage']
        scene.render.image_settings.file_format = saved['file_format']
        scene.render.image_settings.color_mode = saved['color_mode']
        scene.render.use_file_extension = saved['use_file_extension']
        scene.render.film_transparent = saved['film_transparent']
        if 'cycles_samples' in saved and hasattr(scene, 'cycles'):
            scene.cycles.samples = saved['cycles_samples']
            scene.cycles.device = saved['cycles_device']
            scene.cycles.use_denoising = saved['cycles_denoising']

        for obj in list(rig_collection.objects):
            bpy.data.objects.remove(obj, do_unlink=True)
        bpy.data.collections.remove(rig_collection)
        if temp_camera_data and temp_camera_data.users == 0:
            bpy.data.cameras.remove(temp_camera_data)
        for light_data in temp_light_data:
            if light_data.users == 0:
                bpy.data.lights.remove(light_data)
        if temp_world and temp_world.users == 0:
            bpy.data.worlds.remove(temp_world)
        bpy.context.view_layer.update()  # forget the removed helper objects
```

**Visual-review rules**
- The default front camera is placed on the `+Y` side when `front_axis='+Y'`; this matches the vehicle convention. For characters using `-Y`, pass `front_axis='-Y'`. Do not infer the front direction from the object name.
- For a scene containing a ground plane or multiple assets, pass `names=[...]` or create a review collection so irrelevant geometry does not distort the bounding box.
- `render_views()` creates files; it does not inspect them. The AI must actually open/view the images using a verified image-inspection capability before making visual claims.
- Add category-specific views and close-ups for the actual task. A car, face rig, interior, architectural space, and material swatch require different review evidence.
- The review helper temporarily uses a neutral world and lights. It restores the prior scene state afterward; it is not a replacement for the final presentation lighting setup.

### Appendix C - qa_report.py (evidence-based mesh checks)

This helper reports the checks it actually performs. It deliberately separates boundary edges from internal non-manifold edges because open surfaces can be valid. It also distinguishes a measured value from a pass/fail judgement: a non-unit scale, an origin at the world origin, missing UVs, or a boundary edge is only a defect when the asset policy requires otherwise.

The default return value of `qa_all()` remains the total evaluated triangle count for compatibility with older examples. Pass `return_details=True` to receive the complete report structure.

```python
"""Evidence-based mesh QA helpers for Blender.

Example:
    from qa_report import qa_all
    result = qa_all(
        spec_dims={'Body': (4.8, 1.9, 1.8)},
        spec_origins={'Body': (0.0, 0.0, 0.0)},
        mesh_policies={
            'Body': {
                'require_closed': True,
                'require_manifold': True,
                'require_unit_scale': True,
                'needs_uv': True,
                'needs_material': True,
                'expected_outward': True,
            }
        },
        return_details=True,
    )
"""
import bpy
import bmesh
import math
import re


def _rounded_tuple(values, digits=4):
    return tuple(round(float(v), digits) for v in values)


def _distance(a, b):
    return math.sqrt(sum((float(a[i]) - float(b[i])) ** 2 for i in range(3)))


def report(obj, spec_dims=None, spec_origins=None, mesh_policies=None,
           dimension_tolerance=0.03, origin_tolerance=0.001,
           name_patterns=None, scale_tolerance=1e-4, epsilon=1e-10):
    """Inspect one mesh. Unconfigured checks are reported, not silently assumed."""
    if obj.type != 'MESH':
        return {
            'name': obj.name,
            'status': 'NOT_CHECKED',
            'reason': 'Object is not a mesh.',
            'failures': [], 'warnings': [], 'checks': {},
        }

    spec_dims = spec_dims or {}
    spec_origins = spec_origins or {}
    mesh_policies = mesh_policies or {}
    policy = mesh_policies.get(obj.name, {})
    failures, warnings = [], []
    checks = {}
    evaluated = None
    mesh = None
    bm = None

    try:
        depsgraph = bpy.context.evaluated_depsgraph_get()
        evaluated = obj.evaluated_get(depsgraph)
        mesh = evaluated.to_mesh()
        if mesh is None:
            raise RuntimeError('Could not obtain evaluated mesh data.')
        mesh.calc_loop_triangles()
        tris = len(mesh.loop_triangles)
        # World-axis bounding box, so object rotation and parents are included.
        # Policy 'dimension_space': 'local' compares object-local dimensions instead.
        local_dims = _rounded_tuple(evaluated.dimensions, 4)
        points = [evaluated.matrix_world @ v.co for v in mesh.vertices]
        world_dims = _rounded_tuple(
            [max(p[i] for p in points) - min(p[i] for p in points) if points else 0.0
             for i in range(3)], 4)
        dims = local_dims if policy.get('dimension_space') == 'local' else world_dims
        scale = _rounded_tuple(obj.scale, 4)
        origin = _rounded_tuple(obj.matrix_world.translation, 4)

        bm = bmesh.new()
        bm.from_mesh(mesh)
        bm.normal_update()

        boundary_edges = sum(1 for edge in bm.edges if edge.is_boundary)
        wire_edges = sum(1 for edge in bm.edges if edge.is_wire)
        internal_nonmanifold = sum(
            1 for edge in bm.edges
            if not edge.is_manifold and not edge.is_boundary and not edge.is_wire
        )
        inconsistent_winding = sum(
            1 for edge in bm.edges
            if edge.is_manifold and hasattr(edge, 'is_contiguous') and not edge.is_contiguous
        )
        loose_vertices = sum(1 for vertex in bm.verts if not vertex.link_edges)
        zero_area_faces = sum(1 for face in bm.faces if face.calc_area() <= epsilon)
        zero_length_edges = sum(
            1 for edge in bm.edges
            if (edge.verts[0].co - edge.verts[1].co).length <= epsilon
        )

        signed_volume = None
        if policy.get('expected_outward', False) or policy.get('report_signed_volume', False):
            try:
                signed_volume = float(bm.calc_volume(signed=True))
            except Exception:
                warnings.append('Signed volume could not be calculated for this mesh.')

        uv_layers = list(mesh.uv_layers)
        uv_outside_01 = None
        if uv_layers:
            uv_outside_01 = sum(
                1 for uv in uv_layers[0].data
                if uv.uv.x < -1e-6 or uv.uv.x > 1.0 + 1e-6
                or uv.uv.y < -1e-6 or uv.uv.y > 1.0 + 1e-6
            )

        checks['evaluated_triangle_count'] = {'status': 'PASS', 'value': tris}
        checks['dimensions_world_units'] = {'status': 'MEASURED', 'value': world_dims}
        checks['dimensions_local'] = {'status': 'MEASURED', 'value': local_dims}
        checks['object_scale'] = {
            'status': 'MEASURED', 'value': scale,
            'is_unit_scale': all(abs(v - 1.0) <= scale_tolerance for v in obj.scale),
        }
        checks['origin_world'] = {'status': 'MEASURED', 'value': origin}
        checks['boundary_edges'] = {'status': 'MEASURED', 'value': boundary_edges}
        checks['internal_nonmanifold_edges'] = {'status': 'MEASURED', 'value': internal_nonmanifold}
        checks['wire_edges'] = {'status': 'MEASURED', 'value': wire_edges}
        checks['inconsistent_winding_edges'] = {'status': 'MEASURED', 'value': inconsistent_winding}
        checks['loose_vertices'] = {'status': 'MEASURED', 'value': loose_vertices}
        checks['zero_area_faces'] = {'status': 'MEASURED', 'value': zero_area_faces}
        checks['zero_length_edges'] = {'status': 'MEASURED', 'value': zero_length_edges}
        checks['uv_layers'] = {'status': 'MEASURED', 'value': len(uv_layers)}
        checks['uv_outside_0_1'] = {
            'status': 'MEASURED' if uv_outside_01 is not None else 'NOT_CHECKED',
            'value': uv_outside_01,
        }
        assigned = sum(1 for slot in obj.material_slots if slot.material)
        checks['material_slots'] = {'status': 'MEASURED', 'value': len(obj.material_slots)}
        checks['assigned_materials'] = {'status': 'MEASURED', 'value': assigned}
        checks['signed_volume'] = {
            'status': 'MEASURED' if signed_volume is not None else 'NOT_CHECKED',
            'value': signed_volume,
        }

        # Structural defects are findings. Severity depends on the asset's policy.
        if internal_nonmanifold:
            (failures if policy.get('require_manifold', False) else warnings).append(
                '%d internal non-manifold edges' % internal_nonmanifold)
        if boundary_edges and policy.get('require_closed', False):
            failures.append('%d boundary edges on an asset required to be closed' % boundary_edges)
        if wire_edges:
            (failures if policy.get('disallow_wire_edges', True) else warnings).append(
                '%d wire edges' % wire_edges)
        if loose_vertices:
            (failures if policy.get('disallow_loose_vertices', True) else warnings).append(
                '%d loose vertices' % loose_vertices)
        if inconsistent_winding:
            (failures if policy.get('require_consistent_winding', False) else warnings).append(
                '%d manifold edges with inconsistent face winding' % inconsistent_winding)
        if zero_area_faces:
            (failures if policy.get('disallow_zero_area_faces', True) else warnings).append(
                '%d zero/near-zero-area faces' % zero_area_faces)
        if zero_length_edges:
            (failures if policy.get('disallow_zero_length_edges', True) else warnings).append(
                '%d zero/near-zero-length edges' % zero_length_edges)
        if not checks['object_scale']['is_unit_scale']:
            (failures if policy.get('require_unit_scale', False) else warnings).append(
                'Object scale is not unit scale; confirm this is intentional for the target pipeline.')
        if policy.get('needs_material', True) and assigned == 0:
            (failures if policy.get('require_material', False) else warnings).append('No material assigned (no slots, or only empty slots).')
        if policy.get('needs_uv', False) and len(uv_layers) == 0:
            failures.append('UVs are required but no UV layer exists.')
        if policy.get('uv_mode') == '0-1' and uv_outside_01:
            (failures if policy.get('require_uv_inside_01', False) else warnings).append(
                '%d UV loop coordinates are outside the 0-1 tile.' % uv_outside_01)
        if policy.get('expected_outward', False) and signed_volume is not None and signed_volume <= 0:
            failures.append('Signed volume is non-positive; outward orientation may be incorrect for this closed-solid policy.')

        if obj.name in spec_dims:
            expected = tuple(float(v) for v in spec_dims[obj.name])
            mismatches = []
            for axis, got, want in zip('XYZ', dims, expected):
                if abs(want) > epsilon and abs(got - want) / abs(want) > dimension_tolerance:
                    mismatches.append({'axis': axis, 'got': got, 'expected': want})
            checks['dimensions_vs_spec'] = {
                'status': 'FAIL' if mismatches else 'PASS',
                'expected': expected,
                'tolerance': dimension_tolerance,
                'mismatches': mismatches,
            }
            if mismatches:
                failures.append('Dimensions differ from SPEC beyond tolerance: %s' % mismatches)
        else:
            checks['dimensions_vs_spec'] = {'status': 'NOT_CHECKED', 'reason': 'No expected dimensions supplied.'}

        if obj.name in spec_origins:
            expected_origin = tuple(float(v) for v in spec_origins[obj.name])
            delta = _distance(origin, expected_origin)
            checks['origin_vs_spec'] = {
                'status': 'PASS' if delta <= origin_tolerance else 'FAIL',
                'expected': expected_origin,
                'distance': delta,
                'tolerance': origin_tolerance,
            }
            if delta > origin_tolerance:
                failures.append('Origin differs from expected location by %.6f units.' % delta)
        else:
            checks['origin_vs_spec'] = {'status': 'NOT_CHECKED', 'reason': 'No expected origin supplied.'}

        pattern = (name_patterns or {}).get(obj.name) if isinstance(name_patterns, dict) else name_patterns
        if pattern:
            try:
                valid_name = re.fullmatch(pattern, obj.name) is not None
            except re.error as exc:
                valid_name = None
                warnings.append('Invalid name regex: %s' % exc)
            checks['name_pattern'] = {
                'status': 'PASS' if valid_name is True else ('FAIL' if valid_name is False else 'NOT_CHECKED'),
                'pattern': pattern,
            }
            if valid_name is False:
                failures.append('Object name does not match the project naming pattern.')
        else:
            generic_names = {'cube', 'sphere', 'uvsphere', 'icosphere', 'cylinder', 'cone', 'torus', 'plane', 'circle', 'mesh'}
            looks_generic = obj.name.lower().split('.')[0] in generic_names
            checks['generic_name_check'] = {
                'status': 'WARNING' if looks_generic else 'PASS',
                'value': obj.name,
            }
            if looks_generic:
                warnings.append('Generic default object name; confirm whether production naming is required.')

        status = 'FAIL' if failures else ('WARNING' if warnings else 'PASS')
        return {
            'name': obj.name,
            'status': status,
            'triangles': tris,
            'dimensions': dims,
            'scale': scale,
            'origin_world': origin,
            'failures': failures,
            'warnings': warnings,
            'checks': checks,
        }
    except Exception as exc:
        return {
            'name': obj.name,
            'status': 'FAIL',
            'failures': ['QA execution failed: %s' % repr(exc)],
            'warnings': warnings,
            'checks': checks,
        }
    finally:
        if bm is not None:
            bm.free()
        if evaluated is not None and mesh is not None:
            evaluated.to_mesh_clear()


def qa_all(spec_dims=None, tolerance=0.03, spec_origins=None, mesh_policies=None,
           name_patterns=None, return_details=False, print_report=True):
    """Run mesh QA. Default return remains total triangle count for compatibility.

    `mesh_policies` is keyed by object name. Supported policy keys include:
    require_closed, require_manifold, require_unit_scale, needs_material,
    require_material, needs_uv, uv_mode='0-1', require_uv_inside_01,
    expected_outward, require_consistent_winding, disallow_wire_edges,
    disallow_loose_vertices, disallow_zero_area_faces, disallow_zero_length_edges.
    """
    spec_dims = spec_dims or {}
    spec_origins = spec_origins or {}
    mesh_policies = mesh_policies or {}
    object_reports = []
    total_triangles = 0

    for obj in bpy.data.objects:
        if obj.type != 'MESH':
            continue
        result = report(
            obj,
            spec_dims=spec_dims,
            spec_origins=spec_origins,
            mesh_policies=mesh_policies,
            dimension_tolerance=tolerance,
            name_patterns=name_patterns,
        )
        object_reports.append(result)
        total_triangles += result.get('triangles', 0)
        if print_report:
            print('QA:', result['name'], result['status'])
            for item in result.get('failures', []):
                print('  FAIL:', item)
            for item in result.get('warnings', []):
                print('  WARNING:', item)
            for key, value in result.get('checks', {}).items():
                print('  %s: %s' % (key, value))

    counts = {
        status: sum(1 for r in object_reports if r.get('status') == status)
        for status in ('PASS', 'WARNING', 'FAIL', 'NOT_CHECKED')
    }
    summary = {
        'total_triangles': total_triangles,
        'mesh_count': len(object_reports),
        'status_counts': counts,
        'objects': object_reports,
    }
    if print_report:
        print('QA SUMMARY:', summary['status_counts'], '| TOTAL triangles:', total_triangles)
    return summary if return_details else total_triangles


if __name__ == '__main__':
    qa_all()
```

**QA interpretation**
- `PASS` means all configured checks passed; it does not mean every possible Blender or production check was run.
- `WARNING` means a measured condition deserves review but was not configured as a hard failure.
- `FAIL` means at least one configured acceptance rule failed or the QA procedure itself could not complete.
- `NOT_CHECKED` means no evidence was collected for that check. Never rewrite it as a pass.
- `inconsistent_winding_edges` detects adjacent manifold faces whose edge winding is inconsistent. It is not a universal proof that every normal points outward. `expected_outward` uses signed volume only for a closed-solid policy; do not apply it blindly to open shells, thin surfaces, nested shells, or intentionally inverted surfaces.
- This script does not automatically prove UV non-overlap, correct deformation, material appearance, rig behavior, simulation stability, target-engine compatibility, or visual quality. Use the relevant specialist QA and Appendix AZ evidence matrix.

### Appendix D - environment and worked example (wheel: render + GLB + blend)
Environment check:
```bash
python3 --version
python3 -c "import bpy; print('bpy OK, Blender', bpy.app.version_string)" || pip install bpy --break-system-packages
```
The `bpy` wheel only installs on the matching Python version (for example 4.5 needs Python 3.11 and 5.x needs Python 3.13); check `python3 --version` first, and use a separate environment or a Blender executable if it differs.
If `bpy` cannot be installed, do not claim to have run Blender (see Stage 3 in `SKILL.md`). The wheel has no front direction, so it uses the raw exporter; for a `+Y`-front asset use `scripts/export_gltf_front.py`. Worked example, `example_wheel.py`:
```python
"""Worked example: wheel (tire + rim), preview render, GLB and blend export.
Run: python example_wheel.py   (needs bpy)"""
import bpy, math, os

OUT = '/mnt/user-data/outputs'
os.makedirs(OUT, exist_ok=True)

bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene
scene.unit_settings.system = 'METRIC'
print('Blender', bpy.app.version_string)

def make_mat(name, color, metallic=0.0, roughness=0.5, coat=0.0):
    mat = bpy.data.materials.new(name)
    try:
        mat.use_nodes = True  # deprecated in 5.x but harmless; materials already have nodes there
    except Exception:
        pass
    b = mat.node_tree.nodes['Principled BSDF']
    b.inputs['Base Color'].default_value = (*color, 1.0)
    b.inputs['Metallic'].default_value = metallic
    b.inputs['Roughness'].default_value = roughness
    if 'Coat Weight' in b.inputs:
        b.inputs['Coat Weight'].default_value = coat
    return mat

rubber = make_mat('Rubber', (0.02, 0.02, 0.02), 0.0, 0.85)
steel = make_mat('Steel', (0.8, 0.8, 0.82), 1.0, 0.25)
ground_mat = make_mat('Ground', (0.5, 0.5, 0.5), 0.0, 0.9)

bpy.ops.mesh.primitive_torus_add(major_radius=0.30, minor_radius=0.11,
    major_segments=64, minor_segments=24, location=(0, 0, 0.41), rotation=(math.pi / 2, 0, 0))
tire = bpy.context.active_object
tire.name = 'Tire'
tire.data.materials.append(rubber)
bpy.ops.object.shade_smooth()

bpy.ops.mesh.primitive_cylinder_add(vertices=48, radius=0.20, depth=0.16,
    location=(0, 0, 0.41), rotation=(math.pi / 2, 0, 0))
rim = bpy.context.active_object
rim.name = 'Rim'
rim.data.materials.append(steel)
bev = rim.modifiers.new('Bevel', 'BEVEL')
bev.width = 0.008
bev.segments = 3
bev.limit_method = 'ANGLE'
if hasattr(bpy.ops.object, 'shade_smooth_by_angle'):
    bpy.ops.object.shade_smooth_by_angle(angle=math.radians(35))
else:
    bpy.ops.object.shade_smooth()

bpy.ops.mesh.primitive_plane_add(size=6, location=(0, 0, 0))
ground = bpy.context.active_object
ground.name = 'Ground'
ground.data.materials.append(ground_mat)

target = bpy.data.objects.new('Target', None)
scene.collection.objects.link(target)
target.location = (0, 0, 0.4)

def aim(obj):
    c = obj.constraints.new('TRACK_TO')
    c.target = target
    c.track_axis = 'TRACK_NEGATIVE_Z'
    c.up_axis = 'UP_Y'

bpy.ops.object.light_add(type='AREA', location=(2, -2, 3))
key = bpy.context.active_object
key.data.energy = 300
key.data.size = 2
aim(key)

bpy.ops.object.camera_add(location=(1.6, -1.6, 0.9))
cam = bpy.context.active_object
cam.data.lens = 60
scene.camera = cam
aim(cam)

world = bpy.data.worlds.new('World')
scene.world = world
try:
    world.use_nodes = True  # deprecated in 5.x
except Exception:
    pass
bg = world.node_tree.nodes['Background']
bg.inputs[0].default_value = (0.8, 0.85, 0.9, 1.0)
bg.inputs[1].default_value = 1.0

scene.render.engine = 'CYCLES'
scene.cycles.device = 'CPU'
scene.cycles.samples = 64
scene.cycles.use_denoising = True
scene.render.resolution_x = 1280
scene.render.resolution_y = 720
scene.render.filepath = OUT + '/wheel_preview.png'
bpy.ops.render.render(write_still=True)

bpy.ops.object.select_all(action='DESELECT')
for o in (tire, rim):
    o.select_set(True)
bpy.context.view_layer.objects.active = tire
bpy.ops.export_scene.gltf(filepath=OUT + '/wheel.glb', export_format='GLB',
    use_selection=True, export_apply=True, export_yup=True)
bpy.ops.wm.save_as_mainfile(filepath=OUT + '/wheel.blend')
print('Exported to', OUT)
```

### Appendix E - Reference research

Use this research workflow BEFORE modeling when the requested result depends on a real subject, accurate dimensions, a specific variant, supplied references, or factual visual fidelity. For abstract/stylized design, simple edits, material or lighting tasks, and tasks whose supplied project already contains the authoritative references, use only the research that materially improves the result. When a ready-made model is selected for reuse, verify its dimensions and visible design against the appropriate references; do not assume the asset is correct because it was found.

#### Tools and honesty
- Google itself is not directly available. Use web_search / web_fetch and image_search; say so.
- Images are viewed in the conversation; the sandbox network is limited, so internet images usually cannot be loaded into Blender. If the user uploads photos or blueprints, they can be used as background reference images or measured.
- Images are references only: model from them, do not reproduce/trace them for publication. Check the license before using any image as a texture.

#### Images to find (separate searches)
1. Front, rear, side, top.
2. "blueprint", "orthographic", "technical drawing", "3 view" (most valuable).
3. Three-quarter views.
4. Close-ups: lights, grille, handles, hinges, wheels/rims, undercarriage, connectors, logos.
5. Interior, if visible.
6. Variants (year, trim). Ask the user which one or choose a default and say so.
Compare at least 2-3 photos per angle; avoid wide-angle distortion for measuring.

#### Dimensions to find
General: overall length/width/height; size of each major part and the distance between parts; ground clearance and part heights from the floor; wheel and rim diameter, tire width, axle spacing; thickness of key parts (panels, frames, glass); corner radii (for Bevel); weight only if physics is needed.

Trailer example (semi-trailer): total length/width/height; cargo box inner and outer size and wall thickness; floor height; chassis beams; kingpin distance from the front; axle count, spacing, distance from rear; tire/rim size; landing gear; rear doors, hinges, locks; rear under-run bar; lights; fenders/side skirts.

#### Sources (trust order)
1. Manufacturer spec sheets, catalogs, official site.
2. Regulations / homologation / transport standards.
3. Trusted dimensioned blueprints.
4. Specialist publications and parts catalogs.
5. Wikipedia / general sites only as a secondary check.
Search in English too ("specifications", "dimensions", "technical data", "blueprint"). Search per part, not one generic query. Use two independent sources per number; record conflicts and the chosen value with a reason. If a number cannot be found, estimate from photos using a known scale (wheel diameter, door height) and mark it `estimated`.

#### SPEC format used by build scripts
```python
SPEC = {
  'name': 'object_name',
  'dims_m': {
    'length': {'v': 0.0, 'src': 'manufacturer sheet', 'status': 'verified'},
    'kingpin_from_front': {'v': 0.0, 'src': 'photos', 'status': 'estimated'},
  },
}
def D(key): return SPEC['dims_m'][key]['v']
```
Values above are placeholders; fill them from research only.

#### Report to the user before building
- Reference images found (count, angles, blueprint yes/no).
- Dimension table with source and status (verified/estimated).
- Conflicts between sources and the decision.
- Chosen variant/version.
Ask one short question only if something is truly ambiguous; otherwise state the default and go on.

### Appendix F - Blender API notes

Always print `bpy.app.version_string`. If a name fails, inspect (`node.inputs.keys()`, `dir()`) and adapt instead of guessing.

#### Coordinates and units
Z up, right-handed, meters. glTF is Y up; the exporter converts (`export_yup=True`). Apply scale before export. Vehicles: front toward +Y, Origin at base center.

glTF treats +Z as an asset's front, which corresponds to -Y in Blender. A +Y-front vehicle therefore faces -Z after export. When the target expects glTF's standard front, export with `scripts/export_gltf_front.py` (`export_glb(path, objects, front_axis='+Y')`), which turns the objects 180 degrees only during export. Skip it if the target application expects -Z forward.

#### Rendering
- No GPU: use `scene.render.engine = 'CYCLES'`, `scene.cycles.device = 'CPU'`, low samples, denoising.
- Eevee engine id: `'BLENDER_EEVEE_NEXT'` in 4.2-4.5, `'BLENDER_EEVEE'` in 5.x. Eevee needs a working GPU graphics backend (Vulkan is the default on Linux and on non-ARM Windows since 5.3; OpenGL or Metal elsewhere) and usually fails headless without a GPU.

#### Materials
`material.use_nodes = True` may warn as deprecated in 5.x; drop it if it errors (nodes exist by default).
Principled BSDF inputs (4.x+): Base Color, Metallic, Roughness, IOR, Alpha, Normal, Coat Weight, Coat Roughness, Emission Color, Emission Strength, Transmission Weight, Specular IOR Level.

| Material | Metallic | Roughness | Notes |
|---|---|---|---|
| Car paint | 0-0.6 | 0.3-0.4 | Coat Weight 1, Coat Roughness ~0.03 |
| Rubber | 0 | 0.8-0.9 | near-black, bump for tread |
| Polished steel | 1 | 0.2-0.3 | chrome ~0.05 |
| Aluminum | 1 | 0.3-0.4 | |
| Plastic | 0 | 0.4-0.6 | |
| Glass | 0 | 0-0.05 | Transmission Weight 1, IOR ~1.45 |

#### Shading
Auto Smooth was removed in 4.1. Use `bpy.ops.object.shade_smooth_by_angle(angle=radians(35))` (or Smooth by Angle modifier). Small Bevel (0.005-0.01 m) + Weighted Normal for hard-surface. Fix flipped normals: `bpy.ops.mesh.normals_make_consistent(inside=False)` in Edit Mode.

#### UV
`bpy.ops.uv.smart_project(angle_limit=math.radians(66), island_margin=0.02)` in Edit Mode; seams + `bpy.ops.uv.unwrap()` for control. Keep texel density consistent. Bake procedural nodes to images before glTF export.

#### glTF export
`bpy.ops.export_scene.gltf(filepath, export_format='GLB', use_selection=True, export_apply=True, export_yup=True)`. Optional Draco: `export_draco_mesh_compression_enable=True`. Export only model objects. Supported: Principled BSDF with image textures; not supported: procedural nodes.

#### Common errors
| Problem | Cause | Fix |
|---|---|---|
| Model huge/tiny in Three.js | scale not applied | apply scale, check meters |
| Black/blotchy surfaces | flipped normals | normals_make_consistent |
| Ugly edge shading | no bevel / bad smoothing | small Bevel + smooth by angle |
| Material flat in GLB | procedural nodes | bake to textures |
| KeyError on input name | version rename | print inputs.keys() |
| Eevee error headless | no usable GPU graphics backend (Vulkan/OpenGL/Metal) | Cycles CPU |
| Object sunk in ground | wrong origin/height | base on Z=0 |
| Huge file | too many tris/textures | Decimate, smaller textures, Draco |

### Appendix G - Modeling guide and build plans

#### Workflow summary
Spec -> references -> blockout -> main forms -> details -> topology cleanup -> UV (only if needed) -> materials -> lights/camera -> multi-view render -> fix -> QA -> export.

#### Tools (bpy)
| Tool | Use | Code |
|---|---|---|
| Primitives | start shapes | `bpy.ops.mesh.primitive_cube_add(...)` |
| Extrude/Inset/Bevel | volumes, frames, rounded edges | `bmesh.ops.extrude_face_region`, `inset_region`, `bevel` |
| Mirror | build half, mirror | `modifiers.new('Mirror','MIRROR')` |
| Array | repeated parts | `modifiers.new('Array','ARRAY')` |
| Bevel modifier | edge highlights | `modifiers.new('Bevel','BEVEL')` |
| Subdivision | smooth organic | `modifiers.new('Subsurf','SUBSURF')` |
| Solidify | thickness | `modifiers.new('Solid','SOLIDIFY')` |
| Boolean | cutouts, wheel arches, windows | `modifiers.new('Bool','BOOLEAN')` |
| Weighted Normal | clean shading | `modifiers.new('WN','WEIGHTED_NORMAL')` |
| Curves | pipes, cables, lathe shapes | `bpy.data.curves.new` |
| Geometry Nodes | procedural patterns | `modifiers.new('GN','NODES')` |
| Decimate | reduce triangles | `modifiers.new('Dec','DECIMATE')` |
Sculpting is poor for code-driven work; hard-surface objects (vehicles, furniture, tools) suit primitives + modifiers.

#### Structure
Collections: Body, Glass, Lights, Wheels, Interior, Trim, Details. Wheels, doors and rotating parts are separate objects with Origin at their pivot. Name everything.

#### Lighting and review
Area key light + world color, camera with Track To. Review renders: front, side, top (orthographic) and 3/4 perspective via Appendix B (`render_views.py`). Compare each with the references and list defects.

#### Build plan example: Mercedes G-Class (W463/W463A)
Approximate dims from memory (VERIFY by search before use): length ~4.82 m, width ~1.93 m without mirrors, height ~1.97 m, wheelbase ~2.89 m. Ask which version (old W463, new W463A, G63 AMG, G500).
1. Blockout: box body, flat hood, near-vertical windshield, flat roof, near-vertical rear, four flared fenders, axle positions.
2. Body: mirror half, small bevels (edges are crisp), wheel arches and fender flares, panel gaps 3-5 mm via Boolean/Inset.
3. Signature details: round LED headlights, fender-top turn signals, slatted grille, bumpers, external door hinges, big mirrors, side steps, roof rails, rear spare wheel with cover, vertical tail lights, fuel flap.
4. Wheels: start from `example_wheel.py`, add tread, alloy rim, brake disc; each wheel a separate object.
5. Glass (transmission) and a simple interior (seats, dashboard, steering wheel); lighter interior for game use.
6. Materials: clearcoat paint, matte plastic, chrome, rubber.
7. Multi-view review rounds, QA, triangle budget (about 80k-150k for web/game), export GLB/blend/PNG.
Logos/lettering: approximate only; do not claim official.

#### Build plan example: semi-trailer
Research all part dimensions first (see Appendix E, `appendix-E.md`). Build: chassis beams and floor, cargo box with wall thickness and rear doors (hinges, locks, seals), kingpin plate, landing gear, axle group (3 axles, spacing from research), wheels/rims, fenders and side skirts, rear under-run bar, lights and reflectors, ladder/handles. Each axle/wheel separate for animation.

#### Delivery
Files in `/mnt/user-data/outputs/`: `.glb`, `.blend`, preview PNG(s), `.fbx` if Unity. Call `present_files`. State what was verified, what was estimated, and the model's limits.

### Appendix H - Sculpting (organic shapes)

> Related (Sculpting): start here; for more depth see AA.

#### Where Appendices H-K fit
| Appendix | Read it when |
|---|---|
| H - Sculpting | the object is organic: character, creature, rock, terrain, cloth folds, dents and wear |
| I - Retopology | a sculpted, scanned, voxel-remeshed or Dyntopo mesh must become a clean, UV-ready, animatable or game-ready mesh |
| J - Professional topology | you build or judge edge flow, poly budgets and topology quality (organic or hard-surface) |
| K - Rigging | anything must move or be posed: characters, creatures, wheels, doors, steering, props |

Organic pipeline: references (Appendix E) -> blockout -> sculpt (H) -> retopology (I, rules in J) -> UV -> bake high-poly to low-poly (I.7) -> materials -> rig (K) -> test poses -> QA (Appendix C + J.4 + K.9) -> export (Stage 7 in `SKILL.md` + K.8).

Conventions: meters, scale applied. Vehicles keep this skill's convention (front toward +Y). Characters and creatures use Blender's own convention: facing -Y (Front view, Numpad 1) with the character's left side on +X (`.L` bones). Write the chosen convention into SPEC; the glTF exporter converts axes.

#### H.1 When to sculpt, and honest limits
- Sculpt organic forms. Hard-surface objects (cars, trailers, tools) stay on Appendix G; use sculpting only for details on them (dents, worn rubber, ground, seat cushions, fabric wrinkles).
- Brush strokes are interaction-heavy operations. A headless script cannot be assumed to reproduce intentional artistic strokes, and `bpy.ops.sculpt.brush_stroke` requires an appropriate UI context. First inspect the AI's actual capabilities (Appendix AZ); do not hand work to a human merely because a code-only route is limited. Select and report the method used:
  - A. AI interactive sculpt: when the AI has verified Blender UI control, use Sculpt Mode tools through the UI, observe the result, and iterate with symmetry, masks, face sets, and resolution appropriate to the form.
  - B. Procedural sculpt by code: use noise displacement, vertex-group masks, Multires, BMesh, curves, and Geometry Nodes for forms that can be described procedurally (for example rocks, terrain, pebbles, stylized blobs, wear, and dents).
  - C. Hybrid AI workflow: generate the base geometry procedurally, use UI automation for interaction-dependent sculpting when available, then return to scripts for repeatable cleanup and validation.
  - D. Capability-limited workflow: if the AI has neither UI control nor a reliable procedural solution for the required artistic form, state the precise limitation and provide a prepared, recoverable scene only as a last resort. Do not imply that the AI completed work it did not perform.
- Do not claim a hand-sculpted look from a script. Never export a sculpt directly as the final asset when the target requires clean topology; preserve the sculpt and follow Appendix I/H.7 as appropriate.

#### H.2 Workflow (do the stages in order)
1. References and proportions: front/side/back views, anatomy or real-object photos. For characters fix proportions first (for example a head-unit canon), then details.
2. Blockout with primitives, metaballs or the Skin modifier (a skeleton of vertices and edges with a radius per vertex; scale radius with Ctrl+A in Edit Mode; add Subdivision on top). Lock proportions and silhouette here.
3. Unify with Voxel Remesh. First pass voxel size about object height / 100 to / 200 (for a 1.8 m character: 0.01-0.02 m). Smaller voxel = more detail = heavier.
4. Primary forms (large masses): big brushes at low resolution with symmetry ON. Grab, Clay Strips, Inflate, Smooth, Mask + move. Check the silhouette from front, side, top and 3/4.
5. Secondary forms (muscles, folds, major features): raise resolution (smaller voxel remesh, or Multires level 2-3, or Dyntopo). Clay, Crease, Pinch, Layer, Flatten.
6. Tertiary details (pores, wrinkles, scratches, stitching): Draw Sharp, Crease, textured brushes, alphas. Turn symmetry OFF at the end so the result is not too perfect.
7. Finish: Smooth pass, re-check silhouette, count faces, then go to Appendix I. Do not sculpt fine detail before the large forms are right.

#### H.3 Brushes and shortcuts
Brush names are the same in 4.x/5.x (in 4.3+ brushes are assets chosen from the Tool/Brush panel). Shortcuts depend on the keymap: if one does not work, use the header or the Tool tab.

| Brush | Use | Tip |
|---|---|---|
| Draw | add/remove volume | low strength, build slowly |
| Clay Strips / Clay | main forms, planes | most used brush for body forms |
| Grab | move big areas | turn on Surface falloff for clean moves |
| Smooth | clean noise | hold Shift with any brush for temporary smooth |
| Inflate / Blob | puffy volumes | use sparingly |
| Crease / Pinch | sharp valleys, fold lines | Ctrl inverts to make a ridge |
| Layer | raised plates, scales | has a height limit, good for wear |
| Flatten / Fill / Scrape | planar areas, fill dents | for hard-ish surfaces |
| Draw Sharp | crisp cuts | for final details |
| Snake Hook | pull tentacles, horns, spikes | needs high resolution or Dyntopo |
| Pose / Elastic Deform | pose and bend big parts | for fixing proportions |
| Mask | protect an area or isolate a move | Alt+M clears the mask; Ctrl+I inverts it |
| Face Sets | split into parts for hide/isolate | good for hands, ears, armor |

General keys: F = brush radius, Shift+F = strength, Ctrl = invert brush, Shift = smooth, Ctrl+R = Voxel Remesh (check the Remesh panel if it differs), Ctrl+D = toggle Dyntopo. Use a tablet if possible; otherwise lower strength and make more strokes.

#### H.4 Resolution strategy
| Method | What it does | Strength | Warning |
|---|---|---|---|
| Voxel Remesh | rebuilds the mesh with uniform quads | best for early forms, fixes stretched topology | removes UVs and shape keys |
| Dyntopo | adds/removes triangles under the brush | fast for big form changes and Snake Hook | triangle soup, removes UVs, unpredictable density |
| Multires | subdivision levels over a fixed base mesh | keeps base topology; good for details AFTER retopo and for baking | base mesh cannot change; needs a clean quad base |
Rule: voxel remesh for early forms, Multires after retopology for fine detail. Do not mix Dyntopo with Multires on the same mesh.

#### H.5 sculpt_setup.py (prepare an object for sculpting)
```python
"""Prepare a mesh for sculpting and add Multires. Run inside Blender 4.x/5.x.
Names of some tool settings changed between versions: if an attribute is missing, print dir() and adapt."""
import bpy

def prepare_for_sculpt(obj, voxel_size=0.02, symmetry_x=True, enter_sculpt=False):
    bpy.ops.object.select_all(action='DESELECT')
    obj.select_set(True)
    bpy.context.view_layer.objects.active = obj
    bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)  # sizes in meters
    obj.data.remesh_voxel_size = voxel_size
    obj.data.remesh_voxel_adaptivity = 0.0
    bpy.ops.object.voxel_remesh()
    bpy.ops.object.shade_smooth()
    # symmetry: stored on the mesh in recent versions, on the sculpt settings in older ones
    if hasattr(obj.data, 'use_mirror_x'):
        obj.data.use_mirror_x = symmetry_x
    sculpt = bpy.context.scene.tool_settings.sculpt
    if hasattr(sculpt, 'use_symmetry_x'):
        sculpt.use_symmetry_x = symmetry_x
    print('Faces after remesh:', len(obj.data.polygons))
    if enter_sculpt:
        bpy.ops.object.mode_set(mode='SCULPT')

def add_multires(obj, levels=3):
    """Subdivide the (retopologized, quad) base mesh levels times; sculpt on the top level."""
    bpy.context.view_layer.objects.active = obj
    mod = obj.modifiers.new('Multires', 'MULTIRES')
    for _ in range(levels):
        bpy.ops.object.multires_subdivide(modifier=mod.name, mode='CATMULL_CLARK')
    mod.levels = mod.sculpt_levels = mod.render_levels = levels
    return mod
```
Dyntopo (only if needed): `bpy.ops.sculpt.dynamic_topology_toggle()` in Sculpt Mode; detail settings live on `bpy.context.scene.tool_settings.sculpt` (`detail_size`, `detail_type_method`); inspect with `dir()` before setting.

#### H.6 Procedural "sculpt by code" (mode B)
`sculpt_rock_example.py`: noise-displaced rock with a flat base, Origin at the base center, Z up.
```python
"""Procedural rock: ico sphere displaced by fractal noise. Run in Blender 4.x/5.x."""
import bpy, bmesh
from mathutils import Vector, noise

def make_rock(name='Rock', radius=0.5, seed=3, subdivisions=5, bump=0.30, ridge=0.12,
              flatten_bottom=0.55, squash=(1.0, 0.85, 0.7)):
    bpy.ops.mesh.primitive_ico_sphere_add(subdivisions=subdivisions, radius=radius, location=(0, 0, 0))
    obj = bpy.context.active_object
    obj.name = name
    me = obj.data
    bm = bmesh.new()
    bm.from_mesh(me)
    off = Vector((seed * 17.3, seed * 5.1, seed * 9.7))
    for v in bm.verts:
        n = v.co.normalized()
        p = n * 1.6 + off
        d = noise.fractal(p, 1.0, 2.0, 5) * bump
        d += noise.ridged_multi_fractal(p * 1.3, 1.0, 2.0, 4, 1.0, 2.0) * ridge
        co = n * (radius * (1.0 + d))
        co = Vector((co.x * squash[0], co.y * squash[1], co.z * squash[2]))
        floor = -radius * squash[2] * flatten_bottom
        if co.z < floor:
            co.z = floor
        v.co = co
    bm.to_mesh(me)
    bm.free()
    zmin = min(v.co.z for v in me.vertices)
    for v in me.vertices:
        v.co.z -= zmin            # base on Z = 0
    for poly in me.polygons:
        poly.use_smooth = True
    me.update()
    return obj

def add_masked_displace(obj, vertex_indices, strength=0.01, scale=0.25, group='Wear'):
    """Wear/dents only where the vertex group is painted. Legacy textures; if bpy.data.textures
    is missing in a future version, use a Geometry Nodes noise instead."""
    vg = obj.vertex_groups.get(group) or obj.vertex_groups.new(name=group)
    vg.add(list(vertex_indices), 1.0, 'REPLACE')
    tex = bpy.data.textures.new('WearNoise', type='CLOUDS')
    tex.noise_scale = scale
    mod = obj.modifiers.new('WearDisplace', 'DISPLACE')
    mod.texture = tex
    mod.strength = strength
    mod.mid_level = 0.5
    mod.vertex_group = group
    return mod

if __name__ == '__main__':
    print('Blender', bpy.app.version_string)
    rock = make_rock()
    print('Triangles ~', len(rock.data.polygons))
```
Other code-driven options: Subdivision + Displace with a noise texture for terrain; Geometry Nodes (Noise Texture -> Set Position along normal) for rocks, cliffs, scales; Solidify + Displace for thick cloth. Check the result with `render_views` (Appendix B) and run `qa_all()` (Appendix C).

#### H.7 Sculpt QA and pitfalls
- Silhouette is good from front, side, top and 3/4 (use Appendix B).
- Symmetry is correct, no holes, no thin shells that will break on remesh, no floating pieces.
- Face count is known: sculpts can be 1-5 million faces. Never export a high-poly sculpt as the final GLB; retopologize first (Appendix I). Keep the high-poly as a separate hidden object/collection `HighPoly` for baking.
- Save the .blend before every Voxel Remesh and every big Multires step.

| Problem | Cause | Fix |
|---|---|---|
| Brush feels slow / viewport lags | too many faces | hide parts, lower Multires viewport level, use Face Sets isolate |
| Stretched, ugly triangles | Dyntopo or moved too far | Voxel Remesh again |
| Details vanish after Smooth | too little resolution | raise resolution before detail |
| Lumpy, noisy surface | strength too high, too many tiny strokes | lower strength, Smooth more, work from big to small |
| Thin parts (fingers, ears) break on remesh | voxel size larger than the feature | smaller voxel or sculpt those parts separately |
| UVs or shape keys lost | Voxel Remesh / Dyntopo | do UVs and shape keys after retopology |
| Looks too perfect and symmetric | symmetry never turned off | turn symmetry off for the last detail pass |

### Appendix I - Retopology

> Related (Topology and retopology): read Appendix J first; this one adds depth.

#### I.1 What it is and when it is needed
Retopology builds a new, clean, low-poly mesh over a high-poly one (sculpt, scan, voxel/Dyntopo result) so the model gets good edge flow, a sane triangle budget, clean UVs and correct deformation when animated. The high-poly shape and detail are then transferred back with baked normal maps.
- Needed: after sculpting, Dyntopo/Voxel Remesh, photogrammetry or scans, and for any character that will be animated or any asset with a strict triangle budget.
- Not needed: hard-surface models built from clean primitives and modifiers (Appendix G) that already have good topology.

#### I.2 Choose a method
| Method | Quality | Speed | Use for |
|---|---|---|---|
| Manual (Poly Build + Shrinkwrap/snapping) | best | slow | faces, hands, hero characters, anything animated |
| Quadriflow (built into Blender) | medium | fast | props, rocks, base meshes, first drafts; fix poles by hand afterward |
| Instant Meshes (free external tool) | medium | fast | similar to Quadriflow; user must install it, it is not available in the sandbox |
| Quad Remesher (paid add-on) | good | fast | production, if the user owns it |
| Decimate (Collapse/Planar) | triangle soup | very fast | LODs and static background only, never for animated characters |
| Voxel Remesh | not retopology | fast | sculpting only (Appendix H) |
Default choice: Quadriflow for props and drafts, then manual cleanup; fully manual for faces and joints. Say honestly that automatic results need hand fixes at eyes, mouth, fingers and joints.

#### I.3 Quadriflow script
Quadriflow needs a watertight mesh: merge doubles, fill holes, remove loose pieces first. Apply or evaluate Multires/modifiers before.
```python
"""retopo_tools.py - helpers for retopology. Blender 4.x/5.x."""
import bpy, bmesh
from mathutils import Vector

def clean_for_remesh(obj, merge_dist=1e-5):
    bm = bmesh.new()
    bm.from_mesh(obj.data)
    bmesh.ops.remove_doubles(bm, verts=bm.verts, dist=merge_dist)
    bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    loose = [v for v in bm.verts if not v.link_edges]
    bmesh.ops.delete(bm, geom=loose, context='VERTS')
    bm.to_mesh(obj.data)
    bm.free()
    obj.data.update()

def duplicate_evaluated(src, name):
    """Copy of src with all modifiers (Multires at its viewport level) applied, as a new object."""
    deps = bpy.context.evaluated_depsgraph_get()
    me = bpy.data.meshes.new_from_object(src.evaluated_get(deps))
    dup = bpy.data.objects.new(name, me)
    dup.matrix_world = src.matrix_world.copy()
    (bpy.context.collection or bpy.context.scene.collection).objects.link(dup)
    return dup

def retopo_quadriflow(high, target_faces=4000, name=None, symmetry=True, preserve_sharp=False):
    """Returns a new low-poly object. `high` is left untouched."""
    low = duplicate_evaluated(high, name or (high.name + '_low'))
    clean_for_remesh(low)
    bpy.ops.object.select_all(action='DESELECT')
    low.select_set(True)
    bpy.context.view_layer.objects.active = low
    bpy.ops.object.quadriflow_remesh(
        mode='FACES', target_faces=target_faces,
        use_mesh_symmetry=symmetry, use_preserve_sharp=preserve_sharp,
        use_preserve_boundary=False, smooth_normals=True, seed=0)
    print(low.name, 'faces:', len(low.data.polygons))
    return low

def shrinkwrap_to(low, high, offset=0.0):
    """Keep the low-poly on the surface of the high-poly (also useful while hand-editing)."""
    m = low.modifiers.new('Shrinkwrap', 'SHRINKWRAP')
    m.target = high
    m.wrap_method = 'NEAREST_SURFACEPOINT'
    m.offset = offset
    return m

def make_lods(obj, ratios=(0.5, 0.25, 0.1)):
    """Static LOD copies with Decimate. Not for animated characters."""
    out = []
    for i, r in enumerate(ratios, start=1):
        lod = duplicate_evaluated(obj, '%s_LOD%d' % (obj.name, i))
        mod = lod.modifiers.new('Decimate', 'DECIMATE')
        mod.ratio = r
        mod.use_collapse_triangulate = False
        deps = bpy.context.evaluated_depsgraph_get()
        me = bpy.data.meshes.new_from_object(lod.evaluated_get(deps))
        lod.modifiers.clear()
        lod.data = me
        out.append(lod)
    return out
```
If `quadriflow_remesh` fails: the mesh is not manifold, has intersecting parts, or is too heavy (decimate or voxel-remesh to a coarser version first). Read the console message.

#### I.4 Manual retopology workflow (steps for the user in Blender, or prepared by script)
1. Keep the high-poly as reference: put it in a `HighPoly` collection, make it unselectable (`hide_select = True`), show it solid or X-ray.
2. Start a new mesh object (one vertex or a plane) with Mirror (X, Clipping, Merge) and Shrinkwrap (Nearest Surface Point) modifiers; enable Show in Edit Mode and On Cage for Shrinkwrap so vertices stay on the surface. Use the script below.
3. Edit Mode: use the Poly Build tool (click to add vertices, drag from an edge to extrude a quad, Ctrl+click to delete, hold Shift to relax; the status bar shows hints). Other tools: Extrude (E), Loop Cut (Ctrl+R), Knife (K), Merge (M), Bridge Edge Loops, Grid Fill, Vertex Slide (G G), Relax with Shift+drag in Poly Build.
4. Build the main loops first (see J.2): eye rings, mouth ring, joint rings, then fill the flat areas with a regular quad grid.
5. Work at low density first. Add loops only where the form or deformation needs them.
6. Overlays: turn on Retopology overlay and Face Orientation; check from all sides, also with the high-poly hidden.
7. Finish: apply Mirror (merge center vertices), check symmetry seam, then run topology checks (J.4).

```python
def start_manual_retopo(high, name=None):
    """Create an empty retopo object with Mirror + Shrinkwrap, ready for Poly Build."""
    name = name or (high.name + '_retopo')
    me = bpy.data.meshes.new(name)
    top = max((high.matrix_world @ Vector(c)).z for c in high.bound_box)
    me.from_pydata([(0.0, 0.0, top)], [], [])
    me.update()
    low = bpy.data.objects.new(name, me)
    (bpy.context.collection or bpy.context.scene.collection).objects.link(low)
    mir = low.modifiers.new('Mirror', 'MIRROR')
    mir.use_axis[0] = True
    mir.use_clip = True
    mir.use_mirror_merge = True
    mir.merge_threshold = 0.001
    sw = shrinkwrap_to(low, high, offset=0.001)
    sw.show_in_editmode = True
    sw.show_on_cage = True
    low.show_wire = True
    low.show_in_front = True
    high.hide_select = True
    set_retopo_snapping()
    bpy.context.view_layer.objects.active = low
    return low

def set_retopo_snapping():
    """Snap new vertices onto the high-poly surface. Property names changed in 4.0; tolerant on purpose."""
    ts = bpy.context.scene.tool_settings
    ts.use_snap = True
    for attr, val in (('snap_elements_individual', {'FACE_PROJECT'}),
                      ('snap_elements', {'FACE_PROJECT'}),
                      ('snap_elements', {'FACE'})):
        try:
            setattr(ts, attr, val)
            break
        except Exception:
            continue
    try:
        ts.use_snap_backface_cull = True
    except Exception:
        pass
```
If a property fails, tell the user to set Snap To = Face (Project Individual Elements) in the header manually.

#### I.5 Targets
| Asset | Typical triangle budget (rule of thumb, confirm with the user's engine) |
|---|---|
| Mobile prop | 300 - 3k |
| PC/console prop | 1k - 15k |
| Background NPC | 5k - 20k |
| Hero character (PC/console) | 30k - 100k, the head often takes a third |
| Web/game car (same budget as the Appendix G build plan) | 80k - 150k |
LOD ratios: LOD0 100%, LOD1 about 50%, LOD2 about 25%, LOD3 about 10%.

#### I.6 UV after retopology
Unwrap the low-poly: mark seams in low-visibility places (back of head, inner arms, under objects), `bpy.ops.uv.unwrap(method='CONFORMAL' or 'ANGLE_BASED', margin=0.02)` in Edit Mode, mirror UVs only if the texture is symmetric, keep texel density even, pack islands (`bpy.ops.uv.pack_islands(margin=0.01)`). Check for stretching with a checker texture.

#### I.7 Bake high-poly detail onto the low-poly (normal map)
Needs UVs on the low-poly, the high-poly and low-poly in the same place, and Cycles. Triangulate the low-poly (Triangulate modifier, applied or kept for export) before baking so the baked normals match the exported mesh.
```python
def bake_normal(high, low, size=2048, cage_extrusion=0.02, max_ray=0.05, margin=16, out_path=None):
    scene = bpy.context.scene
    scene.render.engine = 'CYCLES'
    scene.cycles.device = 'CPU'
    scene.cycles.samples = 16
    img = bpy.data.images.new('%s_normal' % low.name, size, size, alpha=False)
    img.colorspace_settings.name = 'Non-Color'
    if not low.data.materials:
        low.data.materials.append(bpy.data.materials.new('%s_mat' % low.name))
    mat = low.data.materials[0]
    try:
        mat.use_nodes = True      # deprecated in 5.x, harmless
    except Exception:
        pass
    nt = mat.node_tree
    tex = nt.nodes.new('ShaderNodeTexImage')
    tex.image = img
    nt.nodes.active = tex                      # the bake writes into the ACTIVE image node
    bake = scene.render.bake
    bake.use_selected_to_active = True
    bake.cage_extrusion = cage_extrusion
    bake.max_ray_distance = max_ray
    bake.margin = margin
    bake.normal_space = 'TANGENT'
    bpy.ops.object.select_all(action='DESELECT')
    high.select_set(True)
    low.select_set(True)
    bpy.context.view_layer.objects.active = low   # selected = high, active = low
    bpy.ops.object.bake(type='NORMAL')
    if out_path:
        img.filepath_raw = out_path
        img.file_format = 'PNG'
        img.save()
    # hook it up: Image (Non-Color) -> Normal Map node -> Principled Normal
    bsdf = nt.nodes.get('Principled BSDF')
    if bsdf:
        nm = nt.nodes.new('ShaderNodeNormalMap')
        nt.links.new(tex.outputs['Color'], nm.inputs['Color'])
        nt.links.new(nm.outputs['Normal'], bsdf.inputs['Normal'])
    return img
```
Check: render the low-poly with the normal map and compare with the high-poly (Appendix B). Common bake errors: black/odd areas = rays miss (raise `cage_extrusion`/`max_ray`), seams = small `margin`, inverted bumps = flipped normals or wrong green channel for the target engine (Blender and glTF/Unity use OpenGL style Y+), wrong results when the low-poly is not triangulated the same way as export. Also bake AO or curvature the same way (`type='AO'`) if needed. Procedural/baked textures must exist as images before glTF export.

#### I.8 Retopology QA
- Run `topology_report(obj)` (J.4): quads >= 90% for animated organic meshes, no n-gons, no poles of 6 or more edges, no non-manifold edges.
- Compare with the high-poly: silhouette and proportions (Appendix B renders side by side), dimensions within tolerance (Appendix C `qa_all`).
- Triangle count within budget, UVs inside 0-1 without overlaps (unless mirrored on purpose), scale applied, normals consistent.
- Deformation test after rigging (K.7): bend elbow, knee, jaw and look at the loops.

| Problem | Cause | Fix |
|---|---|---|
| Quadriflow error | non-manifold, loose parts, intersections | `clean_for_remesh`, voxel remesh once, retry |
| Quadriflow loops ignore anatomy | automatic flow | hand-fix eyes/mouth/joints (J.2) or retopologize those areas manually |
| Low-poly floats above or sinks into high-poly | shrinkwrap offset or snap wrong | offset 0.001, or Apply Shrinkwrap once |
| Shading artifacts on low-poly | n-gons, flipped normals, no triangulation before bake | clean, Triangulate before bake |
| Detail lost | low-poly too coarse or cage too small | more loops in detailed areas, bigger cage extrusion |

### Appendix J - Professional topology

> Related (Topology and retopology): start here; for more depth see I, AI.

Good topology is what makes a mesh deform, shade, subdivide, unwrap and optimize well. Judge and build it with the rules below, then verify with `topology_report` (J.4). Appendix G says how to build shapes; this appendix says how the polygons must be arranged.

#### J.1 Core rules
1. Quads first. Triangles are acceptable on static or hard-surface game assets where they do not distort shading, and everything is triangulated on export anyway. Avoid n-gons (5+ sides), except on flat faces of hard-surface meshes that will not be subdivided or deformed.
2. Edge flow follows the form and the direction of deformation (muscles, folds, panel lines). Loops should continue around the object, not stop at random.
3. Ring loops around anything that opens, closes or bends: eyes, mouth, nostrils, ears, elbows, knees, knuckles, wrists, ankles, wheel arches, door openings.
4. Density follows need: more polygons where there is detail, curvature or deformation, fewer on flat or hidden areas. Keep quad sizes fairly even next to each other (even texel density and smooth shading).
5. Poles (vertices with 3 or 5 edges) cannot be avoided completely. Keep them few, and place them on flat, low-motion areas (forehead, cheek sides, flat panels), never in the middle of a joint, a silhouette curve or a highlight. Avoid vertices with 6 or more edges.
6. Silhouette first: put loops where the outline curves, so the shape holds at low poly.
7. Symmetry: build half, Mirror, and make sure the center vertices are exactly on the axis (Clipping + merge). No doubled vertices on the seam.
8. Clean mesh: no doubles, no loose vertices or edges, no zero-area faces, consistent normals, scale applied, no interior faces.
9. Subdivision-friendly: add support (holding) loops near edges that must stay sharp, or use Bevel/crease weights; do not rely on tiny triangles.
10. Plan for UVs: quads close to square, seams on edge loops in hidden places.

#### J.2 Edge flow guide by area
| Area | Flow pattern | Notes |
|---|---|---|
| Eye | 2-3 concentric rings around the eye socket (eyelid rings) | extra loop on the upper lid so blinking folds correctly |
| Mouth | concentric rings around the lips, continuing to the chin and cheeks | corners of the mouth need a loop each side; avoid a pole at the corner |
| Nose | ring around nostril, loops continue up the bridge and down to the lip | |
| Cheek / forehead | forehead horizontal bands; a loop along the nasolabial fold | poles go on the cheek side, not on the fold |
| Neck | horizontal rings; vertical loops continue to the jaw and collar | |
| Shoulder | radial flow around the deltoid; a star-like pole on the shoulder top, not on the joint | clavicle and chest loops flow into the arm |
| Elbow / knee | 3 loops: one at the joint, one on each side; fully around the limb | more loops on the inner side helps bending |
| Hand / fingers | each finger a clean tube with a loop at each knuckle (at least 2-3 per joint region) | palm: loops flow into the base of each finger |
| Torso | horizontal rings at chest, waist, hips; vertical loops follow the spine and sternum | |
| Foot | ring at ankle; loops across the arch and toe joints | |
| Cloth | loops follow where folds will form; denser at wrinkles and cuffs | |
| Hard-surface panels | panel lines are edge loops; hold loops 1-2 beside each sharp edge | wheel arches and holes: circles with 24-48 segments (a multiple of 8 for easy bridging) |
Holes and circles: cylinder caps as triangle fans or a grid fill, not n-gons, when the part will be subdivided or deformed.

#### J.3 Hard-surface and shading practice
- Bevel modifier (width 0.002-0.01 m, 2-3 segments, `limit_method='ANGLE'`) on every visible hard edge; in 4.1+ enable `harden_normals` or add Weighted Normal so shading stays flat across large faces.
- Auto Smooth is gone since 4.1: use Smooth by Angle (`bpy.ops.object.shade_smooth_by_angle`) and `bpy.ops.mesh.mark_sharp()` for chosen edges.
- After Boolean cuts, clean the result: dissolve degenerate faces, merge near vertices, check for tiny triangles at the cut edges, then remesh or manually reconnect where subdivision is needed.
- Keep flat areas low-poly and put the polygons into curves, bevels and holes.
- Triangulate before baking and before export (Triangulate modifier, quality `BEAUTY` or `FIXED`), so the baked normals match the engine's triangles.

#### J.4 topology_check.py (topology quality report)
```python
"""Topology quality report for one mesh object. Works on the base mesh by default,
or on the evaluated mesh (modifiers applied) with evaluated=True. Blender 4.x/5.x."""
import bpy, bmesh
from collections import Counter

def topology_report(obj, evaluated=False, max_list=15, skinny_ratio=4.0):
    if evaluated:
        deps = bpy.context.evaluated_depsgraph_get()
        ev = obj.evaluated_get(deps)
        me = ev.to_mesh()
    else:
        me = obj.data
    bm = bmesh.new()
    bm.from_mesh(me)

    faces = len(bm.faces)
    tris = sum(1 for f in bm.faces if len(f.verts) == 3)
    quads = sum(1 for f in bm.faces if len(f.verts) == 4)
    ngons = faces - tris - quads
    tri_equiv = sum(len(f.verts) - 2 for f in bm.faces)
    valence = Counter(len(v.link_edges) for v in bm.verts if v.link_edges)
    poles3 = [v.index for v in bm.verts if len(v.link_edges) == 3]
    poles5 = [v.index for v in bm.verts if len(v.link_edges) == 5]
    poles6 = [v.index for v in bm.verts if len(v.link_edges) >= 6]
    non_manifold = sum(1 for e in bm.edges if not e.is_manifold)
    boundary = sum(1 for e in bm.edges if e.is_boundary)
    loose = sum(1 for v in bm.verts if not v.link_edges)
    zero_area = sum(1 for f in bm.faces if f.calc_area() < 1e-9)
    doubles = len(bmesh.ops.find_doubles(bm, verts=bm.verts, dist=1e-5)['targetmap'])
    skinny = 0
    for f in bm.faces:
        if len(f.verts) == 4:
            lens = [e.calc_length() for e in f.edges]
            if min(lens) > 0 and max(lens) / min(lens) > skinny_ratio:
                skinny += 1

    bm.free()
    if evaluated:
        ev.to_mesh_clear()

    quad_ratio = quads / faces if faces else 0.0
    flags = []
    if ngons: flags.append('%d n-gons' % ngons)
    if poles6: flags.append('%d poles with 6+ edges' % len(poles6))
    if non_manifold: flags.append('%d non-manifold edges' % non_manifold)
    if loose: flags.append('%d loose vertices' % loose)
    if zero_area: flags.append('%d zero-area faces' % zero_area)
    if doubles: flags.append('%d doubled vertices' % doubles)
    if skinny: flags.append('%d skinny quads' % skinny)
    if quad_ratio < 0.9: flags.append('quads %.0f%% (< 90%% for animated organic meshes)' % (quad_ratio * 100))
    if len(poles3) + len(poles5) > 0.05 * max(faces, 1):
        flags.append('many poles: %d (3-edge) + %d (5-edge)' % (len(poles3), len(poles5)))

    print('--- Topology: %s ---' % obj.name)
    print('faces %d | quads %d | tris %d | n-gons %d | triangles-equivalent %d | boundary edges %d'
          % (faces, quads, tris, ngons, tri_equiv, boundary))
    print('valence histogram:', dict(sorted(valence.items())))
    print('poles3 %d, poles5 %d (first indices: %s)' % (len(poles3), len(poles5), (poles3 + poles5)[:max_list]))
    print('FLAGS:', flags if flags else 'ok')
    return {'faces': faces, 'quads': quads, 'tris': tris, 'ngons': ngons, 'tri_equiv': tri_equiv,
            'quad_ratio': quad_ratio, 'poles3': poles3, 'poles5': poles5, 'poles6': poles6,
            'non_manifold': non_manifold, 'loose': loose, 'doubles': doubles, 'flags': flags}

def cleanup_mesh(obj, merge_dist=1e-5):
    """Merge doubles, drop loose geometry and degenerate faces, fix normals."""
    bm = bmesh.new()
    bm.from_mesh(obj.data)
    bmesh.ops.remove_doubles(bm, verts=bm.verts, dist=merge_dist)
    bmesh.ops.dissolve_degenerate(bm, dist=merge_dist, edges=bm.edges)
    bmesh.ops.delete(bm, geom=[v for v in bm.verts if not v.link_edges], context='VERTS')
    bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    bm.to_mesh(obj.data)
    bm.free()
    obj.data.update()

def add_wire_preview(obj, thickness=0.002):
    """Wireframe copy so Cycles review renders (Appendix B) show the topology.
    Hide or delete objects named *_WIRE before export."""
    wire = obj.copy()
    wire.data = obj.data.copy()
    wire.data.materials.clear()
    wire.name = obj.name + '_WIRE'
    mat = bpy.data.materials.new('WirePreview')
    try:
        mat.use_nodes = True
    except Exception:
        pass
    mat.node_tree.nodes['Principled BSDF'].inputs['Base Color'].default_value = (0.0, 0.0, 0.0, 1.0)
    wire.data.materials.append(mat)
    m = wire.modifiers.new('Wire', 'WIREFRAME')
    m.thickness = thickness
    m.use_replace = True
    (bpy.context.collection or bpy.context.scene.collection).objects.link(wire)
    return wire
```
Targets for an animated organic mesh: quads at least 90%, no n-gons, no poles with 6+ edges, no non-manifold edges or doubles, few poles and none at joint centers. Static hard-surface game assets can have more triangles; judge by shading and budget.

#### J.5 Review workflow
1. Run `topology_report` and fix the flags.
2. Render a wireframe preview (`add_wire_preview` + `render_views`) from front, side and 3/4, and inspect loops around eyes, mouth, joints, wheel arches, panel lines.
3. Check shading with a clearcoat or matcap-like material under a strong key light: pinching, creases or dark spots mean bad normals or n-gons.
4. Apply a Subdivision modifier level 1-2 temporarily to look for pinching (if the asset should subdivide).
5. After rigging, run the deformation test poses (K.7) and add loops where the mesh collapses.
6. Report to the user in plain terms: counts, what was fixed, what remains.

| Problem | Cause | Fix |
|---|---|---|
| Pinching when subdivided | pole or triangle on a curved area, or uneven support loops | move the pole to a flat area, even out loops |
| Shading creases on flat panels | n-gons, uneven triangulation, non-weighted normals | triangulate evenly, Weighted Normal, smooth by angle |
| Mesh collapses at elbow/knee/shoulder | too few loops, loops not circling the limb | 3 loops at the joint, extra loops on the inner side |
| Stretched UVs | long thin quads, uneven density | re-space loops, add seams, check with checker texture |
| Mirror seam visible | center vertices not on the axis or not merged | Clipping + merge, `cleanup_mesh`, recalc normals |
| Triangle spirals / "tri soup" | Decimate or Dyntopo output used as final topology | retopologize (Appendix I) |
| Hole bridging looks bad | different vertex counts on the two loops | use the same segment count or multiples (24/48) |

### Appendix K - Rigging

> Related (Rigging): start here; for more depth see AB.

**Contents:** K.1 When to rig, rig types, honest limits | K.2 Prerequisites checklist | K.3 Bone concepts and naming | K.4 rig_tools.py - build an armature from a bone list, humanoid example, IK | K.5 Binding: skinned characters and rigid mechanical parts | K.6 Weights, constraints, shape keys, Rigify | K.7 Test poses and basic animation | K.8 Export rigged models | K.9 rig_qa.py and common errors

#### K.1 When to rig, rig types, honest limits
Rig only when something must move or be posed. Pick the lightest method that does the job:

| Case | Method | Notes |
|---|---|---|
| Web/Three.js vehicle (wheels, doors, steering) | NO armature: separate objects, Origin at the pivot, clear names | the engine rotates the nodes directly (Appendix G structure) |
| Vehicle for Blender animation, Unity or Unreal skeletal use | armature with rigid bones (K.5) | each bone = one moving part |
| Character or creature with a bending body | armature + skinned mesh (vertex groups) | needs good loops (Appendix J) |
| Faces, cloth correctives, breathing | shape keys (K.6), optionally driven by bones | names compatible with the target (for example ARKit names) |
| Quick humanoid | Rigify (K.6) | great in Blender; needs baking for export |
| Game export | deform bones only, max 4 influences per vertex, simple hierarchy | verify in the engine |

Honest limits: weight painting and pose polish are interactive work. A script can build bones, bind with automatic weights, clean/normalize/limit weights, run tests and render poses; it cannot judge how a shoulder looks. Never call a rig finished until test poses were rendered and looked at (K.7). Ask the user for screenshots of poses when you cannot run Blender yourself.

Pipeline: final topology (Appendix I/J) -> UVs -> apply scale/rotation -> armature (K.4) -> bind (K.5) -> weights (K.6) -> controls/IK/shape keys -> test poses (K.7) -> QA (K.9) -> export (K.8). Do the rig AFTER topology is final: Voxel Remesh, Dyntopo, Decimate, Quadriflow and most mesh edits destroy vertex groups and shape keys.

#### K.2 Prerequisites checklist
- Scale and rotation applied on the mesh (`Ctrl+A`), Origin sensible (character at floor center, vehicle at base center), units in meters.
- Rest pose: T-pose or A-pose (A-pose, arms about 45 degrees down, deforms shoulders better for games); legs slightly apart; knees and elbows with a very slight bend in the correct direction so IK knows which way to bend.
- Clean topology: loops at joints (J.2), no doubles, no interior faces, loose parts merged or separate on purpose, no non-manifold geometry (Automatic Weights fails on it).
- Symmetric mesh if you want mirrored weights.
- Convention: character faces -Y, left side on +X; vehicle front toward +Y.

#### K.3 Bone concepts and naming
- An armature has bones with head, tail and roll. Edit Mode builds the rest pose; Pose Mode moves bones without changing the rest pose.
- Hierarchy: parent bones move children. `use_connect` snaps the child head to the parent tail (spines, limbs); unconnected for shoulders, thighs and independent parts.
- Deform bones (`use_deform=True`) move the mesh and are what the game engine receives. Control bones (IK targets, poles, helpers) have `use_deform=False` and stay in Blender.
- Names: `Name.L` / `Name.R` (also works with Mirror/Symmetrize and mirrored weights), no spaces, unique, English, consistent (`upper_arm`, `forearm`, `hand`, `thigh`, `shin`, `foot`, `toe`). Game engines map humanoids by name or by their own avatar tool.
- Roll: the bend axis of limbs depends on roll; after creating bones you can set it in Edit Mode with `bpy.ops.armature.calculate_roll(type='GLOBAL_POS_Z')` (select bones first), then limbs bend consistently around local X.
- Bone collections (Blender 4.0+, replaced bone layers) group bones for display: `arm.collections.new('Deform')`.
- Rotation mode: use Euler XYZ on bones you animate by hand (`pb.rotation_mode = 'XYZ'`), avoid mixing quaternion and Euler without knowing why.

#### K.4 rig_tools.py - build an armature from a bone list, humanoid example, IK
```python
"""rig_tools.py - armature helpers for Blender 4.x/5.x. Characters face -Y, left side +X."""
import bpy, math
from mathutils import Vector

def build_armature(name, bones, location=(0, 0, 0)):
    """bones: list of dicts {name, head, tail, parent=None, connect=False, deform=True, roll=0.0}.
    A parent must appear before its children. Coordinates are armature-local meters."""
    arm_data = bpy.data.armatures.new(name)
    arm_obj = bpy.data.objects.new(name, arm_data)
    (bpy.context.collection or bpy.context.scene.collection).objects.link(arm_obj)
    arm_obj.location = location
    bpy.ops.object.select_all(action='DESELECT')
    arm_obj.select_set(True)
    bpy.context.view_layer.objects.active = arm_obj
    bpy.ops.object.mode_set(mode='EDIT')
    eb = arm_data.edit_bones
    for b in bones:
        e = eb.new(b['name'])
        e.head = Vector(b['head'])
        e.tail = Vector(b['tail'])
        e.roll = b.get('roll', 0.0)
        e.use_deform = b.get('deform', True)
        if b.get('parent'):
            e.parent = eb[b['parent']]
            e.use_connect = b.get('connect', False)
    bpy.ops.object.mode_set(mode='OBJECT')
    return arm_obj

def humanoid_bones(h=1.8):
    """Approximate proportions as fractions of body height h (ESTIMATED: fit the joints to the
    mesh in Edit Mode afterwards, or compute them from the mesh bounding box and landmarks)."""
    z = lambda f: f * h
    bones = []
    def add(name, head, tail, parent=None, connect=False, deform=True):
        bones.append({'name': name, 'head': head, 'tail': tail, 'parent': parent,
                      'connect': connect, 'deform': deform})
    add('hips',  (0, 0, z(.53)), (0, 0, z(.58)))
    add('spine', (0, 0, z(.58)), (0, 0, z(.68)), 'hips', True)
    add('chest', (0, 0, z(.68)), (0, 0, z(.78)), 'spine', True)
    add('neck',  (0, 0, z(.78)), (0, 0, z(.84)), 'chest', True)
    add('head',  (0, 0, z(.84)), (0, 0, z(.97)), 'neck', True)
    for side, s in (('L', 1), ('R', -1)):
        x = lambda f, s=s: s * f * h
        add('shoulder.' + side,   (x(.02), 0, z(.77)),   (x(.09), 0, z(.77)), 'chest')
        add('upper_arm.' + side,  (x(.09), 0, z(.77)),   (x(.276), z(.01), z(.77)), 'shoulder.' + side, True)
        add('forearm.' + side,    (x(.276), z(.01), z(.77)), (x(.422), 0, z(.77)), 'upper_arm.' + side, True)
        add('hand.' + side,       (x(.422), 0, z(.77)),  (x(.53), 0, z(.77)), 'forearm.' + side, True)
        add('thigh.' + side,      (x(.055), 0, z(.53)),  (x(.055), -z(.01), z(.285)), 'hips')
        add('shin.' + side,       (x(.055), -z(.01), z(.285)), (x(.055), 0, z(.045)), 'thigh.' + side, True)
        add('foot.' + side,       (x(.055), 0, z(.045)), (x(.055), -z(.08), z(.02)), 'shin.' + side, True)
        add('toe.' + side,        (x(.055), -z(.08), z(.02)), (x(.055), -z(.12), z(0.0)), 'foot.' + side, True)
    return bones

def add_ik_limb(arm_obj, tip_bone, chain_len, ik_name, ik_pos, pole_name=None, pole_pos=None):
    """IK for a limb. tip_bone 'shin.L' with chain_len 2 = shin + thigh; ik_pos = tip bone TAIL position.
    The pole angle depends on bone roll: try 0, 90, -90, 180 until the limb does not twist."""
    bpy.context.view_layer.objects.active = arm_obj
    bpy.ops.object.mode_set(mode='EDIT')
    eb = arm_obj.data.edit_bones
    ik = eb.new(ik_name)
    ik.head = Vector(ik_pos)
    ik.tail = Vector(ik_pos) + Vector((0, 0, 0.1))
    ik.use_deform = False
    if pole_name:
        pole = eb.new(pole_name)
        pole.head = Vector(pole_pos)
        pole.tail = Vector(pole_pos) + Vector((0, 0, 0.1))
        pole.use_deform = False
    bpy.ops.object.mode_set(mode='POSE')
    c = arm_obj.pose.bones[tip_bone].constraints.new('IK')
    c.target = arm_obj
    c.subtarget = ik_name
    c.chain_count = chain_len
    if pole_name:
        c.pole_target = arm_obj
        c.pole_subtarget = pole_name
        c.pole_angle = math.radians(-90)
    bpy.ops.object.mode_set(mode='OBJECT')
    return c

def assign_bone_collection(arm_obj, bone_names, coll_name):
    arm = arm_obj.data
    if not hasattr(arm, 'collections'):      # before 4.0 there are bone layers instead
        return
    coll = arm.collections.get(coll_name) or arm.collections.new(coll_name)
    for n in bone_names:
        coll.assign(arm.bones[n])

# usage
# arm = build_armature('Rig', humanoid_bones(1.8))
# add_ik_limb(arm, 'shin.L', 2, 'foot_ik.L', (0.099, 0, 0.081), 'knee_pole.L', (0.099, -0.6, 0.5))
```

#### K.5 Binding: skinned characters and rigid mechanical parts
Skinned mesh with automatic weights:
```python
def bind_auto(mesh_obj, arm_obj):
    """Armature + Automatic Weights. Needs a manifold mesh without doubles and scale applied."""
    bpy.ops.object.select_all(action='DESELECT')
    mesh_obj.select_set(True)
    arm_obj.select_set(True)
    bpy.context.view_layer.objects.active = arm_obj       # armature must be active
    bpy.ops.object.parent_set(type='ARMATURE_AUTO')
    print('Vertex groups:', [g.name for g in mesh_obj.vertex_groups][:12])
```
If it reports "Bone Heat Weighting: failed to find solution": fix doubles, non-manifold or intersecting parts, zero-length bones, unapplied scale, or bones outside the mesh; or bind with `type='ARMATURE_NAME'` (empty groups) or `'ARMATURE_ENVELOPE'` and paint the weights by hand.

Rigid parts (vehicle, robot, props): full weight to ONE bone; no deformation, exports as a normal skin:
```python
def bind_rigid(obj, arm_obj, bone_name):
    vg = obj.vertex_groups.get(bone_name) or obj.vertex_groups.new(name=bone_name)
    vg.add(list(range(len(obj.data.vertices))), 1.0, 'REPLACE')
    if not any(m.type == 'ARMATURE' for m in obj.modifiers):
        mod = obj.modifiers.new('Armature', 'ARMATURE')
        mod.object = arm_obj
    obj.parent = arm_obj
    obj.matrix_parent_inverse = arm_obj.matrix_world.inverted()   # keeps the world position
```
Alternative in the UI: Ctrl+P > Bone parents the object to a bone (the child is placed relative to the bone tail, so use the operator rather than setting `parent_bone` by hand). It is fine in Blender, but it is not a skin for engines.

Vehicle rig (front toward +Y, wheel centers in meters):
```python
def build_vehicle_rig(name, wheels, doors=None):
    """wheels: {'FL': (x, y, z), 'FR': ..., 'RL': ..., 'RR': ...}  centers; x > 0 is the right side.
    doors: {'door_FL': ((hx, hy, hz_bottom), hinge_height)} hinge axis vertical.
    Bones: root > body > steer.FL/FR > wheel.FL/FR ; wheel.RL/RR under body ; door bones under body."""
    bones = [
        {'name': 'root', 'head': (0, 0, 0), 'tail': (0, 0.5, 0)},
        {'name': 'body', 'head': (0, 0, 0.3), 'tail': (0, 0.5, 0.3), 'parent': 'root'},
    ]
    for key, (x, y, z) in wheels.items():
        parent = 'body'
        if key in ('FL', 'FR'):
            bones.append({'name': 'steer.' + key, 'head': (x, y, z), 'tail': (x, y, z + 0.3), 'parent': 'body'})
            parent = 'steer.' + key
        d = 0.15 if x > 0 else -0.15                    # bone axis = axle, so spin = local Y rotation
        bones.append({'name': 'wheel.' + key, 'head': (x, y, z), 'tail': (x + d, y, z), 'parent': parent})
    for dname, ((hx, hy, hz), height) in (doors or {}).items():
        bones.append({'name': dname, 'head': (hx, hy, hz), 'tail': (hx, hy, hz + height), 'parent': 'body'})
    return build_armature(name, bones)

def limit_door(arm_obj, bone_name, max_deg=70, right_side=True):
    pb = arm_obj.pose.bones[bone_name]
    pb.rotation_mode = 'XYZ'
    pb.lock_location = (True, True, True)
    pb.lock_rotation = (True, False, True)              # only rotation around the hinge (local Y)
    c = pb.constraints.new('LIMIT_ROTATION')
    c.owner_space = 'LOCAL'
    c.use_limit_y = True
    lo, hi = (0.0, math.radians(max_deg)) if not right_side else (-math.radians(max_deg), 0.0)
    c.min_y, c.max_y = lo, hi

def drive_wheel_spin(arm_obj, wheel_bone, root_bone='root', radius=0.35, forward_sign=-1):
    """Blender-only driver: wheel spin follows root movement along Y (spin = distance / radius).
    forward_sign = -1 when the bone points toward +X, +1 when toward -X; verify by looking at it."""
    pb = arm_obj.pose.bones[wheel_bone]
    pb.rotation_mode = 'XYZ'
    fc = pb.driver_add('rotation_euler', 1)
    d = fc.driver
    d.type = 'SCRIPTED'
    var = d.variables.new()
    var.name = 'dist'
    var.type = 'TRANSFORMS'
    t = var.targets[0]
    t.id = arm_obj
    t.bone_target = root_bone
    t.transform_type = 'LOC_Y'
    t.transform_space = 'WORLD_SPACE'
    d.expression = '%d * dist / %f' % (forward_sign, radius)
```
Drivers do not export to glTF/FBX: the game code must rotate `wheel.*`, `steer.*` and door bones itself (or bake animation). Wheel radius must come from the researched SPEC (Appendix E).

#### K.6 Weights, constraints, shape keys, Rigify
Weight painting (interactive, tell the user these steps):
1. Select the mesh, then Ctrl+click the armature to enter Weight Paint with bone selection (or pick bones in Pose Mode and switch). Red = 1, blue = 0.
2. Fix from the root outward: hips/spine first, then limbs, hands, head. Use Draw/Add/Subtract with low strength, Blur/Average to smooth, Gradient for long transitions.
3. Turn on Auto Normalize and X-Mirror; limit influences to 4 for games.
4. Pose the rig (Pose Mode) while painting; fix the worst areas: shoulders, elbows, knees, hips, jaw, wrists.
5. Joints need loops (J.2); weights cannot fix too few loops.

```python
def finalize_weights(mesh_obj, max_influences=4, clean_limit=0.01):
    """Clean tiny weights, limit influences and normalize. mesh_obj needs an Armature modifier."""
    bpy.ops.object.select_all(action='DESELECT')
    mesh_obj.select_set(True)
    bpy.context.view_layer.objects.active = mesh_obj
    bpy.ops.object.vertex_group_clean(group_select_mode='BONE_DEFORM', limit=clean_limit, keep_single=True)
    bpy.ops.object.vertex_group_limit_total(group_select_mode='BONE_DEFORM', limit=max_influences)
    bpy.ops.object.vertex_group_normalize_all(group_select_mode='BONE_DEFORM', lock_active=False)

def mirror_weights(mesh_obj):
    """Left -> right (paint one side first). Needs a symmetric mesh and .L/.R names."""
    bpy.context.view_layer.objects.active = mesh_obj
    bpy.ops.object.vertex_group_mirror(mirror_weights=True, flip_group_names=True, all_groups=True)
```
Constraints and controls:
| Tool | Use |
|---|---|
| IK (K.4) | legs/arms that must reach a point (feet planted) |
| Copy Rotation / Copy Location | a bone follows another (twist bones, wheel pairs) |
| Limit Rotation | joint ranges (knee only bends one way, doors stop at the hinge limit) |
| Damped Track / Track To | eyes and head look at a target |
| Stretch To | squash/stretch, cables |
| Child Of | grab/hold (a hand holding an object) |
| Drivers + custom properties | one slider controls many things (finger curl, door open amount) |
Twist problems ("candy wrapper" at forearm/shoulder): add twist bones with Copy Rotation limited to the twist axis, and more loops.

Shape keys (face, correctives): add them on the FINAL topology only.
```python
def add_shape_key(obj, name, value=0.0):
    if obj.data.shape_keys is None:
        obj.shape_key_add(name='Basis', from_mix=False)
    sk = obj.shape_key_add(name=name, from_mix=False)
    sk.value = value
    sk.slider_min, sk.slider_max = 0.0, 1.0
    return sk
```
Then edit the new key in Edit/Sculpt Mode with the key selected. For web/AR face rigs use the target's names (for example ARKit: `eyeBlinkLeft`, `eyeBlinkRight`, `jawOpen`, `mouthSmileLeft`, `mouthSmileRight`, `browInnerUp`). glTF exports shape keys as morph targets.

Rigify (quick humanoid, Blender-only workflow):
```python
bpy.ops.preferences.addon_enable(module='rigify')     # if it fails, enable it in Preferences > Add-ons
bpy.ops.object.armature_human_metarig_add()           # creates the 'metarig'
# 1) fit the metarig to the mesh in Edit Mode (move/scale bones to joints, do not add/remove bones)
# 2) with the metarig active:
bpy.ops.pose.rigify_generate()                        # creates the object 'rig'
# 3) bind the mesh to 'rig' with Automatic Weights (bind_auto): weights go to the DEF- bones
```
Rigify controls (IK/FK, custom shapes) do not export. For glTF/Unity: bake the animation onto the DEF- deform bones and export with `export_def_bones=True` (K.8). Be honest that fitting the metarig and the first weight pass still need a human eye.

#### K.7 Test poses and basic animation
Never claim a rig works without rendering test poses. Check: arms up and down, elbow and knee bend about 90 degrees, hip and shoulder rotation, torso twist, head turn, jaw open, squat, wheels spinning and steering at full lock, doors fully open.
```python
import os, math

def reset_pose(arm_obj):
    for pb in arm_obj.pose.bones:
        pb.rotation_mode = 'XYZ'
        pb.rotation_euler = (0.0, 0.0, 0.0)
        pb.location = (0.0, 0.0, 0.0)
        pb.scale = (1.0, 1.0, 1.0)

def apply_pose(arm_obj, pose_deg):
    """pose_deg: {'forearm.L': (x_deg, y_deg, z_deg)} in bone-local Euler XYZ.
    Axes and signs depend on bone roll: check the first render and flip signs if needed."""
    for bone, (x, y, z) in pose_deg.items():
        pb = arm_obj.pose.bones[bone]
        pb.rotation_mode = 'XYZ'
        pb.rotation_euler = (math.radians(x), math.radians(y), math.radians(z))

def render_pose_set(arm_obj, poses, out_dir):
    """poses: {'elbow_bend': {...}, 'squat': {...}}. Uses render_views from Appendix B."""
    from render_views import render_views
    for name, pose in poses.items():
        reset_pose(arm_obj)
        apply_pose(arm_obj, pose)
        bpy.context.view_layer.update()
        render_views(os.path.join(out_dir, name))
    reset_pose(arm_obj)
```
Look at the renders, list the defects (collapsing elbow, stretched shoulder, wheel not spinning on its axis), fix weights or loops, repeat.

Basic keyframes (character or vehicle):
```python
scene = bpy.context.scene
scene.render.fps = 24
scene.frame_start, scene.frame_end = 1, 48
pb = arm_obj.pose.bones['wheel.FL']
for frame, deg in ((1, 0.0), (48, 360.0 * 4)):
    pb.rotation_euler[1] = math.radians(deg)
    pb.keyframe_insert(data_path='rotation_euler', index=1, frame=frame)
```
In Blender 4.4/5.x actions are slotted/layered, so inspect the Action API before editing F-curves in code; keyframe insertion as above is stable. For a continuous spin use a driver (Blender) or code in the engine.

#### K.8 Export rigged models
```python
def export_rigged_glb(path, objs):
    """objs: the armature and its meshes. export_apply is OFF on purpose: applying modifiers
    prevents exporting shape keys; apply other modifiers (Mirror, Bevel...) yourself first."""
    bpy.ops.object.select_all(action='DESELECT')
    for o in objs:
        o.select_set(True)
    bpy.ops.export_scene.gltf(filepath=path, export_format='GLB', use_selection=True,
        export_apply=False, export_skins=True, export_def_bones=True,
        export_animations=True, export_morph=True, export_yup=True)
```
- Unity FBX: `bpy.ops.export_scene.fbx(filepath=..., use_selection=True, object_types={'ARMATURE', 'MESH'}, add_leaf_bones=False, use_armature_deform_only=True, bake_anim=True)`. Leaf bones off, deform bones only, scale applied. Humanoid avatars in Unity map by bone names: use the standard names or map them in the Avatar window.
- Procedural materials and drivers do not export; bake materials, bake or replace drivers.
- Re-import the exported file into an empty scene, pose a bone and render once to confirm that the skin works (same rule as Stage 7 in `SKILL.md`).

#### K.9 rig_qa.py and common errors
```python
import bpy


def rig_qa(arm_obj, max_influences=4, norm_tol=0.01):
    """Checks armature and bound meshes. Returns a list of issues (empty = ok)."""
    issues = []
    arm = arm_obj.data
    if tuple(round(s, 4) for s in arm_obj.scale) != (1.0, 1.0, 1.0):
        issues.append('armature scale not applied')
    names = {b.name for b in arm.bones}
    for b in arm.bones:
        if b.length < 1e-4:
            issues.append('zero-length bone: ' + b.name)
        if b.name.endswith('.L') and b.name[:-2] + '.R' not in names:
            issues.append('no .R twin for ' + b.name)
        if b.name.endswith('.R') and b.name[:-2] + '.L' not in names:
            issues.append('no .L twin for ' + b.name)
    deform = {b.name for b in arm.bones if b.use_deform}
    bound = 0
    for o in bpy.data.objects:
        if o.type != 'MESH' or not any(m.type == 'ARMATURE' and m.object == arm_obj for m in o.modifiers):
            continue
        bound += 1
        if tuple(round(s, 4) for s in o.scale) != (1.0, 1.0, 1.0):
            issues.append('%s: scale not applied' % o.name)
        gname = {g.index: g.name for g in o.vertex_groups}
        unweighted = over = unnorm = 0
        for v in o.data.vertices:
            ws = [g.weight for g in v.groups if gname.get(g.group) in deform and g.weight > 1e-4]
            if not ws:
                unweighted += 1
            if len(ws) > max_influences:
                over += 1
            if ws and abs(sum(ws) - 1.0) > norm_tol:
                unnorm += 1
        if unweighted: issues.append('%s: %d vertices without deform weights' % (o.name, unweighted))
        if over: issues.append('%s: %d vertices with more than %d influences' % (o.name, over, max_influences))
        if unnorm: issues.append('%s: %d vertices with weights not summing to 1' % (o.name, unnorm))
        missing = sorted(n for n in deform if n not in {g.name for g in o.vertex_groups})
        if missing:
            print('info: %s has no weights for bones: %s' % (o.name, missing[:10]))
    if not bound:
        issues.append('no mesh is bound to this armature')
    print('RIG QA:', issues if issues else 'ok')
    return issues
```

| Problem | Cause | Fix |
|---|---|---|
| Mesh does not follow the bone | vertex group name differs from the bone name, or Armature modifier missing/pointing elsewhere | names must match exactly, check the modifier object |
| "Bone Heat Weighting failed" | non-manifold, doubles, intersecting parts, zero-length bones, unapplied scale | clean the mesh, apply scale, or bind with empty groups and paint |
| Limb flips or twists with IK | no bend in the rest pose, wrong pole angle | slight bend in rest pose, tune `pole_angle` |
| Collapsed elbow/knee/shoulder | too few loops, weights too hard | 3 loops at the joint (J.2), blur weights, add corrective shape key |
| Candy-wrapper twist | weights between forearm and hand blend too far | twist bones, tighter weights |
| Vertices fly away | vertices with no weights, or non-deform bones used for skinning | `rig_qa`, assign weights, keep skinning on deform bones |
| Model rotated or huge in the engine | scale/rotation not applied, wrong axes | apply transforms, check export axes, test import |
| Weights or shape keys vanished | remesh, Decimate or Dyntopo after rigging | rig after final topology; re-bind if topology changed |
| Wheel spins around the wrong axis | bone not along the axle, or origin not at the wheel center | bone head at the wheel center, tail along the axle |
| Animation missing after export | Rigify controls animated, not deform bones, or NLA/action not exported | bake to deform bones, export animations, test import |

### Appendix L - Animation

> Related (Animation): start here; for more depth see O, AC.

**Contents:** L.1 What can be done honestly | L.2 Plan first: animation SPEC | L.3 The 12 principles, in practice | L.4 Scene timing setup | L.5 animation_tools.py - actions, keys, interpolation, loops | L.6 Workflow for characters and creatures | L.7 Loops | L.8 Mechanical and vehicle motion (exact, from numbers) | L.9 Cameras, turntables and review renders | L.10 anim_qa - animation quality checks | L.11 Multiple clips, NLA and export | L.12 Common animation problems | L.13 Delivery checklist

This appendix extends K.7 (test poses and basic keyframes). Use it for any motion: characters and creatures, vehicles (wheels, steering, suspension, doors), props and mechanisms, shape-key faces, cameras and turntables, and delivering clips to Blender, Three.js, Unity or Unreal.

#### L.1 What can be done honestly
| Type of motion | Code can do | Needs a human eye |
|---|---|---|
| Mechanical (wheels, doors, pistons, turntables, camera moves) | almost everything, from SPEC numbers | final timing taste |
| Cycles (idle, walk, run) from key poses | build the structure, loop, timing, export | pose quality, weight, personality |
| Character acting (emotion, dialogue, fight, dance) | blocking from a pose list, cleanup, QA | the performance itself |
| Physics (cloth, rigid body, particles) | set up and bake | tuning and art direction |
Rules: say which parts were generated and which need polish; never claim a performance is good without rendering and looking at frames (L.9); ask the user for reference video or a pose list for acting shots. Do not narrate internal tools.

#### L.2 Plan first: animation SPEC
Write the plan before keyframing, with the same status marks as Appendix E (`verified` / `estimated`):
```python
ANIM_SPEC = {
  'fps': 30,                       # film 24, games/web usually 30 or 60: match the target engine
  'clips': {
    'idle':  {'frames': (1, 90),  'loop': True},
    'walk':  {'frames': (1, 32),  'loop': True,  'speed_mps': 1.4},   # estimated
    'open_door': {'frames': (1, 36), 'loop': False},
  },
  'units': 'meters', 'axis': 'characters face -Y, vehicles face +Y',
  'target': 'glb for Three.js',    # or blend / fbx for Unity
}
```
Typical timings (rules of thumb, tune by eye): idle breathing loop 60-120 frames; walk cycle 24-32 frames for two steps at 24-30 fps; run cycle 14-20 frames; jump 20-40 frames; door open 24-48 frames; blink 6-10 frames. Real-world numbers (wheel radius, speed, door angle limits) come from the research in Appendix E.

#### L.3 The 12 principles, in practice
| Principle | What to do in Blender |
|---|---|
| Timing and spacing | fewer frames = faster; adjust spacing with interpolation and handles in the Graph Editor |
| Ease in / ease out | Bezier with Auto Clamped handles; linear only for constant motion (wheel roll, turntable) |
| Anticipation | a small opposite move before the main action (crouch before jump, door nudges closed before opening) |
| Follow-through and overlap | tails, hair, antennas, loose parts finish later than the body: offset their keys by 2-4 frames |
| Arcs | motion paths should be smooth curves (use Motion Paths to check) |
| Squash and stretch | scale on controls or shape keys; keep volume; use sparingly for realistic work |
| Staging / silhouette | the pose reads clearly as a black silhouette from the camera |
| Straight-ahead vs pose-to-pose | pose-to-pose (blocking then splining) is the default workflow |
| Secondary action | breathing, blinking, weight shifts |
| Exaggeration | push poses 10-20% further than feels natural, then pull back if needed |
| Weight | heavy things accelerate slowly and settle; vehicles pitch under braking and roll in turns |
| Appeal | clear, readable shapes and timing |

#### L.4 Scene timing setup
```python
import bpy, math

def set_timing(fps=30, start=1, end=60):
    scene = bpy.context.scene
    scene.render.fps = fps
    scene.render.fps_base = 1.0
    scene.frame_start, scene.frame_end = start, end
    scene.frame_set(start)
    return scene
```
Blender frame numbers start at 1 by convention here. Keep fps identical in Blender, export and the engine; seconds = frames / fps. Name every clip (action) clearly.

#### L.5 animation_tools.py - actions, keys, interpolation, loops
Blender 4.4+ introduced slotted/layered actions and 5.x removes parts of the old `action.fcurves` API, so F-curve access is wrapped in one tolerant helper. Inserting keys with `keyframe_insert` is stable in every version.
```python
"""animation_tools.py - Blender 4.x/5.x helpers. Print bpy.app.version_string first."""
import bpy, math

def new_action(obj, name, start, end, loop=False):
    """Create a named action, assign it to obj and mark it so it is not lost on save."""
    ad = obj.animation_data or obj.animation_data_create()
    act = bpy.data.actions.new(name)
    act.use_fake_user = True
    ad.action = act
    try:
        act.use_frame_range = True
        act.frame_start, act.frame_end = start, end
        act.use_cyclic = loop
    except Exception:
        pass
    return act

def action_fcurves(obj):
    """All F-curves of obj's active action, in old and new (slotted) action APIs."""
    ad = obj.animation_data
    if not ad or not ad.action:
        return []
    act = ad.action
    if hasattr(act, 'fcurves'):
        try:
            return list(act.fcurves)
        except Exception:
            pass
    out = []
    slot = getattr(ad, 'action_slot', None)
    for layer in getattr(act, 'layers', []):
        for strip in layer.strips:
            if strip.type == 'KEYFRAME' and slot is not None:
                cb = strip.channelbag(slot)
                if cb:
                    out.extend(cb.fcurves)
    return out

def key_pose(arm_obj, pose, frame):
    """pose: {'bone': {'rot': (x_deg, y_deg, z_deg), 'loc': (x, y, z)}}. Keys exactly the listed channels.
    Axes depend on bone roll (see K.3/K.7): check the first render."""
    for bone, tr in pose.items():
        pb = arm_obj.pose.bones[bone]
        pb.rotation_mode = 'XYZ'
        if 'rot' in tr:
            pb.rotation_euler = [math.radians(a) for a in tr['rot']]
            pb.keyframe_insert('rotation_euler', frame=frame)
        if 'loc' in tr:
            pb.location = tr['loc']
            pb.keyframe_insert('location', frame=frame)

def set_interpolation(obj, kind='BEZIER', extrapolation=None):
    """kind: 'CONSTANT' (stepped, for blocking), 'LINEAR', 'BEZIER' (splined).
    extrapolation: None, 'CONSTANT' or 'LINEAR' (LINEAR keeps a wheel spinning forever)."""
    for fc in action_fcurves(obj):
        if extrapolation:
            fc.extrapolation = extrapolation
        for kp in fc.keyframe_points:
            kp.interpolation = kind
            if kind == 'BEZIER':
                kp.handle_left_type = kp.handle_right_type = 'AUTO_CLAMPED'
        fc.update()

def make_looping(obj):
    """Add a Cycles modifier to every curve so the clip repeats inside Blender."""
    for fc in action_fcurves(obj):
        if not any(m.type == 'CYCLES' for m in fc.modifiers):
            fc.modifiers.new('CYCLES')

def key_cycle(arm_obj, poses_by_frame, length):
    """Pose-to-pose cycle. The first pose is repeated at first+length so the loop closes.
    Blender: frames first..first+length (duplicate end frame, with Cycles modifier).
    Engine export: use first..first+length-1 so the duplicate frame is not played twice (L.7)."""
    scene = bpy.context.scene
    first = min(poses_by_frame)
    for f, pose in sorted(poses_by_frame.items()):
        key_pose(arm_obj, pose, f)
    key_pose(arm_obj, poses_by_frame[first], first + length)
    scene.frame_start, scene.frame_end = first, first + length
    return first, first + length

def bake_animation(arm_obj, start, end):
    """Bake IK/constraints/drivers to plain bone keys (needed before export of controlled rigs)."""
    bpy.ops.object.select_all(action='DESELECT')
    arm_obj.select_set(True)
    bpy.context.view_layer.objects.active = arm_obj
    bpy.ops.object.mode_set(mode='POSE')
    bpy.ops.nla.bake(frame_start=start, frame_end=end, only_selected=False, visual_keying=True,
                     clear_constraints=False, use_current_action=True, bake_types={'POSE'})
    bpy.ops.object.mode_set(mode='OBJECT')
```
Keep bake_animation for rigs with IK, constraints or Rigify controls. Check the result visually; if the operator signature differs in the installed version, print `bpy.ops.nla.bake.get_rna_type().properties.keys()` and adapt.

#### L.6 Workflow for characters and creatures
1. Blocking (stepped): key only the main poses at the right frames; `set_interpolation(arm, 'CONSTANT')`. Judge timing and silhouettes first. Add breakdowns (in-betweens that define arcs).
2. Splining: switch to `'BEZIER'`; fix overshoot and floaty motion in the Graph Editor (flatten handles at holds, keep rotation curves smooth).
3. Polish: overlap and follow-through (offset keys of secondary bones), arcs (Motion Paths: `bpy.ops.pose.paths_calculate(start_frame=..., end_frame=...)`), weight shifts, blinks, breathing.
4. Cleanup: delete redundant keys, remove tiny noise, check Euler flips (Graph Editor > Key > Discontinuity (Euler) Filter), make loops match (L.7).

Useful UI shortcuts (default keymap; use the menus if they differ): I = insert keyframe, Alt+I = delete keyframe, Space = play, Left/Right = step one frame, Up/Down = jump to next/previous keyframe, Shift+Left = jump to start. Dope Sheet / Graph Editor: T = interpolation mode, V = handle type, Shift+E = extrapolation (Graph Editor), G/S/R = move/scale/rotate keys, Ctrl+C / Ctrl+V = copy/paste keys. Auto-keying is the record button in the Timeline (`scene.tool_settings.use_keyframe_insert_auto`). Onion-skin style ghosts are in the armature's Viewport Display.

Walk cycle key poses (two steps in 24 frames, mirror the second half; tune per character):
| Frame | Pose | What to check |
|---|---|---|
| 1 | Contact (right foot forward) | heels strike, legs longest, hips at middle height |
| 4 | Down (recoil) | weight on front leg, hips lowest |
| 7 | Passing | back leg passes under the body, hips rising |
| 10 | Up (high point) | push-off, hips highest |
| 13 | Contact (left foot forward) | mirror of frame 1 |
| 16, 19, 22 | Down, Passing, Up for the other side | mirror of 4, 7, 10 |
| 25 | = frame 1 | closes the loop |
Arms swing opposite to the legs; the head stays almost level; the root bone (or hips) moves in a sine-like bounce. Idle: breathing on chest and shoulders (chest up/down 1-2 cm, 60-120 frames), tiny weight shifts, blinks every 2-4 seconds.

Foot sliding: for a walk at speed v (m/s), the planted foot must move backward at exactly v relative to the body. Keep the character in place and animate in-place (root motion in code/engine) or move the root at v and make the planted foot's world position stay constant. Check numerically with:
```python
def check_plant(arm_obj, ik_bone, frames, tol=0.005):
    """Max world-space drift of a planted IK control over the given frames (meters)."""
    scene = bpy.context.scene
    pts = []
    for f in frames:
        scene.frame_set(f)
        pb = arm_obj.pose.bones[ik_bone]
        pts.append(arm_obj.matrix_world @ pb.head)
    drift = max((p - pts[0]).length for p in pts)
    print('plant drift %s: %.4f m %s' % (ik_bone, drift, 'ok' if drift <= tol else 'SLIDING'))
    return drift
```

#### L.7 Loops
- Last pose = first pose (closed cycle, L.5 `key_cycle`), and velocity continuous across the seam. Add a Cycles F-curve modifier (`make_looping`) so Blender repeats it.
- Blender plays frames first..first+length (the end frame equals the first). Engines must play first..first+length-1; otherwise the first pose is shown twice and the loop hitches. Set the action or the export frame range accordingly.
- Verify with `anim_qa` (L.10): first and last pose match within tolerance.
- Loops that travel (walk, run, wheel): keep them in place and move the root in code, or keep root motion identical per cycle (distance = speed x duration).

#### L.8 Mechanical and vehicle motion (exact, from numbers)
Rolling wheel: rotation angle = distance / radius (radians). At speed v m/s and fps f, the wheel turns v / (radius x f) radians per frame. Forward is +Y, the axle is X, so a forward-rolling wheel rotates by a negative angle about X.
```python
def animate_vehicle_drive(vehicle_root, wheels, radius, speed_mps, fps=30, start=1, end=90, roll_axis=0):
    """vehicle_root moves along +Y at speed_mps; each wheel (Origin at its center, parented to the
    vehicle) rolls around its axle. Linear interpolation + linear extrapolation = constant speed."""
    t_end = (end - start) / fps
    dist = speed_mps * t_end
    vehicle_root.keyframe_insert('location', index=1, frame=start)
    y0 = vehicle_root.location.y
    vehicle_root.location.y = y0 + dist
    vehicle_root.keyframe_insert('location', index=1, frame=end)
    for w in wheels:
        w.rotation_mode = 'XYZ'
        w.rotation_euler[roll_axis] = 0.0
        w.keyframe_insert('rotation_euler', index=roll_axis, frame=start)
        w.rotation_euler[roll_axis] = -dist / radius
        w.keyframe_insert('rotation_euler', index=roll_axis, frame=end)
    for o in [vehicle_root] + list(wheels):
        set_interpolation(o, 'LINEAR', extrapolation='LINEAR')
```
Other mechanical cases:
- Steering: animate the steer pivot's rotation about Z (limits from SPEC, for example +-30 degrees at the wheel) with Bezier ease; Ackermann is only needed for realism.
- Suspension and body motion: small pitch under braking/acceleration, roll in turns, a few millimetres of high-frequency noise (F-curve Noise modifier: `fc.modifiers.new('NOISE')`, set `scale`, `strength`).
- Doors, hoods, hatches, flaps: rotate about the hinge pivot (Origin at the hinge or a hinge bone). Ease out at the stop; add a tiny overshoot and settle for heavy doors. Limits come from research.
```python
def animate_hinged(obj, axis, open_deg, start, end, closed_deg=0.0):
    obj.rotation_mode = 'XYZ'
    obj.rotation_euler[axis] = math.radians(closed_deg)
    obj.keyframe_insert('rotation_euler', index=axis, frame=start)
    obj.rotation_euler[axis] = math.radians(open_deg)
    obj.keyframe_insert('rotation_euler', index=axis, frame=end)
    set_interpolation(obj, 'BEZIER')
```
- Pistons, linkages, scissor mechanisms: use constraints (Track To / Damped Track on both parts, Copy Location) instead of keying every part.
- Paths (conveyor, train, camera rail): a Curve plus a Follow Path constraint, animate `Evaluation Time` or the constraint offset.
- Gears and rotors: constant linear rotation; ratios from tooth counts.
- Shape-key animation (face, breathing, corrective): `obj.data.shape_keys.key_blocks[name].keyframe_insert('value', frame=f)`; for lip-sync key mouth shapes (closed M/B/P, open A, wide E, round O/U, teeth-on-lip F/V) about 2-4 frames before the sound.
- Physics (cloth, rigid body, soft body, particles): set up, bake the cache, then bake to keyframes if the result must be exported (`bpy.ops.object.visual_transform_apply` plus keys, or Bake Action). Engines do not receive Blender physics.
- Geometry Nodes or modifier animation does not export to glTF; bake it to shape keys or alembic (or animate in the engine).

#### L.9 Cameras, turntables and review renders
```python
from mathutils import Vector

def make_turntable(center=(0, 0, 0.5), radius=6.0, height=2.0, frames=96, fps=24):
    """Camera orbits the object once (linear) while looking at the center."""
    scene = bpy.context.scene
    coll = bpy.context.collection or scene.collection
    pivot = bpy.data.objects.new('TurntablePivot', None)
    pivot.location = Vector(center)
    coll.objects.link(pivot)
    cam_data = bpy.data.cameras.new('TurntableCam')
    cam = bpy.data.objects.new('TurntableCam', cam_data)
    coll.objects.link(cam)
    cam.parent = pivot
    cam.location = (0, -radius, height)
    tt = cam.constraints.new('TRACK_TO')
    tt.target = pivot
    tt.track_axis = 'TRACK_NEGATIVE_Z'
    tt.up_axis = 'UP_Y'
    scene.camera = cam
    set_timing(fps, 1, frames)
    pivot.rotation_euler[2] = 0.0
    pivot.keyframe_insert('rotation_euler', index=2, frame=1)
    pivot.rotation_euler[2] = 2 * math.pi
    pivot.keyframe_insert('rotation_euler', index=2, frame=frames + 1)
    set_interpolation(pivot, 'LINEAR')
    return cam
```
- Camera moves: key location/rotation with Bezier; slow ease in/out; for fly-throughs use a Follow Path; animate focal length (`cam.data.lens`) for dolly zooms.
- Review without a GPU: render only key frames, not the whole clip. Look at them.
```python
import os
def render_frames(out_dir, frames, res=(960, 540), samples=24):
    """Still renders of chosen frames (Cycles CPU), to check poses and timing."""
    os.makedirs(out_dir, exist_ok=True)
    scene = bpy.context.scene
    scene.render.engine = 'CYCLES'
    scene.cycles.device = 'CPU'
    scene.cycles.samples = samples
    scene.cycles.use_denoising = True
    scene.render.resolution_x, scene.render.resolution_y = res
    scene.render.image_settings.file_format = 'PNG'
    for f in frames:
        scene.frame_set(f)
        scene.render.filepath = os.path.join(out_dir, 'frame_%04d.png' % f)
        bpy.ops.render.render(write_still=True)
    print('Rendered', len(frames), 'frames to', out_dir)
```
For multi-angle checks of one frame use `render_views` from Appendix B after `scene.frame_set(f)`.
- Preview video (optional): `scene.render.image_settings.file_format = 'FFMPEG'`, `scene.render.ffmpeg.format = 'MPEG4'`, `scene.render.ffmpeg.codec = 'H264'`, `scene.render.filepath = '/mnt/user-data/outputs/preview.mp4'`, `bpy.ops.render.render(animation=True)`. A single command is stopped after 300 seconds, so render short ranges at low resolution and low samples, or render PNG frames in several runs. If FFMPEG is not available in the installed `bpy`, deliver the PNG frames instead and say so. Eevee usually fails headless without a usable GPU graphics backend (Appendix F).

#### L.10 anim_qa - animation quality checks
```python
def anim_qa(arm_obj, start, end, loop=True, tol=1e-3):
    """start/end = the Blender loop frames (end equals start for a closed cycle). Returns issues."""
    scene = bpy.context.scene
    issues = []
    fcs = action_fcurves(arm_obj)
    if not fcs:
        issues.append('no animation curves found on %s' % arm_obj.name)
        print('ANIM QA:', issues)
        return issues
    fps = scene.render.fps
    print('fps %d | frames %d-%d | duration %.2f s' % (fps, start, end, (end - start) / fps))
    names = {b.name for b in arm_obj.data.bones}
    for fc in fcs:
        dp = fc.data_path
        if dp.startswith('pose.bones["'):
            bone = dp.split('"')[1]
            if bone not in names:
                issues.append('curve for missing bone: ' + bone)
        if dp.endswith('rotation_euler'):
            vals = [kp.co[1] for kp in fc.keyframe_points]
            if any(abs(b - a) > math.pi for a, b in zip(vals, vals[1:])):
                issues.append('possible Euler flip on %s[%d] (> 180 degrees between keys)' % (dp, fc.array_index))
    frames = sorted({kp.co[0] for fc in fcs for kp in fc.keyframe_points})
    if frames and (frames[0] < start - 1e-3 or frames[-1] > end + 1e-3):
        issues.append('keys outside the clip range: %.0f..%.0f' % (frames[0], frames[-1]))
    if any(fc.data_path.endswith('scale') for fc in fcs):
        print('info: scale is animated (some engines ignore or distort it)')
    if loop:
        def snap(f):
            scene.frame_set(int(f))
            return {pb.name: pb.matrix_basis.copy() for pb in arm_obj.pose.bones}
        a, b = snap(start), snap(end)
        for n in a:
            diff = sum(abs(a[n][i][j] - b[n][i][j]) for i in range(4) for j in range(4))
            if diff > tol:
                issues.append('loop does not close on bone %s (difference %.4f)' % (n, diff))
    scene.frame_set(start)
    print('ANIM QA:', issues if issues else 'ok')
    return issues
```
Also check by eye: no pops, no foot sliding (`check_plant`), no interpenetration (feet in the floor, hands through the body), poses read clearly, speeds match the SPEC, clip names are right, and the number of keys is reasonable (clean redundant ones).

#### L.11 Multiple clips, NLA and export
- One action per clip (`idle`, `walk`, `run`, `open_door`), each with `use_fake_user = True` so it is saved. The glTF exporter writes each action as one animation clip; names are kept.
- NLA lets you keep many actions on an armature and blend or sequence them:
```python
def push_to_nla(obj, action, track_name, start=1):
    ad = obj.animation_data or obj.animation_data_create()
    track = ad.nla_tracks.new()
    track.name = track_name
    strip = track.strips.new(action.name, int(start), action)
    return strip
```
In 4.4+/5.x check that the strip got its action slot (`strip.action_slot`); if not, assign it in the NLA editor.
- glTF export with animations. Parameter names vary slightly between versions, so filter them against the installed exporter:
```python
def gltf_kwargs(**kw):
    props = bpy.ops.export_scene.gltf.get_rna_type().properties.keys()
    return {k: v for k, v in kw.items() if k in props}

def export_animated_glb(path, objs):
    bpy.ops.object.select_all(action='DESELECT')
    for o in objs:
        o.select_set(True)
    kw = gltf_kwargs(filepath=path, export_format='GLB', use_selection=True,
                     export_apply=False,                    # keeps shape keys (K.8)
                     export_animations=True, export_animation_mode='ACTIONS',
                     export_skins=True, export_def_bones=True, export_morph=True,
                     export_frame_range=True, export_force_sampling=True,
                     export_optimize_animation_size=True, export_yup=True)
    bpy.ops.export_scene.gltf(**kw)
```
Notes: use ACTIONS mode to export every action as its own clip (NLA_TRACKS to export strips as clips). Bake IK/constraints/drivers first (`bake_animation`). Deform bones only. Scene fps is stored as keyframe times in seconds, so the engine plays at the right speed whatever its own fps. Set the frame range to the engine range (L.7).
- Unity/Unreal FBX: `bpy.ops.export_scene.fbx(filepath=..., use_selection=True, object_types={'ARMATURE', 'MESH'}, add_leaf_bones=False, use_armature_deform_only=True, bake_anim=True, bake_anim_use_all_actions=True, bake_anim_use_nla_strips=False, bake_anim_step=1.0, bake_anim_simplify_factor=1.0)`.
- Three.js: load the GLB, `const mixer = new THREE.AnimationMixer(gltf.scene)`, pick a clip by name (`THREE.AnimationClip.findByName(gltf.animations, 'walk')`), `mixer.clipAction(clip).play()`, `mixer.update(delta)` every frame, crossfade with `fadeIn/fadeOut`. For vehicles without an armature, glTF exports node transforms: animate wheel nodes yourself in code (rotation = distance / radius).
- After export, re-import the file into an empty scene and play at least one clip, or tell the user to check it in the target viewer. Do not claim it was verified in an engine you did not run.

#### L.12 Common animation problems
| Problem | Cause | Fix |
|---|---|---|
| Loop pops or hitches | first and last pose differ, or the duplicate end frame is played twice | key the first pose at the end; engine range first..first+length-1; `anim_qa` |
| Feet slide | root speed does not match stride | compute stride from speed and cycle time, plant IK targets, `check_plant` |
| Limbs flip or spin 360 degrees | Euler discontinuity or gimbal lock | Euler Filter, change the rotation order, or use quaternion on that bone consistently |
| Floaty motion | all Bezier with no holds, no ease | add holds, tighten timing, steeper ease at impacts |
| Mechanical motion looks eased | Bezier on constant motion | LINEAR interpolation and LINEAR extrapolation for rolls and rotors |
| Overshoot or wobble | Bezier handles on rotation curves | Auto Clamped handles, flatten handles at extremes |
| Animation missing after export | no action, wrong mode, not in the NLA, nothing selected | one action per clip, ACTIONS mode, select armature + meshes, `export_animations=True` |
| IK or constraint motion lost | constraints are not exported | bake to bones (`bake_animation`) |
| Drivers or Geometry Nodes motion lost | not exported | bake to keys or shape keys, or recreate in the engine |
| Shape keys not moving in the engine | morph export off or modifiers applied on export | `export_morph=True`, `export_apply=False` |
| Wrong speed in the engine | fps mismatch or wrong frame range | same fps everywhere, clean range, check clip duration in seconds |
| Huge file | a key on every frame for every bone | keep keys sparse, `export_optimize_animation_size`, simplify F-curves, bake only when needed |
| Mesh pokes through itself in poses | weights/loops/collision | test poses (K.7), fix weights and loops, adjust the pose |

#### L.13 Delivery checklist
1. Report the SPEC: fps, clip names and lengths, loop or not, target engine, which numbers are verified and which are estimated.
2. Show rendered key frames (`render_frames`) and, if useful, a preview video or PNG sequence.
3. Run `anim_qa`, `rig_qa` (K.9), `qa_all` (Appendix C).
4. Deliver `.blend` (all actions kept), `.glb` with animations (or `.fbx` for Unity/Unreal), preview PNG/MP4 in `/mnt/user-data/outputs/`, and call `present_files`.
5. State the limits: what is generated motion, what needs polishing by hand, what was not verified in the target engine.

---

# Expanded character and shape-key training

> **Compatibility and preservation note:** This section is an additive extension. All material above this heading is retained verbatim from the source skill. Do not replace, shorten, rename, or remove any earlier section. Use Appendix M for complete character modeling and Appendix N for a complete shape-key workflow. Appendix K and L remain the rigging and animation references; this extension connects to them rather than duplicating or overriding them.

### Appendix M - Complete character modeling workflow

> Related (Character modeling): start here; for more depth see AJ.

#### M.1 Scope and deliverable definition

Character modeling means creating the visible character mesh and its production-ready supporting parts, not merely placing a human-shaped primitive. Before modeling, define:

- **Character type:** realistic human, stylized human, creature, animal, robot, or mechanical character.
- **Purpose:** still render, animation, real-time game, VR, or web/Three.js.
- **View distance:** close-up, medium shot, or distant NPC. This controls detail and polygon budget.
- **Required parts:** body, head, eyes, teeth, tongue, hair, clothing, shoes, accessories, and separate equipment.
- **Deformation needs:** which areas bend, stretch, squash, or need facial expressions.
- **Delivery:** `.blend` source plus GLB for web/game, or FBX when required by the target engine.

Do not invent anatomy, costume details, age, identity, logos, or reference dimensions. If a supplied reference does not show a feature, mark it as an estimate and ask before making a distinctive design decision. Keep a `CHARACTER_SPEC` record containing references, proportions, style, target platform, polygon budget, texture budget, and all uncertain choices.

#### M.2 Reference collection and proportion sheet

Collect, when available:
1. Front, side, rear, and 3/4 full-body views.
2. Front and side head close-ups.
3. Hand, foot, clothing, hair, and accessory close-ups.
4. Expression references if facial animation is required.
5. A neutral pose with arms slightly away from the torso (A-pose or T-pose) for modeling and rigging.

Create an orthographic proportion sheet. Record total height and major landmarks: top of skull, chin, shoulder, chest, waist, pelvis, wrist, fingertips, crotch, knee, ankle, and sole. Use ratios from the reference rather than assuming one universal human proportion. For a creature, define its own landmarks and joint locations. Keep front and side silhouettes consistent before adding detail.

#### M.3 Scene preparation and blockout

1. Set units and scale consistently. For a real-time character, use meters and choose a clear character origin, usually on the ground between the feet.
2. Put reference images in a dedicated `REF_Character` collection. Lock them against accidental selection.
3. Create collections such as `CHR_Body`, `CHR_Head`, `CHR_Eyes`, `CHR_Teeth`, `CHR_Hair`, `CHR_Clothes`, `CHR_Gear`, `CHR_Rig`, and `CHR_Refs`.
4. Start with simple volumes: torso, pelvis, head, upper/lower arms, hands, thighs, calves, and feet. Use capsules, spheres, and low-resolution meshes only as proportion guides.
5. Match silhouette from front, side, and 3/4 views. Do not sculpt pores, seams, wrinkles, or small accessories until the silhouette and proportions are approved.
6. Confirm joint centers: shoulder, elbow, wrist, hip, knee, ankle, neck, and jaw. These locations determine topology and rig placement later.

A blockout is successful only when the character is recognizable from the required views without relying on surface detail.

#### M.4 Choose the correct modeling method

| Character requirement | Recommended approach | Important note |
|---|---|---|
| Organic realistic body | sculpt high-poly, then retopologize | keep the high-poly as a separate source for baking |
| Stylized body | low/mid-poly mesh with controlled subdivision, or sculpt then retopologize | prioritize clean silhouette and deliberate forms |
| Game NPC with limited screen time | direct low-poly modeling | spend polygons on silhouette, face, hands, and joints |
| Hard-surface robot | separate clean meshes, bevels, and weighted normals | keep moving panels separate where useful |
| Creature with unusual anatomy | sculpt blockout, validate joints, then retopologize | do not force human proportions onto it |
| Clothing | separate garment meshes or carefully designed body regions | check thickness, intersections, and deformation |

Use Mirror for symmetrical early work when appropriate. Apply or disable it before operations that require final vertex order, especially shape keys and export. Avoid applying destructive modifiers late in the pipeline.

#### M.5 Sculpting the character

For an organic character, sculpt in this order:

1. **Primary forms:** skull, rib cage, pelvis, torso mass, limbs, and major creature masses.
2. **Secondary forms:** muscle groups, facial planes, joints, hands, feet, and major folds.
3. **Tertiary forms:** skin folds, wrinkles, pores, scales, scars, and small surface details only when the final camera can see them.

Use broad brushes first. Keep the mesh at a resolution suitable for the current stage. Voxel Remesh is useful for joining early sculpt masses, but it changes topology and destroys vertex correspondence. Dyntopo is useful for exploratory sculpting, but it also changes topology. Neither should be used after final retopology, UVs, weights, or shape keys have been made unless those later stages are intentionally rebuilt.

Use symmetry while establishing the main forms, then inspect and introduce asymmetry only when supported by the design. Keep separate high-poly and low-poly objects and name them clearly, for example `Body_High` and `Body_Low`.

#### M.6 Face modeling and facial anatomy

The face needs deliberate topology if it will deform. Build the main facial masses before fine detail:

- Cranium and jaw silhouette.
- Brow ridge and eye sockets.
- Nose bridge, tip, and nostril wings.
- Cheek and muzzle/mouth region.
- Lips and mouth opening.
- Chin and jaw hinge.
- Ear placement and outer silhouette.

For realistic work, use anatomical references rather than guessing muscle or bone placement. For stylized work, keep the same functional regions even when proportions are exaggerated.

**Eye setup:** create separate eyeball meshes, place them inside the sockets, and check that lids wrap the eyeball without visible gaps through the intended range of eye movement. The eye's origin should be at its rotation center. If eyes must look around, use eye bones or a controlled target. Keep cornea, iris, pupil, and sclera as separate materials or meshes only when the design and rendering method need them.

**Mouth setup:** define upper and lower lips, mouth corners, and an interior mouth cavity. Add teeth and tongue only when visible. Test jaw opening early; a mouth that looks good while closed can intersect or reveal gaps when opened.

**Facial topology:** use concentric edge loops around each eye and the mouth. Continue loops into cheeks, brow, nose, and jaw so expressions can spread smoothly. Avoid poles directly on eyelid creases, lip corners, or other high-deformation areas. Keep enough loops to support the largest required expression, but do not add dense geometry without a deformation or silhouette reason.

#### M.7 Hands, feet, and joints

Hands are visually important. Establish palm volume, wrist transition, thumb base, finger lengths, and knuckle positions before nails or wrinkles. Model fingers with enough loops to bend without collapsing. Keep the thumb's direction and saddle joint clear; it does not behave like a fifth parallel finger.

For feet, define heel, arch, ball, toe line, and ankle transition. If shoes are separate, model the foot volume underneath only to the extent required by the animation and camera. Check foot contact with the ground in a neutral stance.

At elbows, knees, shoulders, hips, wrists, and ankles:
- Place joint loops to support bending.
- Avoid long thin faces across a bending crease.
- Add supporting loops only after testing a representative bend.
- Plan corrective shape keys for unavoidable volume loss or pinching.

#### M.8 Retopology for an animated character

Retopologize the approved high-poly sculpt using Appendix I, then apply the topology rules in Appendix J. The low-poly mesh must preserve the approved silhouette and have clean deformation loops.

Recommended order:
1. Retopologize torso and pelvis as connected regions where practical.
2. Retopologize arms and legs with loops crossing the joints.
3. Retopologize the head with eye and mouth loops.
4. Connect the neck, shoulders, hips, wrists, and ankles without accidental poles in critical bends.
5. Inspect front, side, top, and 3/4 views with a wireframe overlay.
6. Test a basic armature pose before committing to final UVs.
7. Fix topology defects, then freeze the vertex layout for shape-key work.

Quadriflow can create a useful starting mesh, but it is not automatically production-ready. Inspect edge flow and joint loops manually. Do not assume a uniform quad count means good topology.

#### M.9 Clothing, hair, and accessories

Treat clothing as a designed layer, not simply a duplicate of the body:
- Define garment thickness and whether the body beneath should remain visible.
- Use Solidify only where appropriate; check open boundaries and intersections.
- Add seams, buttons, zippers, straps, and stitching only where visible at the target camera distance.
- Test shoulder, elbow, hip, knee, and sitting poses for clipping.
- Decide whether garments are skinned to the same armature, use additional bones, or require cloth simulation. For a real-time game, a skinned garment is often more predictable than a live cloth simulation.

Hair may be modeled as mesh clumps, curves converted to mesh, or particle/curve-based strands depending on target and performance. For a real-time character, favor a controlled number of mesh clumps or cards with suitable alpha textures. Keep hair separate from the scalp, avoid excessive transparent layers, and test sorting and shadows in the target engine. The dedicated hair/fur simulation workflow is not replaced by this section.

Accessories should have clear names and origins. Parent rigid accessories to the appropriate bone or attach point; do not weight-paint a rigid object as if it were skin unless it must deform.

#### M.10 UVs, materials, and baking

After retopology and deformation tests:
1. Mark seams in low-visibility areas where possible, but do not distort important face or hand textures.
2. Unwrap the low-poly mesh and inspect stretching with a checker texture.
3. Allocate texel density according to camera importance. Face and hands may need more resolution than hidden body areas.
4. Keep UV islands inside the intended texture space unless the target pipeline explicitly supports tiling or UDIMs.
5. Bake normal, ambient occlusion, and other required maps from high-poly to low-poly using Appendix I.7.
6. Use a consistent tangent-space convention and test the baked normal map in the target renderer.
7. Use Principled BSDF materials and image textures for portable GLB output. Bake unsupported procedural effects.

For Three.js/web delivery, keep texture sizes and material count reasonable. Combine texture maps where appropriate, avoid unnecessary material slots, and verify the GLB in the actual Three.js loader and lighting setup.

#### M.11 Character rigging handoff

Before rigging, ensure final topology, UVs, and object transforms are stable. Follow Appendix K:
- Place the armature in the agreed neutral pose.
- Use a consistent bone naming scheme, including `.L` and `.R` where useful.
- Separate deform bones from control bones.
- Bind with automatic weights only as a first pass.
- Inspect and correct weights around shoulders, elbows, wrists, hips, knees, ankles, neck, and jaw.
- Limit game-export influences to the target's supported maximum; four per vertex is a common practical limit.
- Keep rigid accessories attached to the correct bone or parent object.

Do not create the final facial shape keys until the final facial vertex layout is stable. If the topology changes, rebuild or transfer the keys deliberately and verify every one.

#### M.12 Character quality assurance

A character is not finished because the neutral render looks good. Run these checks:

**Silhouette and proportion**
- Front, side, rear, and 3/4 views match the reference and the character brief.
- Feet sit on the ground; the origin and scale are correct.
- No unexplained asymmetry or missing parts.

**Mesh and topology**
- No accidental holes, duplicate vertices, non-manifold edges, flipped normals, or internal faces.
- No stretched or needle-like polygons in joints or face deformation regions.
- Subdivision does not create unexpected pinching.

**Deformation**
- Test shoulder raise, elbow bend, wrist turn, hip raise, knee bend, ankle flex, torso twist, neck turn, jaw open, and eye movement where applicable.
- Check clothing and accessories for clipping.
- Check the face in neutral, blink, smile, frown, jaw-open, and any required phoneme/expression poses.

**Performance and export**
- Record vertex/triangle count, material count, texture dimensions, and file size.
- Remove hidden construction objects from the export selection.
- Export only intended meshes, armature, and required animations.
- Re-import the GLB/FBX and inspect materials, skinning, morph targets, and animation.

Report failures honestly. Do not label a character production-ready if it has only passed a neutral-pose render.

#### M.13 Common character-modeling problems

| Problem | Likely cause | Fix |
|---|---|---|
| Character looks wrong from the side | only front view was checked | compare front, side, rear, and 3/4 blockout before detail |
| Face looks good but expressions collapse | missing eye/mouth loops or poor pole placement | rebuild facial edge flow and test expressions |
| Elbow or knee caves in | insufficient joint loops or poor weights | add supporting topology and refine weights; use a corrective key if needed |
| Shoulder deforms like a hinge | shoulder mass and topology do not support rotation | revise shoulder/torso loops, weights, and clavicle/scapula motion |
| Clothing clips through body | garment too close, bad weights, or untested poses | add clearance, correct weights, test full motion range |
| Hair is too expensive in a game | too many strands, transparent layers, or draw calls | use mesh clumps/cards, reduce overdraw, combine materials |
| High-poly detail disappears | bake cage/rays, normals, or UVs are wrong | inspect bake setup and compare low-poly against high-poly |
| Exported character is too large | excessive geometry or texture resolution | use target-specific budgets and profile in the engine |
| Character breaks after remesh | vertex correspondence and weights were destroyed | redo retopology, UVs, rigging, and shape keys in order |

### Appendix N - Complete Shape Keys workflow

#### N.1 What shape keys do and when to use them

A Shape Key stores an alternate shape for the same mesh. Blender blends between the neutral shape and the alternate shape using a value, usually from 0 to 1. Shape Keys are also known as morph targets or blend shapes in other 3D applications.

Use Shape Keys for:
- Facial expressions such as blinking, smiling, frowning, raising eyebrows, opening the jaw, and puffing cheeks.
- Mouth shapes for speech and lip-sync.
- Small body or clothing corrections that are easier to create by changing the mesh shape.
- Correcting volume loss around joints after rigging and weight painting.
- Simple squash-and-stretch effects when the target platform supports morph targets.

Use an Armature for large articulated movements such as arms, legs, fingers, and the overall character pose. Shape Keys do not replace bones or a skeleton.

#### N.2 Rules before creating Shape Keys

1. Finish retopology before creating Shape Keys. The vertex count and vertex order must remain stable.
2. Save a backup of the Blender project before starting.
3. Finish required mesh cleanup and topology changes first.
4. Decide on the neutral shape. This will become the Basis and should not be casually changed later.
5. After creating Shape Keys, do not add, delete, merge, split, remesh, or retopologize vertices.
6. Avoid applying modifiers after creating Shape Keys unless the result is known to preserve them and has been tested.
7. Give each key a clear name that describes its movement, such as `eyeBlink_L`, `face_smile`, `jawOpen`, or `corrective_elbow_L`.
8. Keep each key focused on one movement. Do not combine unrelated expressions into one key.

#### N.3 Create the Basis and the first Shape Key

1. Select the final character mesh in the 3D Viewport.
2. Open **Object Data Properties** (the green triangle icon).
3. Find the **Shape Keys** panel.
4. Press the **+** button to create the first key. Blender creates the neutral key named **Basis**.
5. Press **+** again to create a new Shape Key.
6. Rename the new key according to its purpose, for example `face_smile`.
7. Keep its Value at 0 while checking the neutral model.
8. Select the new key, enter Edit Mode, and move only the vertices that should change. You can also use Sculpt Mode with the intended Shape Key active, where supported by the current Blender version.
9. Return to Object Mode and move the key's Value from 0 to 1 to inspect the full deformation.
10. Return the Value to 0 and confirm that the character returns exactly to the neutral Basis shape.

Do not edit the Basis while creating an expression. If the neutral shape changes unexpectedly, undo the change and restore the approved Basis before continuing.

#### N.4 Create and edit Shape Keys safely in Blender

Use the following manual workflow for every new key:
1. Select the character mesh and open Object Data Properties > Shape Keys.
2. Select the Basis and confirm that the character is in its approved neutral state.
3. Add a new key with the **+** button and give it a descriptive name.
4. Select the new key in the list. Confirm that it, not the Basis, is active.
5. Enter Edit Mode or use the appropriate sculpting workflow to change the intended region.
6. Make small, controlled adjustments. Avoid moving unrelated areas of the mesh.
7. Return to Object Mode and raise the key Value gradually from 0 toward 1.
8. Inspect the result from the front, side, and three-quarter views.
9. Test intermediate values such as 0.25, 0.5, and 0.75, not only the full value.
10. Return the Value to 0 before creating the next key.

Never select vertices by guessed index numbers or make arbitrary mesh edits. Select the actual region visually in the Blender viewport and inspect the result immediately.

#### N.5 Facial Shape Key design

Plan the facial key list before sculpting. A practical starter set may include:

| Key name | Intended action | Review points |
|---|---|---|
| `eyeBlink_L` / `eyeBlink_R` | close one eye | eyelids meet without crossing; eyeball is not exposed |
| `eyeWide_L` / `eyeWide_R` | widen the eyes | brow and lids remain smooth |
| `browUp_L` / `browUp_R` | raise brows | forehead transition does not form a sharp ridge |
| `browDown_L` / `browDown_R` | lower brows | brow does not intersect the eyelid |
| `mouthSmile_L` / `mouthSmile_R` | raise mouth corners | lips remain connected; cheeks respond naturally |
| `mouthFrown_L` / `mouthFrown_R` | lower mouth corners | no tearing or corner collapse |
| `jawOpen` | lower jaw | teeth and tongue do not intersect; mouth cavity remains covered |
| `mouthWide` | widen mouth | corners do not stretch into spikes |
| `mouthPucker` | pucker lips | lips remain a continuous surface |
| `cheekPuff` | expand cheeks | no unexpected eye or nose distortion |

This is a starter naming scheme, not a universal standard. If a target application requires a specific naming convention, use the exact names and conventions required by that application. Do not assume compatibility based on names alone.

For speech, create only the mouth shapes required by the intended animation system. Common shapes include closed lips, open jaw, wide vowel, rounded vowel, and teeth-on-lip shape. A phoneme is a speech sound; a viseme is its visible mouth pose. Several sounds can share one viseme. Avoid creating unnecessary keys that will never be used.

#### N.6 Corrective Shape Keys for joints

Corrective keys compensate for deformation problems that remain after good topology and weight painting. Typical locations include the shoulder, elbow, wrist, hip, knee, and neck.

Workflow:
1. Finish the base Armature and weight painting first.
2. Select the Armature and enter Pose Mode.
3. Rotate the joint to the angle where the mesh collapses, pinches, or loses volume.
4. Select the character mesh and create a new Shape Key while preserving the neutral Basis.
5. Give the key a clear name, such as `corrective_elbow_L_90`.
6. Edit or sculpt only the vertices needed to restore the volume and silhouette.
7. Return to the neutral pose and set the corrective key Value to 0.
8. Test the key at the target joint angle and at nearby angles.
9. Only after the deformation looks correct, consider linking the key to a rig control using Blender's interface for Drivers.

A corrective key is not a substitute for fixing poor topology or bad weights. If the mesh collapses across a broad range of poses, repair the topology and weight painting before adding more corrective keys.

#### N.7 Relative keys and combinations

Blender allows a Shape Key to be relative to another key. The Basis is the neutral reference; most facial expressions should remain relative to Basis. Relative keys can be combined, but combinations may cause intersections or unnatural deformations.

Test at least:
- Each key alone at Value 1.
- Each key at Value 0.5 to inspect intermediate deformation.
- Left and right keys together.
- Smile plus blink.
- Jaw open plus mouth shapes.
- Every combination expected in the final animation.

To test combinations, select the relevant keys one at a time in the Shape Keys list and adjust their Values. If two keys interfere with each other, refine the affected sculpted regions, create a corrective key, or deliberately change the relative-key relationship. Do not assume all keys will combine cleanly.

#### N.8 Drivers and control properties in Blender

A Driver can link a Shape Key Value to a bone transform or a custom property. For example, a jaw bone can control `jawOpen`, or a facial control can influence several expression keys. Drivers are useful for controlling a character inside Blender, but they may not transfer to every export format or game engine.

To create a Driver through Blender's interface:
1. Create and test the required Shape Key first.
2. Select the character mesh and open Object Data Properties > Shape Keys.
3. Right-click the Value field of the intended Shape Key and choose **Add Driver**.
4. Open the Graph Editor and change its mode to **Drivers**.
5. Select the new Driver and inspect the Driver panel.
6. Set the Driver Type and add a variable that points to the intended Armature bone property or custom property.
7. Choose the correct transform channel or property path and check the variable target.
8. Move the relevant bone or control and confirm that the Shape Key responds in the intended direction.
9. Adjust the Driver mapping so the key stays within its intended Value range.
10. Test the neutral pose and the full movement again.

Driver settings can be sensitive to bone names, local axes, and transform spaces. If the key moves in the wrong direction or activates too early, inspect the variable target and transform settings in the Driver panel. For game export, do not assume Blender Drivers will be preserved. Test the exported file and recreate the control in the target application when necessary.

#### N.9 Animate Shape Keys in Blender

1. Select the character mesh and open Object Data Properties > Shape Keys.
2. Select the key that should be animated.
3. Move the timeline to the starting frame.
4. Set the key Value to 0 and insert a keyframe by hovering over the Value field and pressing **I**, or use the available Insert Keyframe command.
5. Move to a later frame and set the desired Value, then insert another keyframe.
6. Repeat for the remaining poses and frames.
7. Open the Dope Sheet to review the keyframes.
8. Open the Graph Editor to adjust timing and interpolation.
9. Play the animation and inspect the face from multiple angles.
10. For a loop, make the first and final values match and inspect the transition between the last and first frame.

Facial animation often benefits from overlapping actions, but avoid abrupt changes that cause lips or eyelids to pop. For speech animation, synchronize the viseme sequence to the actual audio timing. Do not create a separate mouth pose for every written letter; use the required speech sounds and blend between neighboring mouth shapes.

#### N.10 Shape Key quality assurance

Use this visual review instead of relying only on automated checks:
- Confirm that Basis is the approved neutral face and body.
- Confirm that every key has a clear name and intended purpose.
- Set each key to 1 and inspect the full deformation.
- Inspect intermediate Values such as 0.25, 0.5, and 0.75.
- Confirm that each key changes only its intended region unless a secondary effect is deliberate.
- Look for cracks, holes, spikes, flipped surfaces, or sudden silhouette changes.
- Confirm that eyelids close correctly and do not pass through the eyeball.
- Confirm that mouth corners remain connected and lips do not fold inside out.
- Confirm that teeth and tongue remain inside the mouth during jaw movement.
- Test combinations that will be used in the final animation.
- Confirm that corrective keys work only in the intended pose range.
- Return every key to 0 and verify that the original neutral shape is restored.

#### N.11 Export Shape Keys to GLB for Three.js

To prepare a character with Shape Keys for GLB export:
1. Save a separate copy of the `.blend` project for export.
2. Confirm that the character mesh has the final topology and that its Shape Keys work correctly.
3. Avoid applying or changing modifiers in a way that removes or invalidates the Shape Keys.
4. Select the character mesh and its required Armature and accessories.
5. Open **File > Export > glTF 2.0**.
6. Choose **glTF Binary (.glb)** as the format.
7. In the export options, enable the relevant mesh, skinning, animation, and morph/Shape Key options available in the installed Blender version.
8. Export the file.
9. Re-import the GLB into a new Blender scene or inspect it with a glTF viewer.
10. Confirm that the character, rig, animations, and morph targets are present and that the Shape Keys still produce the expected deformations.

For Three.js, a GLB mesh with morph targets can expose its morph target names and influence values after loading. The game can use those influences to control expressions, but that runtime control belongs in the game project, not in this Blender training guide. This section only explains how to prepare and verify the asset in Blender.

If the character is split into several meshes, check each mesh separately. Do not assume every mesh contains the same Shape Keys. Confirm that the exported animation and morph targets are present on the intended mesh.

#### N.12 Common Shape Key problems

| Problem | Cause | Fix |
|---|---|---|
| Key has no effect | wrong mesh or key selected, or no vertices were changed | select the intended mesh and key, then inspect the edited region |
| Mesh explodes or spikes | vertex order/count changed, or extreme edits were made | restore the stable topology and rebuild the key from Basis |
| Neutral face changes unexpectedly | Basis was edited or a key Value is not zero | restore the approved Basis and reset all key Values to zero |
| Expression works only at Value 1 | poor interpolation or an over-sculpted extreme | inspect intermediate Values and refine the deformation |
| Smile and blink intersect | keys were sculpted independently without combination tests | refine the affected regions or add a combination corrective |
| Jaw opens but teeth intersect | jaw, teeth, and mouth cavity were not tested together | adjust the jaw pivot, teeth placement, and mouth interior |
| Shape Keys disappear on export | morph export is disabled or a modifier operation changed the mesh | enable the relevant morph export option and test the GLB again |
| Driver works in Blender but not in game | Driver logic is not transferred as expected | recreate the control in the target application or use supported baked animation |
| Corrective key activates at the wrong time | wrong Driver axis, range, or transform space | inspect the Driver variable and transform settings |
| File becomes too large | too many keys or an unnecessarily dense character mesh | remove unused keys and optimize the mesh and textures |

#### N.13 Final Shape Key delivery checklist

1. Keep the neutral Basis and all required Shape Keys in the `.blend` project.
2. Confirm that every key returns to the neutral shape when its Value is 0.
3. Inspect every key at full Value and inspect important combinations at intermediate Values.
4. Confirm that there are no visible cracks, spikes, intersections, or unwanted deformations.
5. Export a GLB with morph/Shape Key export enabled.
6. Re-import or preview the GLB and confirm that the morph targets are present.
7. If facial animation is required, include a short preview animation and state which expressions were tested.
8. Deliver the `.blend`, `.glb`, preview renders, and a list of the included Shape Key names.


---

### Appendix O - Professional Object Animation in Blender (UI-Only Workflow)

> Related (Animation): read Appendix L first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix teaches an AI agent how to create polished, professional animation for a single object or a group of objects directly in Blender's interface. It is intentionally written as Blender workflow guidance, not as a programming tutorial. Do not add Python, JavaScript, scripts, or code examples when following this appendix. The AI agent may use its own coding ability outside this document when the user explicitly requests automation, but the default workflow here is through Blender's interface and tools.

#### O.1 Understand the requested animation before editing

Before touching the scene, identify:
- The exact object or objects that must move.
- The purpose of the animation: product presentation, mechanical movement, a game asset, a looping idle motion, an impact, a transformation, or another effect.
- The intended start pose, end pose, duration, and whether the animation must loop.
- The desired style: realistic, heavy, smooth, energetic, subtle, robotic, or stylized.
- Whether the object should stay in place, travel through the scene, rotate around a pivot, or combine several kinds of motion.
- The target output: a Blender project, rendered video, image sequence, or animated GLB for a real-time engine.

If the request is ambiguous, ask only for the missing information that would materially change the animation. Do not invent a different action or redesign the object.

#### O.2 Prepare the object and scene

1. Open the correct Blender project and save a separate working copy before making animation changes.
2. Select the intended object and confirm that it is the correct mesh or parent object.
3. Give the object a clear, descriptive name. Keep names stable if other scene elements or export workflows depend on them.
4. Inspect the object's dimensions, orientation, scale, and current pose.
5. Apply rotation and scale when appropriate for the intended workflow, but do not apply transforms blindly if existing modifiers, constraints, rigs, or animation depend on them.
6. Set the object's origin deliberately. Use **Object > Set Origin** when the pivot is misplaced. Choose the geometry center, cursor, or another suitable location according to the required motion.
7. For a hinge-like movement, place the origin at the hinge. For a wheel, place it at the axle center. For a lid, door, lever, or mechanical arm, place it at the real rotation axis.
8. Check the local axes using the Transform panel and viewport gizmos. Confirm that the object rotates around the intended axis.
9. Organize related parts into a clear hierarchy. Parent moving components to a root or controller empty when that makes the animation easier to manage. Keep independently moving parts separate.
10. Set the scene frame rate and frame range before detailed keyframing. Choose values appropriate to the final delivery rather than changing them late in production.

#### O.3 Plan motion with key poses

Professional animation should be designed around clear poses and timing, not by inserting random keyframes.

1. Write down the main action as a short sequence: anticipation, main movement, contact or destination, settling, and final hold when those phases apply.
2. Identify the important poses that communicate the action.
3. Place the timeline playhead at the frame for the first pose.
4. Select the object and open the Item/Transform controls or use the viewport transform tools.
5. Set the required Location, Rotation, and Scale values for that pose.
6. Insert keyframes for the required transform channels using **I** or the available Insert Keyframe menu.
7. Move to the next planned frame, create the next pose, and insert the relevant keyframes.
8. Continue until the full action is represented by its main poses.
9. Use only the channels that need to change. Avoid keyframing every property when only rotation or location is required.
10. Play the animation and confirm that the action reads clearly before adding secondary polish.

For a simple object animation, the main transform channels are:
- **Location:** movement through the scene.
- **Rotation:** turning, tilting, rolling, or pivoting.
- **Scale:** controlled growth or shrinkage when appropriate.

Scale animation should be used carefully for realistic objects. It is not a substitute for proper deformation when the object must bend, squash, stretch, or change shape in a physically convincing way.

#### O.4 Create convincing timing and spacing

Timing determines how long an action takes. Spacing determines how far the object travels between frames. Both must be reviewed.

1. Start with the main key poses and play the animation at the intended frame rate.
2. Move keyframes earlier or later in the **Dope Sheet** to change timing.
3. Spread keyframes farther apart for slower movement and bring them closer for faster movement.
4. Use a short anticipation when the action needs preparation, such as a small backward movement before a forward launch.
5. Add a clear ease-in when an object starts moving from rest.
6. Add a clear ease-out when an object approaches a stop or target.
7. Avoid making every movement start and stop with identical timing. Choose timing that matches the object's weight and purpose.
8. For heavy objects, use deliberate acceleration and deceleration. For light objects, movement may be quicker, but it should still feel controlled.
9. Use a brief hold at important poses when the viewer needs time to read the action.
10. Review the motion at normal playback speed. Do not judge timing only by dragging the playhead.

#### O.5 Refine motion in the Graph Editor

The **Graph Editor** is the main workspace for polishing transform animation.

1. Open the Graph Editor and make sure the correct object's animation channels are visible.
2. Identify the Location, Rotation, or Scale curves that control the action.
3. Select the relevant keyframes and choose an interpolation mode from the **Key > Interpolation Mode** menu or press **T**.
4. Use **Bezier** interpolation for smooth acceleration and deceleration.
5. Use **Linear** interpolation when constant speed is required, such as a continuously moving conveyor or a deliberately mechanical movement.
6. Use **Constant** interpolation for stepped changes, switches, or deliberately pose-to-pose motion.
7. Adjust Bezier handles to control how the object enters and leaves each pose.
8. Use **Auto Clamped** handles when automatic smoothing is useful but overshoot must be prevented.
9. Use aligned or free handles when the motion needs more deliberate artistic control.
10. Inspect the curves for unwanted spikes, sudden changes, or overshoot.
11. Avoid excessive smoothing. A curve that is mathematically smooth can still produce motion that feels weightless or sluggish.
12. For a rotation that should pass through a specific angle, inspect the curve and the object's orientation to prevent unexpected flips.
13. If the object rotates through multiple turns, confirm that the rotation values represent the intended number of revolutions.
14. Return to the 3D Viewport and play the animation after every meaningful curve adjustment.

#### O.6 Use the Dope Sheet to organize the animation

1. Open the **Dope Sheet** to see keyframes across the timeline.
2. Rename the object and its animation data clearly.
3. Move groups of keyframes together when the entire action needs retiming.
4. Keep keyframes for related actions aligned when they must happen together.
5. Separate unrelated actions into distinct actions or clearly organized groups when the project requires reusable clips.
6. Remove redundant keyframes only after confirming that the motion remains correct.
7. Keep the timeline readable. A clean keyframe layout makes later editing and troubleshooting easier.

#### O.7 Animate around pivots and create mechanical motion

For doors, lids, wheels, levers, gears, robotic parts, and other mechanisms:

1. Identify the real-world pivot or axis before inserting keyframes.
2. Move the object's origin to the pivot when the object itself should rotate around that point.
3. If changing the object's origin would disrupt the scene, use a parent Empty as a controller and parent the object to it.
4. Place the controller at the correct pivot location.
5. Animate the controller's rotation or location while keeping the child object's local transform correct.
6. For linked parts, create a clear parent-child hierarchy.
7. Animate each independent part only when its movement is genuinely independent.
8. Check that connected parts remain aligned throughout the full motion.
9. For wheels, verify the rotation axis and direction. If the wheel also moves forward, check that its rotation visually matches the direction of travel.
10. For doors and lids, check the opening arc and make sure the object does not pass through the surrounding body.
11. For gears or linked mechanisms, verify that the direction and relative timing of movement are consistent.
12. Play the animation from several viewport angles to catch intersections that are hidden from the main camera.

#### O.8 Animate an object along a path

When an object must follow a curved route:

1. Add a **Bezier Curve** or another suitable curve using the Add menu.
2. Edit the curve points and handles to define the route.
3. Position the object at the intended starting point.
4. Use a **Follow Path** constraint or the appropriate curve-following workflow from the Constraints properties.
5. Set the target curve and inspect the object's orientation.
6. Enable or configure forward/up axes so the object faces the intended direction.
7. Animate the path evaluation or the constraint's supported offset controls, depending on the chosen workflow and Blender version.
8. Adjust the curve handles to remove sudden changes in direction.
9. Check whether the object tilts or banks. Add controlled banking only when it suits the action.
10. Inspect the full route for unwanted rolling, twisting, or orientation flips.
11. If the animation is intended for export, test whether the constraint-driven result is supported. Bake the motion to object transforms when required by the destination format.

#### O.9 Add secondary motion and professional polish

Secondary motion supports the main action; it must not distract from it.

Possible refinements include:
- A small overshoot when an object reaches its destination.
- A controlled settle after a heavy object lands or stops.
- A subtle follow-through on attached parts.
- A slight vibration for a running machine, used only when appropriate.
- A small recoil after a mechanical action.
- A delayed movement in connected components.
- A controlled rotation or tilt that reinforces the object's weight and direction.

Workflow:
1. Finish the main movement first.
2. Duplicate the working scene or save a new version before adding secondary motion.
3. Add secondary keyframes only after the main action is stable.
4. Keep secondary movement smaller than the primary action unless the brief explicitly requires otherwise.
5. Offset related movements slightly in time when a natural follow-through is needed.
6. Use the Graph Editor to keep secondary motion smooth and controlled.
7. Remove any movement that makes the object look unstable or distracts from the requested action.
8. Review the animation at normal speed and at a slower playback speed to inspect intersections and timing.

#### O.10 Create a seamless looping animation

For idle rotations, repeated mechanical cycles, or looping game assets:

1. Decide the exact loop start and end frames.
2. Make sure the final pose matches the first pose in position, rotation, scale, and any animated properties.
3. Inspect the transition between the last frame and the first frame.
4. Use the Graph Editor's extrapolation controls only when the intended motion requires them.
5. For a continuous rotation, make sure the final orientation and rotation curve create a continuous turn rather than a sudden snap.
6. For a repeating movement, check that velocity at the end of the loop matches velocity at the beginning.
7. Remove unnecessary duplicate keys at the loop boundary.
8. Play at least three consecutive cycles to detect a visible or audible-feeling hitch.
9. If the loop is for a game, test the exported clip in the target engine as well as in Blender.

#### O.11 Add modifiers and procedural motion when appropriate

Blender offers animation-related modifiers and procedural tools, but they should be chosen according to the requested result.

- **Cycles modifier:** repeats animation curves for looping behavior.
- **Noise modifier:** adds controlled variation to a curve, useful for subtle vibration or irregular movement.
- **Built-in constraints:** control relationships between objects, such as following, tracking, or maintaining a defined transform relationship.
- **Drivers:** connect one property to another through Blender's driver system. Configure them through the interface when the task calls for a relationship between controls.
- **Motion paths:** visualize an animated object's trajectory for review.

Do not add procedural motion merely because it is available. Keep the motion predictable, editable, and appropriate for the requested animation. For export, verify whether the chosen modifier, constraint, or driver is supported; bake the evaluated result to keyframes when necessary.

#### O.12 Camera, lighting, and animation presentation

When the user requests a rendered presentation rather than only an animation asset:

1. Choose a camera angle that clearly shows the important movement.
2. Keep the object visible throughout the action.
3. Avoid camera movement unless it improves the presentation or is explicitly requested.
4. Use lighting that reveals the object's shape and movement.
5. Avoid changing the object's material or design unless requested.
6. Set the render engine and quality according to the target device and delivery needs.
7. Enable motion blur only when it improves the result and does not hide important details.
8. Render a short preview at reduced resolution before rendering the final animation.
9. Review the preview for clipping, flicker, shadows, missed frames, and distracting motion.
10. Render the final frame range only after the preview has been approved.

#### O.13 Export an animated object for GLB and real-time use

For a single object or a group of objects intended for a real-time engine such as Three.js:

1. Save a separate export copy of the Blender project.
2. Confirm that the object names, origins, hierarchy, and transforms are correct.
3. Remove hidden or unused scene objects from the export selection.
4. Confirm that the animation is stored as an Action and that the intended frame range is correct.
5. If the animation uses constraints, drivers, or procedural modifiers, bake the evaluated motion to keyframes when required.
6. Open **File > Export > glTF 2.0** and choose **glTF Binary (.glb)**.
7. Enable the required object, transform, animation, and material export options available in the installed Blender version.
8. Export only the intended objects and animation data.
9. Re-import the GLB into a clean Blender scene or inspect it with a glTF viewer.
10. Confirm that the object appears in the correct position, with the correct orientation and scale.
11. Play the exported animation and compare it with the original Blender result.
12. Confirm that the animation starts and ends at the intended frames and that looping behaves correctly.
13. If the animation is missing or differs from Blender, inspect unsupported constraints, drivers, modifiers, action assignment, and export settings. Bake supported motion to ordinary keyframes and export again.
14. Do not assume every Blender feature transfers to GLB. Verify the exported result rather than relying on the export dialog alone.

#### O.14 Professional animation quality checklist

Before delivering the animation, confirm all of the following:

- The animation matches the user's requested action and style.
- The correct object is animated; unrelated objects remain unchanged.
- The object's origin and pivot are correct.
- The object does not jump, flip, drift, or move unexpectedly.
- The motion has clear timing and readable key poses.
- Acceleration and deceleration suit the object's apparent weight.
- The Graph Editor curves have no unintended spikes or overshoot.
- Mechanical parts remain connected and do not intersect.
- The camera shows the important parts of the action when a rendered preview is requested.
- The animation plays correctly across the full frame range.
- A loop has no visible jump at the boundary.
- The exported GLB contains the intended object and animation.
- The exported animation has been re-imported or previewed and checked.
- The original project and a separate final version are preserved.

#### O.15 Common object animation problems

| Problem | Likely cause | Recommended Blender workflow |
|---|---|---|
| Object rotates around the wrong point | Origin is misplaced | Set the origin to the correct pivot or use a parent Empty |
| Object jumps when animation starts | Initial transform is not keyed or transforms changed after keyframing | Restore the intended starting pose and key the required channels |
| Motion feels robotic | Timing is uniform and curves are linear everywhere | Refine key spacing and Bezier handles in the Graph Editor |
| Object overshoots its target | Bezier handles create excessive curve overshoot | Use Auto Clamped handles or adjust the handles manually |
| Rotation flips unexpectedly | Rotation values or interpolation pass through an unintended orientation | Inspect rotation curves and correct the key poses |
| Object slides while it should rotate in place | Location and rotation keys are inconsistent | Review the transform channels and keep the pivot fixed |
| Mechanical parts separate | Incorrect parenting or pivot placement | Review the hierarchy, origins, and local transforms |
| Path-following object twists | Incorrect forward/up axis or curve orientation | Correct the Follow Path orientation settings and inspect the curve |
| Loop has a visible snap | First and last poses or their motion speeds do not match | Match boundary poses and refine the start/end curve tangents |
| Animation is missing from GLB | Action or animation export settings are incorrect, or motion depends on unsupported features | Assign the intended Action, enable animation export, bake unsupported motion, and re-test |
| Exported motion differs from Blender | Constraints, drivers, or modifiers were not transferred as expected | Bake the evaluated motion to keyframes and export again |
| Preview looks choppy | Frame rate, playback performance, or key spacing is unsuitable | Check scene frame rate, timing, and playback/render settings |

#### O.16 Delivery requirements

Deliver only what the user requested. When a complete animation project is requested, prefer:
- The editable `.blend` project with the object, hierarchy, actions, and timeline intact.
- An animated `.glb` when a real-time engine or web workflow is the target.
- A preview video or image sequence when visual approval is needed.
- A short note describing the animation name, frame range, frame rate, loop status, and any export limitations.

Never claim that an animation has been exported or verified unless the file was actually created and checked. Preserve the original object and project, and do not redesign the object's appearance unless the user explicitly asks for it.

---

### Appendix P - Complete Physics Simulation Workflow in Blender (AI-Agent, UI-Only)

> Related (Physics and rigid bodies): start here; for more depth see AD, AT.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix is an operational guide for an AI agent working inside Blender. It is not written as a human programming lesson. Follow the workflow through Blender's interface, inspect the scene state, make controlled changes, and verify the simulation visually and through cache/bake status. Do not insert Python, JavaScript, scripts, code snippets, or programming tutorials into the project when using this guide.

The AI agent must treat the user's requested result as the specification. Do not add effects, change object designs, or choose a different physical behavior unless required to make the requested simulation work. If an essential physical property or intended result is unclear, ask one focused clarification rather than inventing it.

#### P.1 Identify the simulation type and intended result

First classify the requested behavior:
- **Rigid Body:** hard objects that collide, fall, roll, bounce, stack, or break into separate rigid pieces.
- **Soft Body:** objects whose shape deforms during motion, such as soft props or flexible forms.
- **Cloth:** thin flexible surfaces such as fabric, flags, curtains, capes, and garments. See Appendix Q for the complete cloth workflow.
- **Fluid:** liquid or gas-like behavior using Blender's fluid system.
- **Particle System:** repeated particles or instances emitted over time, where supported by the Blender version and workflow.
- **Collision-only setup:** an object acts as a collider for another simulation without needing its own simulated motion.
- **Force-field-driven motion:** motion influenced by forces such as wind, turbulence, or attraction/repulsion.

Determine whether the user wants a physically plausible result, a stylized effect, a real-time/game-ready approximation, or a rendered cinematic simulation. These goals have different quality and performance requirements.

#### P.2 Inspect and prepare the scene before simulation

1. Save a separate working copy of the Blender project.
2. Identify the exact simulated objects, collision objects, domain objects, emitters, force fields, and ground surfaces.
3. Check object scale and dimensions. Apply scale when appropriate, especially when simulation behavior is inconsistent, but do not apply transforms blindly to a rigged or already animated asset.
4. Check object origins and orientations.
5. Confirm that meshes are valid and do not contain unintended duplicate geometry, open surfaces, flipped normals, or extreme thin features.
6. Use simple, clean collision meshes when detailed render meshes are too complex for stable simulation.
7. Keep render geometry and simulation/collision geometry separate when that improves stability or performance.
8. Give objects clear names that identify their role, such as simulated object, ground collider, collision proxy, fluid domain, or emitter.
9. Organize objects into collections so the simulation setup is easy to inspect and isolate.
10. Set the scene frame rate, start frame, and end frame before tuning the simulation.
11. Confirm that the timeline starts at the intended simulation start frame.
12. Check for existing keyframes, constraints, or modifiers that may also move the simulated objects. Avoid competing motion systems unless the combination is intentional.
13. Save before expensive simulation or baking operations.

#### P.3 Configure rigid-body simulation

Use rigid bodies for objects that should behave as solid, non-deforming pieces.

**Choose the correct body type**
- **Active:** the object is simulated and responds to gravity, collisions, and forces.
- **Passive:** the object remains controlled by its transform and acts as a collider, such as a floor, wall, ramp, or obstacle.

**Setup workflow**
1. Select the object that should participate in the simulation.
2. Open **Physics Properties** and add a **Rigid Body**.
3. Set the body type to Active or Passive according to its role.
4. For active objects, inspect mass and choose a value that makes sense relative to the other objects in the scene.
5. Choose the collision shape that best matches the object's geometry and motion.
6. Prefer simple collision shapes for stable, efficient simulations. Use more detailed shapes only when the object's silhouette or collision behavior requires them.
7. For passive mesh colliders, use a suitable mesh-based collision shape when the surface must match complex geometry.
8. Check friction and restitution/bounciness. Use values that match the requested material behavior rather than applying extreme values by default.
9. Inspect linear and angular damping. Increase damping only when the object should lose motion more quickly.
10. Add passive rigid bodies to the floor, ramps, walls, and other static obstacles.
11. Ensure active objects begin slightly clear of colliders unless the intended setup requires contact at the first frame.
12. Play the timeline and observe whether objects fall, collide, settle, and remain within the intended scene area.

**Rigid Body World**
1. Open **Scene Properties > Rigid Body World**.
2. Confirm that the correct objects are included in the rigid-body collections.
3. Review the simulation substeps and solver iterations. Increase them when fast motion, small collision features, or dense stacks require more accuracy; do not increase them without a reason because simulation cost rises.
4. Set the cache frame range to cover the full intended action.
5. Use the cache controls to bake the simulation when a stable, repeatable result is required.
6. After baking, replay from the beginning and verify that the result is consistent.
7. If the scene changes, rebake the affected simulation rather than trusting an outdated cache.

#### P.4 Tune rigid-body collisions and stability

If objects pass through each other, jitter, explode apart, or behave unpredictably, inspect the setup systematically:

1. Check that every intended collider has the correct rigid-body type.
2. Check collision shape selection. A primitive collision shape may be too simple for an irregular object.
3. Check object scale and apply it when appropriate.
4. Inspect the distance between objects at the initial frame. Avoid unintended overlaps.
5. Check whether the mesh contains duplicate or intersecting surfaces.
6. Increase solver quality in measured steps when the collision is too fast or complex for the current settings.
7. Increase substeps when objects move a large distance between evaluated frames.
8. Use a simpler collision proxy for highly detailed objects.
9. Reduce extreme mass differences if they cause unstable interactions, while preserving the intended physical relationship.
10. Review friction and restitution. Excessive bounciness or friction can create results that appear unstable.
11. Check whether animated transforms are fighting the rigid-body solver.
12. Clear and rebake the cache after changing relevant settings.
13. Test a short frame range first, then bake the full range after the behavior is stable.

#### P.5 Configure soft-body simulation

Use Soft Body when the object itself must deform while moving.

1. Select the intended mesh and inspect its topology.
2. Add a **Soft Body** physics setup from Physics Properties.
3. Confirm that the mesh has enough geometry to deform smoothly, but avoid unnecessary density.
4. Inspect the soft-body goal behavior and vertex group controls when only selected areas should be constrained.
5. Use pinning or goal controls to keep attachment regions stable where appropriate.
6. Tune mass, stiffness, bending, damping, and other available settings according to the object's material and intended response.
7. Add collision support to objects that should interact with the soft body.
8. Configure self-collision only when the object must collide with itself, because it can significantly increase simulation cost.
9. Test a short range and inspect stretching, collapsing, jitter, and unwanted intersections.
10. Adjust mesh density and physical settings together; a denser mesh is not automatically more realistic.
11. Bake or cache the result when repeatable playback is needed.
12. Verify that the simulated deformation is preserved in the intended final output. If the target format cannot carry the simulation directly, use an appropriate baked/deformed export workflow and test it.

#### P.6 Configure collision objects and force fields

**Collision objects**
1. Select the object that should influence a simulation.
2. Add the appropriate **Collision** physics support in Physics Properties.
3. Check the collision surface and thickness-related settings available for that simulation type.
4. Confirm that the collider's transforms and geometry are stable.
5. Test contact from multiple directions and at the expected speed.

**Force fields**
1. Add the required force field from **Add > Force Field**.
2. Choose a field type that matches the intended effect, such as Wind, Turbulence, Force, or Vortex.
3. Position and orient the field so its influence points in the intended direction.
4. Tune strength and falloff gradually.
5. Adjust the field's influence settings so it affects only the intended simulation objects where possible.
6. Preview the result at low cost before baking.
7. Remove or disable fields that do not contribute to the requested result.

#### P.7 Configure fluid simulation

Use Blender's fluid system when the requested result involves liquid, smoke, fire, or gas-like behavior.

1. Identify whether the simulation is liquid or gas.
2. Create or select the object that will serve as the **Domain**.
3. Make the domain large enough to contain the complete simulation, including expected motion and expansion.
4. Add the Fluid physics setup and choose the correct domain behavior.
5. Configure the domain resolution according to preview or final-quality needs.
6. Add the appropriate **Flow** object and choose whether it emits liquid, smoke, fire, or another supported flow type.
7. Set the flow behavior to the intended mode, such as continuous emission or a one-time initial volume, where supported.
8. Add **Effector** objects for obstacles and collision surfaces.
9. Check object scale, normals, and domain boundaries.
10. Set the cache directory and cache frame range in the fluid cache settings.
11. Use a low-resolution preview first.
12. Inspect the result for leaks, missing flow, clipping at domain boundaries, and collision failures.
13. Increase resolution only after the low-resolution simulation behaves correctly.
14. Bake the required simulation stages in the order shown by the installed Blender version's fluid cache interface.
15. Do not change domain, flow, or effector settings after baking without rebaking the affected cache.
16. For final rendering, use suitable surface, volume, and lighting settings without changing the intended simulation behavior.
17. If the result is for a real-time engine, do not assume the full fluid simulation transfers as a live simulation. Plan a baked mesh, animated sequence, or other target-compatible representation and test it in the engine.

#### P.8 Simulation cache and bake management

A simulation that looks correct only during one playback session is not ready for delivery.

1. Identify the cache system used by the simulation type.
2. Set a clear cache directory and frame range.
3. Confirm that the destination has enough storage space.
4. Save the Blender project before baking.
5. Start with a low-cost preview or a short frame range.
6. Bake only after the setup is stable.
7. Wait for the bake operation to finish and confirm the cache status.
8. Save the project after baking.
9. Replay from the first frame and verify that the baked result loads correctly.
10. If the simulation changes, clear or invalidate the old cache using the relevant controls and bake again.
11. Keep cache files with the project when the project depends on external cache data.
12. Do not move or rename cache folders without updating the project references.
13. Before delivery, reopen the saved project and confirm that the simulation remains available.

#### P.9 Simulation performance and quality strategy

Use a staged workflow:
- **Blockout:** simple geometry, low resolution, short frame range.
- **Preview:** correct the overall behavior and collisions.
- **Refinement:** tune physical properties, solver quality, and mesh resolution.
- **Final bake:** use the required final frame range and quality.
- **Verification:** reopen and replay the baked result.

Performance guidance:
1. Use low-resolution collision geometry where possible.
2. Limit the simulation to objects that actually need to participate.
3. Keep the frame range as short as the requested action allows.
4. Avoid unnecessarily high solver iterations, substeps, or domain resolution.
5. Disable expensive self-collision unless it is required.
6. Hide or exclude unrelated objects from simulation evaluation when appropriate.
7. Use proxy objects for complex render meshes.
8. Save incremental project versions before expensive changes.
9. Test on the intended hardware when performance is a delivery requirement.
10. Do not sacrifice required visual behavior merely to reduce simulation cost; explain trade-offs when a requested quality level is too expensive for the target.

#### P.10 Bake simulations for real-time engines and GLB

Blender physics simulations do not automatically become portable, live physics systems in every target engine.

1. Decide whether the target engine should simulate the physics itself or play back a baked animation.
2. For a baked result, convert the evaluated motion or deformation into an export-compatible representation.
3. For rigid-body object motion, bake the resulting transforms to ordinary keyframes when needed.
4. For deforming soft bodies or fluids, use a supported animated mesh or another compatible representation when required.
5. Keep object hierarchy and origins correct.
6. Export a small test before exporting the complete scene.
7. Re-import or preview the exported asset.
8. Confirm frame range, timing, scale, orientation, materials, and motion.
9. For Three.js or another real-time engine, test the actual exported GLB in the target application. Do not assume that Blender's cache, solver, or physics settings are embedded as a runtime simulation.
10. If interactive physical reactions are required in the target engine, configure an appropriate physics system there; a baked animation alone cannot respond dynamically to new collisions.

#### P.11 Physics simulation quality checklist

- The simulation type matches the requested behavior.
- All intended active and passive objects are correctly configured.
- Object scales, origins, and collision geometry are suitable.
- The initial frame has no unintended overlap or unstable placement.
- Material behavior is plausible for the requested style.
- Collisions are stable and do not visibly pass through objects.
- There is no unwanted jitter, explosion, drifting, or sudden teleportation.
- Force fields affect only the intended objects.
- The simulation covers the full requested frame range.
- The cache is baked and remains available after saving and reopening.
- Final quality is appropriate for the delivery target.
- Exported motion or deformation has been tested in the destination application.
- Original project content and a separate working copy are preserved.

#### P.12 Common physics simulation problems

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Rigid bodies pass through each other | Collision shape or solver quality is unsuitable | Check body types and collision shapes; increase substeps/iterations gradually |
| Objects jitter while resting | Initial overlap, poor scale, complex collision geometry, or solver instability | Inspect transforms, use simpler collision proxies, and rebake |
| Objects bounce too much | Restitution is too high | Reduce bounciness and review collision settings |
| Objects never settle | Damping, friction, or force settings are unsuitable | Tune damping and friction to the intended material |
| Objects fall through the floor | Floor is not a valid passive collider or collision setup is missing | Add/check passive rigid body or the required collision physics |
| Soft body stretches excessively | Mesh, stiffness, mass, or goal settings are unsuitable | Inspect topology and tune physical controls and pinning |
| Fluid leaks from the domain | Domain, flow, or collider setup is incorrect | Check domain bounds, scale, normals, and effector settings |
| Simulation stops before the action ends | Cache frame range is too short | Extend the cache range and rebake |
| Old result remains after edits | Cached simulation is stale | Clear/invalidate the old cache and bake again |
| Playback is too slow | Too many simulated objects or excessive solver/resolution settings | Use proxies, reduce scope, and follow the staged quality workflow |
| Simulation disappears after reopening | Cache path is missing or cache was not saved with the project | Restore the cache path and keep required cache files with the project |
| GLB does not contain the physics behavior | Blender simulation data is not a portable runtime physics system | Bake motion/deformation or implement runtime physics in the target engine |

---

### Appendix Q - Complete Cloth Simulation Workflow in Blender (AI-Agent, UI-Only)

> Related (Cloth and garments): start here; for more depth see AV.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix provides an end-to-end operational workflow for an AI agent creating cloth simulations in Blender. It is designed for AI execution through Blender's interface, not as a programming lesson. Do not add Python, JavaScript, scripts, code samples, or programming instructions. Use the interface, inspect settings, preview the result, bake the cache, and verify the final output.

The user's reference design and requested fabric behavior take priority. Do not redesign a garment, alter its silhouette, add decorative details, or change its material appearance unless explicitly requested.

#### Q.1 Define the cloth task

Before building the setup, determine:
- What the cloth represents: flag, curtain, tablecloth, cape, garment, fabric sheet, sail, or another object.
- Whether it hangs, falls, waves, wraps, drapes, collides, or is pulled by another object.
- Which edges, points, or regions are attached or pinned.
- Whether the cloth must collide with a character, body, prop, ground, or other fabric.
- Whether the movement is driven by gravity, wind, object motion, or a combination.
- Whether the result is for a final render, an editable Blender project, or a real-time asset.
- Whether the fabric should look light, heavy, stiff, elastic, silky, or thick.

If the task requires a garment that fits a character, inspect the garment shape and character pose before simulation. Do not expect cloth simulation to replace proper garment modeling or fitting.

#### Q.2 Prepare the cloth mesh

1. Select the cloth object and inspect its dimensions, orientation, and scale.
2. Ensure the mesh has enough evenly distributed geometry to bend and fold smoothly.
3. Use **Edit Mode** to inspect the mesh and remove unintended duplicate vertices or faces.
4. Ensure the surface is suitable for cloth simulation and that normals are consistent.
5. Avoid extremely long, thin, distorted, or irregular polygons where possible.
6. Add geometry using suitable subdivision or mesh-editing tools when the simulation needs more resolution.
7. Keep the mesh density appropriate for the target hardware and desired folds.
8. Do not subdivide excessively before testing; high mesh density increases simulation cost.
9. Apply scale when appropriate, especially if the object has non-uniform scale that affects simulation behavior.
10. Confirm the cloth starts in the intended position and does not intersect collision objects unintentionally.
11. If the cloth is a garment, inspect its fit in the initial character pose and ensure there is enough clearance to avoid immediate penetration.
12. Save a working copy before configuring physics.

#### Q.3 Create the cloth simulation

1. Select the cloth mesh.
2. Open **Physics Properties**.
3. Add a **Cloth** physics setup.
4. Confirm that the cloth modifier appears in the object's modifier stack.
5. Set the simulation frame range and scene frame rate.
6. Start with the default cloth settings as a baseline.
7. Play a short preview to confirm that the cloth responds to gravity.
8. Stop playback and return to the start frame before changing the setup.
9. Change only a small number of related settings at a time so the effect of each adjustment can be evaluated.
10. Re-preview after each meaningful change.

#### Q.4 Configure fabric physical properties

Cloth behavior depends on several physical properties. Tune them according to the requested material rather than using one universal preset.

- **Tension:** controls resistance to stretching along the fabric.
- **Compression:** controls resistance to compression or shortening.
- **Shear:** controls resistance to distortion across the fabric.
- **Bending:** controls resistance to folding and bending.
- **Damping:** reduces motion over time.
- **Quality/Quality Steps:** affects simulation accuracy and stability.
- **Mass:** influences how heavy the fabric behaves.
- **Air Viscosity and air-related controls:** affect interaction with air where available.
- **Internal friction and collision friction:** influence how cloth layers and colliders interact, depending on the available Blender version.

Workflow:
1. Identify the desired fabric character before tuning.
2. For light, flowing cloth, use settings that permit visible movement and folds without making the fabric unstable.
3. For heavier or stiffer fabric, increase resistance to stretching and bending as appropriate.
4. For a flag or sail, use edge pinning and wind influence rather than trying to create the whole effect through extreme stiffness.
5. For a curtain, use top-edge pinning and gravity, then add gentle wind only if required.
6. For a cape, use attachment points near the shoulders and inspect the cloth while the character moves.
7. For a tablecloth, use a suitable initial drape and verify contact with the table and any objects beneath it.
8. Tune mass and damping in measured steps.
9. Avoid extreme settings that cause jitter, explosive motion, or cloth that behaves like a rigid board.
10. Re-run the same short test after each adjustment so comparisons remain meaningful.

#### Q.5 Pin cloth vertices and define attachments

Pinning keeps selected parts of the cloth attached or fixed.

1. Select the cloth and enter **Edit Mode**.
2. Select the vertices that should remain attached, such as a flag edge, curtain top, cape shoulder region, or garment attachment points.
3. Open **Object Data Properties > Vertex Groups**.
4. Create a clearly named vertex group for the pinned region.
5. Assign the selected vertices to that group with appropriate weights.
6. Return to the Cloth settings.
7. Locate the shape/pinning controls and assign the vertex group to the pinning group field.
8. Preview the simulation and confirm that the intended region remains attached.
9. If the attachment looks too rigid or too loose, adjust the vertex weights gradually.
10. Avoid pinning too many vertices unless the design requires a fixed region.
11. For partial attachment, use a weight transition rather than an abrupt boundary when the cloth should blend from fixed to flexible behavior.
12. Confirm that pinned regions do not drift or detach during the full simulation.

#### Q.6 Configure collision objects

Cloth needs correctly configured collision objects to interact with characters, props, and the environment.

1. Select each object that the cloth should collide with.
2. Add the appropriate **Collision** physics support in Physics Properties.
3. Inspect collision distance and thickness-related settings.
4. Confirm the collider's scale and surface are suitable.
5. Use simplified collision proxies for complex characters or props when possible.
6. Make sure the cloth does not begin deeply intersecting the collider.
7. Test the cloth against each collider individually when troubleshooting.
8. Check the collision behavior from several camera angles.
9. Adjust collision quality and distance gradually. Excessive collision distance can make the cloth appear to float away from the surface.
10. Ensure the collider remains available and correctly evaluated throughout the animation.
11. For moving characters, verify that the character's animation and collision geometry are evaluated correctly during the cloth simulation.

#### Q.7 Configure cloth self-collision

Self-collision is needed when parts of the same cloth must not pass through each other, such as folds, layered fabric, or loose garments.

1. Enable the cloth self-collision option in the Cloth settings.
2. Start with conservative collision distance and quality values.
3. Preview a short section containing the most folded or compressed motion.
4. Inspect whether cloth layers pass through one another.
5. If layers intersect, adjust self-collision quality and distance gradually.
6. If the cloth appears to float or separate unnaturally, reduce excessive collision distance.
7. Use sufficient mesh resolution for the folds that must be represented.
8. Remember that self-collision increases simulation cost.
9. Enable it only when the requested behavior needs it.
10. Re-bake after changing self-collision settings.

#### Q.8 Add wind and cloth motion

1. Add a **Wind** force field from the Add menu when the cloth should be driven by wind.
2. Position the field so its direction matches the intended airflow.
3. Rotate the field to point toward the cloth.
4. Start with low strength and increase gradually.
5. Adjust the field's influence and falloff where available.
6. Add turbulence only when irregular gusting is required.
7. Avoid excessive force that makes the cloth unstable or causes it to pass through colliders.
8. Preview the cloth from the start frame.
9. For a flag, verify that the pinned edge stays fixed while the free area responds to the wind.
10. For a curtain, verify that the top attachment remains stable.
11. For a cape, test wind together with character movement; do not let wind overwhelm the intended action.
12. Remove force fields that do not improve the requested result.

#### Q.9 Simulate cloth with an animated character or moving object

When cloth interacts with an animated body or prop:

1. Confirm that the character or moving object animation is correct before cloth tuning.
2. Check the order and dependencies of animation, collision, and cloth evaluation.
3. Ensure the cloth starts in a suitable pose relative to the first character frame.
4. Use collision geometry that follows the animated object reliably.
5. Play the simulation from the correct starting frame.
6. Inspect high-contact areas such as shoulders, elbows, knees, waist, and moving joints.
7. Adjust garment clearance, collision distance, pinning, and mesh resolution where needed.
8. Avoid fixing intersections by arbitrarily moving the garment away from the body if that changes the intended design.
9. Test the most demanding poses, not only the neutral pose.
10. Bake only after the full character motion and cloth interaction are stable.
11. If the character animation changes, re-evaluate and rebake the cloth cache.

#### Q.10 Cloth modifier stack and deformation order

The order of modifiers can change cloth behavior.

1. Inspect the modifier stack before adding more modifiers.
2. Keep the Cloth simulation in a position that evaluates the intended base mesh and deformation.
3. Use subdivision after the simulation when extra render smoothness is needed without unnecessarily increasing simulation mesh density.
4. If subdivision is required before simulation, test its impact on stability and performance.
5. Avoid modifiers that unpredictably change topology or object shape during simulation.
6. Check that smoothing, solidify, and other surface modifiers do not create visible intersections.
7. For fabric thickness, use a suitable thickness workflow and inspect folds at close range.
8. Re-test the full animation after changing modifier order.
9. Do not apply or reorder modifiers blindly in a rigged or production scene.

#### Q.11 Improve cloth quality and remove common artifacts

Use this troubleshooting order:
1. Return to the first simulation frame.
2. Check scale and initial intersections.
3. Check mesh topology and density.
4. Check pinning and vertex-group weights.
5. Check collision objects and their collision settings.
6. Check cloth physical properties.
7. Check self-collision only if required.
8. Check force-field direction and strength.
9. Increase simulation quality gradually if the behavior still needs more accuracy.
10. Clear and rebake the cache after relevant changes.

Typical artifacts:
- **Cloth passes through the body:** collider setup, collision quality, initial intersection, or cache may be wrong.
- **Cloth floats above the body:** collision distance may be too large.
- **Cloth tears or stretches excessively:** topology, tension, mass, or pinning may be unsuitable.
- **Cloth jitters:** overlapping geometry, extreme settings, poor scale, or insufficient simulation quality may be responsible.
- **Cloth collapses unnaturally:** attachment points or material settings may be wrong.
- **Cloth becomes rigid:** bending/tension settings or pinning may be too strong.
- **Folds look blocky:** mesh resolution may be insufficient.
- **Simulation is too slow:** mesh density, self-collision, quality steps, or collider complexity may be excessive.
- **Cloth changes after reopening:** cache files or cache paths may be missing, or the simulation was not baked correctly.

#### Q.12 Bake, cache, save, and reopen cloth simulation

1. Set the final frame range.
2. Confirm the cloth, collision objects, force fields, and character animation are finalized.
3. Choose and verify the cache location in the Cloth cache controls.
4. Save the project before baking.
5. Run a low-cost preview first.
6. Return to the start frame.
7. Bake the cloth cache using the available cache controls.
8. Wait until baking is complete and confirm the cache status.
9. Save the project again.
10. Play from the first frame through the last frame.
11. Scrub to several intermediate frames and verify that the cloth state is available.
12. Close and reopen the project when practical, then verify that the cache still loads.
13. Keep external cache files with the project.
14. If any relevant setting, mesh, collider, force field, or character animation changes, clear or invalidate the old cache and bake again.

#### Q.13 Render cloth professionally

1. Use lighting that reveals the fabric folds and surface without hiding the silhouette.
2. Choose a camera angle that shows the requested motion.
3. Use suitable fabric materials and roughness values, but do not change the user's requested appearance.
4. Inspect the cloth at both wide and close camera distances.
5. Check for z-fighting, flicker, collision gaps, and unnatural intersections.
6. Use motion blur only when it supports the intended shot and does not obscure folds or edges.
7. Render a short preview before the final frame range.
8. Inspect the preview for cache glitches, flickering, sudden changes, and frame-to-frame instability.
9. Render the final sequence only after the preview is accepted.

#### Q.14 Export cloth animation for GLB and real-time use

A Blender cloth cache is not automatically a live cloth simulation in a game engine.

1. Determine whether the target needs a pre-baked cloth animation or interactive runtime cloth physics.
2. For baked playback, use a target-compatible animated mesh/deformation workflow supported by the export format.
3. Verify whether the chosen Blender-to-GLB export path preserves the required deformation.
4. Keep the exported frame range and timing consistent with the intended clip.
5. Export a short test before committing to a full asset.
6. Re-import or preview the GLB and inspect the cloth motion.
7. Check mesh deformation, normals, material appearance, scale, orientation, and timing.
8. If the deformation is missing, use a compatible bake/export method rather than assuming the simulation cache is embedded.
9. For interactive cloth that must react to new collisions in Three.js or another engine, use a runtime cloth/soft-body solution in the target application. A baked GLB animation cannot dynamically respond to new forces or collisions.
10. Document whether the delivered cloth is a fixed animation or a runtime simulation.

#### Q.15 Cloth simulation quality checklist

- The cloth mesh has suitable topology and density.
- Scale and transforms are appropriate.
- The cloth starts in the intended position.
- Pinning groups and weights match the requested attachments.
- Collision objects are configured correctly.
- Self-collision is enabled only when needed.
- Fabric properties match the intended material.
- Wind and force fields have correct direction and strength.
- Cloth does not pass through colliders or float unnaturally.
- Folds are smooth enough for the target quality.
- The full frame range has been simulated and baked.
- The cache survives saving and reopening.
- The final render has no visible clipping, flicker, or unwanted intersections.
- Exported deformation has been tested in the target application.
- The original garment/object design remains unchanged unless the user requested edits.

#### Q.16 Common cloth simulation problems

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Cloth falls through the character | Character collider or collision evaluation is missing | Check Collision physics, animation evaluation, and cache |
| Cloth floats away from the body | Collision distance is too large | Reduce collision distance gradually |
| Cloth jitters or shakes | Initial intersections, poor scale, or extreme settings | Inspect start pose, scale, and physical properties |
| Cloth looks stiff | Bending/tension is too high or too many vertices are pinned | Tune material properties and pin weights |
| Cloth stretches too much | Tension, topology, or attachment setup is unsuitable | Improve mesh distribution and tune tension/pinning |
| Cloth layers pass through each other | Self-collision is disabled or insufficient | Enable and tune self-collision, then rebake |
| Folds look blocky | Mesh resolution is too low | Add suitable geometry and rebake |
| Cloth moves violently in wind | Force strength or direction is unsuitable | Reduce strength and correct field orientation |
| Cape detaches from shoulders | Pinning group or weights are incorrect | Reassign and tune the attachment vertex group |
| Curtain top edge moves | Pinning group is not assigned or weights are wrong | Verify the pinning group in Cloth settings |
| Simulation is too slow | Dense mesh, complex colliders, or self-collision cost | Simplify proxies and use staged preview/final quality |
| Cloth cache is missing after reopening | Cache path/files were not preserved | Restore the cache location and keep cache data with the project |
| Cloth animation is absent from GLB | Simulation cache is not exported as runtime deformation | Bake to a supported animated-mesh workflow and test the GLB |

#### Q.17 Delivery requirements

Deliver only the requested result. For a complete cloth task, preserve:
- The editable `.blend` project.
- The cloth mesh and its modifier/physics configuration.
- Required collision objects and attachment groups.
- The baked cache and its folder when the project depends on it.
- An exported animated asset only when requested.
- A short delivery note identifying the frame range, frame rate, cache status, and whether the exported result is baked playback or interactive runtime cloth.

Never claim that cloth has been baked, exported, or verified unless the operation was completed and the result was checked.

---

### Appendix R - Advanced Fluid Simulation in Blender (AI-Agent, UI-Only Workflow)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This section is an operational guide for an AI agent using Blender's interface. It is not a programming lesson. Do not add Python, JavaScript, scripts, code samples, or programming tutorials. Use Blender's Fluid physics settings, modifiers, cache controls, viewport previews, and render tools. The exact labels and available options can vary between Blender versions; inspect the installed version's interface and use the equivalent controls when labels differ.

#### R.1 Identify the requested fluid effect

Classify the task before building the setup:
- **Liquid:** water pouring, splashing, filling a container, flowing down a surface, or forming a puddle.
- **Gas:** smoke, steam, dust-like volume, or other gaseous motion.
- **Fire:** flames and associated smoke.
- **Combined fire and smoke:** a burning source with both flame and smoke behavior.
- **Baked visual effect:** a fixed animation for rendering or playback.
- **Interactive effect:** a simulation that must react dynamically in a game engine.

Establish the source, direction, duration, scale, collision surfaces, domain boundaries, desired level of detail, and final delivery format. Do not assume a Blender fluid cache becomes an interactive simulation in another engine.

#### R.2 Prepare the scene

1. Save a separate working copy of the project.
2. Identify the fluid source, domain, effectors/colliders, ground, containers, and any animated objects.
3. Set the scene frame rate and frame range.
4. Check object dimensions, orientation, and scale. Apply scale when appropriate for simulation stability, but do not alter production assets blindly.
5. Check mesh normals and remove unintended duplicate or intersecting geometry.
6. Ensure the source is inside the domain and that the expected fluid motion remains inside the domain throughout the frame range.
7. Make the domain large enough to contain splashes, smoke expansion, and other expected movement.
8. Keep the simulation domain as compact as possible without clipping the effect.
9. Use simplified collision meshes when detailed render meshes are unnecessarily expensive.
10. Name the source, domain, and effectors clearly.
11. Confirm that no unrelated modifiers or animated transforms are interfering with the simulation.
12. Save before beginning expensive cache operations.

#### R.3 Configure a liquid domain

1. Add or select a suitable domain object that encloses the complete liquid simulation.
2. Open **Physics Properties** and add a **Fluid** physics setup.
3. Set the fluid Type to **Domain** and the Domain Type to **Liquid**.
4. Confirm the domain bounds and object scale.
5. Choose a low resolution for the first preview.
6. Review the liquid domain settings available in the installed Blender version, including resolution, time scale, CFL-related controls, and mesh generation options where available.
7. Keep the initial setup simple. Do not tune every advanced parameter before confirming that the source and domain work.
8. Add a visible source object inside the domain.
9. Preview a short frame range and confirm that liquid is generated.
10. If the liquid is absent, inspect the flow object, flow behavior, domain assignment, and cache state before increasing resolution.

#### R.4 Configure liquid flow sources

1. Select the object that should emit or define the liquid.
2. Add Fluid physics and set Type to **Flow**.
3. Set the Flow Type to Liquid.
4. Choose the appropriate Flow Behavior, such as a continuous source or an initial volume, according to the requested effect and available options.
5. Set the Flow Source mode to use the mesh or the appropriate supported source representation.
6. For a continuous pour, use an emitter shape and placement that produces a stable stream.
7. For a one-time splash or starting pool, use an initial-volume workflow where appropriate.
8. Check the source's transforms and ensure it intersects the domain correctly.
9. Preview a short range and inspect whether emission begins at the intended frame.
10. If emission should stop, configure the flow timing or animate the source/flow influence using Blender's interface.
11. Avoid unintended gaps in a continuous stream by checking the source geometry and frame timing.
12. Do not move or resize the source after baking without clearing and rebaking the affected cache.

#### R.5 Configure liquid effectors and obstacles

1. Select each object that should block, redirect, contain, or interact with the liquid.
2. Add Fluid physics and set Type to **Effector**.
3. Inspect the effector settings, including surface thickness or sampling controls available in the installed version.
4. Confirm the collider's scale, normals, and geometry.
5. Ensure containers are watertight when the intended result requires liquid to remain inside them.
6. Use collision proxies for detailed objects when possible.
7. Test each important obstacle with a low-resolution preview.
8. Check for liquid leaking through thin walls, mesh gaps, or open boundaries.
9. Increase obstacle thickness or improve collider geometry only as needed.
10. For moving obstacles, verify that their animation is evaluated throughout the simulation and that the cache is baked after their motion is finalized.

#### R.6 Tune liquid behavior and surface quality

1. Establish the overall flow direction and speed before fine detail.
2. Review domain time scale and relevant liquid solver controls when the liquid moves too quickly, too slowly, or becomes unstable.
3. Use viscosity-related controls when the requested liquid needs noticeably thicker or more syrup-like motion, if supported by the installed version.
4. Keep water-like motion distinct from highly viscous liquid; do not use extreme viscosity to compensate for a poorly configured source.
5. Inspect surface tension-related controls when small-scale droplets or surface behavior require refinement, where available.
6. Enable liquid mesh generation in the domain when a renderable surface is required.
7. Adjust mesh generation settings and smoothing carefully; excessive smoothing can erase small details.
8. Use a lower resolution and simpler mesh settings for previews.
9. Increase resolution only after the low-resolution simulation has correct timing, flow, and collisions.
10. Inspect the surface at close range for holes, spikes, flicker, and disconnected fragments.
11. Use appropriate liquid materials and lighting to reveal the surface without changing the simulated behavior.
12. Remember that visual material settings do not repair an incorrect fluid simulation.

#### R.7 Configure gas, smoke, and fire

1. Create a domain object that encloses the complete expected volume.
2. Add Fluid physics to the domain and set Type to **Domain**.
3. Set Domain Type to **Gas**.
4. Select the source object and add Fluid physics with Type **Flow**.
5. Choose the intended flow behavior, such as smoke, fire, or combined fire and smoke, according to the available controls.
6. Set the source geometry and emission behavior to match the desired shape and duration.
7. Position the source inside the domain and verify that the domain has room for expansion.
8. Add effectors for obstacles that should block or redirect the gas.
9. Preview at low resolution and confirm that the effect begins at the intended frame.
10. Review temperature, density, fuel, and reaction-related controls where exposed by the current Blender version.
11. Use temperature and buoyancy-related behavior to establish whether smoke rises, spreads, or remains low.
12. Tune vorticity or turbulence-related controls gradually when more rolling detail is needed.
13. Avoid excessive detail settings before the broad shape and timing are correct.
14. Inspect the volume at the final camera distance, not only in a close viewport view.
15. Use suitable volume shading, density, color, and lighting for the intended appearance.
16. If fire is required, verify that flame and smoke are both visible at the intended exposure and render settings.
17. Do not confuse a visually bright volume shader with a correctly configured fire simulation.

#### R.8 Cache, bake, and simulation iteration

1. Open the fluid domain's cache controls.
2. Set the cache directory and complete frame range.
3. Select an appropriate cache format and cache type for the intended workflow, using the options available in the installed version.
4. Start with a low-resolution preview cache.
5. Save the project before baking.
6. Bake the required data stages in the order presented by Blender's current cache interface.
7. For liquid, ensure that both simulation data and the final surface mesh are generated when required.
8. For gas, ensure that the required volume data is baked.
9. Wait for every required bake stage to finish.
10. Confirm the cache status and replay from the first frame.
11. If the source, domain, effector, resolution, or relevant settings change, clear or invalidate the old cache and bake again.
12. Preserve external cache files with the project.
13. Reopen the project and verify that the cache loads before delivery.

#### R.9 Improve fluid quality and performance

Use a staged workflow:
- **Blockout:** low resolution, simple source, simple colliders, short frame range.
- **Behavior preview:** verify emission, direction, timing, boundaries, and collisions.
- **Detail preview:** increase resolution and enable the required surface/volume detail.
- **Final bake:** use the approved frame range and final quality.
- **Verification:** reopen the project and inspect the baked result.

Performance rules:
1. Keep the domain only as large as the effect requires.
2. Use the lowest resolution that can prove the setup.
3. Avoid high-resolution baking until the source and obstacles are correct.
4. Simplify collision geometry.
5. Reduce unnecessary effectors and unrelated scene objects.
6. Use shorter preview ranges while tuning.
7. Monitor cache storage requirements.
8. Avoid repeated full-resolution bakes after small speculative changes.
9. Use final-quality resolution only when the camera and delivery requirements justify it.
10. If the target hardware cannot handle the requested resolution, explain the quality/performance trade-off rather than silently degrading the result.

#### R.10 Render and present fluid simulations

1. Confirm that the cache is baked and available.
2. Set the camera to show the important fluid behavior.
3. Use appropriate lighting for liquid surfaces or volumetric effects.
4. For liquid, inspect reflections, refraction, roughness, and surface visibility.
5. For smoke and fire, inspect volume density, scattering, emission, and exposure.
6. Check that the domain does not create visible clipping or unwanted boundaries.
7. Render a short preview before the full sequence.
8. Inspect flicker, surface popping, missing frames, and sudden changes.
9. Use motion blur only when it improves the result.
10. Render the approved frame range only after preview verification.

#### R.11 Export fluid effects for real-time engines

1. Decide whether the destination needs an interactive fluid system or a fixed visual effect.
2. Do not assume Blender's fluid solver or cache is embedded as a live simulation in GLB.
3. For a fixed effect, choose a target-compatible representation such as baked animated geometry, a sequence, or a sprite/volume workflow supported by the engine.
4. For liquid mesh animation, test whether the chosen export path preserves the required animated deformation.
5. For smoke and fire, verify whether the target supports the required volume representation; otherwise use an engine-compatible effect workflow.
6. Export a small test before processing the full effect.
7. Re-import or preview the result in the destination application.
8. Check timing, frame rate, scale, orientation, materials, transparency, and playback.
9. For interactive fluid behavior, configure a runtime fluid solution in the target engine. A baked animation cannot react to new collisions or forces.
10. Document whether the delivery is a baked visual effect or a true runtime simulation.

#### R.12 Fluid simulation troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| No liquid or smoke appears | Flow type, domain type, source assignment, or cache is incorrect | Verify Domain and Flow roles, source timing, and cache state |
| Liquid leaks through a container | Collider has gaps, thin walls, or incorrect effector setup | Inspect watertight geometry, normals, and effector settings |
| Liquid is clipped | Domain is too small | Expand domain bounds and rebake |
| Liquid stream breaks apart unexpectedly | Source geometry, flow timing, or resolution is unsuitable | Check source placement and behavior at low resolution |
| Liquid surface looks blocky | Resolution or mesh detail is too low | Increase resolution gradually and regenerate the surface mesh |
| Liquid surface flickers | Cache, mesh generation, or render settings are unstable | Re-bake and inspect mesh and render settings |
| Smoke disappears too quickly | Domain settings, source emission, or dissipation-related behavior is unsuitable | Inspect source timing and gas controls |
| Smoke does not rise | Temperature, buoyancy, or force setup is unsuitable | Review gas controls and field direction |
| Fire is invisible | Flow behavior or volume shading is incorrect | Verify fire emission and volume shader/render settings |
| Simulation is extremely slow | Domain is too large or resolution is excessive | Reduce domain size and use staged resolution |
| Old result remains after edits | Stale cache | Clear the relevant cache and rebake |
| Effect is missing after reopening | Cache path or external data is unavailable | Restore and preserve the cache directory |
| Fluid behavior is absent in GLB | Blender cache is not a portable runtime solver | Bake to a compatible animated representation or use runtime simulation in the engine |

#### R.13 Fluid delivery checklist

- Correct fluid category and behavior selected.
- Domain fully contains the effect.
- Source emits at the intended location and time.
- Effectors and collision geometry work correctly.
- Scale and mesh normals are suitable.
- Preview confirms correct motion before final baking.
- Final cache stages are baked and verified.
- Liquid mesh or gas volume renders correctly.
- No visible leaks, clipping, flicker, or missing frames.
- Project and external cache files are preserved.
- Exported result has been tested in the destination application.
- Delivery clearly identifies baked playback versus interactive runtime simulation.

---

### Appendix S - Complete Particle System Workflow in Blender (AI-Agent, UI-Only)

> Related (Particles): start here; for more depth see AE, AK.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This section guides an AI agent through particle-based effects using Blender's interface. It is intentionally not a programming tutorial. Do not add Python, JavaScript, scripts, code snippets, or programming lessons. Particle features and interface details can differ across Blender versions. Inspect the installed version and use the available particle, geometry, instance, and simulation tools that best match the task.

#### S.1 Identify the particle task

Determine which result is required:
- Emitter particles such as sparks, dust, rain, snow, debris, bubbles, or magical particles.
- Hair-style particles for fur, grass, or repeated strands when the legacy particle workflow is available.
- Instanced objects such as rocks, leaves, stones, or repeated props.
- Particles following a path or force field.
- Particles colliding with surfaces or deflecting from obstacles.
- A static distribution of repeated objects.
- A procedural or node-based distribution, which may be better handled with Geometry Nodes.
- A baked visual effect or an interactive effect for a real-time engine.

Choose the simplest Blender system that satisfies the requested result. Do not force a legacy particle workflow when the installed Blender version or task is better served by Geometry Nodes.

#### S.2 Prepare the emitter and scene

1. Save a separate working copy.
2. Select or create the emitter surface.
3. Check emitter scale, orientation, normals, and mesh quality.
4. Set the scene frame rate and animation range.
5. Decide the emission region and direction.
6. Identify collision objects, force fields, and any object that particles should follow or avoid.
7. Create or select an instance object when particles should display repeated geometry.
8. Keep the instance object outside the visible emitter area if it should not appear as a separate render object.
9. Name the emitter, instance object, and colliders clearly.
10. Start with a small particle count and short frame range for previews.

#### S.3 Configure an emitter particle system

When the installed Blender version provides the legacy emitter particle system:

1. Select the emitter object.
2. Open **Particle Properties** and add a particle system.
3. Confirm that the system type is Emitter.
4. Set the emission number, start frame, end frame, and lifetime according to the requested duration.
5. Set the emission distribution and source region.
6. Review particle velocity, normal direction, object velocity, and random variation controls.
7. Set gravity and other force influence according to the intended motion.
8. Preview the timeline and confirm that particles are emitted at the correct time and location.
9. Adjust particle count only after confirming the emission behavior.
10. Avoid excessive random variation when the effect requires a controlled pattern.
11. Use the particle system's viewport display controls to keep previews readable and efficient.
12. Confirm that the particle system is assigned to the correct object and is enabled for the intended render.

#### S.4 Control particle appearance and instancing

1. Decide whether particles should appear as points, halos where supported, or instances of an object.
2. For object instancing, select the appropriate render mode and instance object in the particle settings.
3. Confirm that the instance object's origin is placed appropriately.
4. Set particle size and size variation according to the visual scale.
5. Inspect the orientation settings so each instance faces or aligns as intended.
6. Use object or collection instancing when multiple related meshes are needed and the workflow supports it.
7. Check that instances do not overlap excessively unless the effect requires density.
8. Use simple low-polygon instance geometry for large particle counts.
9. Keep render geometry and particle display settings separate when possible.
10. Verify the final appearance in the active render engine, not only in the viewport.

#### S.5 Create directional, random, and varied motion

1. Use emitter velocity controls to establish the main direction.
2. Use normal velocity when particles should leave the emitter surface.
3. Add object velocity when the emitter itself is moving and particles should inherit some of that motion.
4. Add controlled randomness for natural variation.
5. Use gravity for falling particles such as rain, snow, dust, or debris.
6. Add wind to create directional drift.
7. Add turbulence for irregular movement when required.
8. Use vortex or force fields only when the requested motion calls for swirling or rotational behavior.
9. Tune field strength gradually and preview after each adjustment.
10. Keep the main motion readable; excessive random forces can make the effect look noisy.
11. Check the motion from the final camera angle and at normal playback speed.

#### S.6 Configure particle collisions and deflection

1. Select each object that particles should collide with.
2. Add the appropriate **Collision** physics support.
3. Review particle deflection and damping controls available in the installed version.
4. Set friction and damping according to the intended surface.
5. Preview collisions at the expected particle speed.
6. Inspect whether particles stop, slide, bounce, or deflect as intended.
7. Check collision geometry for gaps and unsuitable thin surfaces.
8. Use simpler collision meshes when detailed geometry is too expensive.
9. Tune particle size and collision settings together when particles pass through narrow gaps.
10. Re-test after changing the emitter velocity or force fields.

#### S.7 Particle relationships, children, and hair workflows

Where the legacy particle system exposes Hair or Children controls:

1. Choose Hair when the task requires strands or repeated hair-like instances and the feature is available.
2. Set the initial hair length and emission distribution.
3. Use particle edit tools to comb, smooth, add, or remove strands as appropriate.
4. Configure children when additional interpolated strands are required.
5. Tune child display and render amounts separately to control viewport and final-render cost.
6. Use clumping, roughness, and kink-related controls only when they support the requested strand style and are available.
7. Inspect strand roots and tips for gaps or unwanted intersections.
8. Use suitable material and thickness settings for the final renderer.
9. For modern procedural hair or fur workflows, consider Blender's current Curves-based hair tools instead of assuming legacy particle hair is the best choice.
10. Verify the final result in the installed Blender version and preserve the editable grooming setup.

#### S.8 Particle caches and baking

1. Identify whether the particle setup requires a point cache or another bake workflow.
2. Set the correct frame range.
3. Save the project before baking.
4. Run a short preview and confirm emission, motion, and collisions.
5. Bake the cache when repeatable playback is required.
6. Confirm the cache status and replay from the first frame.
7. If emitter settings, forces, colliders, or frame range change, clear or rebake the affected cache.
8. Preserve external cache data with the project.
9. Reopen the project and verify that the baked simulation remains available.
10. Do not claim a particle simulation is baked until the cache operation has completed successfully.

#### S.9 Optimize particle systems

1. Use the smallest particle count that achieves the desired visual density.
2. Use simple instances for large populations.
3. Reduce viewport display amounts while editing.
4. Keep render counts and viewport counts appropriate to their separate purposes.
5. Limit expensive collision interactions to the objects that matter.
6. Reduce unnecessary force fields and particle sub-effects.
7. Use collection or object instances rather than unique heavy geometry for every particle.
8. Preview at low render samples and a reduced frame range.
9. Avoid increasing particle count to compensate for an incorrect emitter distribution.
10. Check memory use and render time before final delivery.

#### S.10 Render and export particle effects

1. Verify the particle system is enabled for rendering.
2. Confirm instance orientation, scale, material, and visibility.
3. Inspect the effect at the final camera distance.
4. Render a short preview and check flicker, popping, missing instances, and clipping.
5. For a real-time engine, determine whether the effect should be a baked animation, a sprite/point representation, or a runtime particle system.
6. Do not assume a Blender particle cache or legacy particle setup is automatically exported as a live particle system in GLB.
7. For fixed playback, use a target-compatible baked representation and test it.
8. For interactive particles, configure the target engine's particle system and recreate the required emission, forces, collisions, and materials there.
9. Preserve the editable Blender source and any required cache data.

#### S.11 Particle system troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| No particles appear | System disabled, emission range incorrect, or render/display mode hidden | Verify system state, frame range, and display/render settings |
| Particles emit from the wrong region | Emitter source or distribution setting is incorrect | Inspect emitter geometry and source selection |
| Particles move in the wrong direction | Velocity or emitter orientation is unsuitable | Check normals, object orientation, and velocity controls |
| Particles look too uniform | Insufficient variation or unsuitable distribution | Add controlled variation and inspect the emission region |
| Particles pass through obstacles | Collider setup or collision quality is inadequate | Check Collision physics and simplify collider geometry |
| Instances face the wrong way | Instance origin or orientation alignment is incorrect | Correct the instance origin and particle orientation settings |
| Render is too slow | Excessive count or heavy instance geometry | Reduce count, use lighter instances, and optimize render settings |
| Hair/fur looks sparse | Strand count, children, or grooming setup is insufficient | Review distribution, children, and strand grooming |
| Hair/fur is too heavy to render | Excessive children or render strand settings | Reduce render density and simplify strand appearance |
| Simulation changes after reopening | Cache was not baked or external cache is missing | Bake and preserve the required cache files |
| Particle effect is absent in GLB | Blender particle system is not exported as a live runtime system | Bake a compatible visual representation or rebuild it in the target engine |

#### S.12 Particle system delivery checklist

- The selected particle workflow matches the requested effect.
- Emitter geometry and distribution are correct.
- Emission timing, lifetime, count, and velocity are correct.
- Instances have correct scale, origin, orientation, and material.
- Forces and collisions behave as intended.
- Hair/strand grooming is preserved where applicable.
- Viewport and render quality are balanced.
- Cache is baked and verified when required.
- The result has been checked at normal playback speed.
- Exported output is tested in the destination application.
- The delivery distinguishes baked playback from interactive runtime particles.

---

### Appendix T - Complete Geometry Nodes Workflow in Blender (AI-Agent, UI-Only)

> Related (Geometry Nodes): start here; for more depth see AF.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This section teaches an AI agent to build, inspect, refine, and deliver procedural systems using Blender's Geometry Nodes interface. It is an operational guide for AI execution, not a programming lesson. Do not add Python, JavaScript, scripts, code snippets, or programming tutorials. Build node networks through the Geometry Nodes Editor and its interface. Node names and sockets may change between Blender versions; inspect the installed version and choose the corresponding supported nodes.

#### T.1 Determine whether Geometry Nodes is the right tool

Use Geometry Nodes when the task involves:
- Procedural modeling or non-destructive geometry generation.
- Repeating objects along a curve, surface, or volume.
- Scattering rocks, vegetation, debris, or props.
- Parametric assets with user-adjustable controls.
- Geometry selection, transformation, deletion, joining, or instancing.
- Procedural curves, cables, fences, roads, pipes, or modular structures.
- Controlled variation in scale, rotation, position, or material.
- Reusable procedural tools and node groups.
- Simulation-style procedural effects supported by the installed Blender version.

Do not use Geometry Nodes merely because it is available. If a simple mesh edit or modifier is clearer and more reliable, use that instead. Determine whether the user needs a procedural editable asset, a fixed mesh result, or an animation.

#### T.2 Prepare the object and Geometry Nodes workspace

1. Save a separate working copy.
2. Select the object that should host the procedural system.
3. Open the **Geometry Node Editor** workspace or change an editor area to Geometry Node Editor.
4. Create a new Geometry Nodes modifier/node group.
5. Confirm that the group receives the intended input geometry.
6. Rename the node group descriptively.
7. Organize the node editor so the input, processing, and output stages are easy to inspect.
8. Keep the final output connected to the group output.
9. Add a clear group interface with meaningful input names when the system should be reusable.
10. Set sensible default values and limits for exposed controls.
11. Use frames, labels, and reroute nodes to make a complex network readable.
12. Save before major network restructuring.

#### T.3 Understand the core Geometry Nodes workflow

A typical procedural network follows this sequence:
1. **Input:** receive the host geometry or user-controlled values.
2. **Generate or obtain geometry:** create primitives, use existing geometry, or obtain points/curves.
3. **Select:** identify which points, faces, edges, or instances should be affected.
4. **Transform:** move, rotate, scale, or otherwise modify the selected elements.
5. **Combine or instance:** join geometry or place repeated instances.
6. **Assign attributes/materials:** control appearance and variation.
7. **Output:** connect the final geometry to the group output.

Use node search to find the required nodes. Add nodes from the editor, connect compatible sockets, and inspect node tooltips and socket descriptions when a connection is unclear. Do not connect sockets merely because their colors or positions look similar; verify data types and intended behavior.

#### T.4 Build procedural geometry from primitives

1. Add a suitable primitive node, such as a cube, cylinder, UV sphere, grid, circle, or curve primitive.
2. Set dimensions and resolution through node inputs.
3. Add transform nodes to position, rotate, or scale the generated geometry.
4. Use additional geometry operations to bevel, subdivide, extrude, or otherwise refine the result where supported.
5. Join separate components when a single output is required.
6. Keep parameters exposed when the user should be able to change dimensions without editing the node network.
7. Use named group inputs for dimensions, counts, offsets, and other important controls.
8. Preview the result in the 3D Viewport.
9. Inspect shading, normals, topology, and intersections.
10. Keep the node group procedural unless the user specifically requests conversion to a static mesh.

#### T.5 Distribute points and instance objects

For scattering or repeated object placement:

1. Identify the target surface, curve, or volume.
2. Use an appropriate point distribution node, such as distribution on faces or points along curves, depending on the task and Blender version.
3. Set the point count or density.
4. Use a seed control to make the distribution repeatable.
5. Add selection or density controls to exclude unwanted regions.
6. Obtain the object or collection that should be instanced.
7. Use an instance-on-points workflow to place the source geometry on the generated points.
8. Connect rotation and scale data to control instance orientation and size.
9. Use random value nodes for controlled variation.
10. Keep random ranges realistic and appropriate to the asset.
11. Use separate controls for density, scale variation, rotation variation, and seed when the tool should be reusable.
12. Preview from the final camera distance and inspect overlaps and gaps.
13. Use instances rather than realizing every copy when memory efficiency matters.
14. Realize instances only when later operations require actual mesh geometry or when the export workflow demands it.
15. Verify the result at both viewport and render quality.

#### T.6 Control procedural variation and attributes

1. Decide which properties should vary: scale, rotation, position, color, material, or geometry choice.
2. Use suitable random value nodes and connect their outputs to the intended properties.
3. Set minimum and maximum values that preserve the asset's shape and function.
4. Use a stable seed for repeatable results.
5. Use selection fields to apply variation only to the intended points or elements.
6. Use position, normal, index, or other suitable fields when variation should depend on geometry.
7. Use named attributes only when a value must be stored and retrieved across separate parts of the network.
8. Keep attribute names consistent and descriptive.
9. Inspect whether an attribute exists at the expected geometry domain, such as point, edge, face, or spline.
10. Avoid unnecessary attribute storage when a direct field connection is sufficient.
11. Check that the result remains stable when the input geometry changes.

#### T.7 Build procedural systems along curves

For fences, cables, pipes, roads, rails, chains, and repeated objects:

1. Create or use a curve that defines the route.
2. Inspect curve direction, point placement, handles, and spline type.
3. Resample the curve when evenly spaced points are needed.
4. Use points along curves or curve-to-points workflows to create placement locations.
5. Use curve tangent and normal information to orient repeated elements.
6. Instance the required object or profile along the curve.
7. Set spacing, count, rotation, and scale through exposed controls.
8. For a continuous profile such as a pipe or cable, use a curve-to-mesh workflow with an appropriate profile curve.
9. Adjust profile resolution and curve resolution to balance smoothness and performance.
10. Inspect corners and sharp bends for twisting or deformation.
11. Correct curve tilt and orientation when the profile rotates unexpectedly.
12. Add caps or end details when required.
13. Test the procedural result on both straight and curved paths.
14. Preserve the source curve and node group so the route remains editable.

#### T.8 Build procedural surface details and scattering masks

1. Identify the region where procedural elements should appear.
2. Use selection fields, vertex groups, painted attributes, or suitable geometry attributes as masks when supported by the workflow.
3. Convert or transfer the mask into a field that the distribution network can use.
4. Control density using the mask.
5. Exclude areas where instances would intersect important objects or cover required details.
6. Use slope, normal direction, height, or position-based criteria when the distribution should follow terrain conditions.
7. Preview the mask visually before generating a dense result.
8. Check transitions at mask boundaries for abrupt or unwanted changes.
9. Keep the mask editable and clearly named.
10. Use a stable seed so changes to other parameters do not unnecessarily rearrange the entire distribution.

#### T.9 Create reusable node groups and controls

1. Identify which values a user or another AI agent should be able to adjust.
2. Expose only meaningful controls in the group interface.
3. Give every input a clear name and useful description.
4. Set sensible defaults, minimums, maximums, and units where supported.
5. Group related controls logically, such as Geometry, Distribution, Variation, and Appearance.
6. Hide internal implementation details that are not useful to the user.
7. Use node labels and frames to document major stages.
8. Keep the network modular by creating sub-groups for repeated operations.
9. Avoid splitting a simple network into excessive tiny groups.
10. Test the node group on more than one suitable input object.
11. Confirm that changing exposed values produces predictable results.
12. Preserve backward compatibility where the group is used by existing assets.

#### T.10 Use simulation zones and animated procedural effects

When the installed Blender version supports the required Geometry Nodes simulation workflow:

1. Confirm that the requested effect genuinely requires state over time.
2. Build the basic geometry and point/instance setup before adding simulation behavior.
3. Add the appropriate Simulation Input and Simulation Output workflow from the node interface.
4. Keep the simulated state data consistent between the input and output.
5. Add only the state changes required for the effect.
6. Use the timeline to preview the simulation from its designated starting frame.
7. Set the simulation frame range and verify playback behavior.
8. Cache or bake the simulation using the available controls when repeatable playback is required.
9. Re-bake after changing the node network, input geometry, or relevant simulation settings.
10. Test the result after saving and reopening the project.
11. Keep simulation complexity low during network development.
12. Do not assume Geometry Nodes simulation zones export as interactive runtime simulation in GLB.

#### T.11 Geometry Nodes for procedural modeling

1. Identify whether the model should remain fully procedural or become a final static mesh.
2. Start with a clear base shape or generated primitive.
3. Use node operations to define the major silhouette before adding detail.
4. Expose dimensions and proportions as group controls.
5. Use instancing for repeated details where possible.
6. Use mesh operations for actual shape changes that require real topology.
7. Inspect normals, bevel widths, edge transitions, and intersections.
8. Use material assignment nodes or material selection fields where appropriate.
9. Keep high-cost details optional or controlled by a quality input.
10. Compare the procedural result with the user's reference or specification.
11. Do not change the design beyond the requested procedural construction.
12. Convert instances or apply the node modifier only when a static mesh is explicitly required.

#### T.12 Debug and optimize Geometry Nodes networks

1. Follow the geometry connection from group input to group output.
2. Check for disconnected nodes or missing output connections.
3. Inspect socket types and field domains.
4. Use viewer/inspection tools available in the current version to inspect intermediate geometry.
5. Temporarily bypass sections of the network to isolate the stage causing the issue.
6. Check whether a node expects points, curves, instances, or mesh geometry.
7. Verify that selection fields evaluate on the intended domain.
8. Check random seeds and ranges when the result changes unexpectedly.
9. Check whether instances must be realized before the next operation.
10. Check object and collection references when instances are missing.
11. Reduce point density and geometry complexity while debugging.
12. Restore final quality settings only after the network is correct.
13. Remove redundant nodes and repeated expensive operations.
14. Use instances for repeated geometry when possible.
15. Avoid realizing large instance populations without a clear need.
16. Keep node groups organized and label important stages.
17. Save a new project version before major optimization or restructuring.

#### T.13 Materials, shading, and render preparation

1. Decide whether materials should be assigned to the generated geometry or inherited from source instances.
2. Use material assignment nodes when different procedural regions need different materials.
3. Confirm that material references are valid and available in the project.
4. Inspect normals and smooth-shading behavior.
5. Check that realized and instanced geometry render consistently.
6. Use camera and lighting that reveal the procedural form.
7. Preview at the intended render engine and quality.
8. Check for flicker, missing instances, unexpected material changes, and shading seams.
9. Keep visual design changes within the user's request.

#### T.14 Export Geometry Nodes results for GLB and real-time use

1. Determine whether the destination needs a static mesh, a fixed animation, or a procedural runtime system.
2. Do not assume a Geometry Nodes modifier or node network is automatically preserved as an editable procedural system in GLB.
3. For a static asset, evaluate the node result and convert/realize geometry as required by the export workflow.
4. For instanced geometry, verify whether the chosen exporter preserves instances or requires realization.
5. For animation, test whether the specific animated result is supported by the chosen export path.
6. Bake or convert unsupported procedural behavior to a compatible representation when necessary.
7. Keep object names, origins, transforms, materials, and hierarchy correct.
8. Export a small test asset before final export.
9. Re-import or preview the exported file.
10. Inspect geometry, normals, material assignments, scale, orientation, and animation.
11. For a runtime procedural system in Three.js or another engine, recreate the procedural behavior in the target application. A static GLB does not contain the editable Geometry Nodes network.
12. Clearly distinguish between a baked mesh, a baked animation, and a live procedural system in delivery notes.

#### T.15 Geometry Nodes quality checklist

- The node group matches the requested task.
- Input geometry and object references are correct.
- Node connections and socket types are valid.
- Field domains and selection masks behave as intended.
- Distribution density and random variation are controlled.
- Instances have correct orientation, scale, and spacing.
- Curve-based systems follow the intended path without twisting.
- Exposed controls have clear names and useful defaults.
- The network is organized and understandable to another AI agent.
- Viewport and render results have been checked.
- Performance is acceptable at the required scene scale.
- Simulation zones are baked and verified when used.
- Exported geometry or animation has been tested in the destination application.
- The original project and procedural node group are preserved.

#### T.16 Geometry Nodes troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| No geometry appears | Output is disconnected or the wrong geometry is supplied | Trace the geometry chain and verify Group Output |
| Instances are missing | Object/collection reference or instance connection is incorrect | Check source references and instance-on-points inputs |
| Instances face the wrong direction | Rotation field, normal, tangent, or source origin is unsuitable | Inspect orientation inputs and correct the source origin |
| Distribution is uneven | Surface density, point distribution, or mask is unsuitable | Inspect source mesh and distribution settings |
| Random variation changes unpredictably | Seed or input order is changing | Use a stable seed and stable source geometry |
| Selection affects the wrong elements | Field domain or mask is incorrect | Verify point/face/edge domain and selection input |
| Curve instances twist | Curve tilt or tangent orientation is inconsistent | Correct curve direction, tilt, and orientation fields |
| Geometry disappears after an operation | Node expects a different geometry type or selection is empty | Inspect intermediate geometry and socket types |
| Network becomes slow | Too many points, heavy source geometry, or excessive realization | Reduce density and instance lighter geometry |
| Materials are missing | Material assignment or source material reference is invalid | Verify material slots and assignment nodes |
| Exported GLB is empty or incomplete | Procedural result was not evaluated/realized for export | Convert or realize the required result and test export |
| Procedural controls do not transfer | GLB does not preserve the editable Geometry Nodes network | Deliver a baked result or recreate the procedural system in the target engine |
| Simulation does not replay consistently | Cache or simulation start state is invalid | Reset/rebake and verify from the designated start frame |

#### T.17 Geometry Nodes delivery requirements

Deliver the editable `.blend` project with the node group intact when the user requests a procedural asset. Include a baked/static export only when requested or required by the target application. Identify which controls are exposed, whether instances were realized, whether the result is static or animated, and any export limitations. Never claim that a procedural system remains editable in GLB unless that capability has been independently verified.

---

### Appendix U - Complete Texture Painting Workflow in Blender (AI-Agent, UI-Only)

> Related (Materials and textures): read Appendix Y first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix is an end-to-end operational guide for an AI agent creating, editing, inspecting, and delivering texture-painted assets in Blender. It is not a programming lesson. Do not add Python, JavaScript, scripts, code snippets, or programming tutorials. Perform all work through Blender's interface, Texture Paint workspace, Image Editor, UV Editor, material tools, and baking controls. Interface names and available features can vary by Blender version; inspect the installed version and use the equivalent supported controls.

The user's reference images, material requirements, color specifications, and asset design are the source of truth. Do not invent logos, labels, text, patterns, wear, dirt, or stylistic details that were not requested. Preserve the existing model and materials unless a change is necessary for the requested texture-paint task.

#### U.1 Identify the texture-painting goal

Before editing, determine which result is required:
- Paint color directly onto a 3D model.
- Create or refine a 2D image texture in the Image Editor.
- Paint base color/albedo, roughness, metallic, bump, or other material maps.
- Add hand-painted details, gradients, patterns, markings, or edge accents.
- Repair seams, holes, stretching, or uneven texture coverage.
- Paint across multiple material slots or texture sets.
- Prepare game-ready PBR textures.
- Paint stylized, realistic, or reference-matched textures.
- Export texture images for another application or real-time engine.

Identify the target object, texture resolution, UV layout, material slots, intended render engine, color space, output format, and destination platform. If the task requires a particular map type or color, do not substitute another.

#### U.2 Inspect and prepare the model

1. Save a separate working copy of the Blender project.
2. Select the exact object that requires texture painting.
3. Inspect the mesh for missing faces, duplicate geometry, flipped normals, unwanted overlaps, and non-manifold areas that may interfere with painting.
4. Confirm that the object has a material assigned.
5. Inspect all material slots and identify which material should receive the painted image.
6. Confirm whether the object already has UV maps.
7. Inspect existing textures and materials before creating new images; reuse valid existing assets when that matches the request.
8. Check object scale and transforms where they affect the workflow, but do not apply transforms blindly to rigged or animated assets.
9. Rename the object, material, UV map, and image datablocks clearly when names are ambiguous.
10. Preserve the original material and texture files before making destructive changes.
11. Confirm the active render engine and the material preview/render mode used for evaluation.
12. If the mesh is very dense or complex, consider a suitable simplified working copy only when it does not compromise paint accuracy.

#### U.3 Create and validate UV maps

1. Open the UV Editing workspace.
2. Enter Edit Mode and select the faces that need texture coverage.
3. Inspect the existing UV map before unwrapping.
4. Check for overlapping UV islands, unintended mirrored overlaps, excessive distortion, tiny islands, and islands outside the intended image area.
5. If no suitable UV map exists, choose an unwrap method that matches the asset's shape, such as Smart UV Project, seams-based Unwrap, or another appropriate projection.
6. For hard-surface assets, place seams along less-visible or natural boundaries where possible.
7. For organic assets, use seams that follow natural transitions and minimize visible distortion.
8. Unwrap the mesh and inspect the UV islands.
9. Adjust island scale and spacing so texture resolution is distributed appropriately.
10. Maintain sufficient padding between islands to reduce texture bleeding, especially for mipmapped game textures.
11. Keep islands within the 0–1 UV tile unless the target workflow explicitly supports tiled textures.
12. Avoid accidental overlapping islands unless intentional texture sharing or mirroring is required.
13. Use UV packing tools to organize islands while preserving required texel density.
14. Inspect UV distortion with a checker texture.
15. Correct stretched or compressed areas before painting.
16. Do not change a customer's established UV layout without a clear need or permission.

#### U.4 Create images and connect them to materials

1. Decide the map type and target resolution before creating the image.
2. Choose a suitable image size based on asset importance, camera distance, platform, and memory budget.
3. Create a new image from the Image Editor or Texture Paint workflow.
4. Give the image a descriptive name that identifies the asset and map type.
5. Choose the correct base color or neutral value for the map being created.
6. Set the image alpha option only when transparency is actually required.
7. In the material's Shader Editor, ensure the image texture node references the intended image.
8. Connect the image texture to the correct shader input for the map type.
9. For base color/albedo, use the appropriate color input and a color-space setting intended for color data.
10. For non-color data maps such as roughness, metallic, normal, or masks, use a non-color data interpretation where appropriate.
11. Ensure the correct image texture node is active for painting.
12. Verify that the active material and active image correspond to the selected faces and intended texture set.
13. If the object has multiple materials, identify which faces and image belong to each material.
14. Avoid creating duplicate images when a valid image already exists and should be reused.
15. Save newly created images to disk early; do not rely only on unsaved image datablocks.

#### U.5 Configure Texture Paint mode

1. Open the Texture Paint workspace or switch the object to Texture Paint mode.
2. Confirm that the correct object is active and visible.
3. Confirm that the intended material slot and image texture are active.
4. Check the Texture Paint slots and resolve any missing image or material assignment warnings.
5. Select the appropriate brush and painting tool.
6. Set brush radius, strength, falloff, stroke spacing, and blending behavior according to the task.
7. Use a larger brush for broad color blocking and a smaller brush for precise details.
8. Use low strength and gradual strokes for subtle blending.
9. Use higher strength only when a fully opaque or clearly defined mark is required.
10. Enable symmetry only when the model and design require it.
11. Configure cavity, occlusion, or other viewport aids only as visual guides; do not confuse viewport shading aids with painted texture content.
12. Test the brush on a small, non-critical area or a duplicate image before painting the final asset.
13. Inspect the result in both the 3D Viewport and Image Editor.

#### U.6 Paint accurately on 3D surfaces

1. Work from the user's reference and explicit instructions.
2. Establish the large color regions first.
3. Add medium-sized shapes and material transitions second.
4. Add fine details only after the broad layout is approved.
5. Use brush radius and strength appropriate to the model's real scale and texture resolution.
6. Rotate the viewport to inspect areas hidden from the current camera.
7. Use front, side, top, and orthographic views when precise placement is important.
8. Monitor UV island boundaries while painting near seams.
9. Avoid accidental strokes on back-facing or occluded surfaces.
10. Use face selection masking when paint must remain inside selected faces.
11. Use vertex selection masking when a more localized region is needed.
12. Use stencil or projection painting only when it is suitable for the reference and UV layout.
13. Align stencil images carefully and verify their scale, rotation, and placement before applying paint.
14. Use clone or smear tools only when the task requires copying or blending existing image content.
15. Inspect the texture at the final intended viewing distance.
16. Do not add decorative details or alter the asset's design without authorization.

#### U.7 Brush control, blending, and paint tools

Use the appropriate painting tool for the intended result:
- **Draw:** apply color or map values with controlled brush strokes.
- **Soften/Smear:** blend or move existing painted values where supported.
- **Clone:** copy image content from a source region when repairing or duplicating texture detail.
- **Fill:** apply a uniform value to a suitable image or masked region.
- **Masking tools:** restrict paint to selected faces, vertices, or image regions.
- **Gradient workflows:** create smooth transitions where the task requires them.
- **Stencil/projection tools:** place reference imagery or patterns onto a 3D surface when alignment can be controlled.

Operational rules:
1. Inspect the active tool's settings before painting.
2. Keep brush falloff consistent across related details.
3. Use stroke stabilization or smoothing only when it improves control and does not distort intended shapes.
4. Use pressure sensitivity only when the input device supports it and variable pressure is desired.
5. Use blending modes deliberately; confirm the effect on a test region.
6. Avoid excessive repeated strokes that create muddy or uneven color.
7. Use undo and inspect the previous state whenever an unintended mark occurs.
8. Save versions before major paint passes.

#### U.8 Work with PBR texture maps

Treat each map according to its physical meaning and data requirements.

**Base Color / Albedo**
1. Paint the visible surface color without baking lighting or shadows into the map unless the style specifically requires it.
2. Keep color regions consistent across UV seams.
3. Preserve reference colors and material boundaries.

**Roughness**
1. Use brighter or darker values according to the shader's roughness convention.
2. Paint broad roughness regions before fine variation.
3. Keep the map free of accidental color-space interpretation.
4. Avoid arbitrary noise that changes the material beyond the requested design.

**Metallic**
1. Use values appropriate to whether a region is metallic or non-metallic.
2. Keep metallic masks clean and aligned with material boundaries.
3. Do not treat metallic as a general brightness map.

**Normal / Bump**
1. Distinguish between a tangent-space normal map, a bump/height map, and a displacement map.
2. Use the correct image interpretation and shader connection.
3. Do not paint arbitrary RGB colors into a normal map without understanding the required normal encoding.
4. Inspect the result under neutral lighting and from multiple angles.
5. Use baking or dedicated normal-map workflows when a technically correct normal map is required.

**Height / Displacement**
1. Establish whether the target shader uses bump, true displacement, or both.
2. Keep height values consistent with the intended physical scale.
3. Inspect transitions for harsh steps or unwanted artifacts.
4. Verify displacement settings and geometry subdivision where required.

**Opacity / Alpha**
1. Use an alpha map only when transparency or cutout behavior is required.
2. Confirm the material's blending or alpha behavior in the active render engine.
3. Test transparent edges for halos and sorting artifacts.

**Emission**
1. Paint emission masks only for regions intended to glow or emit light.
2. Set emission color and strength in the material separately when appropriate.
3. Avoid using emission to imitate ordinary base color.

#### U.9 Texture layers, masks, and non-destructive workflow

1. Determine whether the task can be completed with separate images, materials, masks, or layered external painting.
2. Preserve original image textures before editing.
3. Use separate image maps for distinct material properties rather than mixing incompatible data into one image.
4. Use masks to isolate regions that should receive a paint pass.
5. Use face or vertex selection masking to protect neighboring areas.
6. When the workflow requires editable paint layers, use a supported layer-based painting solution or maintain separate image passes and combine them through the material workflow.
7. Do not claim that Blender's standard Texture Paint mode provides a full Photoshop-style layer stack if that capability is not present in the installed version.
8. Name each image and mask clearly.
9. Keep a clean source image and a separate edited/final image when the original must remain recoverable.
10. Save each required image externally and verify that the material references the intended version.
11. If an external painting application is part of the workflow, preserve color space, resolution, UV alignment, and file naming when moving between applications.

#### U.10 Seam correction and texture repair

1. Inspect all UV seams in the 3D Viewport and Image Editor.
2. Use a checker texture or test pattern to identify stretching and discontinuities.
3. Paint matching colors across seam edges where the UV layout requires continuity.
4. Use image padding or dilation when supported by the export workflow.
5. Check the texture at reduced mip levels or distant viewing sizes for seam visibility.
6. Inspect UV island borders for color bleeding.
7. Correct accidental paint outside the intended island.
8. Use clone or controlled painting to repair missing texture regions.
9. Re-check the model under neutral lighting to distinguish texture errors from shading artifacts.
10. Do not hide a UV problem by painting over it if the actual issue is incorrect UV layout.

#### U.11 Texture baking and map generation

When a task requires baking:

1. Identify the source material, target image, and map to be baked.
2. Confirm that the target image is active in the relevant material node.
3. Confirm UVs are valid and do not have unintended overlaps.
4. Set the appropriate bake type and relevant bake options in Render Properties.
5. Configure selected-to-active baking only when the source/target relationship requires it.
6. Set a suitable ray distance or cage workflow when baking from a high-resolution source to a lower-resolution target.
7. Use appropriate margin/padding to reduce seams.
8. Save a backup of the target image before baking.
9. Run a small test bake and inspect the result.
10. Correct projection errors, skewing, or missed surfaces before the final bake.
11. Bake the final map at the approved resolution.
12. Save the baked image externally.
13. Reconnect the correct baked image to the material and verify the result.
14. Do not describe a map as baked until the bake operation has completed and the saved image has been checked.

#### U.12 Texture resolution, color management, and image formats

1. Choose resolution based on the asset's screen size, viewing distance, texel density, and target hardware.
2. Use consistent texel density across surfaces when the asset requires uniform detail.
3. Allocate more texture space to important or frequently visible regions when appropriate.
4. Avoid unnecessarily large images that increase memory and loading time.
5. Select an image format that preserves the required quality and alpha channel.
6. Use lossless formats for master texture images when fidelity matters.
7. Use compressed formats only when appropriate for the destination.
8. Keep color textures and non-color data maps correctly interpreted.
9. Verify the project's color management and display transform when comparing colors to a reference.
10. Do not compensate for an incorrect color-space setup by arbitrarily changing painted colors.
11. Inspect texture appearance in the intended render engine and target application.

#### U.13 Save, pack, and organize texture assets

1. Save every modified image through the Image Editor.
2. Use descriptive file names containing asset name, map type, and resolution where useful.
3. Save images to a predictable project texture folder.
4. Confirm that image paths are not broken.
5. Pack resources into the `.blend` file when a self-contained project is required and supported.
6. If images are packed, verify that the project reopens with the textures available.
7. Keep external source images and final images clearly distinguished.
8. Avoid overwriting customer-provided source textures.
9. Save the `.blend` file after saving image changes.
10. Reopen or reload the project and confirm that all texture maps display correctly.

#### U.14 Prepare textures for game engines and GLB

1. Identify the target engine and its supported material model.
2. Confirm whether the target requires base color, metallic-roughness, normal, occlusion, emissive, or other maps.
3. Use the correct color-space interpretation for each map.
4. Verify UV map selection and texture coordinates.
5. Ensure the material uses supported nodes and shader features for export.
6. Do not assume every Blender shader node or procedural texture exports to GLB.
7. Bake unsupported procedural or layered effects into image textures when required.
8. Check normal-map orientation and tangent-space compatibility.
9. Confirm image dimensions, file formats, alpha behavior, and compression requirements.
10. Export a small test asset before final delivery.
11. Re-import the GLB or open it in the target engine.
12. Inspect texture assignment, UV alignment, colors, roughness, metallic response, normal detail, transparency, and material appearance.
13. Keep the editable `.blend` project and source images alongside the exported asset when requested.
14. Clearly state which effects were baked and which remain editable only in Blender.

#### U.15 Texture Painting troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Paint does not appear | Wrong active image, material slot, or paint slot | Verify the selected object, active material, and active image |
| Paint appears on the wrong material | Incorrect material assignment or face selection | Inspect material slots and assigned faces |
| Paint is stretched | UV distortion or unsuitable unwrap | Inspect checker texture and correct UVs |
| Seams are visible | UV border mismatch or insufficient padding | Paint matching edges and add appropriate image margin |
| Paint appears mirrored | Overlapping or mirrored UV islands | Inspect UV overlaps and confirm whether mirroring is intentional |
| Image turns black or pink | Missing image data, broken path, or unsupported material setup | Relink the image and verify material references |
| Texture looks washed out | Color-space or color-management mismatch | Verify image color space and project display settings |
| Roughness looks colored | Data map is interpreted as color data | Set the correct non-color data interpretation |
| Normal map creates strange shading | Wrong normal format, color-space setting, or node connection | Verify tangent-space format and shader connection |
| Paint bleeds onto hidden faces | Occluded surfaces are receiving strokes | Use face/vertex masking and inspect from multiple views |
| Texture looks blurry in the game | Insufficient resolution, mipmapping, or compression | Review texel density, target resolution, and compression |
| Exported material differs from Blender | Unsupported shader nodes or map configuration | Bake unsupported effects and test the exported asset |
| Image changes are lost after reopening | Image was not saved externally or packed | Save the image and verify project resource paths |
| Baking has projection artifacts | Incorrect cage, ray distance, UVs, or source-target setup | Inspect bake configuration and run a test bake |

#### U.16 Texture Painting delivery checklist

- Correct object, material, and image are selected.
- UV map is valid and appropriate for the task.
- Texture resolution and map types are correct.
- Reference colors and design details are preserved.
- Brush settings and masks produce controlled results.
- All required material maps are created or updated.
- UV seams, stretching, and texture bleeding are checked.
- Baked maps are saved and verified where required.
- Image files are externally saved or correctly packed.
- Material appearance is checked in the intended render engine.
- Exported textures are tested in the destination application.
- Original source textures and editable project data are preserved.

---

### Appendix V - Complete Compositing Workflow in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix is a complete operational guide for an AI agent creating, inspecting, refining, and delivering compositor setups in Blender. It is not a programming lesson. Do not add Python, JavaScript, scripts, code snippets, or programming tutorials. Build and edit compositor node trees through Blender's Compositor workspace and interface. Compositor features, node names, and render-pass availability can differ between Blender versions and render engines; inspect the installed version and use supported equivalents.

Compositing must preserve the user's requested image, animation, colors, and visual direction. Do not add cinematic effects, color grades, lens effects, or stylistic changes unless requested. If the user supplies a reference image, use it as the visual target and compare the final composite against it.

#### V.1 Identify the compositing goal

Determine the requested task:
- Combine multiple rendered layers or scenes.
- Adjust exposure, contrast, saturation, hue, or color balance.
- Denoise a rendered image.
- Add glare, glow, bloom-like effects, or lens effects.
- Blur, sharpen, distort, or transform image regions.
- Composite a 3D render over a background image or video.
- Use masks, mattes, alpha, or Cryptomatte selections.
- Add depth-of-field-like post effects or depth-based atmospheric effects.
- Separate and recombine render passes.
- Create a consistent color grade across an animation.
- Prepare final still images, image sequences, or video output.

Identify the source render, required output, alpha/transparency needs, resolution, frame range, render engine, color-management settings, and destination format before editing.

#### V.2 Prepare the project and render settings

1. Save a separate working copy of the Blender project.
2. Confirm the active scene and camera.
3. Confirm render engine, device, resolution, percentage scale, frame rate, and frame range.
4. Confirm color management and view transform before judging image colors.
5. Decide whether the task is a still image, animation sequence, or multi-layer composite.
6. Inspect existing compositor nodes before changing them.
7. Preserve any existing node groups, masks, render layers, and output connections that are still required.
8. Confirm that the scene renders correctly without compositing before adding effects.
9. Save a baseline render for comparison.
10. Verify that the required render passes can be produced by the selected engine and version.

#### V.3 Enable and organize the Compositor

1. Open the Compositing workspace.
2. Enable compositing for the scene using the available scene/compositor controls.
3. Create or inspect the compositor node tree.
4. Confirm that the Render Layers node references the intended scene and view layer.
5. Confirm that the Composite output is connected to the intended final image.
6. Add a Viewer output when interactive preview is useful and supported.
7. Arrange nodes from left to right in a readable processing order.
8. Add frames and labels to group major stages such as Input, Denoise, Color, Effects, and Output.
9. Use descriptive node labels and names.
10. Avoid unnecessary node duplication and excessively long node chains.
11. Keep a clean direct path from source render to final output so effects can be isolated during troubleshooting.

#### V.4 Understand render layers and passes

1. Identify which scene and view layer provide the source image.
2. Enable only the render passes needed for the task.
3. Use Combined when the complete shaded render is required.
4. Use Diffuse, Glossy, Transmission, Emission, or other supported lighting passes when separate control is needed.
5. Use Normal, Depth/Z, Vector, Mist, Position, or other data passes only when the effect requires them and the render engine supports them.
6. Use object/material index or Cryptomatte passes for isolating specific elements where supported.
7. Confirm that each pass is available and populated in the Render Layers output.
8. Avoid enabling many unused passes because they can increase memory and render cost.
9. Check pass interpretation and data range before connecting it to color operations.
10. Do not assume every pass is available in every render engine or Blender version.

#### V.5 Combine images, scenes, and layers

1. Identify the foreground, background, masks, and auxiliary images.
2. Load external images using the appropriate image input nodes.
3. Confirm image dimensions, frame rate, color space, and alpha interpretation.
4. Use the appropriate Alpha Over or equivalent compositing operation to layer foreground over background.
5. Verify the foreground alpha channel and premultiplication behavior.
6. Use Mix or equivalent nodes for controlled blending between images.
7. Use masks to restrict effects to selected regions.
8. Align image scale, position, and crop before blending.
9. Inspect edge halos, dark fringes, and transparent pixels.
10. Use the correct scene or view-layer source for each layer.
11. Confirm that the final composite contains all intended layers and no unintended duplicates.

#### V.6 Color correction and grading

Use color operations deliberately and make small, measurable adjustments.

1. Establish a baseline image before grading.
2. Correct exposure and white balance before applying a creative look.
3. Use exposure/contrast controls to correct overall brightness and tonal range.
4. Use color balance or lift/gamma/gain-style controls when supported to adjust shadows, midtones, and highlights independently.
5. Use hue/saturation controls for targeted color changes.
6. Use curves for precise tonal and channel adjustments when required.
7. Use brightness/contrast or equivalent nodes only when they provide the intended control.
8. Avoid clipping important highlights or crushing shadow detail.
9. Compare the result against the original render and reference image.
10. Keep skin, product, vehicle, and environment colors consistent with the specification.
11. Do not add a yellow cast or any other unrequested color tint.
12. For animation, inspect representative frames throughout the sequence to ensure grading remains consistent.
13. Keep technical color correction separate from creative grading when the node layout allows it.
14. Confirm that the display transform is not being mistaken for a node-based grade.

#### V.7 Denoising and image cleanup

1. Determine whether denoising is required and which denoising method is supported by the render engine.
2. Prefer appropriate render-level denoising when it is available and produces the required quality.
3. If using a compositor denoise node, provide the required image and auxiliary passes such as normal and albedo where the node expects them.
4. Confirm that the required passes are enabled before rendering.
5. Compare denoised and original images at full resolution.
6. Inspect fine textures, thin geometry, hair, foliage, reflections, and edges for loss of detail.
7. Adjust render samples or denoising settings when the denoiser removes important detail.
8. Avoid stacking multiple denoisers unless there is a specific verified need.
9. Use subtle sharpening only when it restores acceptable clarity without creating halos.
10. Inspect the final image at both full resolution and normal viewing size.

#### V.8 Glare, glow, bloom, and lens effects

1. Add glare or glow only when requested or clearly required by the reference.
2. Identify the bright regions that should contribute to the effect.
3. Use a mask or luminance-based isolation when only selected highlights should glow.
4. Choose the effect type that matches the desired appearance and available Blender version.
5. Control threshold, size, quality, and mix/intensity settings carefully.
6. Keep highlights readable and avoid washing out the image.
7. Compare the effect against the original render.
8. For animation, check that the effect does not flicker as brightness changes between frames.
9. Use lens distortion, chromatic effects, or vignetting only when explicitly required.
10. Do not add decorative lens effects to a clean product or game asset render without authorization.

#### V.9 Masks, mattes, and object isolation

1. Identify the object or region that needs separate treatment.
2. Use Cryptomatte when supported and appropriate for object/material isolation.
3. Render the required Cryptomatte or index passes.
4. Select the intended object or material in the matte controls.
5. Inspect the resulting matte for holes, edge noise, and unwanted inclusions.
6. Use mask nodes or image masks for manually controlled regions.
7. Adjust mask contrast, blur, or expansion only as needed.
8. Use the matte to limit color correction, blur, glow, or other effects.
9. Preserve fine edges such as thin wires, foliage, hair, and transparent surfaces.
10. Verify that the mask remains stable across animation frames.
11. Keep masks named and organized so another AI agent can identify their purpose.

#### V.10 Depth-based effects and atmospheric compositing

1. Confirm that a valid depth/Z or Mist pass is available.
2. Inspect the pass values and determine how near and far regions are represented.
3. Normalize or remap depth values when the effect requires a controlled range.
4. Use depth masks to isolate foreground or background regions.
5. Add fog, haze, or atmospheric blending only when required by the visual target.
6. Keep depth transitions smooth enough to avoid visible bands.
7. Check that the depth effect follows the scene's actual geometry and camera.
8. Inspect transparency and objects with complex depth behavior.
9. Avoid treating raw depth data as ordinary color without appropriate remapping.
10. Verify the result at the final camera framing.

#### V.11 Blur, sharpen, transform, and distortion

1. Determine whether the operation should affect the whole image or a masked region.
2. Choose a blur type and radius appropriate to the output resolution.
3. Use directional or vector-based blur only when the required motion data is valid and supported.
4. Use defocus or depth-aware blur only when the required depth information and settings are correct.
5. Use transform nodes to align or reposition images before combining them.
6. Maintain aspect ratio unless the user requests a crop or stretch.
7. Use lens distortion or other distortion nodes only for a defined visual purpose.
8. Inspect edges for empty borders introduced by transforms.
9. Avoid excessive sharpening, which can create halos and amplify noise.
10. Preview all operations at full resolution before final output.

#### V.12 Alpha, transparency, and premultiplication

1. Determine whether the final image requires transparency.
2. Confirm that the render output contains a valid alpha channel.
3. Inspect whether source images use straight or premultiplied alpha.
4. Use the appropriate alpha conversion or compositing behavior when combining images.
5. Check edges against both light and dark backgrounds.
6. Look for black fringes, white halos, or semi-transparent contamination.
7. Ensure the final output format supports alpha when transparency is required.
8. Do not discard alpha accidentally in a color operation or output conversion.
9. Test the exported image in the destination application.

#### V.13 Animation compositing and temporal consistency

1. Confirm the final frame range and frame rate.
2. Verify that every image sequence and movie input has the correct timing.
3. Check that animated masks, transforms, and effect parameters are evaluated over the full range.
4. Render a representative set of frames before the full sequence.
5. Inspect the beginning, middle, and end of the animation.
6. Look for flickering, sudden exposure shifts, changing matte edges, and inconsistent glow.
7. Keep color correction and effect strength consistent unless intentional animation is requested.
8. Confirm that motion blur and vector passes correspond to the same frame and render settings.
9. Render the final sequence only after the compositor has been validated.
10. Check for missing frames and sequence naming problems.
11. Preserve the compositor node tree in the editable `.blend` file.

#### V.14 Render output and delivery

1. Confirm that the Composite output is connected to the intended final image.
2. Choose the output resolution, file format, color depth, and alpha settings.
3. Use image sequences for reliable high-quality animation delivery when appropriate.
4. Choose a video container and codec only when the user requests a video deliverable.
5. Set output paths and file naming clearly.
6. Save a still preview before rendering a long sequence.
7. Render a test frame and inspect the actual saved file, not only the Viewer preview.
8. Confirm that the saved file has the expected dimensions, color, and alpha.
9. For animation, verify that the sequence contains the complete requested frame range.
10. Preserve the `.blend` file, external assets, and any required image sequences.
11. Reopen the project and verify that external image paths and compositor nodes remain valid.
12. Do not claim that a final render or sequence was delivered unless it was actually rendered and checked.

#### V.15 Compositor performance and organization

1. Keep the node tree as simple as the required result allows.
2. Avoid unnecessary high-resolution intermediate images.
3. Use render passes only when needed.
4. Reduce expensive blur, denoise, and distortion operations during previews.
5. Use lower preview resolution while arranging the node tree.
6. Group repeated operations into clearly named node groups when this improves reuse.
7. Label important processing stages.
8. Remove disconnected or redundant nodes after confirming they are unused.
9. Keep the original render path available for comparison.
10. Save before reorganizing a complex compositor.
11. Monitor memory use when combining large images or many render layers.
12. Render at final quality only after the compositor is stable.

#### V.16 Compositing troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Composite is black | Render Layers source, scene, or Composite connection is incorrect | Verify the active scene/view layer and output connection |
| Viewer works but final render does not | Composite output is disconnected or compositing is disabled | Enable compositing and connect the final image to Composite |
| Background does not show through | Alpha channel or Alpha Over order is incorrect | Check foreground alpha and layer order |
| Black or white halos appear | Premultiplication or alpha interpretation mismatch | Verify alpha mode and edge behavior |
| Color changes unexpectedly | Color-space or view-transform mismatch | Check image color space and project color management |
| Denoising removes detail | Insufficient samples or unsuitable denoise inputs | Inspect auxiliary passes and compare with a higher-sample render |
| Glow is too strong | Threshold, size, or mix amount is too high | Reduce effect strength and isolate highlights |
| Object mask is incomplete | Missing Cryptomatte/index pass or incorrect selection | Enable the required pass and inspect matte selection |
| Depth effect has bands | Depth range is poorly remapped | Adjust depth range and smooth the mask transition |
| Blur affects the wrong region | Mask polarity or connection is incorrect | Inspect the mask and its influence on the effect |
| Animation flickers | Frame-dependent masks, passes, or effect settings are unstable | Inspect consecutive frames and stabilize the relevant inputs |
| External image is missing | File path is broken or image was not packed | Relink or pack the image and reopen the project |
| Exported image has no transparency | Output format or alpha setting is incorrect | Choose an alpha-capable format and enable the alpha channel |
| Render output differs from Viewer | Different output path, scene, frame, or settings are being used | Render a test frame and inspect the saved output |

#### V.17 Compositing delivery checklist

- Correct scene, camera, view layer, and render engine are selected.
- Required render passes are enabled and available.
- Node tree is organized and final Composite output is connected.
- Image layers, masks, and alpha behavior are correct.
- Color correction matches the requested reference.
- Denoising and effects preserve important detail.
- Depth, matte, and blur operations are checked for artifacts.
- Animation has been inspected across representative frames.
- Output format, resolution, color depth, and alpha are correct.
- Saved output files have been opened and verified.
- External images and project dependencies are preserved.
- Editable compositor node tree remains in the `.blend` project.


---

### Appendix W - Professional Hair and Fur Grooming, Simulation, and Rendering in Blender (AI-Agent, UI-Only)

> Related (Hair and fur): start here; for more depth see AG, AL, Z.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

**Contents:** W.1 Identify the required hair or fur result | W.2 Choose the correct Blender hair system | W.3 Prepare the scalp, skin, or fur-emitter surface | W.4 Create and attach a Hair Curves object | W.5 Plan a groom before adding density | W.6 Groom with Curves Sculpt Mode | W.7 Human hairstyle grooming workflow | W.8 Animal fur and coat grooming workflow | W.9 Generate, interpolate, and vary curves with Geometry Nodes | W.10 Density, children, clumping, and natural variation | W.11 Strand radius, taper, and geometry quality | W.12 Hair and fur materials | W.13 Hair simulation, motion, and deformation | W.14 Hair and fur lighting requirements | W.15 Optimization and viewport performance | W.16 Hair and fur quality assurance | W.17 Hair and fur troubleshooting | W.18 Hair and fur delivery requirements

This appendix teaches an AI agent to plan, create, groom, refine, animate, shade, render, and deliver professional hair and fur in Blender. It is an instruction-only workflow. By default, do not write programming tutorials for these tasks; the execution-method rule in SKILL.md decides whether verified `bpy` may be used. Perform the work through Blender's interface, including the Curves Sculpt Mode, Geometry Nodes, particle settings when required for compatibility, material controls, and render settings. Prefer the modern Hair Curves workflow for new projects, but inspect the installed Blender version and the existing file before choosing a system.

#### W.1 Identify the required hair or fur result

Before creating curves, determine the subject, purpose, style, camera distance, animation requirements, and target renderer.

Common categories:

- **Human scalp hair:** a deliberate hairstyle with a readable hairline, parting, major locks, layered flow, and controlled flyaways.
- **Eyebrows, eyelashes, beard, and body hair:** shorter, direction-sensitive strands attached to small and often curved surface regions.
- **Animal fur:** a coat with region-specific length, direction, density, clumping, color variation, and silhouette breakup.
- **Short velvet or plush fur:** a dense surface covering with short fibers and relatively little visible strand separation.
- **Long groomed fur:** visible individual strands, locks, tufts, and layered silhouette shapes.
- **Grass and fiber-like surfaces:** repeated strands distributed over a ground or object surface; Geometry Nodes may be more appropriate than a character hair groom.
- **Stylized hair:** larger graphic locks and controlled silhouettes, often with fewer and thicker curves than realistic hair.

Ask or infer whether the result is a static render, an animated character, a close-up hero asset, a background asset, or a real-time asset. These choices determine strand density, curve resolution, radius, simulation needs, material complexity, and delivery format.

Do not begin with maximum density. Establish the silhouette, hairline, length, direction, and major clumps first. Add fine strands only after the large forms read correctly from the final camera distance.

#### W.2 Choose the correct Blender hair system

Use the following decision rules:

| Workflow | Best use | Important considerations |
|---|---|---|
| Modern Hair Curves | New groomed hairstyles, eyebrows, beards, and fur | Preferred modern workflow; supports Curves Sculpt Mode and Geometry Nodes-based generation and deformation |
| Quick Fur | Fast initial fur on a mesh | Convenient starting point based on Geometry Nodes and bundled hair node groups; always inspect and refine its defaults |
| Geometry Nodes hair workflow | Procedural distribution, interpolation, variation, trimming, and reusable fur systems | Best when parameters and repeatability matter; keep the node group understandable |
| Legacy particle hair | Existing scenes, older projects, or compatibility workflows | Use only when the project depends on it or the required controls are still available; do not assume it is the best option for a new groom |
| Mesh-based hair cards or ribbons | Real-time assets and deliberate stylized shapes | Requires careful orientation, texture, alpha, and engine-specific validation |

Do not mix legacy particle hair and modern Hair Curves without a clear reason. They are separate systems with different editing, shading, simulation, and export behavior. Never promise that a native Blender hair setup will export as a fully editable or physically simulated hair system in GLB.

For a new Blender project, inspect the available Curves tools and bundled assets first. If a node, brush, or property is absent in the installed version, use the closest supported workflow and explain the limitation rather than inventing a control.

#### W.3 Prepare the scalp, skin, or fur-emitter surface

1. Use a clean surface mesh that follows the head or body without open gaps, overlapping faces, or severe shading defects.
2. Separate scalp, eyebrow, beard, eyelash, and body-fur regions when independent grooming or density control is needed.
3. Keep the surface topology stable after hair attachment. Topology changes can invalidate attachment information.
4. Check surface normals and smooth shading. Hair roots should emerge from the intended side of the surface.
5. Create or inspect a suitable UV map on the surface. Modern attachment and generation workflows may rely on surface UV coordinates.
6. Use a dedicated scalp cap when the hairstyle needs its own density, hairline, or material boundary. Avoid placing roots on unwanted facial or interior surfaces.
7. Define clear growth regions. Use selection, masks, vertex groups, surface attributes, or separated emitter objects according to the chosen workflow.
8. Create transition zones at the hairline, ears, neck, cheeks, and boundaries between fur lengths. Avoid abrupt density borders unless the design requires them.
9. Keep the original skin or body surface available as the attachment reference. Do not apply destructive changes to it after grooming has begun without checking attachments.
10. Save a version before attaching curves or generating a large groom.

For animal coats, define regions such as head, muzzle, ears, neck, chest, back, belly, legs, tail, and paws. Different regions usually need different strand lengths and flow directions. A single uniform coat across the whole animal commonly looks artificial.

#### W.4 Create and attach a Hair Curves object

1. Select the intended scalp or fur surface and use Blender's supported Curves creation workflow.
2. Confirm that the new Curves object has the correct surface object assigned.
3. Inspect the surface attachment settings and the selected surface UV map.
4. Confirm that the curves and surface transforms are compatible. Avoid unexplained offsets or unapplied transform differences.
5. Check attachment with a few test curves before distributing a dense groom.
6. Confirm that root points sit on the surface and that the curve direction follows the expected growth direction.
7. Keep the surface object accessible and clearly named. A separate scalp collection is useful for complex characters.
8. If the surface UV layout changes or its topology is edited, re-evaluate the attachments. Use the supported snap-to-surface operation appropriate to whether topology was preserved or changed.
9. Do not assume a surface modifier is evaluated by every Curves Sculpt brush. Check the current tool behavior and use a stable base surface when required.

The surface relationship is fundamental. A groom that is not correctly attached may float, slide, detach during deformation, or produce roots inside the mesh.

#### W.5 Plan a groom before adding density

A professional groom is built in layers:

1. **Growth map:** decide where hair exists and where it must be sparse or absent.
2. **Flow map:** define the dominant direction for each region. Follow anatomy, gravity, hairstyle references, and the intended silhouette.
3. **Primary guides:** create a small number of long, clearly shaped guide curves that establish the hairstyle or coat direction.
4. **Secondary guides:** define partings, major locks, tufts, curls, sideburns, ear tufts, cheek fur, and other recognizable shapes.
5. **Density:** add or interpolate supporting strands only after guide flow is convincing.
6. **Variation:** introduce controlled differences in length, radius, curvature, and position.
7. **Flyaways and fine detail:** add a restrained amount of irregularity near the end.

Use reference images from multiple angles. For a character hairstyle, inspect front, side, back, and three-quarter views. For an animal, examine the direction and length of fur around joints, face, ears, tail, and underside. The groom must remain coherent from all important camera angles.

#### W.6 Groom with Curves Sculpt Mode

Use Curves Sculpt Mode for hands-on strand placement and shape refinement. Keep brush strength moderate and make deliberate passes. Change the view frequently; a groom can look convincing from one side and fail from the front or back.

| Tool or brush family | Purpose | Professional guidance |
|---|---|---|
| Add Curves | Distribute new strands on the surface | Set an appropriate count and curve length. Interpolate nearby groomed curves when the new strands should inherit their flow and shape. |
| Delete Curves | Remove unwanted curves | Remove stray roots, intersecting strands, and hair outside the growth region. |
| Density | Add or remove curves based on root spacing | Use it to even out local density rather than painting uniform density everywhere. |
| Comb | Move strands into the hairstyle or coat flow | Work from root toward tip and preserve a believable growth direction. |
| Snake Hook or equivalent curve-shaping tool | Pull and reshape a group of curves | Use broad strokes for large locks and avoid pulling roots away from the surface. |
| Puff Curves | Make curves stand away from the surface | Use for volume, undercoat, and lifted tufts; check for excessive balloon-like spacing. |
| Grow / Shrink Curves | Change curve length | Keep lengths region-specific and avoid making every strand identical. |
| Smooth | Reduce uneven or noisy curve shapes | Smooth isolated artifacts without erasing deliberate curl, wave, or clump structure. |
| Selection and masking tools | Isolate regions | Protect finished sections while refining another area. |

Brush names and available controls may differ by Blender version. Inspect the active toolbar and brush settings rather than assuming every brush is present. Use the brush falloff, radius, strength, and interpolation settings deliberately. Save often, especially before broad grooming changes.

#### W.7 Human hairstyle grooming workflow

1. Establish the scalp boundary and a believable hairline. Avoid a perfectly uniform hairline unless the reference is stylized.
2. Decide the parting, crown direction, and principal flow before adding many curves.
3. Shape the large silhouette first: top volume, side volume, back volume, fringe, ponytail, bun, or other major forms.
4. Build primary locks with longer guide curves. Keep the flow consistent with the hairstyle reference.
5. Form secondary locks that overlap the primary masses. Make the clump sizes varied rather than evenly spaced.
6. Keep the front hairline, temples, sideburns, and area around the ears carefully controlled.
7. Use shorter and thinner curves near the hairline when appropriate, but avoid an unnaturally thin fringe of isolated hairs.
8. Add a smaller number of flyaways to break the silhouette. They should support the design, not obscure it.
9. Inspect the hairstyle against both light and dark backgrounds to reveal gaps and intersections.
10. Check the hairstyle with the character's intended head poses. Hair should not penetrate the face, shoulders, or clothing during important motion.

For stylized hair, prioritize readable lock shapes, intentional overlap, and clear graphic separation. Do not add realistic micro-strands if they weaken the intended art direction.

#### W.8 Animal fur and coat grooming workflow

1. Define coat regions and assign a distinct length and flow target to each region.
2. Establish the main coat direction from the anatomy and reference. Fur often changes direction at joints, around the muzzle, on the ears, and along the underside.
3. Build a short, dense base coat before adding longer guard hairs.
4. Use longer strands selectively to break the silhouette around cheeks, neck, shoulders, tail, and other characteristic areas.
5. Keep the face readable. Use shorter and more controlled fur around eyes, nostrils, lips, paw pads, and other areas that must remain visible.
6. Vary density by region. Avoid identical spacing across the belly, back, and face.
7. Create layered clumps with subtle differences in length and direction. Do not form repeated spikes or evenly spaced tufts.
8. Use a separate groom for whiskers, eyelashes, and other specialized strands when that gives better control.
9. Inspect fur at the final render distance. Fine fibers that are invisible in the final image only add memory and render cost.
10. Check the coat from front, side, back, and three-quarter views before adding micro-detail.

For short plush fur, favor a dense and compact surface appearance. For long fur, preserve separation between major clumps and avoid excessive self-intersection. For realistic close-ups, combine a coherent groom with strand-level variation and appropriate lighting rather than relying on density alone.

#### W.9 Generate, interpolate, and vary curves with Geometry Nodes

Use Geometry Nodes when curve generation must be repeatable, controllable, or applied across large surfaces.

- **Generate Hair Curves:** use when new curves should be sampled across a surface according to the configured surface and UV information.
- **Interpolate Hair Curves:** use when a small number of groomed guide curves should define the direction and shape of many additional strands.
- **Duplicate Hair Curves:** consider it when a simpler duplication workflow is sufficient and a lighter alternative is preferable.
- **Attach Hair Curves to Surface:** use to establish or repair surface attachment when the required surface and UV inputs are available.
- **Deform Curves on Surface:** use when curves need to follow an animated or deformed surface while maintaining their attachment behavior.
- **Trim Hair Curves:** use to adjust strand length and create controlled length variation.
- **Smooth Hair Curves:** use to refine noisy or uneven curves while preserving the intended style.
- **Noise and Frizz hair node groups:** use subtle variation to break perfect uniformity. Keep the effect scale appropriate to the strand length and camera distance.

Recommended procedural order:

1. Obtain the scalp or emitter surface.
2. Establish surface attachment and the intended UV map.
3. Generate or receive guide curves.
4. Interpolate supporting strands when appropriate.
5. Apply length variation and region masks.
6. Introduce restrained noise, frizz, or clumping.
7. Smooth only where needed.
8. Set strand radius and material attributes.
9. Connect the final curves to the appropriate output and inspect the evaluated result.

Keep the guide groom separate from the final high-density result whenever the chosen workflow allows it. This makes later grooming revisions easier and reduces the need to edit thousands of curves individually.

#### W.10 Density, children, clumping, and natural variation

Density is not a substitute for good strand flow. A dense but poorly groomed coat looks like a uniform shell. Use these principles:

- Distribute roots according to the surface region and the intended coat thickness.
- Keep viewport density lower than render density when the workflow supports separate controls.
- Interpolate from well-shaped guide curves rather than multiplying poorly shaped curves.
- Use clumping to form groups of related strands, with variation in clump size and strength.
- Use frizz sparingly and at a scale that suits the material. Tiny random noise across every strand often creates a fuzzy, dirty appearance.
- Vary length and radius in a controlled range. Avoid extreme outliers unless the style calls for them.
- Avoid identical curve point counts and identical curvature across the entire groom.
- Keep the root region dense enough to hide the scalp, but do not bury the surface under unnecessary geometry.
- Use separate density controls for brows, beard, muzzle, ear, and body regions.
- Inspect density at the final output resolution. Do not optimize for a close viewport crop if the deliverable is a distant character.

If the groom looks like a solid mass, first inspect its lighting, radius, clumping, and root distribution. Increasing density may make the problem worse.

#### W.11 Strand radius, taper, and geometry quality

1. Use physically plausible strand thickness relative to the subject's scale and camera distance.
2. Taper hair toward the tip when the style requires fine ends. A blunt uniform radius often makes strands resemble wires.
3. Keep root thickness sufficient for a natural attachment while avoiding visible dark plugs at the surface.
4. Use fewer control points for broad smooth curves and more only where the shape needs bends or tight curls.
5. Avoid unnecessary control points that create wavy or unstable interpolation.
6. Check whether curve resolution is appropriate for the final renderer.
7. Watch for self-intersections, roots crossing the skin, strands passing through clothing, and isolated curves detached from the scalp.
8. Keep normals and curve orientation consistent where the shader or elliptical cross-section depends on them.
9. Verify that the radius attribute is interpreted correctly by the selected render engine and geometry workflow.
10. If the result is too heavy, lower supporting-strand density or curve resolution before damaging the primary guide groom.

#### W.12 Hair and fur materials

Choose the material according to the strand type and render engine.

**Principled Hair BSDF**

- Use the Principled Hair BSDF when working in Cycles and when the shader is supported by the active Blender version.
- Choose the melanin-based controls for physically motivated natural hair coloration, or direct color when a specific art-directed color is required.
- Adjust melanin and melanin redness to establish the broad pigment family; use tint for deliberate dye or stylized color.
- Introduce restrained Random Color and Random Roughness so strands do not look identical.
- Tune longitudinal and radial roughness to control the highlight along and across the strand.
- Avoid extremely low roughness that produces sharp, metallic-looking glints or firefly-like highlights.
- Use the supported hair model and its controls consistently. Do not copy parameter names from an older shader version without checking the current node.

**Principled BSDF or other supported curve material**

- Use a supported surface shader when the render engine or export workflow does not support the hair-specific shader.
- Check whether the curve representation uses an appropriate radius and surface response.
- Use roughness and subtle color variation to keep the result from looking like plastic.
- Do not use a generic transparent shader as a replacement for real strand geometry unless the intended result is a hair-card workflow.

For fur, use a small range of related colors rather than one flat color. Color changes should follow coat regions and strand variation, not appear as random colored noise. Keep the skin or scalp material visible only where the groom naturally parts or thins.

#### W.13 Hair simulation, motion, and deformation

First identify whether the task needs physical strand dynamics or only hair that follows an animated character.

**Groom following a rigged character**

1. Attach the hair surface to the character's deforming head or body mesh using the supported surface workflow.
2. Confirm that the scalp or emitter deforms correctly with the rig.
3. Test head rotations, neck movement, and important body poses before final grooming.
4. Use supported curve-on-surface deformation so roots remain attached as the surface moves.
5. Inspect the root area, hairline, ears, shoulders, and clothing during motion.
6. Add secondary motion only after the base attachment and character deformation are stable.

**Secondary motion and physical response**

- Do not assume that modern Hair Curves automatically behave as a full physical hair solver. Verify the exact capabilities of the installed Blender version and selected system.
- If the required system exposes hair dynamics, such as a compatible legacy particle-hair workflow, configure its dynamic behavior only after the base groom is stable.
- Use collision objects for the head, neck, shoulders, and nearby clothing where supported. Simplified collision meshes may be more reliable than dense production geometry.
- Start with a short playback range and low-cost settings. Check for jitter, excessive stretch, roots detaching, and hair passing through the body.
- Use suitable damping and stiffness behavior for the intended material. Long soft hair should not react like rigid wires; short dense fur should not swing like long locks.
- If modern curves are driven through animation or procedural deformation rather than a dedicated physical solver, state that distinction accurately.
- Bake or cache only through the supported system's interface when repeatable playback is required. Recheck the cache after changing the rig, groom, collider, or frame range.
- Preserve the editable groom and all required cache data.

For a static portrait, physical dynamics may be unnecessary. For animation, always inspect motion at normal speed and across the entire frame range, not only at a few still poses.

#### W.14 Hair and fur lighting requirements

Hair and fur need broad, controlled lighting to reveal strand direction without turning the groom into a noisy mass.

1. Use a broad key light to establish the overall hair shape.
2. Add a restrained rim or back light to separate dark hair from the background.
3. Use a fill light to preserve shadow detail at the roots and between clumps.
4. Avoid placing a tiny, extremely bright light directly into the strand direction; it can create distracting glitter and unstable highlights.
5. Check dark hair against both dark and bright backgrounds.
6. Check pale fur for clipped highlights and loss of strand separation.
7. Use enough render quality to evaluate fine strands, but begin with lower-cost previews.
8. Inspect denoising carefully; fine hair and thin fur can be mistaken for noise and removed.
9. Use the final camera distance and output resolution when deciding whether additional strands are useful.
10. Use the lighting methods in Appendix X for a complete lighting setup.

#### W.15 Optimization and viewport performance

- Keep primary guide curves separate from interpolated supporting curves when possible.
- Reduce viewport density or display percentage during grooming.
- Increase render density only after confirming the silhouette and material.
- Limit unnecessary curve points and avoid excessive interpolation.
- Use separate collections or visibility controls for scalp, guides, final hair, whiskers, and collision proxies.
- Use simplified collision objects for dynamics when supported.
- Disable or reduce expensive modifiers during grooming previews if they are not needed to judge the result.
- Keep a low-cost preview scene or view layer for iteration.
- Monitor memory usage when interpolating large numbers of curves.
- Do not apply or convert the groom destructively until an editable backup exists.
- For real-time delivery, evaluate hair cards, meshes, or a target-engine groom rather than exporting a heavy offline strand system blindly.

#### W.16 Hair and fur quality assurance

Review the groom from multiple views and at multiple scales.

- Hairline or fur boundary is intentional and believable.
- Surface attachment is correct and roots do not float or penetrate the skin.
- Strand flow follows the hairstyle or animal anatomy.
- Major clumps form a readable silhouette.
- Density varies naturally by region.
- Length and radius variation are controlled rather than random noise.
- Fine details do not hide the main shape.
- There are no obvious bald patches, repeated patterns, detached strands, or large gaps.
- The groom does not intersect the face, ears, neck, shoulders, or clothing in required poses.
- Hair and fur materials look correct in the intended render engine.
- Highlights remain controlled and denoising preserves strand detail.
- Animation and caches are stable where dynamics are used.
- Render and viewport density settings are appropriate.
- The `.blend` file reopens with the groom, surface relationship, materials, and required cache data intact.

#### W.17 Hair and fur troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Curves float above the scalp | Surface attachment or transforms are incorrect | Recheck the surface object, UV map, and curve attachment |
| Roots sink into the mesh | Wrong root position, surface normal, or emitter region | Inspect the scalp surface and snap roots to the intended surface |
| Curves detach after topology edits | Stored attachment data no longer matches the surface | Reattach using the correct nearest-surface workflow and inspect every region |
| Hair grows in the wrong direction | Surface normals or guide direction are inconsistent | Check normals and groom direction before increasing density |
| Groom looks like a helmet | Too few large forms, uniform density, or no silhouette breakup | Improve guides, parting, length variation, and local density before adding detail |
| Fur looks like spikes | Curves are too straight, too widely spaced, or excessively puffed | Comb the coat, soften clumps, and use more natural flow |
| Hair looks like wires | Radius is too large or material highlights are too sharp | Reduce radius and soften the strand response |
| Hair looks like plastic | Generic surface shading or excessive specular highlights | Use a suitable hair shader and controlled lighting |
| Bald patches appear | Root distribution or interpolation is uneven | Inspect surface masks and guide placement; repair only affected regions |
| Clumps look repetitive | Interpolation inherits identical guide shapes | Add guide variation and avoid evenly spaced repeated patterns |
| Fine strands disappear in the render | Insufficient output resolution, too-small radius, or denoising loss | Inspect at final resolution and adjust render quality or denoising |
| Hair flickers during animation | Unstable simulation, insufficient cache, or changing curve evaluation | Review consecutive frames and rebake supported caches after changes |
| Hair passes through the body | Missing or unsuitable collision behavior | Improve collision coverage or use a more controlled deformation method |
| Render becomes too slow | Excessive density, curve points, or complex shader | Reduce supporting strands and simplify the groom while preserving guide curves |
| Hair does not export as expected | Unsupported curve, particle, shader, or animation features | Test the destination format and use a target-compatible representation |

#### W.18 Hair and fur delivery requirements

- Preserve the original surface and editable groom.
- Keep guide curves, final curves, collision objects, and materials clearly organized.
- Include all required caches or baked data when the effect depends on them.
- State whether the result uses modern Hair Curves, Quick Fur, Geometry Nodes, legacy particle hair, hair cards, or another representation.
- State whether motion is physically simulated, procedurally deformed, or simply attached to a rig.
- Render and inspect representative stills and animation frames.
- Verify the result in the destination renderer or application.
- Never claim that hair dynamics are simulated, cached, or exported unless those operations have been completed and checked.

---

### Appendix X - Advanced Lighting, Look Development, and Render Illumination in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

**Contents:** X.1 Define the lighting objective before adding lights | X.2 Understand Blender light types | X.3 Prepare the scene for reliable lighting | X.4 Build a controlled three-point lighting setup | X.5 Professional product and hard-surface studio lighting | X.6 Character portrait and face lighting | X.7 World illumination and HDRI workflows | X.8 Natural daylight, sky, and outdoor scenes | X.9 Interior lighting and indirect illumination | X.10 Light color, temperature, and exposure | X.11 Volumetric lighting, fog, and atmospheric depth | X.12 Cycles lighting quality and light transport | X.13 EEVEE lighting considerations | X.14 Light linking, shadow linking, and light groups | X.15 Color management and exposure | X.16 Render layers, passes, and compositing handoff | X.17 Lighting review workflow | X.18 Common lighting problems | X.19 Advanced lighting delivery checklist

This appendix teaches an AI agent to design, balance, troubleshoot, and validate professional lighting in Blender. It covers Cycles and EEVEE workflows, world illumination, HDRI lighting, studio setups, cinematic lighting, interior and exterior lighting, volumetrics, light linking, render quality, and color management. Use Blender's interface and inspect the active version. By default, do not write programming tutorials for these tasks; the execution-method rule in SKILL.md decides whether verified `bpy` may be used.

#### X.1 Define the lighting objective before adding lights

Lighting should reveal the subject and support the intended mood. Before editing the scene, identify:

- The subject's important shapes, materials, and surface details.
- The final camera and framing. Lighting must be judged from the intended view.
- The visual target: product photography, character portrait, architecture, automotive studio, cinematic scene, interior, exterior, or stylized illustration.
- The intended mood: neutral, warm, cool, dramatic, soft, high-key, low-key, foggy, or naturalistic.
- Whether the result is a still image, animation, turntable, or real-time scene.
- The active render engine and whether the destination requires a particular color-management pipeline.
- Whether the user expects an existing scene to be preserved or allows full relighting.

Do not add lights randomly. Every light should have a purpose such as key illumination, fill, rim separation, background control, practical illumination, environmental contribution, or a deliberately shaped reflection.

#### X.2 Understand Blender light types

| Light type | Behavior | Typical use | Main controls to inspect |
|---|---|---|---|
| Area | Emits light from a surface with a controllable shape | Studio softboxes, product lighting, broad highlights, soft shadows | Power, shape, size, spread, color, exposure |
| Point | Emits in all directions from a point | Small practical sources, bulbs, local accents | Power, radius, color, exposure, shadow settings |
| Spot | Emits a cone of light | Focused pools of light, stage lighting, theatrical accents | Power, cone size, blend, radius, color |
| Sun | Provides directional light with effectively distant source behavior | Daylight, outdoor scenes, consistent directional shadows | Strength, angular size, color, rotation |
| World | Provides environment illumination from all directions | Ambient illumination, sky, HDRI reflections, base fill | Surface shader, color, strength, environment texture, rotation |
| Emission surface | Emits from an object's material | Screens, signs, strips, luminous props, practical fixtures | Emission color and strength; sampling and visibility considerations |

Area light size affects shadow softness and highlight shape. A larger area source generally produces softer shadows and broader reflections; a smaller source produces harder shadows and sharper highlights. Use the source shape and placement to control the reflection, not only its power.

#### X.3 Prepare the scene for reliable lighting

1. Confirm real-world or intentionally scaled scene dimensions. Light behavior is easier to reason about when the scene scale is consistent.
2. Confirm the active camera and final output aspect ratio.
3. Separate subject, background, floor, environment, and practical-light collections where that improves control.
4. Check object normals, material assignments, and roughness before diagnosing a lighting problem.
5. Remove or disable duplicate lights that may be contributing unintentionally.
6. Set a neutral initial world illumination before balancing local lights.
7. Choose the render engine before final tuning. Cycles and EEVEE may differ in shadowing, indirect lighting, volumetrics, and node support.
8. Use a low-cost preview mode while positioning lights, then validate with final-quality settings.
9. Save a lighting baseline before making a dramatic look change.
10. Keep the camera and subject unchanged while comparing lighting iterations, unless camera changes are part of the task.

#### X.4 Build a controlled three-point lighting setup

Three-point lighting is a starting framework, not a mandatory formula.

**Key light**

- Establish the main direction, contrast, and readable form.
- Place it so that it reveals the important geometry and material response.
- Use an Area light for controllable soft illumination or another type when the desired source requires it.
- Adjust its size and position before increasing power excessively.

**Fill light**

- Controls the darkness of shadows created by the key.
- Keep it weaker or broader when a natural contrast ratio is required.
- Use a large Area light, world contribution, or bounce surface according to the scene.
- Avoid filling every shadow equally; retaining shape is important.

**Rim or back light**

- Separates the subject from the background and reveals the outer silhouette.
- Place it behind or to the side of the subject, outside the intended camera frame when appropriate.
- Watch for unwanted lens flare, clipping, or bright outlines that do not match the reference.
- Use a controlled size so the edge highlight is not wider than the form requires.

Set the key first, then the fill, then the rim. Evaluate one light at a time and inspect both the render and material reflections. A three-point setup should be adapted to the object's geometry and materials, not applied mechanically.

#### X.5 Professional product and hard-surface studio lighting

For polished products, vehicles, machinery, furniture, and hard-surface assets, reflections are often as important as direct illumination.

1. Use large Area lights as reflection cards to create clean, readable highlight shapes.
2. Position long rectangular sources to describe long body panels, bevels, and curved surfaces.
3. Use strip lights to reveal edges and curvature without washing out the whole object.
4. Use broad soft sources for smooth materials and narrower sources where a crisp highlight is required.
5. Introduce negative fill with dark cards or flags when reflections need stronger contrast. A dark surface near a glossy object can shape a dark reflection without changing the material.
6. Separate background illumination from subject illumination when the subject must remain controlled.
7. Inspect metallic, glossy, and transparent materials from the final camera angle. A physically plausible material can still look poor if the environment contains nothing useful to reflect.
8. Make sure light reflections follow the object's curvature and do not produce accidental bright bands or distracting hotspots.
9. Use light linking when only selected objects should receive a particular light, if the active render engine and version support it.
10. Check the object against both the intended background and a neutral diagnostic background.

For vehicles, create highlights that describe the hood, roof, fenders, doors, bumpers, glass, and wheel arches. Avoid a single frontal light that flattens the body and hides panel curvature.

#### X.6 Character portrait and face lighting

1. Begin with a soft key that reveals the facial planes and the eye area.
2. Choose the key direction according to the reference and the intended mood.
3. Add fill only as needed to retain detail in the shadow side.
4. Use a subtle rim or hair light to separate the head from the background.
5. Keep catchlights purposeful and consistent with the visible light sources.
6. Avoid placing a bright source so that it creates distracting reflections on the eyes, skin, glasses, or jewelry.
7. Inspect skin roughness, subsurface response, and hair highlights together. Do not compensate for an incorrect skin shader by continually changing the lights.
8. Use a neutral reference render to check whether the face is readable before applying a stylized grade.
9. Review the face at its final on-screen size. Small details that cannot be seen in the deliverable do not need additional complexity.
10. For animated characters, inspect light and shadow continuity over the full head and body movement.

#### X.7 World illumination and HDRI workflows

The World provides environment illumination and can display a background, a sky, or an HDRI image.

1. Open the World properties or Shader Editor and switch to the World context.
2. Use an Environment Texture for an HDRI environment rather than treating an HDRI as an ordinary flat image texture.
3. Confirm that the image is a suitable environment map and that its projection and mapping are correct.
4. Rotate the environment to place useful highlights and reflections where the subject needs them.
5. Adjust world strength to establish the base illumination. Do not use world strength as the only control for a scene that needs directional shaping.
6. Use separate local lights to add controlled key, fill, and rim illumination.
7. Decide whether the HDRI should be visible in the camera background. Keep environment illumination separate from background presentation when required.
8. Use a background plate or a separate background shader only when the composition requires it, and verify that the lighting remains coherent.
9. Check reflections on metallic and glossy objects after rotating the HDRI.
10. Pack or preserve external HDRI files so the project reopens correctly.

An HDRI may produce convincing reflections but still give weak subject definition. Combine environment lighting with carefully placed lights when the subject needs clearer shape and contrast.

#### X.8 Natural daylight, sky, and outdoor scenes

1. Establish the sun direction and the intended time-of-day mood.
2. Use the Sun light for consistent directional sunlight and the World for sky contribution.
3. Adjust the Sun angle to control shadow softness.
4. Use atmospheric haze or volume only when the environment and scale justify it.
5. Keep the light direction consistent with the sky, shadows, and visible environment.
6. Use bounce light or fill to preserve important shadow detail without removing the natural contrast.
7. Inspect contact shadows under objects and at ground intersections.
8. Check the exposure and highlights in bright sky regions; do not let the sky and sunlit surfaces clip unintentionally.
9. For architectural scenes, verify window direction, interior spill, and shadow orientation.
10. For animation, make sure the sun, sky, and environment changes remain coherent across frames.

#### X.9 Interior lighting and indirect illumination

Interior scenes require more careful light transport because light enters through windows and interacts with walls, ceilings, floors, and furniture.

1. Identify all realistic light openings and practical sources.
2. Establish the exterior environment and window light before adding arbitrary interior fill.
3. Use area lights at windows when a controlled soft source is needed, and keep their orientation and scale consistent with the opening.
4. Use practical lights such as lamps or ceiling fixtures as visible motivated sources when they are part of the design.
5. Use fill lights selectively to correct areas that are too dark for the intended image, while preserving the direction of the main light.
6. In Cycles, inspect indirect lighting and light-bounce settings if the interior remains unexpectedly dark or noisy.
7. Consider Light Portals where the supported Cycles workflow benefits from improved sampling of environment light entering an interior. Place them at real openings and verify the feature in the installed version.
8. Do not use Light Portals as ordinary visible lights. Their purpose is sampling the environment.
9. Use simple collision-free geometry around windows and openings so light is not accidentally blocked.
10. Check glossy reflections, glass, and small bright sources for noise.

A bright interior does not automatically require extreme light power. Review exposure, world brightness, light openings, and bounce settings before adding many strong lights.

#### X.10 Light color, temperature, and exposure

1. Start with neutral light while establishing the basic balance.
2. Introduce warm or cool color only when it supports the reference or intended mood.
3. Use color temperature controls when available for believable practical-light color relationships.
4. Avoid assigning a different saturated color to every light. Too many competing hues make materials difficult to evaluate.
5. Use light exposure and power consistently. Understand that exposure adjustments can change intensity substantially.
6. Check that the subject material color is not being confused with colored illumination.
7. Compare a neutral-light render with the final colored-light render when color accuracy matters.
8. Preserve highlight detail and shadow separation; a strong color cast should not remove all surface information.
9. Keep animation lighting stable unless the scene explicitly requires animated lights.
10. Record the purpose of each light in its name or collection label.

#### X.11 Volumetric lighting, fog, and atmospheric depth

1. Define the region that should contain fog, smoke, or another volume.
2. Choose a volume shader and density appropriate to the physical size of the scene.
3. Use an appropriate volume object or world volume according to whether the effect should be localized or global.
4. Add a directional or visible light source that can produce readable volumetric scattering.
5. Keep the density low enough that the subject remains visible unless an opaque atmosphere is intentional.
6. Inspect noise and sampling in dark regions and around bright light shafts.
7. Use suitable volume sampling settings in the chosen render engine.
8. Check whether volumetric shadows and light bounces are required for the intended effect.
9. Review the effect at the final camera distance, because a volume that looks subtle in the viewport may dominate the final image.
10. For animation, check for flicker, changing noise patterns, and volume boundaries.

Do not add volumetrics simply to make a render look cinematic. Use them only when atmospheric depth or visible light scattering is part of the visual target.

#### X.12 Cycles lighting quality and light transport

When using Cycles, inspect the following areas when lighting quality is poor:

- **Sampling:** increase samples when the image contains persistent noise, especially in difficult glossy, transparent, or volumetric regions.
- **Denoising:** use denoising as a finishing aid, not as a substitute for a sound light setup or sufficient sampling.
- **Light Paths:** understand total, diffuse, glossy, transmission, transparent, and volume bounce limits. Lower limits may improve speed but can remove important indirect interactions.
- **Clamping:** use carefully to control extreme fireflies. Excessive clamping can remove physically valid bright contributions and flatten the image.
- **Multiple Importance Sampling:** inspect light sampling options for appropriate light types and difficult reflective situations.
- **Cast Shadow:** disable shadow casting only for a deliberate reason. It changes the scene's illumination behavior and can create physically inconsistent results.
- **Caustics:** use supported caustic features only when required and after checking their performance and restrictions.
- **Light Portals:** consider for appropriate interior environment-light sampling, not for outdoor lighting.
- **Light Groups and Light Linking:** use when separate control over light contributions or object receivers is required and supported.

Change one setting at a time and compare identical renders. Do not increase every bounce or sample value blindly; diagnose the type of noise or missing light contribution first.

#### X.13 EEVEE lighting considerations

1. Confirm the exact EEVEE engine available in the installed Blender version.
2. Check shadow settings and contact-shadow behavior where available.
3. Review reflection and screen-space or ray-tracing features supported by that version.
4. Check transparency and volumetric behavior separately from Cycles expectations.
5. Use supported probes, reflection captures, or other EEVEE-specific features when the scene needs environment reflections and the version exposes them.
6. Do not assume that every Cycles feature or light shader node behaves identically in EEVEE.
7. Test glass, transparent materials, hair, volumetrics, and glossy surfaces using final EEVEE settings.
8. Inspect shadow resolution and aliasing at the final output dimensions.
9. Keep the scene's real-time performance budget in mind.
10. If the visual target depends on path-traced indirect light or a Cycles-only shader, use Cycles or redesign the look for EEVEE rather than promising identical output.

#### X.14 Light linking, shadow linking, and light groups

Use light linking when a light should illuminate only selected objects or collections. Use shadow linking when only selected objects should block a light. Use light groups when the render needs separate lighting contributions for controlled compositing.

1. Identify the exact receiver objects for each light.
2. Create and assign the intended receiver collection through the supported light-linking interface.
3. Keep shadow blockers separate when the light's shadow behavior needs independent control.
4. Check whether the selected render engine supports the required feature.
5. Render a test and verify both included and excluded objects.
6. Confirm that reflections and indirect interactions behave as expected; direct-light linking does not imply that every indirect contribution is isolated in the same way.
7. Name collections clearly so their purpose is unambiguous.
8. Use Light Groups only when separate contribution control is actually required.
9. Preserve a simple fallback lighting setup if the destination workflow does not support the same linking behavior.
10. Recheck all assignments after duplicating or reorganizing collections.

#### X.15 Color management and exposure

Color management is part of lighting, not a final decorative step.

1. Open the Color Management controls in the Render properties or the corresponding scene settings.
2. Choose a display device, view transform, look, exposure, and gamma appropriate to the project's Blender version and reference.
3. Use a view transform such as AgX when its highlight handling and appearance suit the task; use other transforms only when they are required by the established pipeline or artistic target.
4. Do not assume that Standard, AgX, and other transforms produce identical contrast or saturation.
5. Establish exposure before making unnecessary material color changes.
6. Check highlights on white, metallic, and emissive surfaces. A clipped highlight can hide all material detail.
7. Check shadow colors and skin tones under neutral lighting.
8. Keep the same color-management settings when comparing lighting revisions.
9. For animation, avoid frame-to-frame exposure changes unless intentionally animated.
10. Record the final color-management setup when delivering a project that must match a reference.

Do not treat display transforms as substitutes for correct material values or light intensity. If a material looks wrong only under one transform, diagnose both the shader and the display pipeline.

#### X.16 Render layers, passes, and compositing handoff

Use render passes and view layers when the lighting result needs flexible post-processing.

- Separate subject, background, and effects into view layers when independent control is useful.
- Enable only the passes required for the task, such as diffuse, glossy, transmission, emission, shadow, normal, depth, or supported matte passes.
- Use Cryptomatte or another supported isolation method when particular objects or materials need independent grading.
- Use Light Groups when independent light contribution control is needed.
- Confirm that the selected engine produces the required passes.
- Keep the original Combined render available for comparison.
- Preserve the compositor node tree and external dependencies.
- Inspect the final saved image rather than relying only on an intermediate Viewer result.

Follow Appendix V for detailed compositing. Do not attempt to repair major lighting errors with extreme compositing corrections when the scene can be lit correctly at source.

#### X.17 Lighting review workflow

1. Render a neutral gray or simple diagnostic material pass when material color is obscuring form.
2. Check the subject silhouette and primary form before fine reflections.
3. Render with the key light only, then add fill and rim separately.
4. Rotate the camera slightly or inspect other views to find unwanted lighting artifacts.
5. Inspect the final camera, not only the viewport perspective.
6. Check dark and bright materials together, because one setup may suit one material and fail another.
7. Review contact shadows, reflection shapes, highlight clipping, and background separation.
8. Inspect the render at full resolution and normal viewing size.
9. For animation, check representative frames and any frame where the subject changes orientation.
10. Compare the render with the reference and list specific issues before changing settings.

#### X.18 Common lighting problems

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Subject looks flat | Key and fill are too similar in direction or intensity | Reposition the key and restore controlled contrast |
| Subject is too dark | Exposure, world illumination, or key placement is inadequate | Check color management, world strength, and light direction before adding many lights |
| Shadows are too harsh | Source is too small or fill is insufficient | Increase area size or add controlled fill |
| Shadows are too soft | Source is too large or there are too many fill contributions | Reduce source size or simplify the setup |
| Metallic object looks black | Environment has no useful reflections | Add or rotate an HDRI and create shaped reflection sources |
| Glossy surface has distracting bands | Area lights are placed poorly or are too small | Reshape and reposition reflection sources |
| Highlights are clipped | Light intensity or exposure is excessive | Reduce the contributing light or exposure and preserve highlight detail |
| Shadows are noisy | Insufficient samples, difficult indirect lighting, or problematic light sampling | Diagnose the light path and improve sampling or denoising carefully |
| Interior remains dark | Openings, world contribution, or indirect bounces are insufficient | Inspect window illumination and Cycles light paths; consider portals where appropriate |
| Volumetric rays are noisy | Volume sampling, density, or light contribution is unsuitable | Simplify the volume and improve the relevant sampling settings |
| Hair sparkles or looks metallic | Extremely sharp highlights, shader roughness, or denoising issue | Broaden the light source and refine the hair shader |
| Background is overexposed | Background and subject lighting are not controlled independently | Separate background illumination and adjust the environment or background material |
| EEVEE result differs from Cycles | Engine features and light transport differ | Use engine-specific settings and validate the intended renderer |
| Animated lighting flickers | Unstable light settings, exposure, or volume noise | Inspect consecutive frames and stabilize the relevant settings |

#### X.19 Advanced lighting delivery checklist

- Final camera, render engine, and output dimensions are confirmed.
- The key, fill, rim, world, and practical lights have clear purposes.
- Light type, placement, size, spread, color, and strength are deliberate.
- HDRI and world settings are correct and external assets are preserved.
- Subject reflections and shadows support the intended materials.
- Volumetrics are used only when needed and are free of distracting artifacts.
- Light linking, shadow linking, and light groups are verified if used.
- Color management and exposure are consistent with the reference.
- Cycles or EEVEE-specific render settings have been validated in the active engine.
- Denoising preserves hair, fur, thin geometry, and fine surface detail.
- Animation frames have been checked for lighting continuity.
- The `.blend` file reopens with all lights, world textures, and render settings intact.

---

### Appendix Y - Complete Shader Editor and Node-Based Material Workflow in Blender (AI-Agent, UI-Only)

> Related (Materials and textures): start here; for more depth see U, AU.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

**Contents:** Y.1 Understand the purpose and context of the Shader Editor | Y.2 Inspect and prepare a material before editing | Y.3 Navigate and organize the Shader Editor | Y.4 Understand the Principled BSDF as the main surface shader | Y.5 Establish material values before adding texture detail | Y.6 Build a PBR image-texture workflow | Y.7 UV, Texture Coordinate, and Mapping control | Y.8 Use procedural textures for controlled surface variation | Y.9 Color Ramp, Mix, Math, and mask control | Y.10 Normal Map, Bump, and displacement workflows | Y.11 Build layered materials and material masks | Y.12 Glass, transparent, and transmissive materials | Y.13 Subsurface scattering and skin materials | Y.14 Fabric, leather, rubber, wood, stone, and metal material principles | Y.15 Emission and luminous surfaces | Y.16 Volume materials, smoke, and atmosphere | Y.17 Hair and fur shading in the Shader Editor | Y.18 World and Light shader contexts | Y.19 Node compatibility, render engines, and version awareness | Y.20 Material baking and export to GLB or real-time applications | Y.21 Material performance and node-tree optimization | Y.22 Shader Editor quality assurance | Y.23 Shader Editor troubleshooting | Y.24 Shader Editor delivery requirements

This appendix teaches an AI agent to create, understand, organize, troubleshoot, and validate professional materials through Blender's Shader Editor. It covers material structure, Principled BSDF, procedural textures, image textures, coordinate systems, masks, normal and bump detail, displacement, transparency, transmission, subsurface effects, emission, volumes, hair shading, world shaders, light shaders, baking, and export considerations. This is a node-editor training guide, not a programming tutorial. By default, do not write programming tutorials for these tasks; the execution-method rule in SKILL.md decides whether verified `bpy` may be used. Build and inspect node networks through Blender's interface.

#### Y.1 Understand the purpose and context of the Shader Editor

The Shader Editor is a node-based workspace for defining how surfaces, worlds, and lights behave. Before editing, identify which context is active:

- **Object / Material:** defines the surface appearance of an object through its assigned material.
- **World:** defines the environment background and environment illumination.
- **Light:** defines supported light shader behavior, including emission-based light output in Cycles.
- **Line Style:** used for supported line-rendering workflows.

Do not edit the World or Light context when the task requires a surface material. Confirm the selected object and active material slot before changing nodes.

A typical material network has three stages:

1. **Inputs and sources:** image textures, procedural textures, geometry data, coordinates, and values.
2. **Processing and control:** mapping, color adjustment, math, masks, mixing, normal detail, and other utility nodes.
3. **Shader and output:** a surface or volume shader connected to the appropriate Material Output input.

Only nodes that contribute to the connected output affect the rendered material. Disconnected nodes are not part of the final result.

#### Y.2 Inspect and prepare a material before editing

1. Select the intended object in the 3D Viewport.
2. Inspect its material slots and identify the material assigned to the relevant faces.
3. Open the Shader Editor and confirm that it displays the correct material context.
4. Check whether the material is shared by other objects. Avoid changing a shared material when only one object should change; use a separate material when appropriate.
5. Inspect the existing node network before creating a replacement.
6. Identify the active render engine and whether the required shader features are supported.
7. Confirm whether the material must remain editable in Blender or must be exported to GLB or another target.
8. Preserve the original material or duplicate it before major restructuring.
9. Rename the material and important node groups meaningfully.
10. Keep object scale, normals, UVs, and material assignment in mind. A shader cannot fix every geometry or UV problem.

#### Y.3 Navigate and organize the Shader Editor

- Use node search to find the required node by its Blender name or function.
- Arrange nodes from left to right in the order that data flows.
- Keep image sources and procedural sources near the left side, utility nodes in the middle, and the final shader and output on the right.
- Use frames and labels to group related functions such as Base Color, Roughness, Normal Detail, Masking, and Surface Output.
- Give important nodes descriptive labels without changing their actual function.
- Use reroute nodes where they make long connections easier to read.
- Keep links clear and avoid unnecessary crossings.
- Collapse or mute unused branches only when their purpose is understood.
- Remove disconnected nodes only after confirming they are no longer needed.
- Zoom out and inspect the full node tree before final delivery.

A professional node graph should be understandable by another artist or AI agent without guessing why a connection exists.

#### Y.4 Understand the Principled BSDF as the main surface shader

Use Principled BSDF as the default general-purpose physically based surface shader when the material requires a broad range of common surface properties. The available controls and organization can change between Blender versions, so inspect the actual node sockets in the installed version.

Main material controls include:

- **Base Color:** the diffuse or metallic surface color. It should represent the material's color, not baked lighting or shadows unless the art direction explicitly requires that.
- **Metallic:** controls whether the material behaves as a conductor or a non-metal. Most painted plastics, wood, stone, skin, rubber, and fabrics are non-metallic. Metals should use appropriate metallic behavior and realistic reflection color.
- **Roughness:** controls the spread of reflections. Lower roughness creates sharper reflections; higher roughness creates broader and less defined reflections.
- **IOR / Specular-related controls:** influence dielectric reflection and the appearance of non-metal surfaces. Use plausible values and avoid increasing specular response to compensate for bad lighting.
- **Transmission:** supports light passing through a surface, useful for glass and other transmissive materials where supported by the renderer.
- **Subsurface:** represents light scattering beneath a surface, useful for skin, wax, some leaves, and other translucent-looking materials.
- **Coat:** adds a clear surface layer, useful for lacquer, varnish, and clear-coated paint.
- **Sheen:** helps represent cloth-like grazing reflections where supported by the current shader version.
- **Anisotropic behavior:** controls directional reflections where the material and current shader support them, such as brushed metal.
- **Emission:** makes a surface contribute light or appear self-illuminated. Emission strength should be deliberate and checked against scene exposure.
- **Alpha:** controls opacity behavior where supported by the render engine and material settings.
- **Normal:** receives normal information from normal-map or bump workflows. Connect through the correct node rather than feeding a color map directly into the shader normal input.

Do not attempt to use every input on every material. Start with the properties that define the real surface and add complexity only when the reference requires it.

#### Y.5 Establish material values before adding texture detail

1. Begin with a simple Principled BSDF and a neutral lighting setup.
2. Set the broad Base Color.
3. Set Metallic according to whether the material is truly metallic.
4. Adjust Roughness to establish the main reflection response.
5. Add Coat, Subsurface, Transmission, Sheen, or Anisotropy only when physically or artistically justified.
6. Check the material under more than one light direction.
7. Compare it with reference images and known material behavior.
8. Add textures only after the main response is correct.
9. Avoid using Base Color to imitate highlights or shadows from a reference photograph.
10. Do not use Metallic as a generic shininess slider. Non-metallic glossy materials can have sharp reflections with low Metallic values.

#### Y.6 Build a PBR image-texture workflow

For image-based materials, determine the map set before connecting nodes.

| Map | Purpose | Color interpretation | Typical destination |
|---|---|---|---|
| Base Color / Albedo | Visible surface color | Color / sRGB where appropriate | Principled Base Color |
| Roughness | Surface reflection spread | Non-Color data | Principled Roughness |
| Metallic | Metal mask or metallic value | Non-Color data | Principled Metallic |
| Normal | Encoded surface direction | Non-Color data | Normal Map node, then shader Normal |
| Height | Height variation for bump or displacement | Non-Color data | Bump or supported displacement workflow |
| Ambient Occlusion | Local occlusion information | Non-Color data | Use only in a workflow that expects AO; do not confuse it with real lighting |
| Opacity / Alpha | Transparency mask | Non-Color data where it represents a mask | Shader Alpha or target-specific transparency workflow |
| Emission | Self-illuminated color | Color / sRGB where appropriate | Emission input or supported emission shader |

1. Confirm that every image belongs to the correct object and material.
2. Set color-space interpretation according to the map's meaning, not according to its file extension.
3. Use color data for Base Color and non-color data for numeric maps such as roughness, metallic, masks, height, and normal.
4. Connect each map to the correct shader input.
5. Use a Normal Map node for tangent-space normal textures and connect its output to the shader's Normal input.
6. Do not connect a normal texture directly to Base Color or treat it as ordinary color.
7. Check the UV map and texture orientation.
8. Verify that the image resolution and texel density are appropriate for the asset.
9. Inspect the material under neutral and final lighting.
10. Save external image files and preserve their paths or pack them as required.

#### Y.7 UV, Texture Coordinate, and Mapping control

Texture coordinates determine how image and procedural textures are placed on a surface.

- Use the UV output when a carefully unwrapped texture must align to the mesh.
- Use Generated coordinates for a convenient normalized projection when the object's generated bounds are suitable.
- Use Object coordinates when a stable reference object should control the texture placement.
- Use a Texture Coordinate node and Mapping node when the material needs explicit control over position, rotation, or scale.
- Use appropriate projection methods for planar, box-like, cylindrical, or spherical surfaces when supported.
- Check for seams, stretching, mirroring, and unwanted scale changes.
- Keep the coordinate source consistent across related maps so color, roughness, and normal details remain aligned.
- Do not use Generated coordinates when later object deformation or changing bounds would make the texture slide or rescale unexpectedly.
- For repeated tiled textures, ensure that the target renderer and export format support the intended mapping behavior.

When a procedural pattern appears stretched, diagnose the coordinate source and object scale before changing the texture's frequency.

#### Y.8 Use procedural textures for controlled surface variation

Procedural textures are useful when the material needs adjustable patterns, natural variation, or detail that should not depend on a painted image.

Common node families include:

- **Noise Texture:** broad or fine irregular variation for stone, dirt, clouds, roughness, and organic surfaces.
- **Musgrave-style fractal behavior or its current equivalents:** layered natural-looking variation; node availability and naming may vary by Blender version.
- **Voronoi Texture:** cell-like structures useful for stone, scales, cracks, spots, and stylized patterns.
- **Wave Texture:** directional bands or rings for wood grain, brushed patterns, and other repeated structures.
- **Wave/Band or Gradient-style patterns:** useful for controlled transitions and directional variation.
- **Image Texture:** use for authored reference-driven texture detail or PBR map sets.
- **White Noise and random sources:** use for discrete variation or per-element variation when the correct geometry context is available.

Professional procedure:

1. Choose a texture based on the physical pattern being represented.
2. Choose the coordinate system and scale.
3. Adjust scale, detail, roughness, distortion, or other exposed controls gradually.
4. Remap the output with Color Ramp or suitable math controls when a specific value range is required.
5. Use separate branches for color, roughness, bump, or masks when their required patterns differ.
6. Keep procedural detail subtle at the final camera distance.
7. Avoid connecting raw noise to every material channel. This usually creates incoherent surface variation.
8. Check whether the procedural pattern follows the object's real scale.
9. Inspect the result on curved and flat areas.
10. Bake procedural effects to image textures when the export target does not support the required nodes.

#### Y.9 Color Ramp, Mix, Math, and mask control

Use control nodes to shape the output of a texture rather than accepting its default range.

- **Color Ramp:** remaps a texture or mask into a chosen range and creates controlled thresholds or transitions.
- **Mix nodes:** combine colors, vectors, or shader results where the selected node type and socket compatibility allow it.
- **Math nodes:** perform numeric operations such as multiply, add, clamp, compare, or remap where supported.
- **Vector Math:** combines, scales, or transforms vectors for coordinate and directional operations.
- **Map Range:** remaps values from one interval to another and can clamp the result when required.
- **Separate / Combine Color:** isolates or recombines channels for masks and color operations.
- **Geometry data nodes:** provide position, normal, UV, pointiness or other attributes when supported and available in the active render engine.

Use masks to isolate scratches, dust, edge wear, color variation, or roughness changes. Keep mask polarity and value range clear. A mask that is inverted or too contrasty can produce abrupt, artificial material transitions.

#### Y.10 Normal Map, Bump, and displacement workflows

These methods affect surface detail in different ways.

**Normal Map**

- Use for encoded tangent-space or object-space normal textures.
- Interpret the texture as non-color data.
- Connect the texture to a Normal Map node, then connect that output to the shader Normal input.
- Confirm the normal-map convention and target-engine expectations.
- Inspect seams, mirrored UV islands, and shading across hard edges.

**Bump**

- Use a height source to perturb the shading normal without changing the underlying silhouette.
- Adjust distance and strength conservatively.
- Use multiple scales only when the material needs distinct broad and fine relief.
- Avoid excessive bump on glossy surfaces because it can create noisy reflections.

**Displacement**

- Use when actual surface displacement or silhouette variation is required and supported by the active render engine and render settings.
- Confirm that the mesh or subdivision settings provide enough geometric resolution.
- Check bounds, mid-level interpretation, and displacement scale.
- Use true displacement for large physical relief only when the render and performance budget justify it.
- Do not expect a low-resolution mesh to show detailed geometric displacement.

Do not connect a height map directly to a Normal input. Choose the correct interpretation and processing node.

#### Y.11 Build layered materials and material masks

1. Decide which parts of the surface need different material responses.
2. Use separate material slots when regions are genuinely different materials and require independent editing.
3. Use masks and shader mixing when the transition is spatially blended on one surface.
4. Separate the color, roughness, bump, and other contributions for each material layer.
5. Use procedural masks, painted masks, UV masks, or geometry attributes according to the required control.
6. Keep the transition scale appropriate to the object's real dimensions.
7. Avoid overly sharp boundaries unless the surface has a real coating, decal, or hard material break.
8. Check the material from every relevant camera angle.
9. Keep the node tree readable and label each material layer.
10. Verify that the target export can represent the chosen layering. Bake unsupported combinations when required.

Useful layered-material examples include painted metal over a substrate, dirt over clean surfaces, wet patches on rough ground, worn edges, dust accumulation, fabric with printed detail, and mixed stone or organic surfaces.

#### Y.12 Glass, transparent, and transmissive materials

1. Determine whether the surface should be physically transmissive, alpha transparent, or a thin transparent card.
2. Use a suitable IOR and transmission behavior for real glass when the renderer supports it.
3. Set roughness according to the glass finish. Clear glass and frosted glass require different roughness and transmission behavior.
4. Check thickness and surface normals. Thin single surfaces may need a different approach from solid glass objects.
5. Use appropriate volume absorption or tint when colored glass requires depth-dependent color.
6. Confirm the active engine's transparency and refraction requirements.
7. Inspect glass against both bright and dark backgrounds.
8. Check reflections, refractions, double surfaces, and shadow behavior.
9. Avoid stacking overlapping glass shells unless the design requires them; multiple layers can create dark or noisy results.
10. For GLB, use supported material settings and verify transparency mode, sorting, and refraction limitations in the target application.

Do not use alpha transparency as a universal substitute for glass. It removes or blends surface contribution differently from true transmission.

#### Y.13 Subsurface scattering and skin materials

1. Begin with a restrained Base Color, roughness, and specular response.
2. Add Subsurface only when the surface should scatter light below its outer boundary.
3. Use the supported subsurface method and radius or scale controls available in the current Principled BSDF.
4. Keep subsurface scale consistent with the scene units and subject size.
5. Avoid overly strong scattering, which can make skin look waxy or translucent.
6. Use subtle roughness variation in appropriate regions rather than uniform gloss across the entire face.
7. Keep lips, eyelids, ears, nose, and other regions differentiated when the reference requires it.
8. Check the skin under neutral and final lighting.
9. Do not use subsurface to repair incorrect geometry, normals, or lighting.
10. For real-time export, verify which subsurface features are supported by the destination material model.

#### Y.14 Fabric, leather, rubber, wood, stone, and metal material principles

**Fabric**
- Use non-metallic behavior and a rough surface response.
- Introduce subtle weave or fiber detail at a scale appropriate to the camera distance.
- Use Sheen where supported and appropriate to the fabric type.
- Avoid strong mirror-like reflections unless the fabric is intentionally coated.

**Leather**
- Use a non-metallic surface with controlled roughness and subtle grain.
- Vary roughness and color gently across panels and wear zones.
- Avoid uniform high gloss over the entire object unless the reference shows polished leather.

**Rubber**
- Use non-metallic behavior and generally broad, soft reflections.
- Add fine bump or tread detail only where it will be visible.
- Keep rubber distinct from black painted metal through roughness and reflection response.

**Wood**
- Use a wood-grain direction that follows the actual cut and object construction.
- Combine broad color variation with fine grain only when the scale supports it.
- Use a clear coat or varnish only when the reference shows a finished surface.

**Stone and concrete**
- Use broad color and roughness variation with subtle bump.
- Avoid excessive high-frequency noise that makes the surface look dirty or artificially rough.
- Use larger-scale procedural detail for large architectural surfaces.

**Metal**
- Use metallic behavior for actual metals and choose the base tint according to the alloy or finish.
- Use roughness to distinguish polished, brushed, oxidized, and painted finishes.
- Use anisotropic reflection where supported and appropriate for directional brushing.
- Provide useful environment reflections; metal cannot be evaluated correctly in an empty black world.

#### Y.15 Emission and luminous surfaces

1. Use Emission for screens, LEDs, signs, glowing elements, and other self-luminous surfaces.
2. Choose the emission color and strength based on the intended appearance and exposure.
3. Separate the visible luminous surface from actual light sources when the scene needs stronger illumination on nearby objects.
4. In Cycles, use supported emission contributions and sampling options as needed.
5. In EEVEE, verify how emission contributes to the scene and whether additional bloom or compositor effects are required.
6. Avoid extreme emission values that erase surface detail or contaminate nearby colors.
7. Use masks or separate material regions when only part of an object should glow.
8. For animation, inspect flicker and exposure changes.
9. Verify that the target format supports the intended emissive output.
10. Do not assume an emissive material automatically creates the same visible glow in every renderer.

#### Y.16 Volume materials, smoke, and atmosphere

1. Decide whether the effect is a solid surface or a volume occupying space.
2. Use an appropriate volume shader and connect it to the Material Output volume input.
3. Control density, color, scattering, absorption, and emission according to the intended effect.
4. Use physically appropriate volume scale; a density that works in a small object may be opaque in a large domain.
5. Provide lighting that can reveal scattering when visible light shafts are required.
6. Check volume samples, step size, and render engine limitations.
7. Avoid placing a dense volume over the entire scene when only a localized region needs atmosphere.
8. Inspect the volume at the final camera distance.
9. For animation, review temporal stability and noise.
10. Use Appendix R for the simulation setup; this appendix focuses on material appearance.

#### Y.17 Hair and fur shading in the Shader Editor

Hair materials need strand-specific shading and controlled variation.

- Use the Principled Hair BSDF in Cycles when supported and appropriate for the groom.
- Use melanin-based controls for natural hair pigment and direct color for deliberately art-directed colors.
- Adjust roughness along and across the strand to control the glint shape.
- Use Random Color and Random Roughness for restrained per-strand variation.
- Use a suitable hair random source when the shader requires one and when the geometry context provides it.
- Keep hair highlights broad enough to avoid metallic-looking streaks.
- Use the correct hair curve radius and groom density; shader controls cannot repair an incorrectly shaped groom.
- For render engines or export targets that do not support the hair shader, use a compatible surface material and test the result.
- Confirm that the curve material is assigned to the intended hair geometry, not only to the scalp surface.
- Inspect dark, blonde, red, gray, white, and dyed hair under the final lighting when these colors are relevant to the task.

For animal fur, use a restrained range of related strand colors and roughness values. Avoid random color variation so strong that it resembles spots or noise.

#### Y.18 World and Light shader contexts

The Shader Editor can also edit World and supported Light node trees.

**World context**

- Use the Background shader to define environment color and strength.
- Use an Environment Texture for HDRI-based environment lighting.
- Use mapping controls to rotate the environment and position reflections.
- Combine environment and local lighting when the subject needs more shape than the HDRI provides.
- Confirm whether the environment should be visible to the camera or only contribute illumination, using the supported node and render workflow.

**Light context**

- In Cycles, light objects can use shader nodes to define emission-based light output.
- Keep a valid Light Output connection.
- Use Emission as the source for light color and strength.
- Mix or control emission nodes only when a patterned, animated, or otherwise specialized light is required.
- Do not assume arbitrary BSDF surface shaders are supported as light output.
- Do not assume light shader nodes work the same way in EEVEE; verify engine support.

#### Y.19 Node compatibility, render engines, and version awareness

1. Identify the active Blender version and render engine before building a node network.
2. Verify that each selected node exists in the installed version.
3. Check node sockets and labels in the actual editor. Principled BSDF organization and names may change across versions.
4. Confirm whether the feature works in Cycles, EEVEE, or both.
5. Do not assume a node used in one engine has identical behavior in another.
6. If a required node is unavailable, choose a supported alternative and explain the difference.
7. Avoid mixing older tutorials and newer node names without verifying the current interface.
8. Keep version-sensitive workflows simple and inspectable.
9. Render a test material before applying a complex network across many objects.
10. Preserve the Blender project when the material depends on renderer-specific nodes.

#### Y.20 Material baking and export to GLB or real-time applications

A complex Shader Editor network may not be portable to a real-time format.

1. Identify the destination format and its material capabilities before designing the final node tree.
2. Use a Principled-based workflow when a portable PBR material is required.
3. Identify which features are unsupported, including complex procedural textures, arbitrary node mixing, volume shading, specialized hair shaders, and engine-specific effects.
4. Bake unsupported color, roughness, metallic, normal, AO, emission, or other required information into image textures where the export format supports those maps.
5. Confirm UVs, image resolution, margins, and color-space settings before baking.
6. Save and inspect every baked image.
7. Reconnect baked images to the correct material channels.
8. Confirm the active material and image assignments before export.
9. Export a small test asset before processing the entire scene.
10. Re-import the GLB or open it in the target application and inspect base color, metallic, roughness, normal detail, transparency, emissive behavior, and texture paths.
11. Preserve the fully editable `.blend` file and source textures.
12. Clearly state which effects are baked and which remain Blender-only.

Do not claim that a procedural material is exported intact until the destination application has been tested. Blender's Shader Editor can represent effects that are not part of the target format's material specification.

#### Y.21 Material performance and node-tree optimization

- Reuse shared materials when multiple objects genuinely have the same appearance.
- Avoid duplicating large networks unnecessarily.
- Use node groups for repeated material logic when they improve clarity and control.
- Reduce unnecessary high-frequency procedural detail.
- Use image textures for complex authored detail when that is more efficient than many procedural branches.
- Keep texture sizes appropriate to the asset's screen size and platform.
- Avoid unnecessary transparent layers, which can increase sorting and rendering cost.
- Limit complex shader mixing to areas where the effect is visible.
- Use simplified preview materials when a final complex shader is too expensive during layout or animation review.
- Preserve an editable master material before simplifying or baking the final asset.
- Check render time and memory after introducing major shader complexity.

#### Y.22 Shader Editor quality assurance

- Correct object, material slot, and Shader Editor context are selected.
- Material Output is connected to the intended surface and volume shaders.
- No required node is disconnected or unintentionally muted.
- Base Color, Metallic, Roughness, IOR-related controls, and other properties suit the real material.
- All image maps use the correct color-space interpretation.
- Texture coordinates and UV mapping are stable and correctly aligned.
- Normal, bump, and displacement maps use the correct node and connection.
- Masks and mixed layers have correct polarity and transition ranges.
- Transparency, transmission, emission, and subsurface behavior are validated in the active renderer.
- Hair or fur uses an appropriate strand shader and material assignment.
- World and Light contexts are edited only when those outputs are intended.
- The material is tested under neutral and final lighting.
- External images are saved, packed, or linked reliably.
- The target export has been tested in the destination application.
- The node tree is organized, named, and understandable.

#### Y.23 Shader Editor troubleshooting

| Problem | Likely cause | Recommended workflow |
|---|---|---|
| Material renders pink or missing | Image path is broken or image data is unavailable | Relink or pack the image and verify that it is saved |
| Material is black | Missing output connection, incorrect texture, or insufficient environment reflections | Inspect the node output and lighting before changing shader values |
| Texture is stretched | Incorrect UVs or coordinate mapping | Inspect the UV map and coordinate source |
| Roughness map has colored artifacts | Data texture is interpreted as color data | Set the correct non-color interpretation |
| Normal map creates strange shading | Wrong color space, format, tangent basis, or connection | Verify the normal map and its dedicated node |
| Bump looks too strong | Height contrast or bump distance is excessive | Reduce strength and remap the height input |
| Displacement has no visible effect | Unsupported engine setup or insufficient mesh resolution | Verify displacement support and surface subdivision |
| Material looks too metallic | Metallic input is too high or material classification is wrong | Set metallic according to the actual material type |
| Glass looks opaque | Transmission, normals, thickness, or engine settings are unsuitable | Inspect geometry and renderer-specific transmission support |
| Glass looks invisible | Reflection and IOR cues are missing or transparency is misconfigured | Improve reflections and verify the material model |
| Skin looks waxy | Excessive subsurface or unsuitable scale | Reduce scattering and check scene scale and lighting |
| Fabric looks plastic | Roughness or sheen response is unsuitable | Increase appropriate roughness and refine the fabric response |
| Procedural pattern is too large or too small | Coordinate scale or object scale is wrong | Check the coordinate source and mapping scale |
| Material changes between engines | Node or feature support differs | Use engine-specific alternatives and verify both results |
| Hair looks metallic | Hair roughness is too low or highlights are too sharp | Broaden highlights and tune the hair-specific shader |
| Exported material is flat | Procedural or unsupported nodes were not baked | Bake the required maps and re-import the export for verification |
| Node graph is difficult to maintain | Unclear naming, excessive crossings, or duplicated branches | Group and label the network and remove confirmed unused nodes |

#### Y.24 Shader Editor delivery requirements

- Preserve the editable material node tree in the `.blend` file.
- Keep source images and external textures available.
- Name materials and node groups according to their purpose.
- State the render engine used to validate the material.
- State whether the material is fully procedural, image-based, or a combination.
- Identify any renderer-specific features.
- For GLB or real-time delivery, document which effects were baked and verify the exported result in the target application.
- Do not claim a shader, texture, bake, or export is complete unless it has been checked.

---

### Appendix Z - Integrated Hair, Lighting, and Shader Look-Development Workflow

> Related (Hair and fur): read Appendix W first; this one adds depth.

Use this appendix when a task requires all three systems to work together, especially for character portraits, animals, creatures, close-up product renders, and cinematic scenes.

#### Z.1 Recommended order of work

1. Finalize the subject's proportions, surface topology, and intended camera distance.
2. Prepare the scalp or fur-emitter regions and stable surface attachment.
3. Build the primary hair or fur guide shapes.
4. Establish supporting density and controlled strand variation.
5. Assign an appropriate hair or fur material and confirm the active render engine.
6. Create a neutral lighting setup that reveals the groom without strong color casts.
7. Correct shader values under neutral light before introducing a stylized lighting design.
8. Build the final key, fill, rim, and world illumination.
9. Refine hair highlights and strand separation under the final lighting.
10. Check denoising, render samples, and final output resolution.
11. Test animation, deformation, and any required caches.
12. Verify the saved `.blend` file and any external textures or simulation data.

#### Z.2 Diagnose the correct system when the result looks wrong

- If the silhouette is wrong, revise the groom or geometry rather than changing the shader.
- If strand distribution is uneven, revise the surface region or density control rather than increasing all strands.
- If the hair appears plastic or metallic, inspect strand radius, hair shader, roughness, and light-source size.
- If the fur looks flat, improve clump flow and directional lighting before adding more detail.
- If the material color is wrong under neutral light, revise the shader or texture; do not use colored lights to hide the problem.
- If the material looks correct under neutral light but wrong in the final shot, inspect the final light balance and color management.
- If hair disappears after denoising, compare the raw render and denoised image and adjust sampling or denoising carefully.
- If the groom fails during animation, inspect attachment, rig deformation, collision behavior, and caches before changing material settings.
- If the exported result differs from Blender, identify unsupported hair, shader, or lighting features and prepare a target-compatible representation.

#### Z.3 Final professional review

A professional result must be coherent as a complete image, not merely technically complex. Review the silhouette, strand flow, density, material response, light direction, reflections, shadows, color management, camera framing, and final output together. Use the simplest workflow that meets the visual target, preserve editable source data, and describe limitations honestly.

---

### Appendix AA - Advanced Professional Sculpting in Blender (AI-Agent, UI-Only)

> Related (Sculpting): read Appendix H first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AA.1 Purpose, scope, and decision making

This appendix extends Appendix H from a general organic-sculpting workflow into a production-level sculpting method. Use it for realistic characters, stylized characters, creatures, anatomy studies, props with sculpted wear, and high-resolution detail assets.

Before editing, identify the intended final use:

| Intended result | Recommended sculpting strategy | Required next stage |
|---|---|---|
| Portfolio or cinematic hero sculpt | High-resolution sculpt with controlled primary, secondary, and tertiary forms | Presentation, materials, lighting, and optional retopology |
| Animated character | High-resolution sculpt designed around a separate deformation-ready base | Manual retopology, UVs, baking, rigging, and deformation tests |
| Game character | Sculpt for silhouette and bakeable detail, not for final runtime density | Optimized retopology, UVs, normal and supporting texture baking |
| Creature or animal | Anatomy-led sculpt with explicit skeletal landmarks and functional joints | Retopology, rigging, and pose validation |
| Hard-surface or manufactured object | Use mesh modeling for exact dimensions; sculpt only where organic damage or hand-formed detail is intended | Clean topology and shading review |
| 3D-printable sculpt | Closed, watertight geometry with appropriate wall thickness and scale | Manifold and printability validation |

Do not treat one remeshing method as a universal solution. Voxel Remesh is useful for rebuilding a sculptable volume, but its uniform topology is not final deformation topology. A character intended to bend still needs topology designed around its joints and deformation areas. Use a clean quad base for Multiresolution work. The exact remesh options and interface labels should be checked in the installed Blender version.

#### AA.2 Establish a professional sculpt brief

Before sculpting, record:

- Subject type, age or creature category where relevant, style, intended emotion, and visual target.
- Required views: front, side, back, three-quarter, close-up, and any silhouette-critical pose.
- Proportion landmarks: total height, head units, shoulder width, pelvis width, limb lengths, joint centers, and major anatomical masses.
- Intended output: static render, animation, game asset, 3D print, or sculpt reference.
- Detail budget: large forms, medium forms, small forms, and details that must survive the final camera distance.
- Symmetry policy: symmetric construction during early development, followed by intentional asymmetry where the design requires it.
- Blender version, render engine, units, object scale, and whether the project must remain editable.

Use orthographic front and side references whenever proportion accuracy matters. Do not sculpt from a single perspective image when the final object must match a consistent three-dimensional design.

#### AA.3 Prepare the sculpt object and workspace

1. Save a versioned project before any destructive remesh or topology conversion.
2. Confirm object scale and orientation. Apply scale when the workflow requires consistent brush, modifier, and remesh behavior.
3. Set the intended unit system and verify the object's dimensions numerically in the Item panel.
4. Separate the sculpt from reference objects, blockout meshes, hidden backups, and presentation objects using clearly named collections.
5. Confirm that the mesh is a closed volume when Voxel Remesh is required. Open surfaces and thin sheets may not remesh as expected.
6. Enable X symmetry for bilateral blockout only when the subject is intended to be symmetric.
7. Place reference images in appropriate orthographic views and lock their transforms to avoid accidental movement.
8. Choose a viewport shading mode that exposes form clearly. Use MatCap or studio lighting for shape review, not as a substitute for final material evaluation.
9. Keep the camera and a neutral material available for consistent before-and-after comparisons.
10. Establish a practical performance target before increasing mesh density.

#### AA.4 Select the correct adaptive-resolution method

| Method | Best use | Advantages | Limitations and cautions |
|---|---|---|---|
| Voxel Remesh | Early blockout and rebuilding a sculptable closed volume | Uniform density, joins intersecting volumes, removes many internal intersections | Does not create deformation-aware edge flow; can erase small features and attributes depending on settings |
| Dyntopo | Local detail creation when geometry must be added under the brush | Detail follows the sculpting work area | Can create irregular triangles, heavy density, and difficult downstream topology |
| Multiresolution Modifier | Detailed sculpting on a clean base mesh with subdivision levels | Preserves a structured base and allows work at different resolutions | Requires suitable clean topology; large level increases can consume substantial memory |
| Manual mesh refinement | Local control over specific sculpt regions | Predictable topology and feature placement | Requires deliberate mesh-editing work and is not a replacement for sculpting skill |

Recommended decision sequence:

1. Use a simple blockout and establish the silhouette.
2. Use Voxel Remesh while combining or reshaping large volumes.
3. Use Dyntopo only when local adaptive detail is more useful than predictable topology.
4. For a character that will deform, create or retain a separate retopologized mesh.
5. Add a Multiresolution workflow to the clean base when high-frequency sculpting and baking are required.
6. Keep the high-resolution sculpt and deformation-ready mesh separate and clearly named.

Never assume that a remesh operation preserves UVs, shape keys, vertex groups, or rigging data. Check the current Blender manual and the object's state before using a destructive remesh operation.

#### AA.5 Sculpt in a controlled form hierarchy

**Stage 1 - Silhouette and proportion**

- Work with large brush radii and restrained strength.
- Use Grab, Move, Elastic Deform, or equivalent current sculpt tools to correct the overall mass distribution.
- Review front, side, back, top, and three-quarter views frequently.
- Check the negative spaces between limbs, horns, ears, tail, and torso.
- Do not add wrinkles, pores, scales, or tiny folds while the silhouette is still changing.

**Stage 2 - Primary anatomical or structural masses**

- Establish rib cage, pelvis, shoulder mass, major muscle groups, skull mass, jaw, and major limb volumes for a human or humanoid.
- For creatures, define the skull, jaw hinge, shoulder girdle, pelvis, major limb masses, tail root, and visible load-bearing structures.
- For stylized forms, exaggerate the intended design language consistently rather than adding random detail.
- Use Clay Strips, Clay, Draw, Inflate, and broad Flatten or Scrape operations according to the shape.
- Check transitions between masses; avoid building the subject from disconnected rounded blobs unless that is the intended style.

**Stage 3 - Secondary forms**

- Establish anatomical planes, muscle separations, tendon transitions, major folds, eyelids, lips, nostrils, ears, and joint landmarks.
- Use Crease, Pinch, Draw Sharp, Layer, Flatten, and controlled masking to establish sharper transitions.
- Keep the surface rhythm consistent with the anatomy or material.
- Avoid drawing every muscle as an isolated raised tube. Muscle forms should integrate with the underlying volumes and their attachment points.

**Stage 4 - Tertiary detail**

- Add pores, subtle wrinkles, skin folds, scars, scales, pores, fur direction marks, fabric weave impressions, or surface damage only after the underlying form is correct.
- Use alphas and textured brushes selectively. Rotate and vary stamps to avoid visible repetition.
- Keep detail frequency appropriate to the final camera distance and output resolution.
- Turn off symmetry for selected final passes when natural asymmetry is required.

**Stage 5 - Cleanup and presentation**

- Remove accidental bumps and brush artifacts without flattening intentional planes.
- Recheck silhouette and surface continuity under neutral lighting.
- Review the subject at the final output size.
- Preserve an untouched high-resolution backup before any retopology or decimation.

#### AA.6 Human anatomy sculpting standards

For realistic human figures, use anatomical landmarks rather than memorized generic proportions alone.

- Head: establish cranial mass, facial plane, brow ridge, cheekbone, jaw angle, chin, ear placement, and jaw hinge before tiny facial details.
- Torso: distinguish rib cage from pelvis; establish sternum, clavicles, scapulae, spine rhythm, abdominal plane, oblique transition, and waist compression.
- Shoulder: connect clavicle, scapula, deltoid, upper arm, and chest mass. The shoulder should not read as a simple sphere attached to the torso.
- Arm: establish upper-arm masses, elbow landmarks, forearm taper, wrist transition, and the relationship between palm and fingers.
- Hand: build palm volume and the thumb saddle first. Set finger lengths, knuckle rhythm, webbing, and joint bends before nails and skin creases.
- Pelvis and legs: establish hip landmarks, gluteal mass, thigh planes, knee structure, calf mass, ankle bones, heel, arch, and toe direction.
- Feet: make sure the foot has a readable heel, arch, ball, and toe spread. Avoid treating it as a simple wedge.
- Facial features: construct eye sockets and eyelid thickness around the eyeball; keep lips attached to the mouth volume; treat nostrils, alar forms, and nasal bridge as connected structures.

Validate anatomy from front, side, and three-quarter views. A convincing front view can still hide incorrect depth, joint placement, or overlapping forms in profile.

#### AA.7 Face and expression sculpting

1. Establish the cranium and jaw before facial features.
2. Position the eyeballs and confirm that both eye sockets have appropriate depth.
3. Build upper and lower eyelids around the eyeballs rather than placing flat shapes on the surface.
4. Define brow and forehead transitions without creating an unrelated hard ridge.
5. Connect the nose bridge, tip, wings, and nostril openings as a coherent structure.
6. Shape the mouth opening, lip volumes, philtrum, and surrounding facial planes.
7. Inspect cheek volume and jaw silhouette in profile.
8. Test neutral, smiling, frowning, surprised, and asymmetric expressions if the character will be animated.
9. Preserve a neutral sculpt as a reference before creating expression-specific modifications.
10. For facial animation, coordinate sculpt detail with the planned shape keys and facial rig; do not sculpt fine skin folds that will break under expression deformation.

#### AA.8 Sculpting hands, feet, and deformation-sensitive regions

- Build joint landmarks and silhouette first.
- Use masks or Face Sets to isolate fingers, toes, eyelids, lips, and other small regions.
- Verify that fingers and toes remain distinct at the intended viewing distance.
- Sculpt joint folds only after the underlying hinge or bending volume is correct.
- Rotate the hand, wrist, foot, ankle, knee, elbow, shoulder, and hip through likely poses while checking the form.
- Do not rely on smoothing to hide poor joint construction.
- Keep thin features thick enough to survive the chosen remesh resolution and expected deformation.

#### AA.9 Masking, Face Sets, and regional sculpt control

Use masks and Face Sets to keep unrelated regions stable while sculpting.

- Mask areas that must retain their current silhouette while adjusting neighboring forms.
- Use gradual mask transitions where the surface should blend naturally.
- Use Face Sets to isolate limbs, facial regions, armor plates, or separate sculpt regions.
- Hide isolated regions to improve performance and prevent accidental brush influence.
- Invert or clear masks deliberately and confirm the visible mask state before continuing.
- Avoid hard mask boundaries where the final sculpt should have continuous anatomy or material transitions.
- Recheck the surface after revealing hidden geometry; hidden intersections can remain unnoticed during isolated work.

#### AA.10 Surface detail and alpha discipline

- Use alpha stamps as a detail source, not as a replacement for form construction.
- Match alpha scale to real-world or design scale.
- Rotate, mirror, and vary repeated details where appropriate.
- Avoid uniform pore size, identical wrinkles, evenly spaced scales, and repeated damage patterns.
- Follow anatomical flow, hair direction, fabric tension, wood grain, or stone fracture logic.
- Use lower brush strength and layered passes rather than a single overly strong stroke.
- Keep detail masks separate when a region requires independent control.
- Inspect under grazing light to reveal unwanted stamp borders and surface artifacts.

#### AA.11 Sculpt-to-production handoff

For an animated or game-ready character:

1. Freeze the approved high-resolution sculpt as a protected reference.
2. Retopologize a separate mesh according to Appendix I and Appendix J.
3. Confirm deformation loops at shoulders, elbows, wrists, fingers, hips, knees, ankles, jaw, and eyelids as required.
4. Create UVs on the production mesh.
5. Bake normal and other required maps from the high-resolution sculpt to the production mesh.
6. Inspect bake skewing, cage intersections, ray distance, seams, and shading.
7. Rig and test the production mesh before final texture and detail polish.
8. Keep the source sculpt available for future edits and rebakes.

For a static sculpt render, preserve the high-resolution mesh, but optimize visibility, subdivision, and render memory according to the scene requirements. For 3D printing, check watertightness, normals, wall thickness, scale, and disconnected shells in a dedicated validation pass.

#### AA.12 Sculpt QA checklist

- Primary silhouette reads clearly from all required views.
- Anatomy, material structure, and weight distribution are credible for the chosen style.
- Large, medium, and small forms are clearly separated in visual importance.
- No unintended holes, non-manifold areas, internal shells, or detached fragments remain.
- Thin parts survive remeshing and expected production use.
- Symmetry is intentional rather than accidentally left on for every detail pass.
- Surface details follow the form and do not look stamped or randomly noisy.
- Sculpt density is appropriate for the task and hardware.
- High-poly and production meshes are clearly separated.
- Retopology, UVs, baking, and deformation tests are completed where required.
- The saved project reopens with all reference, sculpt, and production objects organized.

#### AA.13 Sculpt troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| Sculpt looks lumpy | Primary forms were not established before small details | Return to large brushes and simplify the surface |
| Silhouette is weak | Work was judged only from perspective view | Inspect orthographic views and correct the large masses |
| Fine details disappear | Mesh resolution or final output scale is insufficient | Increase detail resolution only where justified and inspect at final size |
| Remesh destroys fingers or ears | Voxel size is too coarse for thin features | Protect or separate thin regions and reduce voxel size where needed |
| Surface becomes noisy | Excessive brush strength or repeated small strokes | Reduce strength, simplify the surface, and rebuild form hierarchy |
| Sculpt is too heavy to navigate | Excessive density or too much visible geometry | Hide regions, lower display detail, use a suitable remesh strategy, and preserve a backup |
| Character deforms poorly after rigging | Sculpt was mistaken for production topology | Retopologize around joints and test deformation before detail polish |
| Alpha detail repeats visibly | Repeated stamp scale, direction, or spacing | Vary placement, rotation, scale, and spacing while respecting surface flow |
| Mask border remains visible | Mask transition was too sharp or not cleaned | Blur the mask and blend the surface before final detail |

---

### Appendix AB - Advanced Character and Mechanical Rigging in Blender (AI-Agent, UI-Only)

> Related (Rigging): read Appendix K first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AB.1 Rigging objective and architecture selection

This appendix extends Appendix K into a production rigging guide. A rig is not merely a set of bones: it is a predictable control system that allows posing, animation, correction, and reliable export.

| Asset | Recommended rig architecture | Key concern |
|---|---|---|
| Realistic humanoid | Deform skeleton, animator controls, IK/FK limbs, foot controls, facial rig | Joint deformation and animator usability |
| Stylized character | Simplified deform skeleton with carefully placed controls and corrective shapes | Clear silhouettes and expressive poses |
| Creature or quadruped | Spine, limb chains, paws or hooves, tail, neck, head, optional wings | Species-specific locomotion and contact |
| Mechanical assembly | Separate rigid parts parented to bones or controlled by constraints | Correct pivots and rigid motion |
| Facial-only rig | Facial bones, shape keys, or a hybrid | Expression range and lip-sync control |
| Game character | Export skeleton with a restrained hierarchy and deform-only bones where appropriate | Target-engine compatibility and influence limits |

Do not create a complex character rig before the production mesh, joint positions, and rest pose are stable. Retopology changes can invalidate vertex weights and corrective deformation data.

#### AB.2 Pre-rig inspection and preparation

1. Confirm the final production mesh and preserve a separate high-resolution sculpt.
2. Check object scale, rotation, origin, normals, mesh integrity, and intended forward direction.
3. Confirm that the character's neutral pose is suitable for the intended rig and animation range.
4. Use a T-pose or A-pose according to the character design and target deformation needs.
5. Position elbows and knees with a small, anatomically appropriate bend so the preferred IK bend direction is clear.
6. Confirm that joint centers align with the mesh landmarks.
7. Inspect topology around shoulders, hips, elbows, knees, wrists, ankles, fingers, jaw, and eyelids.
8. Separate rigid accessories and independent mechanical parts where rigid parenting is more appropriate than skinning.
9. Identify the target: Blender animation, FBX, glTF, game engine, motion capture, or reusable rig asset.
10. Define naming, side suffixes, bone collections, control visibility, and export policy before building the full hierarchy.

#### AB.3 Production skeleton design

A typical humanoid deformation skeleton may include:

- Root or global control for moving the character as a whole.
- Pelvis or hips control and deform region.
- Multiple spine segments, chest, and upper chest where needed.
- Neck and head chain.
- Clavicle or shoulder region, upper arm, forearm, hand, and finger chains.
- Thigh, shin, foot, and toe chains.
- Optional twist bones for upper arm, forearm, thigh, or shin when the character or target requires better axial deformation.
- Optional helper bones for shoulders, breasts, jaw, eyes, ears, tail, wings, clothing, or other specialized regions.

Use a hierarchy that reflects mechanical or anatomical relationships. Avoid excessive bone counts without a clear deformation or control benefit. Keep control bones distinct from deform bones. Organize controls with Bone Collections in Blender versions that provide them, and confirm the current interface if the project was authored in an older version.

#### AB.4 Bone placement, orientation, and naming

- Place each bone head and tail according to the intended joint or segment, not merely the geometric center of the mesh.
- Check bone roll consistently across left and right limbs.
- Keep connected bones connected only when the anatomical relationship requires a continuous joint chain.
- Use clear side naming such as `.L` and `.R` for bilateral structures.
- Use stable names that are meaningful to animators and downstream tools.
- Keep helper, mechanism, control, and deform bones identifiable by naming convention or collection.
- Verify local bone axes before building constraints, especially for limbs that must bend predictably.
- Avoid mirrored bone placement assumptions when the character has intentionally asymmetric anatomy or design.
- Check that the rest pose is saved and remains the neutral reference state.

#### AB.5 Build an animator-friendly control system

A professional rig should expose controls rather than forcing animators to manipulate every deform bone directly.

**Global and body controls**

- Provide a global control for character translation and rotation.
- Provide a root or center-of-mass control that supports locomotion and body placement.
- Use pelvis, chest, and head controls for large pose changes.
- Keep controls easy to select and visually distinguishable from deform bones.
- Ensure the character can be moved without breaking world-space foot placement or control relationships.

**IK and FK arm controls**

- Use IK when hands or feet must remain planted or reach a target.
- Use FK when a limb follows a deliberate rotational arc or when animator control over each segment is important.
- Provide a clear IK/FK switching method and ensure the pose remains visually stable when switching.
- Use a pole target to control elbow or knee direction.
- Set appropriate chain length and stretch behavior.
- Test pole targets near straight-limb positions, where flipping or unstable bending can occur.
- Ensure the IK target and pole control remain easy to position and do not accidentally inherit unwanted transforms.

**Foot controls**

- Support foot placement, heel lift, toe pivot, bank, and roll as required by the design.
- Keep foot roll pivots at meaningful anatomical contact points.
- Prevent the foot from sliding during planted phases.
- Test heel-to-toe transfer, stepping, crouching, and uneven-ground contact.

**Hand and finger controls**

- Provide accessible finger curling, spreading, and thumb opposition controls.
- Ensure fingers can form a relaxed hand, fist, pointing pose, and grasp.
- Check palm volume and knuckle deformation during extreme bends.
- Keep accessory attachment points available for props.

#### AB.6 Constraints, spaces, and dependency management

Blender constraints are evaluated in a stack and may influence later results. The order and dependency design must be deliberate.

- Use Copy Transforms, Copy Location, Copy Rotation, Child Of, Track To, Damped Track, Limit Rotation, Limit Location, and IK only where they solve a clear control need.
- Understand the difference between world space, local space, and the relevant owner/target spaces for each constraint.
- Configure constraint influence and keyframing only where switching or blending is intended.
- Avoid dependency cycles in which controls indirectly drive themselves.
- Test constraint stacks after parenting changes and after moving the armature object.
- Keep mechanical constraints separate from character deformation controls where possible.
- Use clear control-space switching for props that move between world, body, and hand spaces.
- Verify that constraint results remain stable when the character root is translated and rotated.

#### AB.7 Weight painting and deformation refinement

1. Bind the production mesh to the armature using a method appropriate to the mesh and rig.
2. Inspect automatic weights immediately; never accept them as final without pose tests.
3. Enable suitable normalization and mirrored painting where the mesh and rig are symmetric.
4. Inspect the active vertex group and selected deform bone before editing.
5. Paint from major body regions toward smaller regions: pelvis and torso, limbs, hands and feet, neck and head, then facial and helper regions.
6. Use Add, Subtract, Draw, Blur, Average, and Gradient tools according to the weight transition required.
7. Use low-strength passes for subtle transitions rather than one aggressive paint stroke.
8. Inspect normalized weight influence and unintended bone overlap.
9. Check shoulder, armpit, elbow, wrist, hip, groin, knee, ankle, jaw, and finger regions in extreme poses.
10. Use topology loops and corrective shapes to solve structural deformation problems; weight painting alone cannot compensate for missing geometry.
11. For real-time export, respect the target's maximum influences per vertex and verify the final exported weights.
12. Re-test the mesh after any topology or modifier change that could affect the deformation stack.

#### AB.8 Corrective deformation and joint helpers

Use corrective systems when ordinary weights cannot preserve the required shape.

- Add twist support where a limb needs axial rotation without collapsing the mesh.
- Use helper bones for shoulder, elbow, wrist, hip, knee, or other difficult deformation zones when the rig architecture justifies them.
- Use corrective Shape Keys for poses that require a specific volume or surface correction.
- Establish a neutral reference and test the corrective at the exact pose range where it is required.
- Drive corrective activation through the appropriate rig controls only after the deformation is stable.
- Avoid corrective shapes that fix one pose but create artifacts in nearby poses.
- Keep corrective names and control relationships documented.

#### AB.9 Facial rigging: bones, Shape Keys, and hybrid methods

**Bone-based face rig**

- Use eye controls for gaze and aim direction.
- Use jaw controls for jaw opening and rotation.
- Use lip, cheek, brow, and eyelid bones only where they provide clean animator control.
- Keep eye orientation and eyelid contact stable during extreme gaze directions.
- Avoid using too many facial bones when a smaller set of Shape Keys would be more predictable.

**Shape-Key face rig**

- Build a neutral Basis and create expression or phoneme shapes with consistent naming.
- Include mouth, jaw, eyelid, brow, cheek, and eye-related shapes according to the animation target.
- Test combinations, not just individual sliders.
- Use corrective shapes when simultaneous expressions cause pinching or volume loss.
- Keep neutral and symmetrical expressions separate from deliberately asymmetric acting shapes.

**Hybrid face rig**

- Use bones for broad jaw, eye, or head controls and Shape Keys for detailed facial expression.
- Ensure the modifier and deformation order is stable.
- Test face deformation with head movement and body animation together.

#### AB.10 Rigify and reusable rig systems

When Rigify is available and appropriate in the installed Blender version:

1. Enable the add-on or extension through Blender's supported interface.
2. Add the appropriate meta-rig for the character type.
3. Fit the meta-rig to the character's joint landmarks in the rest pose.
4. Check limb lengths, shoulder position, hip placement, feet, hands, neck, head, and spine.
5. Generate the control rig only after the meta-rig fit is approved.
6. Bind the production mesh to the generated rig and inspect the weights.
7. Test all major controls and deformation extremes.
8. Keep the generated rig and the original meta-rig organized for future updates.
9. Do not assume the generated control rig is directly suitable for every game engine; create or identify the export skeleton separately when necessary.
10. Verify the installed Rigify version and current workflow because add-on packaging and interface details can change between Blender releases.

#### AB.11 Mechanical and prop rigging

For vehicles, doors, tools, machinery, and accessories, use rigid control relationships where possible.

- Place origins at meaningful pivots such as wheel axles, hinges, steering axes, and rotating shafts.
- Use parenting when the child must follow a single parent transform.
- Use constraints when the motion requires a defined axis, limit, target, or relationship.
- Keep wheels, doors, suspension, steering, and other moving parts as separate objects when they must move independently.
- Test full travel range and verify that no part clips through neighboring geometry.
- Keep the root and mechanical subassemblies logically grouped.
- Do not skin rigid mechanical parts to a deforming body mesh unless deformation is actually required.

#### AB.12 Rig validation pose suite

At minimum, test:

- Neutral rest pose and full-body translation and rotation.
- Arms raised, lowered, crossed, and extended forward.
- Elbows bent through a full useful range and forearms twisted.
- Hands opened, closed, and gripping a prop.
- Legs raised, crossed, crouched, and extended backward.
- Knees bent through a full useful range.
- Feet planted, heel raised, toe raised, and rotated on an uneven surface.
- Torso twisted, bent sideways, arched, and compressed.
- Head turned, tilted, and pitched.
- Facial expressions and eye directions if facial controls exist.
- IK/FK switching at representative poses.
- Root motion and prop attachment.

Review deformations in solid shading and under neutral studio lighting. A pleasing material or dramatic lighting setup can hide rigging defects.

#### AB.13 Rig export and interoperability

- Separate the animation/control rig from the export skeleton when the target requires a simplified hierarchy.
- Confirm target bone naming, root conventions, hierarchy, rest pose, units, axis orientation, and influence limits.
- Bake constraints and control-rig motion to the target skeleton when the exporter or engine requires baked animation.
- Decide whether Shape Keys, facial animation, custom properties, and root motion are supported by the destination.
- Export a small test before final delivery.
- Re-import the file into a clean Blender scene or target application and verify bone orientation, skinning, animation, and scale.
- Do not claim that a Blender control rig, Rigify controls, drivers, or constraints are preserved by a format that only exports baked deform skeleton data.

#### AB.14 Rigging troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| IK limb bends the wrong way | Pole target or rest-pose bend direction is incorrect | Correct pole placement and rest pose; recheck local axes |
| IK flips near a straight limb | Chain approaches a singular or ambiguous bend pose | Adjust pole placement, preferred bend direction, and usable pose range |
| Shoulder collapses | Poor topology, weights, or missing shoulder support | Revisit edge flow, weight distribution, and corrective deformation |
| Elbow or knee pinches | Insufficient loops or abrupt weight transitions | Improve topology and distribute weights across the joint |
| Mesh moves unpredictably | Transform, parenting, constraint-space, or dependency issue | Inspect object transforms, parent relationships, spaces, and constraint order |
| IK/FK switch pops | Controls are not matched or switching is not pose-preserving | Match the control transforms before switching and retest representative poses |
| Feet slide | Foot contacts are not held consistently | Improve foot controls, contact keys, and ground reference |
| Exported character deforms differently | Unsupported hierarchy, bone mapping, weights, or scale | Recheck export skeleton and perform round-trip validation |
| Corrective shape breaks another pose | Corrective activation range or shape design is too broad | Limit the corrective to the intended pose region and retest combinations |

---

### Appendix AC - Advanced Character Animation, Acting, and Motion Polish in Blender (AI-Agent, UI-Only)

> Related (Animation): read Appendix L first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AC.1 Animation is performance, not keyframe quantity

This appendix extends Appendix L and Appendix O. Character animation must communicate intention, weight, balance, personality, timing, and contact. A technically moving rig is not necessarily a convincing performance.

Before animating, establish:

- Character identity, emotional state, motivation, and action objective.
- Shot length, frame rate, camera, staging, and screen direction.
- Whether the motion is realistic, stylized, exaggerated, comedic, restrained, or mechanically precise.
- Contact events: feet, hands, props, floor, walls, and other characters.
- Required controls, rig limitations, and whether facial animation is included.
- Whether the animation must loop, remain editable, or export to a real-time engine.

#### AC.2 Reference and motion analysis

1. Gather reference that shows the complete movement, not only a still pose.
2. Identify the start pose, anticipation, action, contact, follow-through, and settle.
3. Mark contact frames and weight-transfer events.
4. Identify the center-of-mass path and major body arcs.
5. Determine which body parts lead and which follow.
6. Observe timing differences between fast, heavy, light, tired, confident, and hesitant movement.
7. Separate observed movement from artistic interpretation; do not reproduce accidental details that weaken the intended performance.
8. Build a short animation plan before creating polished keys.

#### AC.3 Blocking and pose design

- Start with a small set of clear key poses.
- Use stepped or constant interpolation while judging pose design and timing.
- Prioritize silhouette, line of action, balance, and readable staging.
- Ensure every important pose communicates the action when viewed as a still frame.
- Use clear changes of direction and avoid visually ambiguous overlaps.
- Add breakdown poses to define arcs, spacing, and transitions between key poses.
- Keep the character's center of mass credible relative to the support foot or hand.
- Use camera framing to confirm that the important action reads from the intended shot.

Do not begin by adding keys to every control. Too many early keys make timing and pose correction unnecessarily difficult.

#### AC.4 Timing, spacing, and the Graph Editor

- Use frame spacing to control perceived speed and acceleration.
- Use holds intentionally to communicate thought, weight, anticipation, or emphasis.
- Avoid mechanically uniform spacing unless the motion is intentionally mechanical.
- Review location and rotation channels separately where that helps isolate motion problems.
- Use the Graph Editor to refine ease-in, ease-out, overshoot, settle, and controlled motion arcs.
- Check Bezier handles for unwanted overshoot or abrupt changes.
- Use linear interpolation where constant speed is required and stepped interpolation for deliberate blocking or held poses.
- Separate channels that require different timing rather than forcing all body parts to share identical curves.
- Inspect motion at real-time playback speed; single-frame inspection alone can hide jitter and timing flaws.

#### AC.5 Body mechanics and weight transfer

**Standing and balance**

- Establish a believable support base.
- Keep the pelvis, torso, and head coordinated around the center of mass.
- Use subtle counter-rotation and balance adjustments where the motion requires them.
- Check that a character does not appear to float or lean without support.

**Walking and running**

- Define contact, down, passing, and up phases.
- Keep foot contact stable during the planted interval.
- Coordinate pelvis lift, side-to-side shift, torso rotation, arm swing, and head stabilization.
- Make stride length and cadence match the character's size, speed, and personality.
- Avoid identical left/right motion when the performance or terrain calls for asymmetry.
- Check foot roll from heel contact through toe-off where the rig supports it.
- Review the cycle from front, side, and three-quarter views.

**Lifting, pushing, and pulling**

- Establish anticipation and a stable stance before force is applied.
- Show the direction of effort through the feet, pelvis, spine, shoulders, and hands.
- Keep the object and character contact relationship consistent.
- Use follow-through and recovery to communicate effort and object weight.
- Check whether the character's support base is sufficient for the apparent load.

**Jumping and landing**

- Establish preparation, takeoff, flight, landing anticipation, impact, compression, and recovery.
- Coordinate the center-of-mass trajectory with foot and hand contact.
- Make landing compression reflect the character's apparent mass and surface stiffness.
- Avoid a floating pause at the apex unless intentionally stylized.

#### AC.6 Arcs, overlap, and follow-through

- Use motion paths to inspect the arcs of hands, feet, head, pelvis, and prop pivots.
- Keep arcs smooth where the motion should be continuous; allow deliberate corners only when the action calls for them.
- Offset secondary motion to create overlap between torso, shoulders, arms, hands, head, ears, tail, clothing, and accessories.
- Use follow-through to make flexible or loose parts continue after the main body stops.
- Do not offset every part by the same amount; timing should reflect mass, length, stiffness, and motion direction.
- Check that overlapping motion does not create intersections or destroy the intended silhouette.

#### AC.7 Facial acting and eye direction

- Establish the emotional pose through brows, eyelids, cheeks, mouth, jaw, and head angle as a coordinated system.
- Direct the eyes toward a clear target when attention matters.
- Use blinks to support thought, reaction, or changes in focus; avoid random blinking without acting purpose.
- Keep eyelid contact with the eyeball and check extreme gaze directions.
- Coordinate jaw opening with mouth shapes and head motion.
- Maintain clear lip silhouettes and avoid unnecessary mouth jitter.
- Use asymmetric facial poses when they support the acting.
- Check facial expressions at the final camera size; small details that cannot be read in the shot may not justify extra complexity.

#### AC.8 Lip sync and speech performance

1. Obtain the approved dialogue or audio and establish its timing.
2. Mark phrase starts, stressed syllables, pauses, and key phonetic changes.
3. Create clear mouth-shape groups appropriate to the language and character design.
4. Match mouth closure, open vowels, rounded vowels, teeth exposure, jaw motion, and cheek response.
5. Avoid assigning one unique mouth pose to every spoken sound; neighboring phonemes often blend.
6. Place emotional expression and eye behavior on top of the phonetic foundation.
7. Review lip sync with audio at normal speed and without audio to check visual readability.
8. Check for mouth intersections, teeth visibility errors, tongue placement, and jaw popping.
9. Keep dialogue timing and facial keys editable for revision.

#### AC.9 Using constraints and prop interaction in animation

- Use appropriate constraints to keep a hand attached to a prop during a grasp or to transfer an object between hands.
- Match world and local spaces deliberately when switching attachment targets.
- Maintain the object's orientation and contact point during handoffs.
- Key constraint influence only where a deliberate transition is required.
- Inspect the constraint stack and dependency relationships after changes.
- Avoid hidden pops caused by mismatched transforms when a parent or target changes.
- Validate that prop contacts are stable under camera movement and character root motion.

#### AC.10 Actions, NLA, and shot organization

- Keep distinct actions for reusable motion clips such as idle, walk, run, turn, jump, and gestures.
- Use clear action names and descriptive metadata where available.
- Use the Action Editor for focused action editing and the NLA Editor for layering or sequencing clips where suitable.
- Use NLA strip blending and influence intentionally; avoid unexpected double transforms.
- Keep facial and body animation separate when independent editing is useful.
- Establish a consistent frame range and frame rate for every shot.
- Verify action compatibility after changing rigs or control hierarchies.
- Check Blender version-specific Action data behavior before performing batch or interchange work; do not assume older file organization is identical to newer releases.

#### AC.11 Looping and cyclic motion

- Identify the exact loop start and end poses.
- Ensure root displacement, foot contact, body phase, and secondary motion are continuous at the loop boundary.
- Check that the first and last frame do not duplicate or omit a required transition frame.
- Use cyclic animation tools or modifiers only after the motion has a clean base cycle.
- Inspect several repeated cycles to detect drift, foot sliding, or visible phase resets.
- Separate in-place cycles from root-motion cycles and document which type is being delivered.

#### AC.12 Motion capture and retargeting cleanup

- Confirm source and target skeleton proportions and joint naming before retargeting.
- Map corresponding joints and establish a compatible rest pose.
- Check coordinate systems, scale, forward direction, and root motion.
- Remove or correct unwanted source noise, foot sliding, wrist drift, and abrupt joint changes.
- Rebuild contacts and stylized timing where motion capture does not meet the shot requirements.
- Preserve the original imported motion separately from the cleaned animation.
- Do not assume that retargeting preserves the character's original facial performance or all rig controls.

#### AC.13 Camera-aware animation review

- Review the final camera first, but also use alternate views for technical diagnosis.
- Confirm that major actions remain readable through the shot.
- Check silhouette overlap, screen direction, staging, and prop visibility.
- Inspect motion blur at the intended shutter and frame rate.
- Check the first and last rendered frames of every shot.
- Review at full resolution and at the actual delivery playback speed.
- Ensure that lighting and materials do not hide foot contact, facial acting, or important motion.

#### AC.14 Animation delivery and QA

- Save an editable Blender project with rig and actions organized.
- Include a clear list of action names, frame ranges, frame rate, and loop status.
- State whether motion is in-place or includes root motion.
- State whether facial animation, prop constraints, dynamics, or secondary motion are included.
- Bake required controls or constraints only when the destination requires it.
- Verify animation after save and reopen.
- Test exported animation in the destination application when interoperability is required.
- Render representative pose sheets or review clips when requested.

#### AC.15 Animation troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| Character looks floaty | Weak contact, unclear weight transfer, or excessive easing | Clarify support, spacing, and impact timing |
| Feet slide | Planted foot transforms are not held | Rebuild contact keys and inspect foot controls |
| Motion feels mechanical | Uniform spacing and no overlap | Add deliberate timing variation, arcs, and secondary motion |
| Character loses balance | Center of mass does not relate to support | Adjust pelvis and torso over the support base |
| Facial acting is unreadable | Features are too subtle or poorly staged | Increase clarity of brow, eye, mouth, and head pose |
| Lip sync pops | Phoneme transitions are too abrupt or keys are poorly timed | Blend neighboring mouth shapes and inspect audio timing |
| Loop visibly jumps | Start and end states or root displacement do not match | Correct the cycle boundary and test repeated playback |
| NLA motion doubles | Multiple active strips or transform layers overlap unexpectedly | Inspect strip blending, action assignment, and influence |
| Prop pops during handoff | Constraint spaces or transforms are not matched | Match the prop transform before changing attachment influence |

---

### Appendix AD - Advanced Physics Simulation and Rigid-Body Engineering in Blender (AI-Agent, UI-Only)

> Related (Physics and rigid bodies): read Appendix P first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AD.1 Select the correct simulation system

Blender provides several physics systems. Choose the system according to the physical behavior, not according to whichever panel is easiest to find.

| Desired behavior | Preferred Blender system | Important distinction |
|---|---|---|
| Solid objects collide and tumble without changing shape | Rigid Body | Changes object position and rotation, not mesh shape |
| Soft object bends, compresses, or jiggles | Soft Body | General deformable behavior; not a replacement for specialized cloth |
| Fabric bends and folds | Cloth | Use Appendix Q for the full fabric workflow |
| Liquid, smoke, and fire | Fluid | Use Appendix R for domain and cache workflow |
| Many emitted moving elements | Particle System | Use Appendix AE for emitter and legacy particle workflows |
| Procedural state changes over time | Geometry Nodes Simulation Zone | Use Appendix AF and validate what is baked or exported |
| Character secondary motion | Armature, Shape Keys, Soft Body, or supported curve dynamics | Select the least complex method that meets the visual requirement |

Cloth and Fluid are separate specialized appendices. This appendix focuses on choosing, combining, and validating general physics systems, especially rigid bodies, soft bodies, constraints, forces, and production cache behavior.

#### AD.2 Establish physical scale and simulation conditions

1. Set scene units and realistic object dimensions before tuning simulation values.
2. Confirm object scale and apply it when required by the chosen physics setup.
3. Set frame rate and frame range before simulation testing.
4. Identify the moving objects, passive colliders, support surfaces, and force sources.
5. Use simplified collision proxies when high-detail render geometry is too expensive or unstable.
6. Set a clear initial state and avoid accidental overlap at the first simulated frame.
7. Confirm that all participating objects are in the same relevant scene and simulation context.
8. Use a short frame range and low-cost settings during early tests.
9. Save before large bake or cache operations.
10. Keep simulation controls, visual geometry, and render-only details organized separately.

#### AD.3 Rigid Body: active and passive objects

**Active objects** are simulated and respond to forces and collisions. **Passive objects** provide collision surfaces without being dynamically moved by the solver, unless they are deliberately animated through supported settings.

- Use Active for falling, rolling, bouncing, breaking-apart pieces, and other dynamic objects.
- Use Passive for floors, walls, shelves, fixed machinery, and static obstacles.
- Use the Animated option when a rigid body must follow authored animation while still participating in the simulation according to the intended workflow.
- Confirm that the object is a suitable mesh type for the rigid-body system.
- Check object scale and collision shape before fine tuning mass or friction.
- Do not animate simulated transforms manually unless the system is designed to combine animation and physics.

#### AD.4 Collision shapes and contact quality

Choose collision shapes according to the object and the needed accuracy.

- Convex Hull is often a robust approximation for simple solid objects.
- Mesh collision is appropriate where concavity matters, but it can cost more and may be less stable for complex or thin geometry.
- Primitive collision shapes are useful for simple boxes, spheres, capsules, and other predictable forms where supported by the workflow.
- Avoid unnecessarily dense collision meshes.
- Use simplified collision proxies for small details, complex bevels, thin plates, or deforming render meshes.
- Ensure the collision shape matches the intended physical contact silhouette.
- Check collision margins; margins that are too large can make objects float apart, while unsuitable small margins can cause penetration or instability.
- Inspect objects from multiple views at contact frames.

#### AD.5 Mass, friction, restitution, and damping

Tune parameters in a controlled order rather than changing everything at once.

1. Start with plausible mass relationships between objects.
2. Establish stable collision geometry and contact before adjusting surface response.
3. Use friction to control sliding and grip.
4. Use restitution to control bounce; do not add high bounce to every material.
5. Use linear and angular damping to control residual motion where appropriate.
6. Compare simulated motion with the intended material and scale.
7. Change one parameter group at a time and replay the same frame range.
8. Avoid relying on extreme values to compensate for incorrect scale or overlapping initial geometry.

#### AD.6 Rigid Body World, solver quality, and cache

- Confirm the Rigid Body World is configured and that its object and constraint collections contain the intended participants.
- Use appropriate substeps and solver iterations for the speed, collision density, and precision required.
- Increase solver quality only after confirming that object scale, collision shapes, initial overlap, and frame rate are correct.
- Set the cache frame range to cover the full simulation and any required motion-blur evaluation.
- Bake after the motion is approved and before final rendering or delivery.
- Clear or rebake the cache after changing collision objects, object transforms, mass, constraints, frame range, or relevant simulation settings.
- Save the project after baking and verify the cached result after reopening.
- Avoid changing the initial frame or scene configuration after baking without checking cache validity.

#### AD.7 Rigid Body Constraints and mechanical behavior

Use Rigid Body Constraints to connect simulated objects when they must behave as a mechanism rather than as unrelated falling pieces.

Common constraint behaviors include:

- Fixed: maintain a rigid connection.
- Point: allow rotation around a shared point.
- Hinge: permit rotation around a defined axis.
- Slider: constrain translation along an axis.
- Generic: define selected translational and rotational limits.
- Spring: allow controlled elastic response.

For every constraint:

1. Place the constraint object at the intended joint or connection point.
2. Set the two connected objects explicitly.
3. Verify the local constraint axes and orientation.
4. Define only the degrees of freedom that the mechanism needs.
5. Set limits that reflect the physical or design requirement.
6. Test the mechanism with a small simulation range.
7. Inspect for unexpected separation, twisting, jitter, and impossible movement.
8. Increase solver quality only after the connection geometry and axes are correct.

#### AD.8 Destruction and break-apart workflows

For a controlled destruction shot:

1. Build a clean source object and preserve an unbroken version.
2. Create separate fracture pieces with meaningful size and distribution rather than random fragments of one uniform scale.
3. Check that the pieces cover the source volume without major gaps or unintended overlaps.
4. Assign appropriate origins and collision shapes to the pieces.
5. Establish the pre-impact state and the intended break trigger.
6. Use fixed or other suitable rigid-body constraints to hold pieces together before the break, where appropriate.
7. Animate or simulate the constraint release only through a supported and repeatable workflow.
8. Apply forces and collisions that communicate the intended impact direction and energy.
9. Add smaller debris only after the large pieces and overall silhouette work.
10. Use separate collections for source geometry, fracture pieces, debris, colliders, and render details.
11. Inspect scale, collision, and solver stability at the exact impact frames.
12. Bake and verify the entire shot after changes.

Do not use a high fragment count as a substitute for convincing large-scale motion. Large pieces establish the action; small debris is secondary detail.

#### AD.9 Soft Body simulation

Soft Body is useful for general deformable volumes and secondary motion, such as flexible props, soft objects, and controlled jiggle. For dedicated fabric behavior, use Cloth.

- Use a mesh with an appropriate vertex distribution; very uneven topology can produce uneven deformation.
- Decide whether the object should preserve shape, stretch, sag, or compress.
- Configure the soft-body goal behavior when the object must follow an authored base shape while reacting to motion.
- Use edge springs and bending-related settings according to the desired stiffness and flexibility.
- Add collision interaction where required and inspect self-collision only when necessary.
- Add force fields carefully; excessive influence can destabilize the object.
- Test with a simple collider before introducing a complex animated character.
- Inspect deformation at the intended frame rate and scale.
- Do not use Soft Body to imitate cloth when a dedicated Cloth simulation is more appropriate.

#### AD.10 Force Fields and environmental influence

- Wind: use for directional environmental flow such as foliage, loose pieces, or suitable particle motion.
- Turbulence: use for irregular, non-uniform movement; keep the influence controlled.
- Vortex: use for rotational or swirling behavior where appropriate.
- Drag: use to damp motion through an air-like resistance effect.
- Point and other localized fields: use when the effect should originate from a specific region.
- Curve Guide: use where the supported simulation must follow a designed path.

For every force field, inspect its type, direction, strength, falloff, influence, and affected system weights. Force fields can affect more than one simulation type; explicitly reduce or exclude influence when the effect should apply only to selected systems.

#### AD.11 Combine animation and simulation deliberately

- Decide which motion is authored and which motion is simulated.
- Use animation for exact timing, choreography, and repeatable control.
- Use simulation for secondary response, collision, and natural variation.
- Avoid two systems fighting over the same object transform.
- If a simulated object must start from a precise animated pose, establish the transition and initial state before baking.
- If the simulation must resume after authored motion, validate how the selected system handles the animated state.
- Inspect interaction with parent transforms and constraints.
- Bake or convert the final result only when the required delivery needs deterministic playback.

#### AD.12 Simulation optimization strategy

1. Use proxy colliders and simplified collision shapes.
2. Reduce the number of active bodies during setup.
3. Test with low-quality preview values and a short range.
4. Add secondary debris, soft objects, and extra forces after the main motion is stable.
5. Increase substeps, iterations, or quality only where collisions or fast motion require it.
6. Keep simulation and render geometry separate where that improves performance.
7. Disable unnecessary visibility and expensive modifiers in preview collections.
8. Use consistent cache naming and frame ranges.
9. Do not change multiple solver variables in a single test iteration.
10. Record the approved settings and final bake state in the project notes.

#### AD.13 Physics simulation QA checklist

- Object scale, frame rate, units, and frame range are correct.
- Active and passive participants are assigned correctly.
- Collision shapes represent the required contact surfaces.
- Initial geometry does not contain unintended overlaps.
- Mass and material response are plausible for the intended effect.
- Constraints use correct object references, locations, and axes.
- The motion is stable and has no unexplained jitter, tunneling, or separation.
- Force fields influence only the intended systems.
- Cache covers the full required range and remains valid after reopening.
- Render and viewport results agree at critical frames.
- Delivery clearly distinguishes simulated motion from hand-keyed or procedurally deformed motion.

#### AD.14 Physics troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| Objects pass through each other | Fast motion, unsuitable collision shape, insufficient solver quality, or bad scale | Improve collision geometry and scale first, then increase solver quality if needed |
| Objects jitter at rest | Overlap, unstable constraints, unsuitable margin, or poor initial state | Remove overlap and inspect constraints and collision margins |
| Objects appear to float | Collision margin or proxy shape is too large | Refine the collision shape and margin |
| Rigid body falls through floor | Floor is not a valid passive collider or collision setup is incorrect | Recheck passive assignment, collision shape, and transforms |
| Mechanism explodes apart | Constraint axes, anchor placement, object references, or solver quality are wrong | Verify constraint positions and axes before increasing solver iterations |
| Soft body stretches excessively | Spring/goal behavior or mesh structure does not match the desired material | Refine topology and tune stiffness and goal response |
| Simulation changes after reopening | Cache is missing, invalid, or not saved as expected | Re-bake and verify the saved project and cache location |
| Motion changes after editing an object | Cached data no longer matches scene settings | Clear and rebake the affected simulation |

---

### Appendix AE - Advanced Particle Systems in Blender: Emitters, Instancing, and Effects (AI-Agent, UI-Only)

> Related (Particles): read Appendix S first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AE.1 Choose between a traditional Particle System and Geometry Nodes

Blender's traditional Particle System remains useful for existing scenes and specific emitter, hair, boid, keyed, and physics workflows. Geometry Nodes is often a better choice for new procedural placement, art-directed distribution, reusable scattering tools, and node-based effects.

| Requirement | Prefer traditional Particle System when | Prefer Geometry Nodes when |
|---|---|---|
| Time-based emitter particles | The scene depends on the built-in emitter simulation and particle physics | The effect is custom procedural or needs node-based state and controls |
| Hair from a legacy project | The asset already uses particle hair or its supported dynamics | A modern Hair Curves groom is needed |
| Object or collection instancing | Existing particle render and timing workflow is appropriate | Placement, masks, attributes, and per-instance control must be procedural |
| Foliage, rocks, or repeated environment assets | A legacy scene already uses particle distribution | A reusable, art-directed scattering system is required |
| Complex custom variation | Particle settings are sufficient | Geometry, selection fields, attributes, and node groups need to interact |

Do not automatically convert every existing particle scene. Preserve it when it is stable and meets the requirement. Do not start a new procedural asset in the legacy system when Geometry Nodes provides more direct control.

#### AE.2 Define the particle effect before setup

Record:

- Whether particles are static placements or moving over time.
- Whether each particle is a point, path, instance, or rendered object.
- Emission location and distribution method.
- Start and end frames, lifetime, count, and seed behavior.
- Initial velocity, emitter inheritance, gravity, drag, and other forces.
- Collision requirements and target objects.
- Whether particle instances must rotate, scale, animate, or inherit materials.
- Whether the output is a render effect, a baked animation, or a real-time export.

#### AE.3 Prepare the emitter object

1. Use a mesh surface with appropriate normals and a suitable surface area.
2. Apply or verify transforms where required by the particle workflow.
3. Decide whether emission should come from vertices, faces, or volume where supported.
4. Use vertex groups or available density/length controls to restrict emission to intended regions.
5. Exclude hidden, interior, or unwanted faces from emission.
6. Verify that the emitter's animation and transform are correct before adding particles.
7. Keep a separate render mesh if the emitter must be hidden in the final output.
8. Confirm the target frame rate and simulation range.

#### AE.4 Configure emitter timing and distribution

- Set the particle count according to the required density and visual scale.
- Establish emission start and end frames.
- Set particle lifetime to match the effect duration.
- Use the random seed for repeatability.
- Adjust distribution so particles do not cluster unexpectedly or leave large gaps.
- Inspect whether face area, vertex density, or emitter geometry causes uneven placement.
- Use a short test range before raising the particle count.
- Confirm the first and last emission frames and the particle lifetime at the intended output range.

#### AE.5 Motion, velocity, and orientation

- Establish normal-direction velocity only when particles should emerge from the emitter surface.
- Add object velocity inheritance when particles should carry motion from a moving emitter.
- Use randomized velocity and rotation sparingly and according to the effect.
- Control particle size and size variation to preserve scale consistency.
- Use object rotation alignment when instances must follow velocity, surface normals, or another defined direction.
- Check local object axes before using an instanced object; correct its origin and forward direction if needed.
- Keep random variation bounded so particles do not appear unrelated to the design.

#### AE.6 Physics behavior and forces

- Use gravity for falling or ballistic motion.
- Use drag or air resistance to control how quickly particles lose speed.
- Add Wind for directional flow and Turbulence for irregular variation.
- Use Vortex or other localized forces only when the effect requires them.
- Configure collision behavior for particles that must bounce, slide, deflect, or stop.
- Confirm that collision objects are enabled and correctly positioned.
- Adjust particle and collision settings in small controlled steps.
- Check whether the intended force field also affects other simulations in the scene and restrict influence when necessary.

#### AE.7 Render particles as objects or collections

- Choose the appropriate render representation for the target engine and visual purpose.
- Use object instancing for repeated copies of one mesh.
- Use collection instancing when a particle should represent a multi-object asset.
- Keep source geometry outside the visible emitter area or disable its direct render where appropriate.
- Set instance scale and random scale within useful visual limits.
- Confirm source object origin, orientation, material assignments, and applied transforms.
- Use low-poly source geometry for dense particle populations.
- Test material and render compatibility with the chosen engine; particle render options can differ between Cycles and EEVEE and between Blender releases.
- Confirm that animated source objects behave as intended when instanced.

#### AE.8 Particle children and density control

For hair or keyed particle workflows that support children:

- Use a manageable number of parent particles as the guide structure.
- Add children only after the parent distribution and shape are correct.
- Choose an appropriate child distribution method and inspect clumping, length, and roughness controls.
- Keep children from creating uniform density everywhere.
- Use vertex groups or supported density controls to shape the result regionally.
- Check root spacing and final density from the render camera.
- Avoid excessive child counts when the final output cannot resolve individual particles.

For modern hair grooming, use Appendix W and Appendix AG rather than assuming particle children are equivalent to modern Hair Curves interpolation.

#### AE.9 Boids, keyed motion, and flock-like behavior

When the project specifically requires a flock or group behavior supported by the traditional particle system:

1. Define the desired collective behavior and target area.
2. Establish a small test population.
3. Configure the boid brain rules in a deliberate order.
4. Test separation, alignment, cohesion, goal seeking, and avoidance behavior only as supported by the chosen setup.
5. Set suitable perception, speed, and flight or movement constraints.
6. Add obstacles and collision behavior after basic flock behavior is stable.
7. Review the group silhouette and avoid synchronized or overly uniform motion.
8. Increase particle count only after the small test gives the intended result.
9. Bake the result and verify it after reopening the file.

Use hand-authored animation or Geometry Nodes when the desired group motion is more art-directed than the built-in flock behavior can provide.

#### AE.10 Particle edit and legacy hair considerations

- Traditional Hair particle systems expose their own styling and particle-edit workflows.
- Confirm whether the scene uses emitter particles or hair particles before editing settings.
- Use the appropriate particle edit mode and understand that some editing operations require a compatible in-memory bake.
- Do not assume legacy particle hair and modern Hair Curves share the same tools, data structure, or simulation capabilities.
- Keep a backup before converting between hair representations.
- For modern curves, use Curves Sculpt Mode and the Hair Curves workflows in Appendix W and Appendix AG.

#### AE.11 Cache, bake, and iteration control

- Set the correct scene and particle cache range.
- Use preview settings during look development.
- Bake after the emission, forces, collisions, and instancing are approved.
- Re-bake after changing emitter geometry, particle settings, force fields, collision objects, frame range, or relevant animation.
- Keep the cache available with the project when repeatable playback is required.
- Save, close, reopen, and test the baked simulation.
- Do not render a final sequence from a stale or incomplete cache.

#### AE.12 Performance and large populations

- Use low-cost preview objects and reduced particle counts during development.
- Reduce expensive source geometry and materials where detail is not visible.
- Prefer instances over duplicated mesh data when the workflow allows.
- Keep the emitter and render representation separate when helpful.
- Use region masks to avoid generating particles where they cannot be seen.
- Evaluate density from the final camera, not only from close-up viewport inspection.
- Avoid adding children or secondary debris before the base effect is correct.
- Monitor memory and render time as particle count increases.

#### AE.13 Particle System troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| No particles appear | Wrong frame range, disabled system, or no valid emitter geometry | Inspect system type, emission range, object assignment, and cache |
| Particles emit from the wrong region | Distribution or density mask is incorrect | Review emitter faces, vertex groups, and emission source |
| Particles move in the wrong direction | Velocity orientation or emitter normals are unexpected | Check normals and velocity settings |
| Instanced objects point sideways | Source object origin or local axes are inconsistent | Correct source orientation and retest a single instance |
| Particles collide poorly | Collision object or particle interaction settings are incomplete | Verify collision assignment, surface, and solver quality |
| Simulation changes between previews | Seed, cache state, or initial scene conditions differ | Fix the seed and reset or rebake the cache |
| Render is too heavy | Too many particles, children, or complex source assets | Reduce count, simplify source geometry, and restrict emission |
| Modern hair edit tools are missing | The scene uses a different hair representation | Identify the active system and use its matching workflow |

#### AE.14 Particle delivery requirements

- State whether the project uses the traditional Particle System or Geometry Nodes.
- Keep emitter, particle settings, source objects, collision objects, and force fields clearly organized.
- Include the required cache and confirm the saved project can replay it.
- Verify the chosen render engine and particle representation.
- For export, test whether the target supports the baked result; do not assume the editable Blender particle system is embedded in an interchange file.
- Distinguish between live simulation, baked animation, and static instanced geometry.

---

### Appendix AF - Advanced Procedural Modeling and Simulation with Geometry Nodes in Blender (AI-Agent, UI-Only)

> Related (Geometry Nodes): read Appendix T first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AF.1 Geometry Nodes as a procedural system

This appendix extends Appendix T into a more systematic approach to reusable procedural assets, large-scale environments, attribute-driven workflows, simulation, and production-grade node organization.

Geometry Nodes is a node-based system that evaluates geometry through a modifier and node group. It can work with meshes, curves, point clouds, volumes, and instances. The AI agent must identify the geometry type at each stage and avoid treating every output as a mesh.

Use Geometry Nodes when the result benefits from repeatability, exposed controls, non-destructive variation, procedural placement, or a reusable asset. Use conventional modeling when a simple fixed mesh is faster and clearer.

#### AF.2 Plan the node architecture before building

Before adding nodes, define:

- Input geometry and expected input type.
- Output type: mesh, curves, instances, points, volume, or a deliberate combination.
- Main procedural stages and their order.
- User-facing controls and default values.
- Attributes or fields that must be transferred between stages.
- Whether the result is static, animated, simulated, or intended for runtime use.
- Performance target and expected instance count.
- Whether the final result must remain editable or be converted to a static mesh.

A professional node group should have a clear data path from input to output. Keep the network modular without splitting every small operation into a separate group.

#### AF.3 Understand fields, domains, and evaluation context

- A field is an instruction evaluated on the geometry domain that consumes it.
- A value may be evaluated per point, edge, face, spline, instance, or another supported domain.
- A domain change can alter how data is sampled or interpolated.
- Selection fields determine which elements are affected by an operation.
- Geometry sockets and field sockets serve different purposes; do not connect them as if they were interchangeable.
- The same field can produce different results when evaluated on a different domain.
- Use explicit domain conversion or capture when an attribute must persist beyond its original evaluation context.
- Inspect the actual geometry and intermediate values when a field seems to evaluate unexpectedly.

When a node result is wrong, first determine whether the error is the geometry type, socket type, domain, selection, or field context. Do not immediately rebuild the entire network.

#### AF.4 Geometry type and conversion discipline

Know when the network is working with:

- Meshes: vertices, edges, faces, and topology operations.
- Curves: splines, control points, tangent direction, tilt, and curve resolution.
- Point clouds or point-based geometry: distribution, point attributes, and instancing.
- Volumes: density and volumetric data where supported.
- Instances: references to source geometry with per-instance transforms and attributes.

Use conversion nodes only when the next operation requires a different geometry type. Converting too early can increase memory use and remove the benefit of instances or procedural representation.

#### AF.5 Professional node-group interface design

- Expose only controls that meaningfully affect the result.
- Group controls into logical categories such as Geometry, Shape, Distribution, Variation, Detail, Animation, and Output.
- Use descriptive labels and useful socket descriptions.
- Set practical default values and sensible ranges.
- Use consistent units and explain whether values represent meters, angles, percentages, or counts.
- Provide a seed control for repeatable randomization.
- Separate quality controls from art-direction controls.
- Hide internal parameters that users should not normally edit.
- Add node frames and labels to explain major stages.
- Preserve meaningful input names when updating an asset used by other projects.

#### AF.6 Procedural hard-surface modeling

A robust hard-surface Geometry Nodes asset should be built from large forms to details.

1. Define major dimensions and proportions through inputs.
2. Build the primary body and major structural pieces.
3. Use controlled boolean, extrusion, bevel, and profile operations where supported by the chosen node workflow.
4. Keep repeated features instanced when they do not need independent topology.
5. Add optional secondary details through separate groups or controlled branches.
6. Check bevel width relative to object scale.
7. Inspect normals, shading, intersections, and thin features.
8. Expose a detail-quality control so expensive features can be disabled for previews.
9. Keep the design editable and compare the result against the reference.
10. Convert to a static mesh only when the next production stage requires it.

#### AF.7 Procedural environments and scattering

For rocks, foliage, grass, debris, and repeated environmental assets:

- Define the scatter surface and verify its normals.
- Use selection masks to exclude paths, roads, buildings, water, or reserved regions.
- Use slope, height, normal direction, or painted attributes to control suitability.
- Use density and spacing controls to avoid unnatural uniformity.
- Instance optimized source assets rather than generating full geometry for every copy.
- Use stable random seeds so revisions do not rearrange every placement unnecessarily.
- Vary scale, rotation, and asset selection within believable ranges.
- Avoid intersections with terrain and neighboring objects.
- Use different density levels for foreground, midground, and distant regions.
- Inspect from the final camera and at the intended render distance.

#### AF.8 Curve-based procedural construction

Use curves for cables, pipes, roads, fences, hair guides, roots, tentacles, decorative trim, and repeated elements along a path.

1. Establish curve direction and control points.
2. Select an appropriate curve type and resolution.
3. Resample when even spacing is needed.
4. Use tangent and normal information to align instances or profile geometry.
5. Control tilt and orientation to avoid unexpected twisting.
6. Convert curves to mesh only when actual surface topology is required.
7. Check sharp corners, end caps, and self-intersections.
8. Expose path, spacing, profile, and thickness controls where the group is reusable.
9. Test both straight and complex curved paths.
10. Preserve the editable input curve separately from the generated output.

#### AF.9 Attribute workflows and data transfer

- Decide where an attribute is created, where it is stored, and where it is read.
- Use named attributes only when cross-stage or cross-group access is genuinely required.
- Keep names unique and descriptive.
- Ensure the data type matches the intended use: float, integer, vector, color, boolean, or another supported type.
- Ensure the domain matches the intended geometry elements.
- Use capture workflows when a field must be evaluated and retained for later operations.
- Transfer or sample attributes deliberately when geometry is resampled, transformed, joined, or converted.
- Verify whether an operation preserves, interpolates, or discards the attribute.
- Do not assume that attributes survive every conversion or export format.

#### AF.10 Instancing and realization

- Use Instance on Points for efficient repeated geometry placement.
- Keep instances as references as long as downstream operations permit.
- Use instance transforms and attributes to control location, rotation, and scale.
- Use collection or object references only when the source geometry is valid and available.
- Realize instances only when subsequent operations require actual mesh elements or when a delivery format requires it.
- Remember that realizing large populations can significantly increase memory and geometry size.
- Use a single test instance to validate orientation and scale before distributing thousands of copies.
- Confirm material inheritance and source-object visibility.

#### AF.11 Reusable procedural asset patterns

**Parametric product asset**

- Expose dimensions, bevel amount, panel spacing, and optional detail controls.
- Keep major body shapes separate from repeated components.
- Ensure changes to one dimension do not create unintended intersections.

**Vegetation generator**

- Separate trunk, branch, leaf, and distribution stages.
- Use controlled variation in branch direction, length, thickness, and leaf placement.
- Preserve an efficient preview mode and avoid excessive geometry in distant instances.

**Building facade generator**

- Expose floor count, bay spacing, window size, frame depth, and facade variants.
- Use repeatable modules and masks for doors, openings, and special regions.
- Ensure dimensions remain consistent when the building height or width changes.

**Procedural cable or pipe**

- Expose route, cross-section, thickness, resolution, and end treatment.
- Control tilt and orientation along the route.
- Validate bends and attachment points.

**Surface scatter**

- Expose source assets, density, masks, scale ranges, rotation ranges, and seed.
- Avoid collision with prohibited or reserved regions.
- Preview at final camera scale.

#### AF.12 Simulation Zones and stateful procedural effects

Simulation Zones allow the result of one frame to influence the next. Use them only when the effect genuinely needs stored state over time.

- Establish the input geometry and state data before adding the zone.
- Identify which values are initialized once and which are recalculated each simulation step.
- Keep the geometry and state data consistent between Simulation Input and Simulation Output.
- Build the smallest working simulation first.
- Use the timeline to inspect frame-by-frame behavior from the correct start frame.
- Define the frame range and initial state clearly.
- Use the supported bake controls for repeatable playback where available.
- Re-bake after changing the node network or relevant inputs.
- Save and reopen the project to confirm that the simulation can be reproduced.
- Document whether the result is live procedural simulation, cached simulation, or baked geometry/animation.

#### AF.13 For Each Geometry Element Zones and larger networks

When the installed Blender version supports For Each Geometry Element zones, use them only when each geometry element genuinely needs an independently evaluated operation.

- Identify the element domain being processed.
- Keep per-element operations efficient.
- Avoid using an expensive element-by-element workflow when one vectorized field evaluation can solve the same task.
- Test on a small input before scaling to dense geometry.
- Inspect output count and memory cost.
- Keep the zone's purpose and expected input geometry documented.

#### AF.14 Geometry Nodes for deformation and animation

- Decide whether animation comes from animated inputs, time-dependent fields, simulation state, or deformation of an attached object.
- Use the timeline and frame range intentionally.
- Avoid unstable random values that change every frame unless temporal randomness is required.
- Keep seeds and identifiers stable when instances must preserve identity over time.
- Inspect motion blur and sub-frame behavior if the output requires it.
- Check that curve and mesh deformation does not twist, stretch, or detach at joints and attachment points.
- Bake or convert procedural animation only when required by the target.
- Do not assume that a Geometry Nodes simulation is embedded as a live simulation in GLB or other static interchange formats.

#### AF.15 Debugging and performance review

1. Follow the geometry path from Group Input to Group Output.
2. Inspect each major stage with viewer or inspection tools available in the installed version.
3. Temporarily bypass branches to isolate the stage that causes the error.
4. Confirm geometry types and socket compatibility.
5. Check field domains and selection masks.
6. Verify object and collection references.
7. Check whether a node expects realized geometry or can work with instances.
8. Test random seed stability.
9. Reduce point count and detail while debugging.
10. Remove unnecessary conversions and repeated expensive operations.
11. Keep high-cost details behind optional controls.
12. Save a version before major restructuring.

#### AF.16 Geometry Nodes QA checklist

- The node group has a clear purpose and predictable inputs and outputs.
- Geometry types and fields are used correctly.
- Attribute domains and data types are valid.
- Instances are retained until realization is needed.
- Randomization is stable and art-directed.
- Masks and density transitions behave correctly.
- Exposed controls have useful names and safe ranges.
- The asset works on more than one valid input where intended.
- Simulation zones start, play, bake, and reopen reliably.
- Performance is appropriate for the expected scene size.
- Materials, normals, shading, and export are validated.
- The project preserves the editable node groups and their dependencies.

#### AF.17 Geometry Nodes troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| No output geometry | Missing connection or wrong input type | Trace the geometry path and verify Group Output |
| Field has no visible effect | Wrong domain, selection, or evaluation context | Inspect the domain and field at the consuming node |
| Instances disappear | Invalid source reference or wrong instance workflow | Verify the source object/collection and instance input |
| Later nodes cannot edit an instance | The operation requires realized geometry | Realize only at the stage that needs actual geometry |
| Scatter is uneven | Surface distribution, normals, or mask are unsuitable | Inspect source surface, density mask, and spacing |
| Curve profile twists | Inconsistent tilt, tangent, or normal orientation | Correct curve direction and orientation handling |
| Attributes vanish | A conversion or operation did not preserve the attribute | Re-capture or transfer the attribute after that operation |
| Simulation does not update | Wrong frame start, stale bake, or incomplete zone state | Reset or rebake from the intended start frame |
| Network becomes slow | Too many points, realized instances, or repeated expensive geometry operations | Reduce density, retain instances, and simplify the network |
| Procedural result exports incorrectly | The target format does not preserve the node system | Bake or convert to a supported representation and test re-import |

---

### Appendix AG - Advanced Hair and Fur Dynamics, Attachment, and Animation in Blender (AI-Agent, UI-Only)

> Related (Hair and fur): read Appendix W first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AG.1 Identify the hair representation before editing

Blender supports more than one hair workflow. The AI agent must identify the representation in the project before selecting tools or promising simulation behavior.

| Representation | Typical use | Important distinction |
|---|---|---|
| Modern Hair Curves | New groom workflows, guide curves, interpolation, modern curve sculpting, procedural hair assets | Surface attachment and curve deformation are central; do not assume it has the same physical solver as legacy particle hair |
| Quick Fur / bundled Hair node groups | Fast fur or hair generation using Geometry Nodes assets | Convenient procedural generation; inspect and customize the node group rather than assuming it is a full strand-dynamics solver |
| Legacy Particle Hair | Existing files and hair workflows that use the traditional particle system | Includes its own styling, children, and supported Hair Dynamics workflow |
| Hair cards or mesh strands | Game and real-time assets | Usually require target-specific deformation and shading rather than an offline strand solver |

Before proceeding, inspect the object type, modifiers, particle systems, node groups, surface attachment, and Blender version. Do not combine instructions from different hair representations as if they were one unified system.

#### AG.2 Choose the required motion behavior

Classify the requirement:

- Static groom: hair does not move and only needs a clean render.
- Character-following groom: roots remain attached while the scalp or character deforms.
- Procedural secondary motion: guide curves or curve geometry receive controlled deformation.
- Strand-level physical dynamics: hair responds to inertia, gravity, wind, and collision through a compatible dynamics workflow.
- Fur coat motion: short, dense strands follow body motion with limited visible secondary movement.
- Real-time groom: the representation must be supported by the target engine and should be optimized for runtime.

Do not describe a groom as physically simulated merely because it follows an animated head or is procedurally deformed. State whether the motion is attached, procedurally deformed, hand-animated, or physically simulated.

#### AG.3 Prepare the scalp or emitter surface

1. Use a clean surface mesh with appropriate normals and a valid UV map when required by the Hair Curves attachment workflow.
2. Separate scalp or fur-emitter regions from unrelated geometry.
3. Confirm object transforms and surface alignment.
4. Define hairline, parting, growth direction, density zones, and exclusion areas.
5. Keep scalp geometry stable after curve attachment whenever possible.
6. If the surface topology changes, use the appropriate reattachment workflow and inspect every affected root.
7. Preserve a backup of the attached groom before topology changes.
8. Keep collision proxies separate from render geometry.

#### AG.4 Modern Hair Curves creation and surface attachment

- Create a Hair Curves object using the current Blender curve workflow or the available empty-hair workflow.
- Confirm that the intended scalp or emitter mesh is assigned as the surface object.
- Verify that a suitable surface UV map is available when required by the attachment nodes.
- Use the Hair Curves attachment workflow to bind roots to the intended surface.
- Confirm that curve roots align with surface normals and do not float above or sink into the mesh.
- Use the supported surface deformation workflow when the character mesh is animated.
- Check that the surface and curve object transforms match as required by the attachment setup.
- Inspect attachments before adding interpolation or high-density supporting strands.

When the surface topology has not changed, use the supported deformed-surface reattachment behavior. After topology changes, use the nearest-surface or appropriate reattachment method and inspect the result manually. Reattachment is not a substitute for stable production topology.

#### AG.5 Grooming guides and primary hair shapes

1. Begin with a small number of guide curves.
2. Establish hairline, parting, direction, length, and major clump structure.
3. Work from roots toward tips and check the scalp attachment frequently.
4. Use the curve sculpt tools for adding, combing, moving, trimming, puffing, smoothing, and shaping according to the installed version.
5. Keep the large silhouette correct before increasing density.
6. Build major locks or coat directions first, then add intermediate and fine curves.
7. Use natural variation in length, direction, and curvature.
8. Avoid a uniform helmet-like shell or evenly spaced spikes.
9. Check side and back views as often as the front view.
10. Keep guide curves organized separately from generated or interpolated curves when possible.

#### AG.6 Human hair grooming

- Define the hairline and parting before adding large density.
- Establish primary flow from the scalp, crown, temples, and back of the head.
- Build large locks that match the hairstyle's design.
- Add secondary locks to break up large clumps.
- Add flyaways sparingly and keep them consistent with the style.
- Create believable changes in direction around the crown and hairline.
- Keep roots attached and avoid sudden direction changes at the scalp.
- Check forehead, ears, neck, shoulders, and clothing for intersection.
- For long hair, ensure the silhouette reads from side and back views and test all major head and torso poses.
- For short hair, use controlled clump variation rather than simply increasing density.

#### AG.7 Animal fur and coat grooming

- Study the coat direction, length, density, and regional variation of the species or design.
- Separate short coat, longer tufts, mane, tail, beard, whiskers, and feather-like regions when their behavior differs.
- Follow muscle and body-flow direction rather than distributing curves randomly.
- Use dense short curves for close coat regions and longer guides for mane or tail regions where appropriate.
- Preserve the underlying animal silhouette; fur should support the body form rather than obscure it.
- Keep face, nose, eyelids, paw pads, and other exposed regions clear.
- Use multiple related colors and controlled roughness rather than uniform color noise.
- Test fur at both close-up and full-body camera distances.

#### AG.8 Interpolation, duplication, density, and variation

- Establish clean guide curves before generating supporting curves.
- Use interpolation to create additional curves from the guide groom where the workflow supports it.
- Use surface masks to control where curves are generated.
- Keep density higher only where it contributes to the final image or coat coverage.
- Use stable distribution and seed settings so revisions are predictable.
- Control clumping, length, frizz, noise, and direction as separate artistic parameters.
- Avoid changing guide shapes and density simultaneously while diagnosing a problem.
- Keep viewport and render density separate where supported.
- Inspect root distribution and tip distribution independently.
- Do not use excessive curve counts to conceal a weak guide groom.

#### AG.9 Deformation and character attachment

For modern Hair Curves on an animated character:

1. Confirm that the scalp or head mesh deforms correctly with the rig.
2. Confirm that curve roots remain attached to the intended surface coordinates.
3. Use the supported surface-deformation workflow in the correct modifier and node order.
4. Preserve a rest surface or rest-state reference where the workflow requires it.
5. Check hairline and parting during head rotation, neck bending, and facial movement.
6. Inspect roots near ears, temples, and the back of the head.
7. Review the groom with the final rig, not only with a static scalp.
8. Correct curves that stretch, detach, or slide after deformation.

For particle hair, use the matching particle-hair workflow and confirm the emitter and particle system remain valid after rigging or topology changes.

#### AG.10 Physical hair dynamics with legacy Particle Hair

The traditional Particle Hair system includes a supported Hair Dynamics workflow that uses Blender's physics simulation behavior. Use it only when the project actually uses Particle Hair and the required dynamics are available in the installed Blender version.

- Stabilize the groom and particle paths before enabling dynamics.
- Establish the hair emitter and parent strand shape.
- Enable the supported Hair Dynamics controls for the particle-hair system.
- Tune quality steps, pin or goal behavior, and collision settings in a controlled order.
- Use suitable collision geometry for the head, neck, shoulders, and nearby body regions.
- Keep collision distance small enough to preserve a natural appearance but large enough to prevent penetration.
- Test with a short frame range and restrained movement.
- Inspect jitter, stretching, root detachment, collision penetration, and unexpected hair bunching.
- Bake or cache after motion and collision settings are stable.
- Include any required extra evaluation frame for motion blur according to the installed version's documentation.
- Re-bake after changing the emitter, rig, colliders, frame range, or simulation settings.

Do not apply these particle-hair settings to modern Hair Curves as though they are the same system. If modern Hair Curves are required and the installed version does not expose a compatible strand-level solver for the desired effect, use an explicitly supported alternative such as carefully controlled guide deformation, a compatible legacy hair workflow, or a target-specific simulation pipeline. State the method honestly.

#### AG.11 Procedural secondary motion for modern curves

When strand-level physical dynamics are not available or are unnecessary:

- Use a limited number of guide curves as the motion source.
- Build controlled deformation that responds to head or body movement.
- Keep root positions anchored while allowing greater movement toward the tips where appropriate.
- Use subtle inertia-like lag, controlled waves, or art-directed offsets rather than random motion at every frame.
- Preserve stable identifiers and seeds to avoid temporal flicker.
- Use different secondary-motion intensity for short, stiff hair and long, flexible hair.
- Keep the effect restrained around roots and more visible near loose tips.
- Check that motion does not cause clipping through shoulders, clothing, or the character face.
- Review at normal playback speed and across the full animation range.
- Do not label procedural deformation as a physical solver.

#### AG.12 Collision design and stability

- Use simplified colliders for head, neck, shoulders, chest, and clothing where supported.
- Confirm collision surfaces cover the regions the hair can reach.
- Avoid unnecessarily dense render meshes as dynamic colliders.
- Check collision thickness and offsets against the strand radius.
- Test extreme poses such as head tilt, head turn, shoulder raise, crouch, and torso bend.
- Inspect both outer hair silhouette and internal intersections.
- Use the smallest reliable collider set; too many overlapping colliders can create unstable or difficult-to-diagnose behavior.
- Where the selected system cannot provide suitable collisions, use controlled deformation or adjust the groom to prevent intersections.

#### AG.13 Materials, strand radius, and render quality

- Use a hair-specific shader when supported by the active render engine and Blender version.
- For modern curves, set curve radius and material response consistently with the intended strand scale.
- Tune melanin or direct color controls according to the shader model available.
- Use restrained roughness and color variation.
- Avoid sharp, metallic highlights unless intentionally stylized.
- Keep strand thickness realistic at the final render resolution.
- Check dark hair against bright and dark backgrounds.
- Check pale fur for clipped highlights and loss of separation.
- Inspect denoising for disappearing or flickering strands.
- Use representative render samples before final high-density rendering.
- Confirm that the target render engine supports the selected hair shader and geometry representation.

#### AG.14 Bake, cache, save, and version control

- Keep an editable guide groom and a separate high-density or generated result where possible.
- Save before destructive conversion or applying a generated hair modifier.
- Bake dynamics only after groom, rig, collider, and frame range are stable.
- Re-bake after any change that affects attachment, geometry, animation, collision, or simulation settings.
- Save the project and required cache data together.
- Reopen the project and test representative frames, including the first frame, contact frames, maximum motion, and last frame.
- Keep a versioned backup of the pre-bake and approved groom.
- Document the Blender version and hair representation used.

#### AG.15 Hair and fur export strategy

- For offline Blender rendering, preserve the native groom, node groups, materials, and cache.
- For real-time engines, determine whether the target supports curves, hair cards, meshes, groom assets, or only static geometry.
- Convert or bake only as required by the target pipeline.
- Preserve guide curves and the editable Blender source.
- Test a small representative export before processing the entire character.
- Verify root attachment, strand density, material response, animation, and scale after import.
- Do not assume native Blender Hair Curves, particle hair dynamics, or Geometry Nodes are preserved as editable systems by GLB or another interchange format.

#### AG.16 Hair and fur QA checklist

- Hair representation and Blender version are identified correctly.
- Scalp or emitter surface is valid and attachment data is correct.
- Hairline, parting, and growth direction are intentional.
- Guide curves establish a strong large-scale silhouette.
- Density, clumping, length, radius, and color variation are controlled.
- No unintended bald patches, repeated patterns, floating roots, or detached strands remain.
- Hair does not penetrate the face, ears, neck, shoulders, or clothing in required poses.
- Physical dynamics, when used, are genuinely supported by the chosen representation and have a valid cache.
- Procedural deformation is not mislabeled as physical simulation.
- Render quality preserves fine strands without excessive noise or denoising loss.
- The project reopens with groom, materials, attachment, node groups, and caches intact.

#### AG.17 Hair and fur troubleshooting

| Problem | Likely cause | Corrective action |
|---|---|---|
| Modern curves have no particle dynamics controls | The object uses Hair Curves, not legacy Particle Hair | Use the matching curve deformation workflow or another supported solver |
| Roots detach after topology edits | Stored surface attachment no longer matches the scalp | Reattach using the correct surface workflow and inspect affected roots |
| Curves float above the scalp | Surface object, UV map, or transforms are incorrect | Verify the surface assignment, UV map, and matching transforms |
| Hair follows the head but looks weightless | Only root attachment is active; secondary motion is absent | Add controlled tip deformation or a compatible dynamics workflow |
| Hair jitters in simulation | Unstable cache, insufficient collision quality, or conflicting colliders | Simplify colliders, test a shorter range, and rebake after correction |
| Hair penetrates shoulders | Collision coverage is incomplete or motion exceeds the groom envelope | Improve collision design or adjust the groom and secondary motion |
| Hair looks like a helmet | Guide curves and major clumps are too uniform | Improve parting, silhouette, clump hierarchy, and regional variation |
| Fur looks spiky | Guides are too straight, sparse, or outward-facing | Refine coat direction, curve shape, and density distribution |
| Fine strands disappear | Render size, radius, samples, or denoising are unsuitable | Inspect at final resolution and adjust strand visibility and denoising |
| Groom render is too slow | Excessive supporting curves or complex materials | Reduce generated density and simplify expensive shading |
| Exported groom is missing | Target format does not preserve the native Blender representation | Convert or bake to a target-supported form and verify by re-importing |

---

### Appendix AH - Official Blender Documentation and Version Verification for Appendices AA-AG

The following official Blender Manual topics support the workflows in the advanced appendices. The exact interface names, available assets, and node options must be checked against the Blender version installed in the active project. Do not assume that every feature or add-on has identical packaging or behavior across releases.

- Sculpting and adaptive resolution: https://docs.blender.org/manual/en/5.3/sculpt_paint/sculpting/introduction/adaptive.html
- Voxel and quad remeshing: https://docs.blender.org/manual/en/5.3/modeling/meshes/retopology.html
- Armature properties and motion paths: https://docs.blender.org/manual/en/5.3/animation/armatures/properties/introduction.html
- Inverse Kinematics: https://docs.blender.org/manual/en/5.3/animation/constraints/tracking/ik_solver.html
- Constraints: https://docs.blender.org/manual/en/5.3/animation/constraints/introduction.html
- Motion Paths: https://docs.blender.org/manual/en/5.3/animation/motion_paths.html
- Rigid Body: https://docs.blender.org/manual/en/5.3/physics/rigid_body/introduction.html
- Soft Body: https://docs.blender.org/manual/en/5.3/physics/soft_body/introduction.html
- Force Fields: https://docs.blender.org/manual/en/5.3/physics/forces/force_fields/introduction.html
- Particle Systems: https://docs.blender.org/manual/en/5.3/physics/particles/introduction.html
- Particle Hair: https://docs.blender.org/manual/en/5.3/physics/particles/hair/introduction.html
- Hair Dynamics: https://docs.blender.org/manual/en/5.3/physics/particles/hair/dynamics.html
- Curves Sculpt Mode: https://docs.blender.org/manual/en/5.3/sculpt_paint/curves_sculpting/introduction.html
- Hair Curves attachment: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/hair/utility/attach_hair_curves_to_surface.html
- Geometry Nodes introduction: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/introduction.html
- Geometry Nodes instances: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/instances.html
- Geometry Nodes Simulation Zone: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/simulation/simulation_zone.html



---

### Appendix AI - Expert Production Topology in Blender (AI-Agent, UI-Only)

> Related (Topology and retopology): read Appendix J first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix expands professional topology beyond general rules. It is intended for characters and creatures that must survive sculpt refinement, subdivision, rigging, facial animation, deformation, UV production, baking, and export. The AI must build topology for the asset's actual use rather than pursue a universal polygon count or an arbitrary percentage of quads.

#### AI.1 Identify the topology target before editing

Before creating or changing a mesh, determine:

- Is the asset a deforming character, a static presentation model, a game-ready asset, a film-resolution asset, a 3D-printable object, or a procedural/hard-surface asset?
- Will it use Subdivision Surface, Multiresolution, displacement, shape keys, armature deformation, cloth, or only rigid transforms?
- Is the target renderer Blender Cycles, EEVEE, or an external real-time engine?
- Is the source a clean base mesh, a dense sculpt, a scan, a Boolean-heavy object, or an imported mesh?
- Does the delivery require editable quad topology, low triangle count, clean UVs, watertight geometry, or a specific deformation result?

Do not apply character-topology rules to every asset. A flat static panel can use a different topology from an eyelid, a shoulder, or a soft creature muzzle. Triangles are not automatically errors; they become problems when they create shading, subdivision, deformation, or baking defects. N-gons may be acceptable on stable, planar hard-surface areas, but they are risky on curved, subdivided, animated, or deforming surfaces.

#### AI.2 Establish a clean topology workspace

1. Save a versioned copy before destructive cleanup, remeshing, conversion, or modifier application.
2. Confirm object scale, rotation, origin, symmetry plane, and intended unit scale. Apply transforms when the downstream operation requires it, but preserve a non-destructive source when needed.
3. Separate the high-resolution sculpt or scan from the new retopology object. Name and organize them clearly.
4. Use a dedicated collection for reference/high-poly meshes and another for production topology. Keep the high-poly visible as a guide but unavailable for accidental editing.
5. Set the retopology display so the reference surface can be seen through the new mesh. Use the Retopology overlay or an appropriate X-ray display mode without confusing the two.
6. Enable snapping to the reference surface and confirm the correct target object and face/vertex snapping behavior before building a large area.
7. Use Poly Build, extruded boundary loops, bridge operations, and manual vertex placement as appropriate. Do not rely on automatic remeshing to generate final deformation topology.
8. Use Mirror while building symmetrical anatomy. Check centerline alignment and the merge/clipping behavior before completing both sides.

#### AI.3 Plan edge flow from anatomy and deformation

Edge loops should describe both the visible form and the movement expected during animation. The AI must consider the direction of compression, expansion, sliding, and silhouette change.

**Head and face**

- Build concentric loop families around the eyes. The eyelid loops should follow the actual upper and lower lid margins, not merely form decorative circles around the eye socket.
- Provide sufficient geometry for the upper lid to travel over the eyeball during blinking. The lower lid must also compress and lift without collapsing into a single sharp crease.
- Route loops around the mouth in concentric rings that support lip closure, pursing, smiling, frowning, jaw opening, and cheek movement.
- Treat mouth corners as high-deformation junctions. Avoid placing a high-valence pole directly at a corner or on a major fold line.
- Connect the muzzle, philtrum, nasolabial region, chin, and cheek with deliberate flow. Do not let loops terminate randomly across a moving expression area.
- Model nostril rims and the nose base with loops that support nostril flare and subtle nose movement where the rig requires it.
- Give ears enough local structure for the intended deformation and silhouette, but do not overbuild hidden anatomy without a production reason.
- Keep major poles away from eyelid rims, lip borders, nasolabial folds, and the most visible facial highlight paths.

**Neck, shoulders, and torso**

- Keep neck loops continuous enough to support head turns, nodding, and compression into the shoulders.
- The shoulder is a complex transition between chest, clavicle, deltoid, upper arm, and armpit. Build flow that follows those forms instead of forcing a simple cylinder connection.
- Ensure the armpit has enough topology to compress when the arm lifts and to expand when the arm lowers.
- Add supporting loops around the shoulder region only where they improve the deformation; excessive rings can create pinching and unnecessary density.
- Use torso loops that support bending, twisting, breathing, and abdominal compression. Consider the rib cage and pelvis as distinct volume regions connected by a deformable waist.
- Plan the back and spine region for the expected bending range. Do not place a pole on a strong silhouette or a repeatedly folding region.

**Arms, hands, legs, and feet**

- Plan the elbow with loops on both sides of the joint and additional support on the inner compression side when needed.
- The wrist must transition from forearm volume into the hand without abrupt density changes or a pinched ring.
- Each finger should have continuous longitudinal flow and enough loops around each knuckle for the intended bend. Thumb topology must allow opposition and rotation, not merely hinge-like bending.
- The palm needs topology that fans into the finger bases and supports cupping, spreading, and gripping.
- The hip and groin are multi-directional deformation zones. Build flow that supports leg lift, stride, crouching, and pelvis rotation.
- The knee requires sufficient loops across the front and back to prevent collapse during deep flexion. Test both a straight stance and a deep bend.
- The ankle and foot need a transition that supports foot roll, toe bend, and the arch. Toe loops should follow the intended toe joints.

**Creature-specific regions**

- For muzzles, beaks, horns, hooves, tails, wings, and long ears, orient edge flow according to the actual deformation path and silhouette.
- For a tail, use longitudinal rings with enough cross-sectional resolution to preserve the intended profile and support bending along its length.
- For wings, distinguish a rigid bony or frame-like region from the deforming membrane. The membrane requires orderly flow toward the wing perimeter and attachment points.
- For horns, claws, teeth, and other rigid protrusions, keep the base transition clean and avoid putting a pole on the most visible curvature.

#### AI.4 Pole strategy and edge termination

A pole is a vertex whose connected edge count differs from the regular four-edge quad grid. Poles are part of normal mesh design; the goal is to place and manage them intentionally.

- Use poles to redirect loops where the surface is relatively flat, low-motion, or visually quiet.
- Avoid poles at joints, eyelid borders, lip corners, silhouette peaks, tight curvature transitions, and high-gloss highlight paths.
- Spread multiple poles apart rather than clustering them into a single small patch.
- Avoid abrupt density changes. When edge flow must reduce, transition gradually over a broad area.
- Do not force every loop to continue around the entire character. Terminate or redirect loops in locations where the surface can absorb the topology change without a visible pinch.
- Evaluate poles under Subdivision Surface and under the intended lighting, not only in the flat Edit Mode display.
- A high-valence pole is not automatically invalid, but it needs deliberate placement and shading/deformation tests. Remove it when it produces a star-shaped pinch or breaks a highlight.

#### AI.5 Quad layout, density, and surface quality

- Use quads as the default for organic deforming surfaces and subdivision workflows because they provide predictable loop structure and easier editing.
- Use triangles where they are stable, intentional, and tested. Keep them away from areas that need smooth subdivision or repeated bending.
- Use n-gons only when the surface is planar or when the downstream shading and triangulation have been tested. Do not leave an n-gon across a curved face or deformation zone.
- Match polygon density to silhouette curvature, deformation, surface detail, and camera distance. Do not distribute polygons uniformly merely to satisfy a numerical rule.
- Avoid long, thin quads and abrupt changes in face size. They can create uneven smoothing, difficult UVs, and unpredictable deformation.
- Keep loops reasonably even around circular forms such as eyes, wrists, elbows, knees, and holes.
- Check face orientation and normals regularly. Use Face Orientation display when appropriate and recalculate normals outside only after confirming the mesh is intended to be a closed outward-facing surface.
- Do not confuse smooth shading with good topology. Smooth shading can hide some defects in one view while the mesh still deforms or subdivides badly.

#### AI.6 Hard-surface topology and subdivision control

- Decide whether the object will be controlled by bevels, support loops, crease weights, weighted normals, or a combination.
- Use Bevel modifiers non-destructively for repeated edge treatment when possible. Keep bevel width proportionate to object scale and avoid overlaps at tight corners.
- Use support loops only when the subdivision result needs a controlled transition. Too many support loops create narrow bands, pinches, and dense areas that are difficult to edit.
- Use bevel segments according to the final curvature and render resolution. More segments are not automatically better.
- For Boolean workflows, inspect corners, thin slivers, self-intersections, and face transitions. Do not assume the Boolean result is production-ready.
- Clean Boolean areas with deliberate edge flow where the surface will deform or receive subdivision. For static machined surfaces, use a topology strategy appropriate to the final shading and silhouette.
- Use Weighted Normal or Smooth by Angle workflows only after the actual surface geometry and bevel widths are correct. Normal tools are not a substitute for fixing bad geometry.
- Inspect under broad studio highlights, grazing light, and the intended material. Hard-surface defects often become obvious as broken highlight lines.

#### AI.7 Retopology from a sculpt or scan: production sequence

1. Preserve the high-poly source and establish the final silhouette and major anatomical landmarks.
2. Identify deformation zones before placing the first loops. Mark eye, mouth, shoulder, elbow, wrist, hip, knee, ankle, and any creature-specific joints.
3. Create a low-density base around the largest forms. Avoid detailing small features before the primary proportions and silhouette are correct.
4. Build the major loops manually with snapping and surface projection. Keep the surface target stable.
5. Add local loops for eyes, mouth, nostrils, joints, fingers, toes, and other regions that need deformation or silhouette accuracy.
6. Relax and space the loops while preserving the form. Do not smooth vertices so aggressively that they drift away from the reference.
7. Check the mesh from front, side, top, three-quarter, and close-up views. Confirm that the low-poly surface does not float above or cut into the high-poly reference.
8. Check difficult regions with temporary subdivision and smooth shading.
9. Review the mesh with the expected rig pose range. Add supporting topology only where the test proves it is needed.
10. Only after the topology is approved should the AI move to UVs, baking, rigging, corrective shapes, or export.

#### AI.8 Topology for deformation, shape keys, and facial rigs

- Maintain consistent vertex order and mesh structure when shape keys are required. Topology changes after shape keys are created can invalidate the intended correspondence.
- Create the base mesh and finalize required topology before producing a large set of shape keys.
- Test neutral, extreme, and combined facial expressions. An eye blink should be tested with cheek raise and brow motion; mouth shapes should be tested with jaw opening and smiling/frowning combinations.
- Ensure the mouth cavity, inner lips, teeth, tongue, and eye objects do not intersect visibly during their required motions.
- Use corrective shape keys only after the primary deformation has been tested. Corrective shapes should address a repeatable, identifiable deformation issue rather than conceal a fundamentally poor edge flow.
- For body rigs, test shoulder raise, arm twist, elbow flex, wrist rotation, hip flex, knee flex, ankle roll, and torso twist.
- Inspect volume preservation, silhouette, pinching, candy-wrapper twisting, collapsing folds, and intersections.
- If a mesh only looks good in the rest pose, it is not approved for a deforming character.

#### AI.9 UV, baking, and export implications

- Place UV seams where they are hidden or naturally separated, but do not sacrifice deformation topology just to create a convenient seam.
- Keep UV islands organized, use consistent texel density where appropriate, and check distortion around eyes, mouth, fingers, and joints.
- Before baking, verify high-poly and low-poly alignment, cage coverage, normals, ray distance, and triangulation behavior.
- If the target engine triangulates the mesh, test the triangulated result before the final normal bake or export. Different triangulation can change tangent-space shading.
- Preserve a clean editable Blender source. Keep a separate export-ready object or collection for triangulation, modifier application, and engine-specific preparation.
- Do not apply every modifier automatically. Decide which modifiers must remain editable and which must be evaluated for the target format.

#### AI.10 Topology QA gate

A topology candidate must pass all relevant checks before it is called production-ready:

- Intended use and deformation requirements are documented.
- Silhouette and proportions match the approved reference.
- Major loops follow anatomy and anticipated motion.
- No unintended duplicate, loose, zero-area, internal, or non-manifold geometry remains on a closed character surface.
- Normals and face orientation are consistent.
- Poles are intentional and placed away from critical folds and silhouette areas.
- N-gons and triangles are intentional and tested under subdivision and export.
- Quad density is appropriate to the asset; no rigid universal quad percentage is used as the sole quality test.
- Subdivision, bevel, and normal behavior is clean under representative lighting.
- Rig deformation and combined shape-key tests pass.
- UVs and bake projection are valid for the target pipeline.
- Exported triangulation and shading are verified after re-import where required.

#### AI.11 Topology troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Star-shaped pinch after subdivision | Pole or edge termination in a high-curvature area | Move the pole to a quieter region, redirect loops, and retest subdivision |
| Shoulder collapses when arm is raised | Poor armpit/shoulder transition or insufficient deformation loops | Rebuild the shoulder flow and test the full arm-raise range |
| Mouth corner creases sharply | Loops converge at the corner or there is a pole on the fold | Re-route the lip loops and distribute topology across the cheek/chin transition |
| Elbow or knee forms a hard ridge | Insufficient or badly spaced joint loops | Add or redistribute loops on both sides of the joint and retest deep flexion |
| Long thin quads create shading waves | Uneven density or poorly aligned loops | Relax spacing, redirect flow, and inspect with grazing light |
| Boolean edge looks lumpy | Tiny sliver faces, overlapping bevels, or poor normal control | Clean the transition, simplify local topology, and re-evaluate bevel and normals |
| Retopology floats above sculpt | Wrong snap target, offset, or surface mismatch | Verify the target, snapping mode, and projection offset; inspect close-up |
| Retopology sinks into sculpt | Projection direction or offset is incorrect | Correct projection settings and manually adjust the affected area |
| Normal bake has diagonal artifacts | Triangulation differs or cage rays are invalid | Match triangulation, inspect the cage, and rebake a small test area |
| Character looks good only in neutral pose | Topology has not been deformation-tested | Run the full pose test set and revise the actual failing regions |

---

### Appendix AJ - Complete Professional Character Modeling in Blender (AI-Agent, UI-Only)

> Related (Character modeling): read Appendix M first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix defines a production workflow for building a complete character in Blender, from design brief and references through blockout, sculpt/modeling, clean topology, facial construction, clothing, accessories, polish, and delivery. It is written for an AI agent operating Blender through its interface. It contains no scripts or code; the execution-method rule in SKILL.md still applies.

#### AJ.1 Character brief and production planning

Before modeling, identify and record:

- Character role, personality, age range where relevant, species, style, and visual language.
- Intended presentation: realistic, stylized, cartoon, creature, toy-like, game character, cinematic character, or product mascot.
- Target platform and camera distance. A close-up cinematic face requires different detail and topology from a distant real-time character.
- Required poses, expressions, and animation range.
- Whether the character will be rigged, sculpted only, rendered as a static image, or exported to a game/animation pipeline.
- Required clothing layers, accessories, props, hair, fur, and separate equipment.
- Polygon, texture, material, and performance budgets when supplied by the production brief.
- Required deliverables: editable .blend, high-poly source, production mesh, UVs, materials, rig-ready model, turntable, and target-format export.

Do not invent exact proportions, style constraints, or target budgets when the brief does not provide them. Use a clearly labeled working assumption and keep it easy to revise.

#### AJ.2 Reference gathering and proportion board

- Collect front, side, back, and three-quarter references where available. For a known design, use approved references rather than improvising distinctive design details.
- Include expression references, hand/foot references, clothing construction, and material references when these affect the model.
- Align orthographic references carefully. Confirm camera orientation and character facing direction before using them as image planes.
- Establish a consistent ground plane, origin, height reference, and anatomical landmarks.
- Create a proportion board or a simple blockout with head height, shoulder width, torso length, pelvis height, limb length, and foot length.
- Treat stylized proportions as intentional design choices. Do not force realistic anatomical ratios onto a stylized character.
- Check the silhouette at thumbnail scale before refining details. The character should remain recognizable from its outline and major value masses.

#### AJ.3 Blockout and primary forms

1. Start with simple volumes for the head, rib cage, pelvis, hands, feet, and major limb sections. Keep the first pass intentionally simple.
2. Establish the centerline, overall height, stance, balance, and major negative spaces between limbs and torso.
3. Confirm front, side, back, and three-quarter silhouettes. Correct proportion errors before adding secondary forms.
4. Use symmetry during early development unless asymmetry is part of the design. Keep a clear plan for when symmetry will be removed or made editable.
5. Keep separate components when that makes proportions easier to change. Join or integrate them only when the final surface and deformation strategy is clear.
6. Use primitive-based blockout for hard-surface parts and broad sculpt forms for organic anatomy. The AI should choose the method that gives the best control, not follow a single mandatory technique.
7. Check the model in a neutral, balanced pose. Extreme perspective can hide proportion problems, so use orthographic views for proportion checks.

#### AJ.4 Realistic anatomy and stylized form design

**Head and skull**

- Establish cranial mass, jaw, cheekbones, brow ridge, eye sockets, nose bridge, muzzle or mouth projection, and chin before small details.
- Check the relationship between forehead, midface, jaw, and back of skull in profile.
- Place eyeballs as independent forms early. Eyelids must wrap the eyeball rather than merely sit as flat rings on the face.
- Build the nose from bridge, tip, wings, nostrils, and base planes. Make sure the silhouette reads from side and three-quarter views.
- Keep the jaw and chin mass consistent with the character's intended age, species, and style.
- For stylized characters, simplify anatomy into readable planes and primary shapes while retaining coherent structure.

**Torso and limbs**

- Establish rib cage and pelvis as distinct masses. Connect them through the waist and abdominal region with believable transitions.
- Build shoulders from clavicle, deltoid, chest, and upper-arm relationships. Avoid treating the upper arm as a cylinder simply attached to the torso.
- Check arm length, elbow placement, wrist position, and hand scale in both front and side views.
- Establish pelvis, gluteal mass, thigh, knee, calf, ankle, and foot as linked but distinct forms.
- Use muscle landmarks as form guides, not as arbitrary grooves. Muscle definition should match the character's build and art direction.
- For creatures, define skeletal landmarks and locomotion logic before adding surface anatomy.

**Hands and feet**

- Model the palm as a volume with a natural arch, not as a flat mitten.
- Separate the thumb base from the finger fan so that opposition and gripping are possible.
- Use distinct finger segments and knuckle transitions. Confirm the hand silhouette when relaxed, spread, and gripping.
- Build the foot from heel, arch, ball, toe region, and ankle transition. Ensure it can support the character's stance.
- Stylized hands and feet may simplify joints, but they still need coherent volume and readable articulation if animation is planned.

#### AJ.5 Sculpt-first workflow

Use a sculpt-first route when organic form exploration, anatomy, creature design, or high-frequency surface detail is central.

1. Establish large forms using broad sculpt brushes and a low or moderate sculpt resolution.
2. Work from primary forms to secondary forms to tertiary details. Do not add pores, wrinkles, scales, or microdetail before the silhouette and anatomy are approved.
3. Use symmetry for the initial form pass. Break symmetry deliberately for character-specific asymmetry, not through accidental brush drift.
4. Choose Voxel Remesh when the mesh needs uniform sculptable topology and the current topology is not important. Understand that voxel remeshing does not create final deformation topology.
5. Use Dyntopo selectively when local adaptive detail is valuable. Watch for irregular density and unnecessary mesh growth.
6. Use Multiresolution when preserving a subdivision-based level structure is important and the base mesh is suitable.
7. Keep a saved checkpoint before each major remesh, resample, or destructive operation.
8. Frequently inspect the sculpt with neutral material and simple lighting. Strong materials and dramatic light can hide anatomy problems.
9. Use Face Sets or masks to isolate regions when working across complex anatomy or overlapping forms.
10. Before detail sculpting, confirm that the character reads correctly at final camera distance.

#### AJ.6 Polygon modeling and hybrid workflow

Use polygon modeling when the character needs precise topology, hard-surface components, predictable subdivision, or a directly rig-ready base.

- Build primary forms with clean loops and controlled Subdivision Surface behavior.
- Use Mirror for symmetrical construction and verify the center seam.
- Use proportional editing and loop placement for shape refinement while maintaining a clear edge-flow plan.
- Use separate objects for eyes, teeth, tongue, claws, horns, armor plates, mechanical joints, and other parts when that improves editing or rigging.
- Integrate geometry only when a continuous surface is needed. Avoid joining unrelated parts merely to reduce object count.
- Use Bevel and Weighted Normal workflows for hard-surface components, but verify the result under the intended lighting.
- Maintain a non-destructive modifier stack until the design and topology are approved.

#### AJ.7 Face construction for production characters

- Establish the eye sockets and eyeballs before final eyelids. The lids should follow the eyeball curvature with enough clearance for blinking.
- Define upper and lower eyelid margins. Add supporting geometry where lids must roll, compress, or meet.
- Model the mouth opening as a cavity when the character needs speech or expressions. Include inner mouth surfaces, gums, teeth, and tongue as separate controllable elements where appropriate.
- Ensure lips have thickness and a clear upper/lower border. A flat painted line is insufficient for close-up facial animation.
- Model cheek, nose, jaw, and chin transitions as continuous forms. Avoid arbitrary seams that interrupt expression folds.
- Check the face at rest, blink, closed-mouth smile, open-mouth smile, jaw open, frown, and wide vowel-like shapes if speech is required.
- For facial animation, plan topology and object separation together. Teeth, tongue, eyes, eyelids, and mouth cavity must move coherently.
- Use separate eye objects when appropriate and verify the eye material, cornea, iris, and pupil remain visually correct under the intended lighting.

#### AJ.8 Clothing and layered garments

- Decide whether each garment is a separate shell, a fitted layer, a simulated cloth object, or a rigid accessory.
- Build a clean garment base before adding seams, folds, stitching, buttons, zippers, straps, or decorative details.
- Avoid visible intersections between body and clothing in the intended pose range. Use thickness only where physically or visually needed.
- Use Solidify for controlled shell thickness when appropriate, but inspect open borders and corners.
- Use cloth simulation for garments that must drape dynamically. For tailored garments, use modeling and art-directed folds where simulation is unnecessary or too unstable.
- Establish garment topology around shoulders, elbows, waist, hips, knees, cuffs, and other bending zones.
- Keep garment seams and material boundaries aligned with the design. Avoid arbitrary seams that cause UV or shading problems.
- For layered clothing, test contact and intersection between inner and outer garments in extreme poses.
- Model straps, belts, collars, cuffs, and rigid trims as separate pieces when that provides better control.

#### AJ.9 Hair, fur, and accessories as character components

- Choose the hair representation according to the character's target: modern Hair Curves for groomable strand workflows, legacy particle hair for compatible existing projects, mesh-based hair clumps for stylized forms, or hair cards for real-time targets.
- Keep the scalp or emitter surface separate and clearly identified. Plan the hairline, parting, sideburns, eyebrows, eyelashes, and facial hair as distinct regions.
- For furred characters, define coat direction and regional length before density. Use body anatomy to guide growth direction.
- Use separate accessories for jewelry, glasses, armor, bags, weapons-free props, and clothing hardware where appropriate. Ensure each accessory has a clear attachment point and does not float.
- Keep accessories from intersecting the body in the required pose range. Use parent relationships, armature weights, or constraints according to the intended behavior.
- See Appendix AL for specialized Hair and Fur production.

#### AJ.10 Surface refinement and detail hierarchy

- Work from primary silhouette to large anatomy planes, then secondary folds and structures, then tertiary texture.
- Use sculpted details only where they contribute at the final render distance.
- For skin, distinguish broad forms, expression folds, and fine surface texture. Do not use noise as a substitute for anatomical structure.
- For stylized skin, control plane breaks and form transitions rather than adding realistic pores by default.
- For creature skin, scales, feathers, plates, or organic patterns, follow the underlying surface flow and avoid obvious repeated tiling.
- Use displacement, bump, or normal details only when their scale and resolution match the shot and renderer.
- Keep high-poly detail separate from low-poly production topology when baking or exporting.

#### AJ.11 Materials, UVs, and character readability

- Assign temporary neutral materials during modeling so that shape and topology can be judged independently of final shading.
- Create material regions that correspond to actual surface differences, not arbitrary polygon selections.
- Plan UVs according to the final texture workflow. Face, hands, and visible costume regions may require more texel density than hidden surfaces.
- Inspect UV distortion around the eyes, mouth, fingers, garment seams, and curved accessories.
- Test skin, cloth, leather, metal, plastic, and hair materials under neutral and final lighting.
- Avoid using extreme roughness, metallic, subsurface, or bump values to conceal poor modeling.
- Verify that the character's face and silhouette remain readable under the intended lighting and camera.

#### AJ.12 Rig-ready modeling requirements

- Finalize vertex order and topology before creating shape keys and production rig weights.
- Keep the body mesh organized for expected deformation. Use separate mesh objects only where the design or rig benefits from them.
- Ensure joints have enough supporting topology without excessive density.
- Avoid internal faces and accidental overlaps where they could affect deformation, simulation, or export.
- Confirm the character's neutral pose and rest transforms before rigging.
- Keep the model's origin, scale, and axis conventions consistent with the planned rig and export pipeline.
- Reserve enough space for eye movement, jaw motion, clothing deformation, and hair attachment.
- Do not merge the body, clothing, teeth, eyes, and accessories into one mesh unless the target pipeline specifically requires it.

#### AJ.13 Character modeling review and approval gates

**Gate 1 - Design and silhouette**

- Character matches the approved design brief and reference set.
- Proportions and negative spaces read clearly in orthographic and three-quarter views.
- The model is recognizable at thumbnail scale.

**Gate 2 - Primary anatomy and construction**

- Major volumes are coherent from all sides.
- Head, torso, pelvis, limbs, hands, and feet are proportionally consistent.
- Separate objects and integrated surfaces are intentional.

**Gate 3 - Secondary forms and face**

- Facial features are correctly positioned and have sufficient volume.
- Clothing and accessories fit the body and remain aligned.
- No obvious silhouette lumps, intersections, or unsupported forms remain.

**Gate 4 - Production topology**

- Topology is appropriate for the target use and deformation.
- Subdivision and shading are clean.
- UV and baking requirements are achievable.

**Gate 5 - Rig and pose readiness**

- Neutral/rest pose is consistent.
- Joint topology and object attachments support the planned rig.
- Test poses do not expose major intersections or collapses.

**Gate 6 - Final delivery**

- Editable source, production mesh, materials, textures, and required exports are organized.
- Names and collections are understandable.
- The file opens cleanly and representative frames render correctly.

#### AJ.14 Character modeling troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Character looks convincing from front but wrong in profile | Blockout was not checked in side view | Return to primary forms and correct depth, skull, jaw, torso, and limb placement |
| Face looks flat or mask-like | Eye sockets, cheek planes, nose projection, or jaw transition lack volume | Rebuild primary facial planes before adding small detail |
| Hands look like mittens | Palm, thumb base, finger roots, and joints are not clearly separated | Rework the palm arch, thumb opposition, and finger articulation |
| Feet do not support the stance | Heel, arch, toe ball, and ankle relationship is unclear | Rebuild the foot silhouette and test weight-bearing poses |
| Clothing floats away from body | Shell offset, normals, or fit are inconsistent | Correct garment base, thickness, and contact in multiple poses |
| Clothing intersects during bending | Topology or garment clearance is insufficient | Test extreme poses and refine garment topology or simulation setup |
| Character appears over-detailed but still weak | Tertiary detail was added before primary form approval | Remove or hide detail and correct silhouette and anatomy first |
| Subdivision destroys facial features | Base loops do not support the intended shape | Rebuild the local edge flow and add deliberate support topology |
| Rigging is difficult despite clean-looking mesh | Mesh was not designed around deformation zones | Revisit shoulder, elbow, wrist, hip, knee, and neck topology |

---

### Appendix AK - Professional Particle Systems and Procedural Effects in Blender (AI-Agent, UI-Only)

> Related (Particles): read Appendix S first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix covers both Blender's legacy Particle System and current Geometry Nodes approaches. They are related but are not the same system. The AI must identify which system an existing project uses before changing it, and must not describe a Geometry Nodes point simulation as a legacy Particle System or vice versa.

#### AK.1 Choose the correct particle workflow

| Requirement | Preferred Blender workflow | Important distinction |
|---|---|---|
| Maintain an existing .blend that uses Particle Properties | Legacy Emitter Particle System | Preserve its existing settings and compatibility unless migration is requested |
| Work with an existing legacy hair particle groom | Legacy Hair Particle System | Treat it as a legacy hair workflow; do not confuse it with modern Hair Curves |
| Build controllable procedural distributions and repeated geometry | Geometry Nodes | Use points, instances, attributes, and node-based controls |
| Build animated point effects with a reusable node setup | Geometry Nodes Simulation Zone where appropriate | Simulation state, baking, and stable identifiers must be managed |
| Create large numbers of render instances | Geometry Nodes instancing or an appropriate legacy instancing workflow | Avoid realizing geometry unless individual mesh data is needed |
| Create a real-time engine effect | Target-specific particles, instances, or baked geometry | Verify what the destination format and engine can preserve |

Use the legacy system when compatibility with an established project or an existing particle-specific feature is required. Prefer Geometry Nodes for new procedural systems when it provides the required behavior and the target project supports it.

#### AK.2 Legacy Emitter Particle System: setup workflow

1. Select the intended emitter mesh and confirm its normals, transforms, surface area, and scale.
2. Add or select a Particle System in Particle Properties. Confirm that its type is Emitter.
3. Establish the frame range and the intended emission window before tuning the effect.
4. Set the emission count, start/end frames, and particle lifetime according to the shot duration. Keep the first test short and low-density.
5. Choose the emission source and distribution method. Compare vertex, face, and volume-based emission according to the visual requirement.
6. Tune initial velocity and emitter velocity inheritance. Confirm whether particles should move outward, follow the object's motion, or use a custom direction.
7. Set gravity and field weights deliberately. Do not compensate for an incorrect emitter orientation by adding arbitrary force values.
8. Add rotation only when the particle representation needs directional orientation. Verify the selected orientation axis against the object's local axes.
9. Choose the render representation: halo/point-like appearance where supported, object instance, or collection instance. Confirm the instanced object's origin, scale, rotation, and material.
10. Preview in solid/material preview and render a low-cost sample before increasing particle count or render quality.

#### AK.3 Emission, timing, distribution, and lifetime

- Emission count controls the total number of particles emitted over the defined interval, not necessarily the number visible in one frame.
- Start and End determine the emission window. Lifetime determines how long each particle remains active.
- Random distribution can create natural variation, but excessive randomness produces noisy or uneven patterns.
- Face-based distribution is generally useful when particles must originate across a surface. Vertex-based distribution can reveal the underlying mesh density if the emitter is not evenly distributed.
- Volume emission is appropriate for effects that originate inside an enclosed volume, provided the emitter is a suitable closed mesh.
- Use a deterministic seed or stable distribution when visual consistency between revisions matters.
- Check whether animated emitter deformation should influence emission direction and particle velocity.
- If emission must start or stop exactly on a shot frame, verify the frame range and preview the first, middle, and final emission frames.
- Do not confuse particle lifetime with the overall simulation cache range; both must cover the required shot.

#### AK.4 Particle motion and physics controls

- Use initial velocity for the main direction and magnitude of motion. Use gravity for the expected world-space fall direction.
- Use drag and damping to control how quickly particles lose motion, where supported by the selected legacy physics mode.
- Use force fields such as Wind, Turbulence, Vortex, or Curve Guide only when they serve a defined motion goal.
- Introduce one influence at a time during diagnosis. Multiple overlapping force fields make cause-and-effect difficult to understand.
- Use particle size, random size, and rotation variation to break repetition without making the system visually chaotic.
- For collisions, ensure collider geometry and collision settings are appropriate to the scale and speed of the particles.
- For particles that must follow a path, use a supported path/guide workflow and verify orientation and velocity behavior.
- For flock-like motion, identify whether Boids behavior is appropriate and test its goal, avoidance, and state behavior with a small population first.
- Do not assume that every force field affects every particle system in exactly the same way. Confirm field weights and the selected physics mode.

#### AK.5 Rendering particles as objects and collections

- Prepare instanced objects with clean origins, applied or intentionally preserved transforms, consistent scale, and correct orientation.
- Use simple low-poly instances for dense effects. High-detail geometry multiplied thousands of times can make the scene unmanageable.
- Use collection instancing for varied particle sets where appropriate. Keep the collection organized and avoid unintended camera/light/utility objects inside the instance source collection.
- Use object and collection instances to create stones, leaves, debris, seeds, snow-like pieces, floating motes, and other non-hazardous scene elements.
- Keep materials shared when possible. Unique material copies per instance can increase memory use and complicate revisions.
- Verify whether particle object rotation follows the particle velocity, emitter normal, or object local axis.
- Check bounding boxes and instance origins. A badly placed origin can make every particle appear offset or rotate around an unexpected pivot.
- Use render visibility and viewport display controls to keep editing responsive while retaining the final render appearance.

#### AK.6 Children, interpolation, and controlled variation

- Use Children when a smaller parent simulation should drive a larger visible population.
- Choose Simple or Interpolated child behavior according to whether the children need to originate from parent positions or fill the surface between parents.
- Use child length, radius, clump, roughness, and size variation where exposed by the active system.
- Keep child count appropriate to camera distance and final resolution. Excessive children can increase render cost without improving visible quality.
- Inspect the distribution from the final camera and from close-up views. A system that looks even from above may show gaps from a low camera angle.
- Use parent visibility intentionally when child particles are enabled. Verify that the parent particles are not accidentally rendered on top of the children.

#### AK.7 Geometry Nodes particle workflow

For new procedural point systems, treat Geometry Nodes as a procedural geometry pipeline rather than a replacement label for the legacy Particle System.

1. Create a dedicated emitter object or use a geometry input that represents the intended emission surface or volume.
2. Establish point distribution using an appropriate point-generation or distribution node. Decide whether the effect needs random, density-weighted, uniform, vertex-based, or volume-based placement.
3. Control the distribution with surface attributes, vertex groups, named attributes, material regions, or masks as appropriate.
4. Use stable IDs and controlled random seeds when particles must remain in consistent locations between frames or revisions.
5. Set point position, rotation, scale, and any custom attributes before instancing geometry.
6. Use Instance on Points for efficient repeated geometry. Keep instances unrealized unless later operations require actual mesh components.
7. Build variation from a small, approved set of source instances. Avoid unbounded random scaling that damages the design or clips other scene objects.
8. Separate viewport preview density from final render density where the node design allows it.
9. Use Simulation Zone only when the effect requires persistent state or frame-to-frame behavior. A static distribution does not need a simulation zone.
10. Bake or cache the simulation when appropriate, then test playback from the start frame and after reopening the project.

#### AK.8 Geometry Nodes motion and simulated effects

- Plan the effect as stages: spawn/distribute, initialize attributes, update motion, apply forces, handle boundaries/collision where supported, and render/instance.
- Keep stable point identity when particles must persist across frames. Unstable point ordering can cause instance flicker or identity changes.
- Use time-dependent noise or controlled variation only when temporal continuity is acceptable.
- Use velocity and direction attributes consistently. Do not mix local-space and world-space values without converting the intended coordinate space.
- Use scene scale and simulation time steps appropriate to the effect. A tiny-scale scene with huge forces or a large-scale scene with very small values can behave unexpectedly.
- Keep the simulation preview simple. Delay complex instanced geometry until the motion is correct.
- Inspect the effect with the final camera, frame rate, and shutter/motion-blur settings.
- Prefer baked or cached results for final rendering when recalculation would be expensive or nondeterministic.
- If a required collision or solver behavior is not available in the active Geometry Nodes system, state the limitation and select a supported alternative instead of pretending the node setup performs a full physical simulation.

#### AK.9 Practical effect recipes and design goals

**Dust and floating motes**

- Use a broad, low-density distribution with subtle size and speed variation.
- Keep motion slow and restrained; avoid identical trajectories.
- Use depth layering so particles do not all occupy one plane.
- Use opacity, emission, or shader response appropriate to the scene and renderer.

**Falling leaves or light debris**

- Vary initial orientation, size, rotation, and fall speed.
- Use gentle wind or turbulence where appropriate.
- Ensure instances have a meaningful pivot and their local up/forward axes are consistent.
- Check collisions or ground contact if the effect requires believable interaction.

**Surface scattering such as grass, stones, or repeated props**

- Use surface masks and density attributes to control where instances appear.
- Exclude paths, roads, hidden regions, and areas close to other geometry.
- Vary scale and rotation within art-directed bounds.
- Use distance-based density reduction or camera-aware optimization when the scene is large.

**Magic-like visual particles and abstract motion graphics**

- Use a clear motion path, controlled emission window, and layered particle sizes.
- Separate core points from secondary sparkle elements.
- Keep glow and compositing effects out of the particle motion diagnosis stage.
- Check that the effect supports the subject rather than obscuring it.

#### AK.10 Performance, caching, and reproducibility

- Begin with low particle count, simple instances, and reduced preview quality.
- Increase one performance variable at a time: count, child count, segments, object complexity, simulation quality, or render samples.
- Use viewport display reduction when available; do not judge final density from a reduced viewport preview alone.
- Use the correct cache range. The cache must include every frame that will be rendered, plus any required extra evaluation frame for motion blur where the selected system requires it.
- Save the project before baking. Store external cache files in a stable project-relative location when possible.
- Re-bake after changing emission, emitter geometry, force fields, collision objects, frame range, or relevant simulation settings.
- Reopen the project and verify that the cache and required assets are present.
- Record the Blender version, system type, frame range, seed, and important settings in the project notes.
- Do not claim that a simulation is deterministic until it has been tested across playback, bake, save, reopen, and render.

#### AK.11 Particle QA checklist

- The AI has identified legacy Particle System versus Geometry Nodes.
- Emitter geometry, coordinate space, transforms, and emission region are correct.
- Frame range, emission window, lifetime, and cache range are consistent.
- Motion direction, force fields, collision behavior, and orientation are visually correct.
- Distribution is stable and has no unwanted clumping, bald gaps, or flicker.
- Instance object/collection origin, scale, material, and axis are correct.
- Viewport preview and final render density are both checked.
- Performance is acceptable at the required frame range and camera distance.
- The project reopens with the required cache and dependencies intact.

#### AK.12 Particle troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| No particles appear | Wrong frame range, emission disabled, wrong system type, or invalid emitter | Verify system type, emission interval, visibility, and emitter object |
| Particles appear at unexpected locations | Wrong distribution source, emitter normals, or coordinate assumptions | Inspect source mode, surface orientation, transforms, and point distribution |
| Particles move in the wrong direction | Initial velocity axis or instance local axis is inconsistent | Verify emitter direction, orientation axis, and velocity inheritance |
| Particle count seems lower than expected | Lifetime, emission window, or viewport display reduction | Inspect active count over time and compare viewport versus render settings |
| Instanced objects lie sideways | Source object's local axes or particle orientation setting is wrong | Correct source orientation or the particle rotation mapping |
| Particles flicker between frames | Unstable random seed, point identity, or changing topology | Use stable IDs/seeds and stable emitter geometry |
| Simulation changes after editing force fields | Cache did not fully invalidate or was not rebaked | Clear the cache and bake again after final settings are set |
| Geometry Nodes instances are too heavy | Too many realized instances or overly complex source geometry | Keep instances unrealized and simplify the source assets |
| Distribution has visible bands | Emitter topology or sampling density is uneven | Use a better distribution method or improve the emitter surface |
| Child particles look too uniform | Insufficient variation or unsuitable child mode | Adjust distribution and art-directed child variation |
| Simulation does not survive reopening | Cache path or external assets are missing | Use a stable cache location, save, reopen, and verify dependencies |

---

### Appendix AL - Advanced Hair and Fur Production in Blender: Grooming, Dynamics, and Delivery (AI-Agent, UI-Only)

> Related (Hair and fur): read Appendix W first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

This appendix unifies professional grooming and simulation guidance while clearly separating modern Hair Curves, legacy Particle Hair, stylized mesh clumps, and real-time hair cards. The AI must identify the representation and Blender version before editing or simulating hair. The term “hair simulation” must not be used to describe simple static grooming or procedural deformation that has not been physically simulated.

#### AL.1 Choose a hair representation deliberately

| Representation | Best use | Advantages | Limitations and cautions |
|---|---|---|---|
| Modern Hair Curves / Empty Hair object | New Blender-native human hair, fur, and groom workflows | Dedicated curve sculpting, surface attachment, procedural generation, node-based grooming | Exact tools and dynamics depend on Blender version; some simulation features are experimental |
| Legacy Hair Particle System | Existing projects and backward-compatible particle hair workflows | Established particle-hair settings, children, particle editing in older workflows, legacy hair dynamics | Older workflow; some editing paths are deprecated; do not treat it as modern Hair Curves |
| Mesh clumps / curve-based stylized forms | Stylized characters, graphic shapes, broad locks, simple fur tufts | Predictable silhouette, easy art direction, straightforward rigging as objects | Not individual strand grooming; can look blocky without careful layering |
| Hair cards | Real-time characters and game assets | Efficient render-time representation, predictable engine performance | Requires card layout, alpha texture work, and target-engine validation |
| Instanced geometry strands | Grass, bristles, feathers, stylized whiskers, and special-purpose strands | Clear geometry control and material flexibility | Dense geometry can become expensive; use only where justified |

For a new Blender-native groom, prefer modern Hair Curves when the installed Blender version supports the required features. Preserve legacy systems when editing an established file unless the user explicitly requests conversion. For real-time export, choose the representation supported by the destination engine rather than assuming native Blender curves will remain editable after export.

#### AL.2 Version and feature verification

- Read the Blender version displayed in the application before choosing menus, node names, or simulation features.
- In Blender 5.3 documentation, Curves Sculpt Mode is the modern grooming workflow, and the older hair Particle Edit workflow is documented as deprecated in favor of the newer Empty Hair object and its Sculpt Mode.
- The modern Hair Dynamics node in Geometry Nodes is documented as experimental in Blender 5.3. Do not treat it as a universally stable production solver. Confirm that it exists in the installed build, inspect its current inputs, test a short simulation, and disclose experimental status in the project notes.
- Legacy Particle Hair Dynamics remains a separate system with its own controls and cloth-based dynamics workflow. Never apply its settings to modern Hair Curves.
- If the active version differs from 5.3, verify the exact current interface and feature status. Do not assume node names, assets, panels, or behavior are unchanged.
- If a documented feature is unavailable in the installed build, do not invent a substitute control. Offer a supported alternative such as guide deformation, a compatible legacy workflow, or target-specific baking.

#### AL.3 Scalp and emitter preparation

1. Create or identify a dedicated scalp/emitter surface. It should follow the head closely and cover only the intended hair-bearing region.
2. Separate scalp regions where growth direction, density, length, or material behavior differs significantly: top, sides, back, hairline, sideburns, eyebrows, eyelashes, beard, and other facial hair.
3. Check surface normals, applied or intentionally preserved transforms, and consistent scale.
4. Ensure the scalp has a suitable UV map when required by modern Hair Curves generation/interpolation tools.
5. Avoid overlapping scalp surfaces and hidden duplicate faces that can produce unstable attachment.
6. Plan the hairline and parting before adding large numbers of curves. A believable hairline is a design feature, not a random edge boundary.
7. Define growth direction for each region. Hair should emerge from the scalp in a coherent direction and transition smoothly across region boundaries.
8. For fur, define coat direction, length, density, and undercoat/guard-hair hierarchy according to the body region and species design.

#### AL.4 Modern Hair Curves: create and attach

- Add an Empty Hair object or use the modern Hair Curves workflow available in the active version.
- Assign the correct surface object and verify that curve roots attach to the intended scalp or fur surface.
- Use the surface attachment and UV requirements appropriate to the chosen generation workflow.
- Begin with a small number of guide curves. Do not generate dense interpolated hair before the guide direction and silhouette are approved.
- Use the current Curves Sculpt Mode tools to add, delete, comb, grow, shrink, puff, smooth, or otherwise shape curves according to the available toolset.
- Confirm the surface assignment before using brushes that depend on the surface. Some curve sculpt tools require a valid surface target.
- Inspect roots at close range. Roots must sit on the surface, follow the skin direction, and remain attached under deformation.
- Where topology changes on the surface, recognize that stored attachment data may no longer correspond correctly. Reattach or snap roots using the correct modern surface workflow and inspect the result.
- Keep guide curves editable. Use generated or interpolated density as a downstream result rather than treating every generated strand as a manually groomed guide.

#### AL.5 Guide-based grooming and density generation

- Establish the primary silhouette with guide curves before refining individual strands.
- Groom in coherent regions: crown, front hairline, part, temples, sides, back, nape, and facial hair as separate passes.
- Use guide curves to establish length, sweep, curl, wave, parting, and clump direction.
- Use Interpolate Hair Curves when a set of guide curves should define a denser groom across the surface. Confirm the resting-surface behavior when generation is combined with later surface deformation.
- Use Duplicate Hair Curves for simpler duplication workflows where that is more efficient than interpolation.
- Use Generate Hair Curves when curves must be generated procedurally from a surface rather than interpolated from existing guides.
- Use guide density and distribution controls to avoid overcrowding the hairline, part, and temple regions.
- Do not increase strand count to hide a weak silhouette. Fix the guide layout and clump structure first.
- Build a hierarchy of large locks, medium clumps, and fine flyaway strands. The large clumps must read clearly before the fine layer is added.
- Preserve variation in length and direction while avoiding random noise that destroys the hairstyle design.

#### AL.6 Human hair grooming standards

- Define a clear parting line or intentional no-part hairstyle. The hair should grow away from the scalp in a plausible direction.
- Establish the main mass and silhouette at a distance before creating fine strand detail.
- Create distinct front, crown, side, and back flow. Avoid the appearance of a single uniform cap.
- Use clumping to form readable locks while retaining fine separation at the tips.
- Use controlled frizz and flyaways sparingly. Flyaways should support the hairstyle and lighting, not create a fuzzy outline everywhere.
- Keep hairline density and transition natural. Avoid a mechanically straight hairline unless the design calls for it.
- For curly hair, create curl structure at the guide level and then generate supporting strands. Random waviness is not a substitute for coherent curl forms.
- For braids, twists, ponytails, and buns, plan the main structural forms first and add secondary strands only after the silhouette is approved.
- For facial hair, use separate grooming regions and account for mouth movement, jaw shape, and neck motion.
- Check the hairstyle from front, side, back, three-quarter, top, and close-up views.

#### AL.7 Animal fur and coat grooming standards

- Separate short undercoat, medium coat, and long guard-hair regions where the design requires them.
- Define growth direction from anatomy: muzzle, cheeks, ears, neck, chest, back, belly, limbs, tail, and paws may need distinct directions.
- Use shorter and denser fur around close-fitting regions and longer strands where the species/design calls for a flowing coat.
- Avoid uniform strand length across the entire animal unless the art direction is intentionally stylized.
- Shape fur around joints so that bending does not create hard clumps or large gaps.
- Preserve the animal's silhouette. At a distance, the coat should read as a coherent mass; close up, individual strands should add detail without destroying that mass.
- Add whiskers, eyelashes, brows, mane, tail tufts, or feather-like elements as distinct systems when that simplifies control.
- Keep fur from covering important facial landmarks, eye visibility, mouth articulation, or paw contacts.
- Use density masks and region boundaries to prevent fur growth on pads, nails, eyes, mouth interiors, and other non-furred surfaces.

#### AL.8 Clumping, smoothing, frizz, and strand variation

- Use Clump Hair Curves or equivalent available nodes to gather nearby curves around designated guide curves. Adjust strength and shape so the effect matches from root to tip.
- Use tip spread and clump offsets to prevent perfect convergence and repetitive bundles.
- Use smoothing to remove accidental kinks and uneven control-point spacing. Preserve the intended natural curl and avoid over-smoothing all strands into parallel lines.
- Use frizz/noise deformation at a restrained level and scale it according to the length and type of hair.
- Vary length, direction, radius, and clump size by region rather than applying identical random values everywhere.
- Keep roots stable and avoid moving the attachment point while refining the tips unless a root-position change is intentional.
- Inspect the groom under multiple lighting directions. Groom defects can be hidden by a single rim light or dark material.

#### AL.9 Rigging and surface attachment

- Decide whether the scalp surface is part of the head mesh or a separate fitted surface. Keep attachment ownership clear.
- Parent or bind the scalp and hair to the intended head/character rig using a method supported by the chosen representation.
- Confirm that hair roots follow head deformation while strands retain the intended secondary movement.
- For hair that crosses the neck or shoulders, plan contact and collision behavior for those regions.
- Test head turns, nods, tilts, jaw motion, shoulder raises, and torso bends before committing to a final groom.
- If the scalp topology changes after attachment, verify and repair surface attachment. Do not assume roots will remain valid after remeshing or retopology.
- Use separate systems for rigid accessories such as clips, pins, beads, or bands when their motion should differ from the strands.

#### AL.10 Hair dynamics: choose the correct simulation method

**Modern Hair Curves dynamics**

- In Blender 5.3, the Hair Dynamics Geometry Nodes asset provides Animation and Physics behavior. Animation mode follows the motion of the attached surface; Physics mode simulates curves as flexible thin rods attached to the surface.
- The documented implementation uses an XPBD Solver and common structural constraints/effectors such as gravity, damping, and surface collision.
- The documentation marks this modern physics feature as experimental. Test it on a short frame range with a low-density groom before depending on it for final shots.
- Keep the groom's rest shape clean; the guide curve shape defines the natural resting state.
- Use appropriate collision geometry for the scalp and nearby body regions. Test head, neck, and shoulder contact.
- Increase simulation quality only after the basic attachment and motion are stable.
- If the installed version does not expose a compatible Hair Dynamics asset or solver, do not claim that a standard Hair Curves object has physical strand dynamics by default.

**Legacy Particle Hair dynamics**

- Use this path only when the project actually contains a legacy Hair Particle System or backward compatibility requires it.
- Enable the legacy Hair Dynamics controls and inspect its quality, pin-goal, and collision settings in the active version.
- Treat the legacy solver and its particle cache separately from modern Hair Curves.
- Test a short motion before increasing quality or density.
- Bake only after the emitter, rig, colliders, frame range, and motion are stable.

**Art-directed secondary motion**

- When physical dynamics are unavailable or unnecessary, use controlled guide deformation or a supported animation workflow.
- Keep roots anchored and allow greater motion toward the tips where appropriate.
- Create delayed, damped follow-through that reflects hair length and stiffness.
- Use restrained waves or offset motion rather than independent random movement on every strand.
- State clearly that this is procedural or art-directed motion, not a physical solver.

#### AL.11 Collision and stability design

- Use simplified collision surfaces for scalp, head, neck, shoulders, chest, and clothing as required by the shot.
- Cover every region the hair may contact. A scalp-only collider will not prevent shoulder or clothing penetration.
- Keep collision geometry stable and avoid unnecessary high-density colliders.
- Match collision thickness and offsets to the strand radius and scene scale.
- Test extreme poses: head turn, head tilt, chin down, shoulder raise, crouch, torso twist, and rapid movement.
- Inspect roots, mid-length sections, and tips separately. Roots can remain attached while tips clip through another surface.
- Avoid excessive overlap between colliders that may cause jitter or unstable response.
- If the selected solver cannot provide reliable collision, adjust the groom envelope or use controlled art direction rather than presenting an unreliable simulation as solved.

#### AL.12 Materials and shading for hair and fur

- Select a hair-specific shader appropriate to the active render engine and Blender version. In Cycles, use the supported hair BSDF or Principled Hair workflow where available.
- Confirm whether the active engine supports the selected hair shader and representation. Do not assume identical appearance between Cycles and EEVEE.
- Tune melanin/color, roughness, and specular response according to the intended hair type and light size.
- Use subtle color variation along strands and between clumps. Avoid noisy per-strand color changes that make the groom look synthetic.
- Use strand radius consistently with the character scale and final render resolution.
- For fur, separate broad coat color from fine strand variation. Preserve enough value contrast to read the animal's form.
- Check dark hair against both bright and dark backgrounds. Check light fur for clipped highlights and loss of strand separation.
- Avoid using excessive metallic response or unnaturally sharp highlights unless the design is intentionally stylized.
- Inspect denoising behavior; extremely fine strands may disappear or flicker when the render is denoised.

#### AL.13 Rendering and performance

- Begin with guide-only or low-density preview. Add interpolated/generated curves only after the groom design is approved.
- Use render density appropriate to camera distance and output resolution.
- Keep a separate low-cost viewport preview where the workflow permits.
- Check strand visibility at final pixel size. A strand that is thinner than a pixel may shimmer, disappear, or produce noise.
- Use motion blur only after checking that the strand geometry and cache support it. Follow the active version's requirements for extra evaluation frames.
- Increase samples and render quality only after the lighting, material, and groom are stable.
- Use a representative close-up and full-body camera. A groom may look attractive close-up but distort the character silhouette at distance.
- Monitor memory and render time. Too many generated curves, excessive curve points, complex shader graphs, and unnecessary modifiers can make grooming impractical.

#### AL.14 Real-time and interchange delivery

- Confirm the target platform's hair representation before conversion: native curves, groom asset, hair cards, meshes, or static geometry.
- Create hair cards when the destination engine requires them. Organize cards in directional layers and preserve the hairstyle's major clumps and silhouette.
- Use alpha textures and normal/tangent conventions appropriate to the target engine. Test transparency sorting and shadow behavior.
- Keep editable guide curves and the native Blender groom as the source of truth.
- Convert or realize hair only when needed. Preserve a non-converted source collection.
- Test a small representative export first. Verify root attachment, orientation, scale, material, transparency, animation, and performance after re-import.
- Do not assume GLB, FBX, or another interchange format preserves Blender's native Hair Curves, Particle Hair dynamics, Geometry Nodes, or simulation caches as editable systems.

#### AL.15 Hair and fur QA checklist

- Blender version and hair representation are identified.
- Scalp/emitter surface, UV requirements, normals, and transforms are valid.
- Hairline, parting, regional growth direction, and silhouette are intentional.
- Guide curves establish the shape before density generation.
- Clump size, density, length, radius, and variation are controlled by region.
- Roots remain attached after character deformation.
- Hair does not penetrate face, ears, neck, shoulders, or clothing in required poses.
- Physical dynamics are only claimed when a supported solver is actually active and tested.
- Experimental dynamics are identified as experimental in the project notes.
- Render quality preserves strand separation without excessive noise or denoising loss.
- Cache, node groups, materials, and external dependencies survive save and reopen.
- Exported representation is tested in the target application or engine.

#### AL.16 Hair and fur troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Curves do not attach to scalp | Surface object or UV map is missing/incorrect | Assign the correct surface and verify the UV requirements of the generation workflow |
| Roots detach after topology edits | Stored attachment no longer matches the changed surface | Reattach or snap roots to the updated surface and inspect the full hairline |
| Hair floats above the scalp | Incorrect surface, transforms, or attachment data | Verify scalp geometry, transforms, and attachment settings |
| Hair looks like a helmet | Too few guide directions, uniform clumps, or missing silhouette layers | Refine the hairline, parting, crown flow, and large-to-small clump hierarchy |
| Hair looks noisy and tangled | Excessive random frizz or inconsistent guide direction | Reduce random deformation and rebuild coherent regional flow |
| Fur looks spiky | Guides are too straight, sparse, or point away from the coat direction | Refine guide shapes and regional growth direction; increase density only after guides are correct |
| Hair has bald patches | Uneven surface distribution or guide interpolation gaps | Inspect scalp region, UVs, guide spacing, and density masks |
| Hair clips through shoulders | Incomplete colliders or motion exceeds the groom envelope | Add or improve body colliders, adjust motion, or refine the groom shape |
| Hair jitters in modern dynamics | Experimental solver, unstable setup, or collision conflict | Reduce test complexity, simplify colliders, check solver settings, and rebake after correction |
| Legacy hair controls are missing | Object uses modern Hair Curves rather than Particle Hair | Use the correct modern curve workflow; do not look for legacy particle controls |
| Particle Edit Mode is unavailable for new hair | The legacy hair editing workflow is deprecated in the active version | Use the Empty Hair object and Curves Sculpt Mode where supported |
| Fine strands disappear in render | Strand radius, pixel size, denoising, or sample quality is unsuitable | Inspect at final resolution and adjust radius, samples, and denoising conservatively |
| Exported hair is missing | Target format does not preserve the native Blender hair representation | Convert or bake to a target-supported form and verify by re-importing |

---

### Appendix AM - Official Blender References and Version-Specific Notes for AI-AJ-AL

The following official Blender documentation is the primary reference for the workflows in these appendices. The Blender 5.3 documentation is used as the baseline where version-specific behavior is mentioned. The AI must still inspect the version installed in the active project and verify exact interface labels and feature availability before operating.

- Blender release history and current stable releases: https://www.blender.org/download/releases/
- Blender 5.3 release notes: https://www.blender.org/releases/5-3/
- Professional retopology and remeshing: https://docs.blender.org/manual/en/5.3/modeling/meshes/retopology.html
- Mesh cleanup: https://docs.blender.org/manual/en/5.3/modeling/meshes/editing/mesh/cleanup.html
- Modern Curves Sculpt Mode: https://docs.blender.org/manual/en/5.3/sculpt_paint/curves_sculpting/introduction.html
- Hair Curves generation: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/hair/generation/generate_hair_curves.html
- Hair Curves interpolation: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/hair/generation/interpolate_hair_curves.html
- Hair Curves dynamics: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/simulation/hair_dynamics.html
- XPBD Solver: https://docs.blender.org/manual/en/5.3/modeling/geometry_nodes/simulation/xpbd_solver.html
- Legacy particle system introduction: https://docs.blender.org/manual/en/5.3/physics/particles/introduction.html
- Legacy emitter particle cache: https://docs.blender.org/manual/en/5.3/physics/particles/emitter/cache.html
- Legacy particle children: https://docs.blender.org/manual/en/5.3/physics/particles/emitter/children.html
- Legacy Hair Particle introduction: https://docs.blender.org/manual/en/5.3/physics/particles/hair/introduction.html
- Legacy Hair Particle dynamics: https://docs.blender.org/manual/en/5.3/physics/particles/hair/dynamics.html
- Particle Edit Mode status and workflow notes: https://docs.blender.org/manual/en/5.3/physics/particles/mode.html

Version-sensitive rules:

1. Never assume that the legacy Particle System and Geometry Nodes are the same system.
2. Never assume that legacy Particle Hair and modern Hair Curves use the same editing or dynamics controls.
3. Treat Geometry Nodes Hair Dynamics as experimental where the Blender 5.3 documentation labels it experimental. Verify newer release status before relying on it.
4. Use Voxel Remesh for sculpt workflow preparation when appropriate, not as final deformation topology.
5. Automatic quad remeshing is a starting point, not a guarantee of production deformation topology.
6. Keep UI navigation and feature references consistent with the installed Blender version. When the version is unknown, inspect it first and avoid version-specific claims.
7. These appendices are educational and UI-oriented. They must not be expanded with scripts or code unless the user explicitly changes that requirement.

---

### Appendix AN - Mandatory Latest-Stable Blender Version Policy (Highest Priority)

This policy takes precedence over every older version number, target-version statement, example, interface label, workflow note, and documentation link elsewhere in this skill.

1. **Use the newest official stable Blender release available when the work is actually performed.** Do not treat the version number written in this skill, in an older appendix, in a sample project, or in a remembered workflow as the required version.
2. Before beginning a new Blender task, check the official Blender download and release pages to identify the newest stable release. Prefer the official Blender website and official release notes. Do not infer the newest version from a third-party download page, an old tutorial, or a cached version number.
3. Distinguish release channels:
   - Stable release: the default choice for new work.
   - LTS release: a valid alternative when the user, studio pipeline, add-ons, hardware, or production-delivery requirements prioritize long-term maintenance and compatibility. Explain the trade-off and do not silently substitute an older LTS for the newest stable release.
   - Alpha, beta, daily build, experimental branch, or early-access build: not the default for production. Use only when the user specifically requests testing or a feature is unavailable in stable; clearly identify the instability and protect production files.
4. Check the version actually running in the user's Blender environment before giving exact interface navigation or relying on a version-dependent feature. A release page tells the AI what is current; it does not prove which version is installed on the user's computer.
5. If the task environment can be updated, use the newest stable release that is compatible with the operating system and hardware. If it cannot be updated, continue only with features supported by the installed version, clearly state the limitation, and never claim that a newer feature is available in the older installation.
6. If the latest stable version changes after this skill is written, follow the newer release. This instruction is intentionally dynamic and must not be replaced with a permanently hard-coded version number.
7. Treat older version-specific references in this skill—including Blender 5.3 documentation links and descriptions—as historical or illustrative references only. Re-check the current manual and release notes before relying on them. Update menu names, node availability, simulation behavior, file-format support, and defaults to match the active release.
8. For any operation that depends on a new feature, verify all of the following before instructing the user or building a scene: the feature exists in the active stable release; its status is stable or explicitly experimental; its prerequisites are met; its limitations are understood; and the resulting file can be reopened in the intended environment.
9. Do not sacrifice project compatibility merely to use a newer feature. For an existing production, check the file's origin version, add-ons, render engine, simulation caches, linked assets, and delivery target. Preserve a safe copy before upgrading. When necessary, keep the production file in its compatible version and create a separate upgraded copy for testing.
10. Never claim that Blender is updated, installed, opened, or used unless that action was actually completed and verified.

**Current-release reference at the time this appendix was authored:** on 21 December 2026, the official Blender release pages identify Blender 5.3.1 (released 8 December 2026) as the current stable release, while Blender 5.2 LTS remains an actively maintained LTS branch. This is a dated reference, not a permanent version target. The AI must re-check the official release page each time this skill is used.

Official version sources:
- Blender downloads: https://www.blender.org/download/
- Blender release history: https://www.blender.org/download/releases/
- Blender active releases and LTS information: https://www.blender.org/releases/

---

### Appendix AO - Professional Architectural Visualization in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AO.1 Purpose, scope, and final quality target

Architectural Visualization (ArchViz) is the production of clear, credible, visually compelling images or animations of buildings and spaces. The objective is not merely to create a room that looks attractive. The scene must communicate the architecture, spatial organization, materials, lighting, scale, construction logic, and intended atmosphere without introducing misleading geometry or visual defects.

Use Blender for architectural modeling, material authoring, lighting, cameras, environment design, rendering, compositing, animation, and presentation. When the source is a CAD or BIM project, treat Blender as the visualization and presentation stage unless the project explicitly requires Blender-based design modeling. Do not represent a Blender visualization as a certified construction document, structural analysis, or code-compliance assessment.

Identify the intended output before modeling: still image, panoramic image, walkthrough, turntable, interactive asset, design-review render, or marketing animation. Output type determines model detail, camera plan, texture resolution, render settings, and optimization strategy.

#### AO.2 Brief, references, constraints, and project planning

- Extract the building type, design intent, location/climate, target audience, architectural style, time of day, season, required views, and delivery format.
- Collect floor plans, elevations, sections, reflected ceiling plans, site plans, material schedules, door/window schedules, furniture references, and high-quality photographs where available.
- Separate confirmed design information from assumptions. Mark uncertain dimensions, unavailable elevations, inferred wall build-ups, and substituted finishes as estimates.
- Build a reference board for architecture, interior styling, material appearance, landscaping, furniture, lighting mood, and camera composition.
- Establish a view list before production. A typical package may need an exterior hero view, entrance view, street/context view, interior overview, key-room views, and selected detail views.
- Define the required level of detail by camera distance. Do not model hidden construction details that cannot affect the final output unless they are needed for close-up views, reflections, shadows, or animation.
- Confirm branding, copyright, and asset-license constraints for furniture, vegetation, people, vehicles, HDRIs, and textures.

#### AO.3 Units, scale, axes, and architectural accuracy

- Establish a consistent real-world unit convention at the beginning of the project. Use metric or imperial units according to the source documentation and delivery requirements; do not mix unit systems without explicit conversion.
- Confirm the scene scale with at least one known dimension, such as a door opening, structural grid spacing, room width, or overall building dimension.
- Keep the vertical axis and project orientation consistent. Record the building front, north direction, site origin, and level datum where these affect sunlight, camera placement, or coordination.
- Model wall thickness, floor build-up, parapets, slabs, reveals, frames, and glazing with plausible dimensions rather than relying on single infinitely thin planes.
- Preserve the difference between finished floor level, structural slab level, ceiling level, and roof level when those distinctions matter to the design.
- Check stair rise/run rhythm, guardrail height, door clearance, window sill height, room proportions, and furniture scale against references. Flag uncertain values instead of inventing architectural certainty.
- Use reference dimensions as constraints. Do not use camera perspective alone to judge whether a building is correctly proportioned.

#### AO.4 Importing CAD, BIM, and external architectural data

- Identify the source format and its limitations before importing. Common project handoffs may include DWG/DXF, IFC, OBJ, FBX, glTF, USD, or intermediary mesh formats; actual support depends on the active Blender release and installed extensions.
- Inspect the source model in its authoring application when possible. Remove duplicate floors, hidden design options, distant survey points, redundant annotations, and irrelevant categories before export.
- Request a clean export with a known unit scale, origin, axis convention, object separation, and material assignment strategy.
- Import a small representative test first. Verify scale, orientation, normals, object hierarchy, material slots, texture paths, and naming before importing the full project.
- Large BIM imports may contain excessive object counts and highly detailed building components. Organize by level, discipline, building element, or view purpose. Keep a clean source collection and a separate visualization collection.
- Preserve semantic separation where useful: walls, floors, ceilings, glazing, frames, doors, stairs, railings, furniture, site elements, and planting should not be merged into one unmanageable mesh.
- When the imported geometry is unsuitable for shading or rendering, create clean visualization geometry while retaining the original source as a hidden or linked reference.
- Never imply that Blender preserves all BIM metadata or parametric behavior after import. Verify what survives the chosen exchange format.

#### AO.5 Architectural blockout and building massing

- Begin with the site boundary, building footprint, floor plates, principal wall volumes, roof masses, major voids, courtyards, balconies, terraces, and circulation zones.
- Use simple materials and orthographic or controlled perspective views to evaluate massing before adding detail.
- Compare every major elevation against drawings and references. Check overall height, floor-to-floor spacing, roof line, façade rhythm, opening proportions, and building footprint.
- Keep building levels aligned and use repeated reference objects or guides to expose inconsistent heights.
- Confirm that windows and doors are placed from the actual façade layout, not distributed decoratively without regard to the architecture.
- Do not detail a massing model until its footprint, proportions, openings, and major architectural relationships are approved.

#### AO.6 Walls, floors, slabs, ceilings, openings, and assemblies

- Choose a modeling approach that suits the building: separate wall solids, modular wall panels, layered assemblies, or a controlled combination.
- Model walls with credible thickness and properly resolved corners, returns, reveals, and junctions. Avoid coincident surfaces and overlapping coplanar faces.
- Model floor slabs, finish layers, thresholds, skirtings, ceiling voids, bulkheads, and roof edges where visible or required by lighting and shadows.
- Create door and window openings with clean geometry. Use non-destructive Boolean workflows where appropriate, then inspect bevels, normals, shading, and topology.
- Treat frames, mullions, glazing, gaskets, handles, and hardware as distinct components when their scale, material, or reflections matter.
- Model stair flights, landings, nosings, handrails, balusters, and guardrails with consistent dimensions and continuous transitions.
- Use bevels intentionally. Real architectural edges are rarely mathematically perfect, but excessive bevel width makes walls and frames look soft or toy-like.
- Verify corners and intersections in close-up renders. Small gaps, light leaks, z-fighting, and intersecting trim are common quality defects.

#### AO.7 Interior architecture and furniture layout

- Establish the room shell before furnishings: wall boundaries, floor, ceiling, openings, circulation, built-ins, and major fixed elements.
- Use furniture dimensions that reflect real-world scale. Verify seating height, table height, counter height, bed size, appliance dimensions, and circulation clearances.
- Keep furniture aligned to architectural intent. Check door swings, cabinet access, window operation clearances, and walking paths.
- Use modular components for repeated cabinetry, shelving, doors, panels, and lighting fixtures.
- Separate hero furniture and visible details from distant set dressing. Allocate geometry and texture resolution according to camera visibility.
- Avoid overcrowding. The furniture must clarify the room's use and scale rather than obscure the architecture.
- For built-in furniture, check contact with walls, floor, skirting, ceiling, and adjacent cabinetry. Avoid unrealistic floating gaps unless the design calls for them.

#### AO.8 Façade systems, glazing, and exterior assemblies

- Break façades into a clear system: structural grid, opaque wall zones, windows, doors, shading devices, balconies, screens, cladding, and parapets.
- Use consistent module spacing and alignment. Inspect horizontal and vertical datums across corners and floor transitions.
- Give glazing credible thickness or a layered construction where close-up views require it. Model frames and mullions at a scale supported by reference material.
- Tune glass according to the intended appearance and render engine. Consider reflection, transmission, roughness, tint, interior visibility, and the contrast between exterior reflections and interior exposure.
- Prevent glass surfaces from becoming uniformly mirror-like or perfectly transparent. Real glass appearance depends on view angle, environment, thickness, coatings, and lighting.
- Use blinds, curtains, interior geometry, and reflected environment strategically to avoid empty black windows or implausible see-through façades.
- Model cladding joints, panel reveals, expansion gaps, and material transitions only to the level visible from the chosen cameras.

#### AO.9 Architectural detailing and modular asset systems

- Build reusable collections for doors, windows, railings, luminaires, furniture, façade modules, vegetation, signage, and common construction details.
- Name assets and variants by function, size, and finish. Keep original masters separate from placed instances.
- Use linked duplicates or instancing for repeated objects when edits should propagate and memory efficiency matters.
- Use Geometry Nodes or arrays for repeated façade fins, louvers, tiles, structural bays, balusters, paving, and modular planting. Expose useful controls and keep the node group understandable.
- Avoid procedural repetition that looks mechanically uniform. Introduce controlled variation in rotation, dimensions, material, and spacing while respecting architectural alignment.
- Use bevels, weighted normals, smoothing, and support geometry consistently. Check that thin architectural details do not disappear at final image resolution.

#### AO.10 Site modeling, terrain, roads, and landscape integration

- Establish the site boundary, ground elevation, access routes, paths, parking, retaining walls, steps, ramps, planting zones, and neighboring context.
- Use terrain geometry with a density appropriate to camera distance and silhouette complexity. Do not use a dense sculpted terrain where a simple controlled surface is sufficient.
- Add terrain transitions around foundations, steps, curbs, drainage channels, and retaining walls so buildings do not appear to float or sink.
- Design roads and paths with believable widths, slopes, curbs, surface transitions, and junctions.
- Use vegetation to reinforce climate, site scale, and architectural intent. Match tree species, density, and canopy size to the visual setting.
- Treat neighboring buildings and distant context as composition elements. Their level of detail should support the building without competing with it.
- Check the building-ground contact from all exterior cameras and look for unwanted gaps or terrain intersections.

#### AO.11 Materials, UVs, and physically plausible surfaces

- Build material families for concrete, plaster, brick, stone, timber, metal, roofing, asphalt, ceramic, glass, fabric, and painted finishes.
- Use measured or reference-based color and roughness where possible. Avoid choosing materials from color alone; surface response is equally important.
- Use physically plausible roughness, normal detail, bump, displacement, and subtle variation. A procedural texture should match the real scale of the material, not merely look detailed in a close-up preview.
- UV unwrap assets when texture direction, scale, seams, labels, or high-quality baked maps require it. Keep wood grain, brick courses, tiles, and panels aligned to their real construction direction.
- Use triplanar or object-based mapping only when appropriate and verify seam behavior at corners and curved objects.
- Add dirt, edge wear, water stains, and age only where environmental exposure and design intent support them. Avoid uniform grunge overlays across every surface.
- Use displacement sparingly and test render cost, silhouette, shadow behavior, and geometry requirements in the active engine.
- Keep material names meaningful and provide a shared material library for repeated project finishes.

#### AO.12 Natural and artificial lighting strategy

- Decide whether the scene is daylight, overcast, sunset, night, or mixed interior lighting before placing fixtures.
- For sun studies, align the sun direction with project north, location, date, and time when those values are known. State assumptions when exact geographic data is unavailable.
- Use HDRI as an environmental source where appropriate, but do not let an HDRI replace the design of key, fill, accent, and practical lights in a controlled interior.
- Balance window exposure with interior luminaires. Watch for blown windows, crushed interior shadows, and inconsistent color temperatures.
- Select light size, distance, intensity, and color according to the physical role of each source. Large area lights create broad soft sources; small sources create sharper highlights and shadows.
- Avoid excessive light energy used to compensate for poor material values or incorrect exposure.
- Check daylight penetration, indirect illumination, corner darkness, color bleed, and shadow softness in representative views.
- Compare Cycles and EEVEE behavior in the active Blender release. Do not assume identical light transport, transparency, volume, or shadow behavior between engines.

#### AO.13 Camera, composition, and architectural perspective

- Choose camera height and focal length to communicate the space without distorting architectural proportions.
- Use vertical perspective correction or an appropriate camera shift where available in the active version. Keep vertical lines intentional and avoid extreme wide-angle distortion.
- Use architectural grids, leading lines, framing, foreground elements, and controlled depth to guide attention.
- Avoid clipping building corners, furniture edges, fixtures, and important site elements. Leave enough breathing room around the subject.
- For interiors, ensure the camera position is physically plausible and does not pass through walls or furniture. Check what is visible through windows and openings.
- Use multiple cameras for different communication goals: overall spatial understanding, human-scale experience, material detail, and exterior context.
- Establish a consistent camera set so a multi-image presentation feels like one coherent project.

#### AO.14 People, vehicles, planting, and scene storytelling

- Add human figures only when they clarify scale, circulation, or intended use. Keep poses, scale, shadows, and contact with the ground credible.
- Use people and vehicles with appropriate asset licenses and consistent detail level. Avoid low-quality cutout assets in otherwise photorealistic scenes.
- Match vegetation to the climate and architectural style. Vary species, size, age, health, and planting density with intent.
- Keep foreground, midground, and background layers distinct. Do not let props distract from the building's principal design features.
- Use lighting, reflections, and visible interior activity to make the scene feel occupied without unnecessary clutter.

#### AO.15 Cycles, EEVEE, render settings, and image quality

- Select the render engine according to the current release, target hardware, required effects, interactivity, and final quality. Verify engine-specific capabilities rather than relying on older tutorials.
- Begin with low-cost preview settings to lock composition, exposure, material balance, and lighting.
- Increase sampling, denoising quality, ray effects, shadow quality, transparency settings, and resolution only after the scene is stable.
- Check glossy interiors, window reflections, fine vegetation, thin railings, glass, and indirect lighting for noise or artifacts.
- Use render regions or representative crops to resolve difficult material and lighting problems before full-resolution output.
- Render a test at final resolution before delivery. A viewport preview is not a substitute for checking the final rendered image.
- Keep separate preview and final quality presets using the current release's available settings.

#### AO.16 Interior and exterior animation walkthroughs

- Plan the route and camera motion before creating animation. The walkthrough must reveal the architecture naturally and avoid abrupt turns or passing through geometry.
- Use smooth camera motion with controlled acceleration and deceleration. Avoid unnecessary camera shake, extreme speed, and constant rotation.
- Check eye height, field of view, door passage, stair transitions, and visibility at every turn.
- Animate doors, curtains, lights, elevators, vehicles, vegetation, or people only when they improve the story or user requirement.
- Ensure animated objects have stable transforms, motion blur behavior, and collision-free paths.
- Use proxy assets and simplified viewport display for heavy vegetation or furniture collections.
- Render a low-resolution preview of the entire camera path to inspect pacing before final output.

#### AO.17 Compositing, presentation, and delivery

- Use compositing for restrained color adjustment, contrast, glare, lens effects, atmospheric depth, and output preparation. Do not hide geometry or lighting defects with post-processing.
- Maintain a consistent color-management transform and exposure across the presentation set.
- Deliver the requested stills, animation, panoramas, or real-time assets at agreed resolution, aspect ratio, frame rate, and color format.
- Pack or organize external textures, HDRIs, linked assets, fonts, and dependencies according to the handoff requirement.
- Save a clean native Blender project with organized collections, cameras, lights, materials, and clearly named render outputs.
- If a real-time engine is the target, test exported geometry, materials, UVs, lightmaps, normals, scale, and texture paths in that target environment.

#### AO.18 Architectural QA checklist

- Project brief, reference set, camera list, unit convention, and assumptions are documented.
- Overall building footprint, height, floor levels, openings, and major dimensions match verified references.
- Imported CAD/BIM geometry is organized and its scale and orientation are verified.
- Walls, floors, ceilings, windows, frames, stairs, and façade details have clean intersections and no obvious light leaks.
- Furniture and people communicate realistic scale and circulation.
- Materials have correct scale, UV direction, roughness, and surface response.
- Interior and exterior lighting are coherent with the selected time and weather.
- Cameras communicate the architecture without accidental distortion or clipping.
- Final-resolution renders have been inspected for noise, artifacts, aliasing, moiré, z-fighting, and texture repetition.
- Project dependencies are available and the file reopens correctly.

#### AO.19 Architectural visualization troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Building looks incorrectly proportioned | Wrong unit scale, unverified dimensions, or camera distortion | Verify a known dimension, review elevations, and correct camera settings |
| Imported CAD appears tiny or enormous | Unit or import-scale mismatch | Confirm source units and use a measured reference object before scaling the full model |
| Interior looks flat | Weak light direction, uniform materials, or poor exposure | Establish a key-light direction, improve material response, and rebalance exposure |
| Windows appear black | Missing interior, incorrect glass response, or exposure imbalance | Add appropriate interior context, inspect transmission/reflection, and rebalance the scene |
| Walls show light leaks | Gaps, thin surfaces, overlapping geometry, or incorrect normals | Inspect junctions, wall thickness, normals, and light paths |
| Repeated façade looks artificial | Perfectly uniform procedural repetition | Add restrained, design-consistent variation while preserving the architectural grid |
| Vegetation overwhelms the building | Excessive density, scale, or contrast | Reduce visual competition and prioritize the architectural focal point |
| Render is too noisy | Difficult indirect light, glossy surfaces, volumes, or insufficient samples | Isolate the source, optimize lighting/materials, then raise quality selectively |
| Walkthrough clips through objects | Poor camera path or insufficient spatial review | Preview the entire route and adjust camera path and eye height |

---

### Appendix AP - Professional Environment Creation and World Building in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AP.1 Scope and environment-production goals

Environment Creation is the design and construction of coherent natural, urban, industrial, fantasy, or science-fiction spaces. A professional environment is more than a collection of assets: terrain, architecture, vegetation, weather, lighting, scale, composition, and visual storytelling must support one another.

Determine whether the environment is for a still render, animation, cinematic sequence, game/real-time scene, virtual production, or an exploratory world-building exercise. That choice defines asset density, texture resolution, level of detail, visibility management, and export strategy.

#### AP.2 World brief, reference collection, and visual direction

- Define geographic or fictional setting, climate, season, time of day, elevation, weather, biome, historical period, and story purpose.
- Collect broad landscape references and close-up references for terrain, rock strata, soil, plants, water, architecture, and atmospheric conditions.
- Establish a color script with primary, secondary, and accent colors. Keep the environment palette coherent across foreground, midground, and background.
- Define the main focal point, player/viewer path, sightlines, landmarks, and major negative spaces.
- Separate real-world references from stylized interpretation. Do not mix incompatible vegetation, geology, architecture, or weather without a deliberate art direction.
- Determine the expected camera distance and screen coverage for every major asset.

#### AP.3 Establish scale, terrain bounds, and world coordinates

- Define the environment's real or intended scale before sculpting. Use known human-scale references such as doors, vehicles, rocks, trees, and paths.
- Establish a clear world origin, ground level, north or primary orientation, and terrain extents.
- Divide large worlds into manageable tiles, sectors, or streaming regions when required by memory or real-time constraints.
- Keep terrain resolution proportional to the smallest feature visible in the final camera. Excessive terrain density increases editing and render cost without improving distant silhouettes.
- Use separate control geometry for cliffs, shorelines, roads, rivers, and building pads when a single terrain mesh cannot provide reliable control.
- Check slope continuity, terrain intersections, and transition zones before placing detailed assets.

#### AP.4 Terrain construction methods

- Choose between manual mesh modeling, Sculpt Mode, displacement, height-field workflows, Geometry Nodes, imported terrain, or a hybrid approach.
- Use broad primary forms first: mountain ranges, hills, valleys, plateaus, basins, ridgelines, coastlines, and drainage direction.
- Establish secondary forms such as ridges, gullies, terraces, erosion channels, rock shelves, and rolling transitions.
- Add tertiary detail—cracks, gravel, small stones, soil breakup, and micro-relief—only after the primary silhouette reads correctly.
- Use sculpting brushes with a clear hierarchy. Avoid random noise as a substitute for geological structure.
- Use displacement maps for surface detail when they provide adequate control and the active render engine supports the required level of displacement.
- Keep the terrain's overall silhouette readable from the target camera. A detailed terrain that has a weak large-scale shape is not a successful environment.

#### AP.5 Geological logic and rock formation

- Match rock shape, layering, fracture direction, color, and scale to the intended geology or art direction.
- Build large cliff and boulder silhouettes before smaller rock scatter.
- Use material transitions to explain changes in rock type, moisture, sediment, exposure, and age.
- Place talus, scree, debris, and fallen rocks in plausible relationships to slopes and cliff faces.
- Avoid uniform rock distribution and identical scale. Use controlled groups and distinct silhouette families.
- For stylized worlds, maintain a deliberate shape language: angular, rounded, layered, exaggerated, or simplified forms.
- Check rock intersections, floating stones, repeated instances, and unnatural orientation from both hero and distant cameras.

#### AP.6 Roads, paths, rivers, coastlines, and traversal

- Design route networks with a clear hierarchy: primary roads, secondary paths, service paths, footpaths, bridges, and trail connections.
- Follow terrain contours when appropriate. Avoid implausible abrupt slope changes or roads that cut through terrain without retaining structures.
- Build roads and paths as controlled curves or modular strips with correct width, shoulder, edge, and surface profile.
- Design rivers from source to outlet with consistent flow direction, banks, bends, width changes, and terrain integration.
- Use separate water surfaces and banks where they require different materials, displacement, or animation.
- For coastlines, create believable transitions among terrain, wet sand, dry sand, rock, foam, and water depth.
- Verify that bridges, culverts, stairs, retaining walls, and crossings connect cleanly to the terrain.

#### AP.7 Biome planning and ecological organization

- Divide the environment into logical biomes or vegetation zones based on elevation, slope, moisture, sunlight, soil, and design intent.
- Establish rules for vegetation type, density, scale, and distribution before scattering assets.
- Use different species and growth forms for canopy, understory, shrubs, grasses, moss, ground cover, and dead vegetation.
- Keep species and density transitions gradual unless a clear ecological or designed boundary exists.
- Do not scatter plants uniformly across cliffs, roads, water, building pads, or other unsuitable regions.
- Use masks derived from slope, altitude, proximity, vertex groups, painted attributes, or procedural fields to control distribution.
- Respect the difference between an ecologically plausible biome and a stylized decorative landscape. The intended style should guide every placement decision.

#### AP.8 Procedural vegetation and Geometry Nodes

- Build a reusable asset library of trees, shrubs, grasses, flowers, rocks, logs, debris, and ground-cover clusters.
- Organize source assets by species/type, size, age, health, season, and detail tier.
- Use Geometry Nodes or other supported instancing workflows to distribute assets along surfaces, curves, masks, and defined regions.
- Expose artist controls for density, scale range, rotation, tilt, random seed, biome mask, slope limit, height range, and exclusion zones where appropriate.
- Align vegetation to terrain normals while limiting extreme tilt. Trees and tall plants should not follow steep slopes without a deliberate reason.
- Use grouped clusters and species relationships to avoid the appearance of independent random objects.
- Vary silhouette and color at the cluster level as well as the individual-instance level.
- Preserve non-destructive source assets and do not realize all instances prematurely. Realize geometry only when required by deformation, export, or a downstream operation.
- Test the node system on a small patch before distributing it across the full world.

#### AP.9 Tree, forest, and ground-cover composition

- Create a clear canopy-height hierarchy and avoid placing every tree at identical height and spacing.
- Use foreground trees to frame cameras, midground trees to establish density, and background silhouettes to create depth.
- Design forest edges, clearings, paths, understory, and fallen vegetation as intentional compositions.
- Add species variation that reflects the climate and setting. Avoid mixing visually incompatible plant species simply to increase variety.
- Prevent roots and trunks from floating above terrain or sinking implausibly into the ground.
- Keep leaf cards, branch geometry, and foliage density appropriate to the camera distance and rendering method.
- Check wind animation and motion consistency when vegetation is animated. Do not let each plant move with an unrelated phase or direction unless the effect is intentionally chaotic.

#### AP.10 Water, snow, ice, mud, and environmental surfaces

- Define water depth, shoreline, transparency, reflection, roughness, color absorption, surface motion, and foam according to the scene scale and style.
- Use a separate shallow-water treatment where the viewer can see the bottom or submerged terrain.
- Create snow accumulation according to surface orientation, shelter, wind exposure, and the shape of the object rather than applying a uniform white material.
- Distinguish ice from snow through transparency, internal structure, roughness, and edge behavior.
- Build mud, wet soil, and puddles with coherent transitions among dry, damp, and saturated regions.
- Use procedural masks and texture variation carefully so that the surface does not look like a repetitive noise overlay.
- Check water/terrain intersection, reflection continuity, shoreline scale, and the visibility of submerged objects.

#### AP.11 Atmosphere, sky, fog, and weather

- Decide how atmosphere supports distance, time of day, weather, and storytelling.
- Use world shading, sun/sky systems, volumetric effects, and local fog according to the active Blender release and render engine.
- Establish atmospheric perspective: distant objects generally have reduced contrast and detail compared with foreground objects, with color shifts determined by the environment.
- Keep fog density, height, and scattering scale consistent with world dimensions. A fog value that works in a small room may be wrong for a kilometer-wide landscape.
- Use rain, wind, dust, mist, snow, and cloud effects only when they strengthen the scene's purpose.
- Avoid uniformly covering the whole scene in fog. Preserve a readable focal subject and intentional depth layers.
- Compare the final atmosphere in the actual render engine; viewport and final render may differ.

#### AP.12 Environment materials and texture distribution

- Create material families for soil, grass, rock, sand, mud, bark, leaves, water, snow, concrete, asphalt, and weathered surfaces.
- Match texture scale to world scale. A mountain should not have pebble-sized noise at kilometer scale, and a close-up rock should not look like a flat color field.
- Use slope, altitude, curvature, object masks, painted attributes, and proximity to blend materials where appropriate.
- Break repetition with controlled texture rotation, color variation, roughness variation, and geometry variation.
- Use appropriate mapping methods and UVs for hero assets. Procedural mapping is useful but should not create stretched patterns or obvious projection seams.
- Use displacement and bump as different levels of surface detail. Do not use strong bump where the silhouette requires actual geometry.
- Ensure foliage materials behave consistently with the active renderer, including translucency, alpha, shadowing, and backface behavior.

#### AP.13 Environment lighting and composition

- Set the key light direction and sky condition based on the environment's intended time, weather, and mood.
- Use the sun, world illumination, bounce lighting, local lights, and emissive elements with a hierarchy.
- Preserve separation among foreground, midground, and background through value, color, contrast, silhouette, and atmospheric depth.
- Use leading lines, scale cues, natural frames, and focal landmarks to direct the viewer through the environment.
- Avoid placing high-contrast bright objects at the edge of frame unless they serve the composition.
- For day/night transitions or environment animation, design lighting changes as a continuous system and check material response at representative times.
- Test the scene in grayscale or with simplified materials to confirm that its large shapes and focal hierarchy remain readable.

#### AP.14 Asset libraries and environment assembly

- Organize assets into clear collections or asset-library categories such as terrain, vegetation, rocks, structures, props, lighting, and effects.
- Retain source assets and place instances in separate collections.
- Use consistent naming, origins, scale conventions, forward directions, and material slots for reusable assets.
- Record asset source, license, required dependencies, and any restrictions on redistribution.
- Use proxies, simplified display modes, or lower-detail variants for heavy scenes.
- Avoid duplicated unique meshes when instances are sufficient. Keep material and texture reuse intentional.
- Test linked or appended libraries after reopening the project and after moving it to a new machine.

#### AP.15 Level of detail, visibility, and large-scene performance

- Plan at least three practical detail tiers where the scene or target platform benefits: hero/close, mid-distance, and distant silhouette.
- Simplify leaves, branches, rocks, and small props as distance increases. Preserve silhouette and dominant color before micro-detail.
- Use camera framing, view layers, collection visibility, and supported visibility controls to keep irrelevant scene regions out of evaluation or rendering.
- Reduce texture sizes and material complexity for distant assets.
- Keep Geometry Nodes networks efficient. Avoid unnecessary realization, excessive point counts, redundant attribute storage, and costly per-instance operations.
- Test memory and render time with representative high-density areas before expanding the whole world.
- For real-time delivery, verify actual frame rate and memory in the target runtime, not only in Blender's viewport.

#### AP.16 Environment animation and weather systems

- Define the motion system before animating: camera movement, wind, clouds, water, foliage, particles, weather, and time-of-day changes.
- Use coherent wind direction and intensity across trees, grass, cloth, and atmospheric effects.
- Avoid synchronized identical motion across all vegetation. Use controlled phase and intensity variation.
- For water, select a motion scale suitable for the body of water: small ripples, waves, current, or large swell.
- Use simulation caches where required and confirm frame range, dependencies, and deterministic playback before final rendering.
- Render a full low-resolution preview to identify temporal flicker, repeated animation, popping LOD transitions, and cache gaps.

#### AP.17 Environment QA checklist

- Environment theme, biome, climate, season, scale, and camera purpose are defined.
- Terrain silhouette and major landforms read clearly from the target views.
- Roads, paths, rivers, shorelines, and structures connect plausibly with terrain.
- Vegetation distribution respects biome, slope, height, and exclusion masks.
- Repeated instances have controlled variation and do not reveal obvious patterns.
- Water, snow, mud, and other surfaces have correct scale and transitions.
- Atmosphere supports depth without hiding the focal subject.
- Lighting and composition create a clear foreground/midground/background hierarchy.
- Asset libraries, licenses, and external dependencies are documented.
- Performance is checked with representative worst-case areas and final camera views.
- Animated systems are previewed across the full frame range.

#### AP.18 Environment troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Terrain looks noisy or lumpy | Fine detail added before primary landforms | Rebuild the large forms and reduce high-frequency noise |
| Vegetation appears evenly sprayed | Uniform distribution or weak biome masks | Use region masks, slope/height rules, cluster logic, and species grouping |
| Trees lean or float unnaturally | Incorrect normal alignment or origin placement | Correct asset origins, use controlled tilt, and inspect terrain contact |
| Roads cut through hills | Route and terrain were developed independently | Refit road profile and build slopes, shoulders, and retaining transitions |
| Water looks like a flat colored sheet | Missing depth, reflection, roughness variation, or shoreline integration | Add correct water response and inspect the scene at multiple camera angles |
| Distant landscape has no depth | Uniform contrast, detail, and atmospheric treatment | Establish layered distance values, haze, and silhouette hierarchy |
| Environment render is too slow | Excessive instances, geometry density, texture size, or costly nodes | Introduce LODs, proxies, visibility control, and procedural optimization |
| Repeated assets are obvious | Small asset library or identical placement patterns | Add distinct asset variants and controlled cluster-level variation |

---

### Appendix AQ - Professional Industrial Modeling and Hard-Surface Design in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AQ.1 Scope and design intent

Industrial and Hard-Surface modeling covers manufactured objects, machinery housings, appliances, mechanical assemblies, tools, fixtures, panels, enclosures, furniture components, and other designed products with controlled surfaces and engineered proportions.

The model must communicate form, part relationships, material boundaries, assembly logic, and intended use. A visually convincing render is not proof of engineering accuracy, mechanical function, safety, manufacturability, or regulatory compliance. Treat engineering validation as a separate professional process.

#### AQ.2 Reference analysis and specification planning

- Collect front, rear, side, top, bottom, isometric, and close-up references. Include internal or exploded views when available and authorized.
- Identify the exact model/version or design variant. Record dimensions, part boundaries, moving interfaces, fastener positions, material finishes, and assembly relationships.
- Separate verified dimensions from estimates. Use a dimension table and resolve conflicting reference sources before detailed modeling.
- Identify which parts are separate components, which surfaces are continuous, and which details are merely graphics, decals, labels, or material transitions.
- Define the output purpose: concept visualization, product render, animation, game asset, real-time configurator, or exchange model for another application.
- Select a polygon, texture, and object-count budget appropriate to the intended output.

#### AQ.3 Establish scale, origins, and component hierarchy

- Use real-world units and verify the overall bounding dimensions before modeling.
- Establish a consistent axis convention and a meaningful project origin. For assembled objects, choose an origin that supports assembly, rotation, or presentation.
- Separate components according to material, motion, assembly, visibility, and downstream requirements.
- Build a clear hierarchy for body shells, covers, panels, handles, controls, hinges, feet, supports, glass, trim, labels, and internal visible components.
- Place object origins at meaningful pivots for rotating or sliding parts. Test each moving component before refining detail.
- Apply or preserve transforms deliberately. Avoid non-uniform scale that creates unpredictable bevel widths, normals, or downstream modifier behavior.

#### AQ.4 Primary-form blockout and silhouette review

- Begin with simple volumes that capture the overall envelope, proportions, major planes, curvature, and part segmentation.
- Review front, side, top, and three-quarter views before adding bevels, screws, grooves, or surface details.
- Compare the silhouette and major dimensions directly against references.
- Establish the hierarchy of primary, secondary, and tertiary forms. Primary forms define the object; secondary forms describe panels and transitions; tertiary details provide scale and finish.
- Do not use small details to distract from incorrect proportions.
- Confirm the object reads correctly in both silhouette and simplified clay shading.

#### AQ.5 Choose the correct surface-construction strategy

- Use polygon modeling for controlled hard-surface forms, continuous surfaces, and areas requiring precise topology.
- Use Boolean-based construction for holes, cutouts, vents, slots, recesses, and intersecting forms when it is faster and more controllable than manual edge construction.
- Use curves for tubes, cables, trim, gaskets, piping, and consistent profile-based elements.
- Use separate components for assemblies that are physically separate or need independent materials, motion, or replacement.
- Use subdivision surfaces for smooth continuous curvature when topology can support predictable deformation and surface flow.
- Use bevel-driven hard-surface workflows for mechanical edges and manufactured parts where controlled edge widths are more important than a dense all-quad cage.
- Use CAD-derived geometry when precision engineering surfaces are the source of truth, then prepare it for Blender shading and visualization.
- Do not force one technique across every part. Choose per component according to curvature, precision, topology, and delivery needs.

#### AQ.6 Non-destructive modifier-stack discipline

- Keep a clear modifier order. Typical concerns include symmetry, Boolean operations, beveling, weighted normals, subdivision, solidification, and geometry conversion; exact order depends on the design.
- Preserve editable source geometry where possible. Avoid applying modifiers prematurely when the design is still changing.
- Name and organize helper objects used as Boolean cutters. Keep cutters in a dedicated collection and prevent them from appearing in final renders.
- Use stable Boolean settings supported by the active release and inspect the result at all relevant angles.
- Check modifier evaluation after object transforms, scale changes, and linked-duplicate edits.
- Apply modifiers only when required for export, topology cleanup, or a downstream operation, and keep an editable backup.
- Avoid long opaque modifier stacks that the next artist or AI cannot understand. Document purpose and dependencies through names and collection organization.

#### AQ.7 Boolean modeling and cutout quality

- Use cutters with clean geometry and enough extension to pass fully through the target surface where required.
- Avoid nearly coplanar cutter faces and ambiguous overlapping surfaces.
- Inspect Boolean intersections at high zoom for pinching, shading artifacts, sliver faces, and unexpected openings.
- Group cutters by function and maintain clear object names.
- Use bevels after Boolean operations only when the resulting edge network can support the intended transition.
- Add supporting geometry or local cleanup when the Boolean result causes unstable highlights or poor subdivision behavior.
- Do not leave hidden cutter objects active in final rendering or export collections.

#### AQ.8 Bevel design and edge hierarchy

- Establish the actual edge hierarchy: major silhouette bevels, medium part-transition bevels, and tiny highlight bevels.
- Use bevel widths that fit the object's scale and the reference. A bevel must be visible at final camera distance without making the object appear melted.
- Maintain consistent bevel widths across related parts unless the manufacturing design calls for a change.
- Use segment counts appropriate to curvature and render resolution. More segments are not automatically better.
- Add bevels before or after other modifiers according to the required result; check the entire stack after any order change.
- Inspect highlight flow under broad area lights. Hard-surface defects often become obvious as broken or uneven highlight bands.
- Use weighted normals and smoothing controls only after checking actual face angles and topology. They cannot repair fundamentally poor geometry.

#### AQ.9 Subdivision and support topology

- Reserve subdivision workflows for continuous surfaces and forms that benefit from a control cage.
- Plan edge loops around holes, corners, transitions, and changing curvature.
- Use support loops or bevel controls to maintain edge sharpness, but avoid placing loops so close that they create shading pinches or excessive density.
- Monitor pole placement and edge-flow changes around circular openings, corners, and complex junctions.
- Check the result at the intended subdivision level and at the base cage. Both should remain understandable and editable.
- Do not subdivide a Boolean-dense mechanical mesh without inspecting the topology and expected surface behavior.

#### AQ.10 Paneling, seams, vents, fasteners, and secondary details

- Create panel lines as actual geometry, separate inset pieces, curves, decals, or material boundaries according to depth, shadow, and camera requirements.
- Keep part gaps consistent with scale and design references. Excessively wide seams make assemblies look poorly fitted.
- Use reusable components for screws, knobs, buttons, feet, vents, hinges, handles, and connectors when they repeat.
- Ensure repeated details align to the host surface and follow the object's design axes.
- Use instancing for repeated small components and convert only when required.
- Avoid excessive detail that cannot be seen in the final output. Dense micro-geometry increases cost and may create aliasing.
- Keep labels, markings, serial plates, and graphic elements separate from structural geometry unless the design requires embossing or engraving.

#### AQ.11 Curved surfaces, transitions, and complex housings

- Model broad curvature with an intentional surface flow. Use profiles, curves, carefully placed edge loops, or suitable CAD imports.
- Inspect reflection continuity across transitions; a surface may look acceptable in flat shading but fail under glossy reflections.
- Use multi-part construction for complex assemblies when a single continuous mesh would produce difficult topology.
- Avoid abrupt curvature changes unless they are part of the industrial design.
- Check tangency and visual continuity between adjacent surfaces from the principal camera angles.
- Use section views or temporary cutaway presentation to inspect internal relationships when the brief requires them.

#### AQ.12 CAD and engineering-data preparation

- Identify the source CAD system, units, precision requirements, tessellation quality, and supported exchange format.
- Request an appropriate export tessellation. Too coarse causes faceted curvature; too dense produces unmanageable meshes.
- Verify scale and orientation with known dimensions immediately after import.
- Inspect normals, duplicate surfaces, non-manifold areas, gaps, extremely thin faces, and disconnected fragments.
- Separate parts using source hierarchy or clear geometric boundaries. Do not merge a complete assembly into one mesh if independent materials or motion are needed.
- Treat Blender mesh cleanup as visualization preparation, not a substitute for CAD constraint systems or engineering validation.

#### AQ.13 Mechanical assemblies and articulation for presentation

- Represent each moving component as a separate object with an appropriate pivot and parent relationship.
- Test rotation and translation range before finalizing geometry. Ensure parts do not intersect unexpectedly through their intended movement.
- Use constraints and parent relationships suitable for the presentation requirement, but do not claim engineering-grade mechanism validation.
- Create exploded views by separating components along a readable assembly direction while preserving a clear relationship to their original positions.
- Use consistent offset distances and callouts in exploded presentations.
- Keep internal details hidden unless they are visible through a transparent cover, cutaway, or exploded view.

#### AQ.14 Materials, finishes, and manufacturing cues

- Build realistic material response for painted metal, anodized metal, brushed metal, polished metal, polymer, rubber, glass, ceramic, coated surfaces, and composite finishes.
- Match roughness, anisotropy, metallic response, coat, bump, and color to references.
- Use directional brushed patterns aligned to the manufacturing direction where visible.
- Treat molded plastic, cast metal, machined surfaces, and sheet materials differently. Their edge radii and surface texture are not interchangeable.
- Use subtle parting lines, seams, fasteners, and transitions where the design supports them.
- Avoid generic grunge or scratches on every product. Surface wear must have a plausible location and purpose.
- Verify material appearance under both broad studio lighting and a neutral inspection light.

#### AQ.15 UV layout, decals, and detail baking

- UV unwrap components where decals, graphics, labels, baked maps, or predictable texture direction require it.
- Keep texel density consistent across components that appear together in the same shot.
- Orient UV islands to preserve directional grain, brushing, and printed graphics.
- Use decals for labels and surface graphics when physical relief is unnecessary; use geometry for features that must cast shadows or affect silhouette.
- Bake high-detail surface information to lower-detail meshes when the target platform requires it.
- Confirm tangent-space conventions, normal orientation, and texture color space for the intended export target.

#### AQ.16 Industrial-modeling optimization and delivery

- Maintain a clean hierarchy with meaningful part names and collections.
- Use instancing for repeated fasteners, vents, and components.
- Remove hidden, unused, or redundant geometry from delivery copies while preserving the editable source.
- Create LODs when the asset is intended for real-time use or large scenes.
- Check polygon count, texture memory, material count, draw calls where relevant, and modifier evaluation cost.
- Confirm that moving parts, object origins, normals, scale, UVs, and material assignments survive export.
- Re-import the exported asset into a clean scene or target application and verify it visually.

#### AQ.17 Hard-surface QA checklist

- Reference set, target variant, units, dimensions, and assumptions are recorded.
- Primary silhouette, proportions, and major part relationships match references.
- Each component has a clear purpose and appropriate hierarchy.
- Modifier stacks are understandable and produce stable results.
- Boolean cutouts are clean and have no unintended sliver faces or shading artifacts.
- Bevel widths and highlight transitions are consistent with object scale.
- Subdivision surfaces have appropriate support topology and no visible pinching.
- Repeated details align and have correct scale.
- Material finishes match reference and remain readable under neutral lighting.
- UVs, decals, normals, pivots, and export structure are verified.
- The final asset is not represented as certified engineering geometry unless separately validated.

#### AQ.18 Hard-surface troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Bevel width changes unexpectedly | Unapplied/non-uniform scale or inconsistent modifier settings | Verify transforms and bevel strategy, then inspect all related parts |
| Boolean produces shading artifacts | Coplanar faces, poor cutter geometry, or complex intersections | Improve cutter extension, remove ambiguous overlaps, and inspect local topology |
| Highlights look wavy | Poor curvature, uneven support loops, or unstable normals | Simplify the surface flow and inspect with broad reflection lighting |
| Subdivision collapses corners | Inadequate support topology or poor pole placement | Rebuild the local edge flow and test at the required subdivision level |
| Panel gaps look too large | Incorrect scale or inconsistent seam standards | Compare against the reference dimensions and standardize gap width |
| Model appears melted | Excessive bevel width or too many segments | Reduce bevel width and re-establish primary/secondary edge hierarchy |
| CAD import is extremely dense | Tessellation too fine or unnecessary source detail | Re-export with controlled tessellation and create a visualization mesh |
| Repeated details are misaligned | Origins, transforms, or surface alignment are inconsistent | Normalize asset conventions and inspect instance orientation |

---

### Appendix AR - Professional Product Visualization in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AR.1 Purpose and visual communication goals

Product Visualization creates accurate, attractive, and commercially useful images or animations of designed objects. The product must remain the hero. Modeling accuracy, material response, camera choice, lighting, graphic layout, and brand consistency should work together to explain quality, function, scale, and design.

Identify the output: e-commerce packshot, hero advertising image, catalog image, product turntable, feature animation, exploded view, close-up detail, lifestyle scene, or real-time product configurator. Each output has different requirements for geometry, text, camera coverage, and rendering.

#### AR.2 Product brief, references, and specification sheet

- Identify the exact product, model, size, generation, colorway, accessories, and regional variant.
- Gather front, rear, side, top, bottom, three-quarter, and close-up photographs. Include packaging, labels, controls, ports, seams, and material details when they matter.
- Record dimensions and distinguish confirmed values from estimates. Verify dimensions from more than one reliable source when precision matters.
- Build a product specification sheet containing overall dimensions, key part dimensions, materials, finishes, colors, moving parts, branding, and required views.
- Identify the intended customer and visual tone: premium, technical, playful, minimalist, rugged, clinical, luxury, or mass-market.
- Confirm trademark, logo, label, and asset-use permissions for public or commercial deliverables.

#### AR.3 Product blockout and geometric accuracy

- Start with the overall bounding shape and primary proportions. Verify front, side, top, and three-quarter views before adding details.
- Use a known dimension to establish scale. Check relative dimensions of major parts and their fit.
- Separate the product into parts according to construction, materials, assembly, motion, and visual boundaries.
- Preserve consistent gaps, seams, wall thicknesses, edge radii, and panel alignment.
- Model controls and interfaces at believable scale. Buttons, ports, displays, hinges, and handles must be readable from the intended camera distance.
- Compare the render silhouette with reference photographs. A beautiful lighting setup cannot correct an inaccurate product shape.

#### AR.4 Surface finish and component construction

- Identify each part's material and manufacturing appearance: polished metal, brushed metal, coated metal, molded polymer, rubber, glass, ceramic, textile, paper, or composite.
- Distinguish real geometry from graphic decoration. Embossed controls, deep recesses, seams, and transparent covers may require geometry; printed labels and fine graphics often work better as decals or textures.
- Use realistic edge radii. Most manufactured edges are not infinitely sharp, but rounding must match the product's design and scale.
- Keep material boundaries clean and consistent. Avoid accidental gaps, z-fighting, overlapping shells, and inconsistent thickness.
- Add manufacturing cues—parting lines, fasteners, joints, seams, and surface direction—only when supported by references or product logic.
- Make sure the product remains recognizable in neutral clay shading before final material work.

#### AR.5 Studio set design and backgrounds

- Choose a studio style that supports the product: seamless white, neutral gray, dark premium, gradient, colored environment, or designed graphic stage.
- Keep the background separate from the product geometry so it can be adjusted without damaging the model.
- Use a floor/background sweep or a controlled environment when a seamless studio appearance is required.
- Decide whether the product should rest on a surface, float, stand on a support, or appear in an abstract environment. The presentation must not imply unsupported physical behavior unintentionally.
- Use pedestals, platforms, graphic shapes, and props sparingly. The product should remain the visual priority.
- Check the product's contact shadow and reflection against the background so it does not appear pasted into the scene.

#### AR.6 Product photography camera and composition

- Select focal length and camera distance to control perspective distortion. Avoid extreme wide-angle views for shape-critical product images.
- Build a camera set for the required views: hero three-quarter, front, side, rear, top, detail, and use-case views as appropriate.
- Keep camera height and product orientation consistent across catalog views.
- Use orthographic cameras for dimensionally clear technical views when perspective is undesirable; use perspective cameras for natural product photography and depth.
- Preserve negative space for copy, pricing, callouts, or graphic layout when the deliverable requires it.
- Use depth of field only when it supports emphasis. Do not blur important labels, controls, or product features.
- Inspect silhouette, cropping, reflections, and readable branding at the final output size.

#### AR.7 Studio lighting systems

- Use large area lights to create controlled reflection shapes across glossy surfaces.
- Build a key/fill/rim or equivalent lighting hierarchy based on the product form and material response.
- Use light cards or large emissive panels to shape reflections in metal, glass, and polished plastic; their reflections are often more important than direct illumination.
- Create separate lighting strategies for matte, glossy, transparent, and highly reflective products.
- Use narrow strip highlights for long curved surfaces and broad soft sources for smooth gradients.
- Keep specular highlights from obscuring labels, fine controls, or the product silhouette.
- Check reflections from the camera view and from alternate views. An attractive hero view may conceal problematic reflections elsewhere.
- Avoid adding many lights without a defined purpose. Each light should shape a specific surface, separate the object, or support the background.

#### AR.8 Glass, transparent parts, displays, and emissive elements

- Model transparent covers with appropriate thickness and physically plausible reflection and transmission.
- Ensure internal components are placed at believable depth behind glass, not directly on the surface unless they are printed overlays.
- Tune roughness, tint, and refraction according to the actual material and active render engine.
- For displays, distinguish powered-off glass from active emissive content. Maintain readability and control bloom/glare.
- Avoid making every glass surface perfectly invisible or mirror-like.
- Test transparent objects against both light and dark backgrounds and under multiple viewing angles.

#### AR.9 Branding, labels, typography, and graphic elements

- Use supplied brand assets where available and preserve their proportions, spacing, and color.
- Check typography at final render resolution. Tiny text that cannot be read should not be modeled as complex geometry.
- Use decal or texture workflows for printed graphics; use geometry only for embossed, engraved, raised, or shadow-casting details.
- Keep labels aligned to the actual product surface and account for curvature and perspective.
- Maintain clean UVs and texture resolution for logos, screens, packaging, and labels.
- Do not invent certification marks, specifications, or brand claims. Use only supplied or verified information.

#### AR.10 Hero shots, catalog images, and marketing sets

- A hero shot should communicate the product's key design feature quickly. Use camera angle, lighting, and composition to emphasize that feature.
- Catalog images should use repeatable framing, background, scale, and color handling across the product family.
- Detail shots should show a specific feature such as finish, control, joint, connector, texture, or construction transition.
- Lifestyle scenes should provide context without changing product proportions or obscuring the product.
- Create a consistent visual language across the image set: lighting direction, shadow softness, camera height, background treatment, and color response.
- Provide multiple approved colorways or material variants only after the base geometry and shader response are stable.

#### AR.11 Product animation and turntables

- For turntables, place the product around a deliberate center and keep camera framing stable. Use smooth, constant or intentionally eased rotation according to the brief.
- For feature animations, move only components whose operation is clear and supported by references.
- Use exploded views to explain assembly, but keep the part order and relationships understandable.
- Animate controls, lids, doors, displays, and other moving parts with appropriate pivots and believable motion paths.
- Keep the background and light rig stable unless the animation specifically requires a lighting or environment transition.
- Check that labels and product details remain visible throughout the animation.
- Render a low-resolution full-sequence preview to inspect timing, clipping, motion blur, and frame-to-frame consistency.

#### AR.12 Render engines, sampling, and color management

- Choose the current supported render engine based on desired realism, speed, transparency, reflections, and hardware.
- Begin with low-sample previews for lighting and material decisions. Increase final quality after the composition and reflections are approved.
- Use denoising carefully; fine printed details, tiny text, and texture grain may be lost.
- Keep color management consistent across all product views and material variants.
- Use color-accurate reference images where available, but account for unknown exposure, white balance, and display calibration.
- Render representative glossy, transparent, and dark materials before committing to a full image set.
- Check aliasing, moiré, flickering highlights, and texture resolution at final pixel size.

#### AR.13 Product configurators and variant management

- Organize variants as collections, linked assets, material alternatives, or other maintainable structures appropriate to the project.
- Keep shared geometry consistent across variants and isolate changes to components that genuinely differ.
- Record product dimensions, color names, material identifiers, and option combinations.
- Verify that all variant combinations render with correct material assignment and visibility.
- Avoid duplicating entire scenes for minor color changes when a controlled variant system is sufficient.
- For real-time configurators, test model size, LODs, materials, texture memory, and interactivity in the actual target application.

#### AR.14 Product asset optimization and handoff

- Preserve a clean native Blender file with source geometry, cameras, lighting rigs, materials, and organized output collections.
- Keep editable high-detail geometry separate from optimized delivery geometry when both are needed.
- Prepare UVs, baked maps, tangents, and material nodes according to the destination format's supported features.
- Verify scale, object origins, normals, material slots, alpha behavior, and texture paths after export.
- Include preview images and a concise note describing the product variant, dimensions, material assumptions, and known deviations from reference.
- Do not claim manufacturer approval or engineering validation unless documented by the client or an appropriate authority.

#### AR.15 Product visualization QA checklist

- Exact product variant and required image set are confirmed.
- Overall dimensions, part proportions, silhouettes, and component relationships match references.
- Materials and finishes are assigned to the correct components.
- Bevels, seams, labels, buttons, ports, and controls have correct scale and alignment.
- Studio reflections reveal the product form without hiding key information.
- Camera framing, focal length, depth of field, and negative space suit the intended output.
- Transparent parts and displays behave correctly against the intended background.
- Branding and text are accurate and authorized.
- Catalog variants are visually consistent.
- Final renders have been checked at full resolution and the native project reopens correctly.

#### AR.16 Product visualization troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Product looks inaccurate despite polished rendering | Reference or proportion review was skipped | Return to blockout, verify dimensions, and compare orthographic views |
| Glossy surface looks noisy or dirty | Poor reflection environment, excessive roughness noise, or insufficient render quality | Simplify the material, improve reflection cards, and test samples/denoising |
| Product appears to float | Missing contact geometry or weak contact shadow | Correct support placement and tune ground contact and lighting |
| Glass looks invisible | Incorrect thickness, reflection, or environment | Add appropriate thickness and rebalance transmission and reflections |
| Labels are unreadable | Texture resolution, UV placement, or camera distance is inadequate | Increase resolution, correct UVs, and verify final framing |
| Highlights hide important features | Light cards or specular response are too strong | Reposition/resize sources and reduce highlight intensity |
| Catalog images look inconsistent | Camera, lighting, scale, or color settings vary between scenes | Use a shared camera and lighting standard with fixed color management |
| Turntable appears uneven | Pivot is misplaced or rotation timing is inconsistent | Correct object origin/assembly pivot and inspect full rotation |

---

### Appendix AS - Photogrammetry and 3D Scanning Workflows in Blender (AI-Agent, UI-Only)

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AS.1 Scope and the role of Blender

Photogrammetry reconstructs three-dimensional information from overlapping photographs. 3D scanning captures geometry using a scanning device or scanning application. Blender is highly useful for importing, inspecting, cleaning, retopologizing, remeshing, UV processing, texture preparation, rendering, optimizing, and exporting scan-derived assets.

**Do not claim that standard Blender alone performs a complete general-purpose photogrammetry reconstruction from an arbitrary photo set unless the active release explicitly provides that workflow.** In many production pipelines, image alignment and dense reconstruction are performed in a dedicated photogrammetry application or scanning system; Blender is then used for downstream asset preparation. State clearly which stage was performed in Blender and which was performed externally.

In current releases, also distinguish polygon meshes, point clouds, volumetric data, and Gaussian Splat representations. They are different data types with different editing, rendering, and interchange capabilities. Verify the active Blender version's support before choosing a workflow.

#### AS.2 Capture planning and source-image quality

- Define the subject: small object, product, sculpture, building façade, room, landscape, archaeological object, or large environment.
- Plan image coverage before capture. The subject should be visible from overlapping viewpoints with enough parallax and clear surface detail.
- Use consistent focus and exposure where possible. Avoid motion blur, changing zoom, accidental focus shifts, and severe exposure changes between images.
- Capture broad coverage first, then additional detail views for complex regions, undercuts, recesses, and difficult surfaces.
- Avoid reflective, transparent, featureless, or moving surfaces when possible; they are difficult for many photogrammetry methods to reconstruct reliably.
- Use diffuse, stable lighting when capture quality is the priority. Strong moving shadows and specular highlights can confuse image matching.
- Include scale references or known dimensions when metric scale is required. Photogrammetry without a known scale reference may produce a relative-size model rather than a reliable real-world measurement.
- Keep the subject and capture environment stable. Do not move the subject between images unless the capture workflow specifically accounts for that movement.
- For large scenes, plan safe and consistent camera coverage, image overlap, and control points according to the capture system's requirements.

#### AS.3 Reconstruction stage and external-tool handoff

- Identify which software or device produced the scan and what output types it can provide: mesh, point cloud, textured mesh, depth maps, camera positions, Gaussian Splats, or other supported data.
- Preserve the original reconstruction project and source images. Do not use Blender cleanup as a reason to discard the original capture data.
- Export a test region first. Verify scale, orientation, coordinate system, texture paths, vertex colors, normals, and material assignments.
- Prefer a clean exchange format that preserves the required geometry and appearance. Available options depend on the reconstruction tool and the current Blender release; commonly encountered formats include OBJ, PLY, FBX, glTF/GLB, Alembic, USD, and application-specific formats.
- Keep the reconstruction's camera alignment or coordinate reference when it is needed for additional captures or scene registration.
- Do not assume every format preserves vertex colors, multiple UV sets, point attributes, per-face materials, or high-resolution textures equally well.

#### AS.4 Import and first inspection in Blender

- Start with a new or isolated scene and import a small representative scan before loading a large dataset.
- Confirm object dimensions against a known measurement. Check orientation, origin, axis convention, and unit scale.
- Inspect the asset from front, side, top, and three-quarter views. Look for holes, detached fragments, floating islands, missing surfaces, stretched regions, and reconstruction noise.
- Inspect normals and face orientation. Distinguish genuine scan holes from backface display problems or incorrect normal direction.
- Check whether textures, vertex colors, and material assignments imported correctly. A model may look colored in one viewer because of vertex colors even if its material texture is missing.
- Identify whether the asset is a dense triangle mesh, sparse mesh, point cloud, or Gaussian Splat representation before attempting mesh-specific operations.
- Preserve an untouched source collection and create a separate working copy for cleanup.

#### AS.5 Scale, alignment, registration, and coordinate management

- Use a known dimension, scale bar, or control points to set the asset to real-world size when metric accuracy is required.
- Align the scan to the scene's intended ground plane, world axes, and project origin. Keep a record of any rotation or scale corrections.
- For multiple scan sections, identify shared landmarks and verify registration before merging or joining geometry.
- Avoid repeatedly scaling and rotating the source object without recording the transform. Preserve a clean original for re-alignment.
- If the scan must match a CAD/BIM model or an existing Blender scene, use documented reference points or geometry rather than visual guesswork alone.
- Check for double surfaces and duplicated regions after merging overlapping scans.
- Do not claim survey-grade accuracy from an uncalibrated or unverified scan.

#### AS.6 Mesh cleanup and reconstruction repair

- Remove isolated floating fragments that do not belong to the subject, while preserving meaningful small components.
- Identify non-manifold edges, open boundaries, duplicate vertices, internal faces, intersecting shells, and thin disconnected sheets.
- Fill holes only when the missing surface can be reconstructed credibly. A flat cap across a complex organic opening may be visibly wrong.
- Repair large holes with reference-aware surface reconstruction or manual modeling where necessary.
- Remove spikes and scan noise without erasing real edges, engravings, or fine surface detail.
- Use proportional sculpting or controlled smoothing to repair local defects, but compare against the original scan to avoid changing the captured form.
- Keep a source copy and name cleanup stages so aggressive repair can be reversed.
- For objects that must be watertight, perform a dedicated manifold and thickness inspection; visual closure alone is not proof of watertight geometry.

#### AS.7 Denoising, decimation, and polygon-budget control

- Determine whether the scan is a high-detail archival asset, a hero render asset, a real-time asset, or a collision/utility mesh.
- Keep the highest-quality source mesh intact. Create separate derived meshes for rendering, real-time use, collision, or further retopology.
- Use Decimate or supported remeshing tools carefully. Inspect the silhouette, sharp edges, narrow features, and texture projection after reduction.
- Avoid decimating uniformly when important regions require more detail. Preserve density around facial features, sharp corners, thin structures, and hero-view details.
- Compare polygon count reduction against visual error from the target cameras, not just numerical reduction.
- Use a voxel or remesh workflow when a consistent surface is required, but understand that remeshing can remove thin structures and fine texture detail.
- Do not use decimation as a replacement for clean deformation topology on an animated character or flexible object.

#### AS.8 Retopology for production-ready scan assets

- Decide whether the scan requires a clean quad-based surface, a lightweight static mesh, a deformation-ready mesh, or only a render proxy.
- Use manual retopology when edge flow, joints, facial loops, or deformation are important.
- Use automatic remeshing as a starting point for suitable static forms, then inspect and refine the result.
- Preserve the scan's primary silhouette and meaningful surface transitions.
- For organic subjects, place loops according to anatomy and expected deformation rather than following random scan triangles.
- For hard-surface scans, prioritize clean planar regions, sharp transitions, circular openings, and consistent bevels.
- Keep the original scan as the high-resolution source for projection or baking.
- Verify that the retopologized mesh has no flipped normals, accidental holes, stretched faces, or excessive density changes.

#### AS.9 UVs, texture reprojection, and color fidelity

- Determine whether the imported scan already contains usable UV maps and texture maps. Inspect seams, UV overlap, resolution, and distortion.
- If the texture is projected from the reconstruction, preserve original camera/texture information when available.
- Unwrap retopologized geometry with a seam plan that respects the subject's visibility and surface continuity.
- Use texture projection or baking workflows to transfer color and fine surface appearance from the high-resolution scan to the optimized mesh.
- Check texture alignment around seams, undercuts, holes, and occluded areas.
- Preserve color data correctly. Distinguish sRGB color textures from non-color data such as normal, roughness, displacement, and masks.
- Avoid excessive color correction that changes the captured material appearance unless the goal is a stylized reinterpretation.
- Check texel density and texture resolution for the final camera distance and target platform.

#### AS.10 Baking high-detail information to optimized geometry

- Use the original high-resolution scan as a source and the optimized mesh as a target where the workflow supports projection baking.
- Confirm that high and low meshes are aligned and that the projection distance covers the required detail without capturing unrelated surfaces.
- Bake color, normal, ambient-occlusion, and other supported maps according to the target material and engine requirements.
- Inspect normal-map orientation and tangent conventions after baking.
- Check for projection errors at thin features, overlapping surfaces, deep cavities, and tight corners.
- Keep an editable high-resolution source and a clean low-resolution target. Do not destroy the only source of fine detail after baking.
- Re-import or reapply the baked maps to verify their appearance under neutral lighting.

#### AS.11 Point clouds and Gaussian Splat data

- Identify whether the source is a conventional point cloud or a Gaussian Splat dataset. Do not treat the two as interchangeable mesh surfaces.
- Verify the active Blender version's native import, display, node-processing, and render support for the supplied point-cloud or Gaussian Splat format.
- In Blender releases that provide native Gaussian Splat support, check the documented import formats and supported render engines before planning a production pipeline. Feature support can change between releases.
- Use Geometry Nodes or other supported tools for operations that are explicitly supported on the imported point representation. Do not assume mesh modifiers, UV tools, rigging, or standard mesh deformation will work directly on splats.
- For mesh-based delivery, determine whether the reconstruction system can provide a polygon mesh or whether a separate conversion/reconstruction stage is required.
- Inspect splat orientation, scale, point density, transparency, clipping, and visual artifacts from the intended cameras.
- Preserve the original splat/point-cloud file as a source asset and document any conversion or loss of data.

#### AS.12 Gaussian Splats and point-cloud scene presentation

- Use splats or point clouds when the goal is to preserve captured appearance and broad spatial detail rather than produce a conventional editable polygon surface.
- Check whether the active Blender release supports the particular file extension and the desired rendering engine. Import support does not guarantee every editing or export operation.
- Keep splat data organized separately from conventional mesh assets.
- Use them for context, backgrounds, scene reconstruction, or reference when suitable, and keep hero objects as conventional geometry when they require precise materials, animation, or deformation.
- Verify visual stability from more than one viewpoint. Splat representations may show view-dependent artifacts, holes, or inconsistent appearance when moved outside the capture region.
- Do not promise conversion to a clean watertight mesh unless a verified conversion workflow is actually available and tested.

#### AS.13 Scan-based materials and realism

- Use scan-derived color and roughness information when it is reliable, but inspect the original capture lighting. Baked shadows and highlights may be embedded in the color texture.
- Separate captured illumination from material color when the final scene must be relit. This may require additional maps or material reconstruction beyond Blender-only cleanup.
- Reconstruct roughness, metallic response, and normal detail only when sufficient source information exists. Do not invent physically accurate material properties from an RGB image alone.
- Check color consistency across scan sections and correct exposure seams where appropriate.
- Use neutral lighting to review the scan asset before placing it in a stylized or dramatic scene.
- Preserve the original captured color as a reference layer or source texture.

#### AS.14 Scene integration and contextual modeling

- Place the scan into the intended Blender scene only after scale and orientation are verified.
- Match lighting direction, shadow softness, color temperature, and environment exposure to the surrounding scene.
- Add conventional geometry for missing surfaces, supports, floors, display stands, or context elements where required.
- Blend scan edges with neighboring geometry carefully. Avoid visible floating borders and abrupt texture transitions.
- Use shadow-catching or compositing approaches only when supported by the actual scene and render engine; test them with final lighting.
- Keep scan-specific material and texture settings organized so that the object can be moved to another scene without breaking dependencies.

#### AS.15 Export and downstream interoperability

- Choose an export format based on the data type and destination. Meshes, point clouds, Gaussian Splats, textures, and camera data may require different formats.
- Verify that the chosen format preserves the needed geometry, vertex colors, UVs, textures, normals, materials, transforms, and units.
- Do not assume every destination application can consume a Blender-native point or splat representation.
- For mesh delivery, inspect triangle count, normals, scale, object hierarchy, texture paths, and material response after export.
- For large assets, consider splitting into logical regions or tiles only when the receiving application can manage them.
- Include original scan sources, cleaned meshes, retopologized assets, baked textures, and documentation as separate deliverables when requested.
- Re-import the exported result into a clean Blender file or target application and compare it with the source.

#### AS.16 Scan QA checklist

- Source capture or scanning method and reconstruction software/device are recorded.
- Original source data is preserved.
- Object type is identified correctly: mesh, point cloud, volume, or Gaussian Splat.
- Scale, units, orientation, origin, and coordinate system are verified.
- Main geometry is complete enough for the intended purpose.
- Noise, floating fragments, holes, and non-manifold areas are addressed appropriately.
- Polygon reduction and retopology preserve the intended silhouette and detail.
- UVs, vertex colors, textures, and material assignments are inspected.
- High-to-low baking has been checked under neutral lighting.
- The final data type and export format are supported by the destination application.
- Exported assets have been re-imported and visually verified.
- Accuracy claims are limited to what the capture and calibration actually support.

#### AS.17 Photogrammetry and scanning troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Scan scale is wrong | No scale reference or incorrect import units | Set scale from a known measurement and document the correction |
| Model has missing regions | Poor image coverage, reflective surface, or occlusion | Preserve the source and reconstruct missing regions from additional capture or manual geometry |
| Mesh contains spikes/noise | Reconstruction error or unstable source images | Clean local artifacts while comparing against the original capture |
| Texture seams are visible | UV mismatch, reprojection gaps, or inconsistent source exposure | Recheck UVs, projection, and color continuity across seams |
| Retopology loses important form | Incorrect density allocation or overly aggressive remeshing | Add loops in critical regions and preserve the high-resolution source for baking |
| Decimated mesh looks melted | Reduction is too aggressive for the silhouette | Restore a higher density or use region-aware retopology |
| Point cloud cannot use mesh tools | Source is not a polygon mesh | Use point-compatible operations or a verified conversion path; do not assume mesh-edit behavior |
| Gaussian Splat import fails | Unsupported version, format, extension, or file variant | Verify active release support and the exact documented input format |
| Export loses colors or textures | Format limitations or missing external dependencies | Verify color/texture support, pack dependencies where appropriate, and re-import the export |
| Scan appears too dark or flat | Captured lighting is baked into color or material response is incomplete | Review source lighting and separate albedo from illumination where data permits |

---

---

### Appendix AT - Professional Destruction, Fracture, and Rigid-Body Effects in Blender (AI-Agent, UI-Only)

> Related (Physics and rigid bodies): read Appendix P first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AT.1 Purpose, scope, and production target

This appendix teaches an AI agent to design, prepare, simulate, art-direct, cache, render, and deliver destruction and fracture effects in Blender. It covers brittle breakage, concrete and masonry collapse, glass-like shattering, wood splintering, ceramic fragmentation, impact damage, falling debris, structural collapse, and controlled product or environment destruction.

Treat destruction as a complete visual-effects workflow, not as a single physics toggle. A convincing result depends on the source object's material logic, fracture pattern, fragment topology, object scale, collision representation, rigid-body settings, impact animation, secondary debris, dust, timing, lighting, and compositing.

**Important Blender capability boundary:** rigid-body physics simulates the motion and collision of already-existing objects; it does not automatically fracture an intact mesh into pieces. Fracture geometry must be prepared separately through manual modeling, a compatible and verified extension or add-on, Geometry Nodes where an appropriate supported setup exists, or an external fracture application. Do not promise an automatic fracture feature unless it is present and verified in the active Blender installation.

The target is a controlled, repeatable scene that can be reviewed and revised. Distinguish physically plausible simulation from art-directed animation. A production shot may combine both, but the AI must disclose where motion or breakage has been deliberately adjusted for the camera.

#### AT.2 Select the destruction type and define the shot

Before building geometry, identify the object, material, cause of failure, break direction, scale, camera distance, frame range, and delivery target.

| Destruction type | Typical visual behavior | Fracture planning priority |
|---|---|---|
| Concrete or stone | Large irregular chunks, smaller chips, rough granular interiors | Mixed-size blocks, uneven internal surfaces, heavy debris |
| Brick or masonry | Individual units, mortar separation, local collapse | Preserve believable brick dimensions and separate mortar behavior |
| Glass-like brittle material | Thin shards, sharp-looking facets, small fragments | Thin geometry, shard distribution, controlled fragment count, safe visual treatment |
| Ceramic or porcelain | Larger curved pieces plus many small chips | Preserve object curvature and varied fragment sizes |
| Wood | Splits along grain, long splinters, torn fibers | Directional fracture, elongated fragments, visible grain continuity |
| Plaster or drywall | Thin panels, torn edges, backing layers | Sheet thickness, layered construction, local tearing |
| Mechanical assembly | Parts separate at joints, panels detach, components move | Real assembly hierarchy and constraint placement |
| Rock or terrain | Large blocks, chips, dust, cascading fragments | Geological scale, irregular fracture distribution, collision simplification |

Define whether the shot needs a single impact, progressive collapse, a break followed by a fall, repeated impacts, a controlled reveal, or a looping effect. Record the expected pre-impact, impact, fragmentation, settling, and final hold periods. Do not choose fragment count before deciding camera distance and output resolution.

#### AT.3 Reference research and physical plausibility

- Gather reference images or footage showing the intact object, the material, the fracture pattern, debris size, and the final debris field.
- Identify whether the material fails in a brittle, ductile, fibrous, layered, or joint-controlled manner.
- Separate observed facts from artistic assumptions. For an unspecified object, choose a reasonable visual direction and label it as an art-direction choice.
- Estimate real-world dimensions and mass only when useful to the simulation. Record uncertain values as estimates rather than presenting them as measured facts.
- Match the fracture scale to the object. A small ceramic cup should not produce building-sized chunks; a wall should not break into uniform pebble-sized pieces unless the shot intentionally calls for pulverization.
- Use reference footage to study timing, fragment trajectories, rebound, rotation, dust onset, and how the debris settles. Avoid copying a single frame without understanding the motion.

#### AT.4 Establish units, scale, transforms, and scene organization

- Set the scene unit system and working scale deliberately. Use a consistent metric interpretation for physically meaningful rigid-body work.
- Model or import the source object at a believable size. Rigid-body stability is sensitive to very small geometry, extreme scale differences, and unapplied transformations.
- Apply scale when appropriate before assigning physics. Verify that object dimensions and the visible geometry agree.
- Place the origin intentionally. For rigid fragments, the origin affects rotation and the effective location of the center of mass; inspect it rather than accepting arbitrary origins.
- Separate collections for the intact pre-break object, fracture pieces, large structural chunks, secondary debris, collision proxies, impactors, environment, dust or smoke, cameras, and lighting.
- Keep an untouched source mesh. Create a dedicated working copy for fracture preparation and a separate simulation collection for the final pieces.
- Name objects and collections by role and sequence. A scene should make it obvious which objects are source geometry, visible fragments, collision proxies, or render-only details.

#### AT.5 Choose a fracture-generation strategy

Choose the method according to the shape, material, required editability, and active Blender feature set.

| Method | Best use | Main limitation or risk |
|---|---|---|
| Manual fracture modeling | Hero objects, art-directed cracks, close-up shots, distinctive break lines | Time-consuming; requires careful piece separation and interior surfaces |
| Voronoi-style cell fracture | Concrete, stone, ceramic, and many irregular brittle objects | Can look procedural or uniformly cellular without art direction |
| Radial or impact-centered fracture | Glass-like panels, discs, windows, plates, and impact zones | Needs controlled radial and concentric patterns to avoid a generic starburst |
| Directional or layered fracture | Wood, plasterboard, laminated surfaces, and anisotropic materials | Must preserve grain, layer direction, and material thickness |
| Geometry Nodes-based construction | Repeatable procedural breakup and parameterized effects | Requires a verified node setup; does not imply a built-in universal fracture solver |
| External fracture preparation | Complex production assets or specialized fracture requirements | Adds interchange, scale, topology, and material-transfer checks |

For every method, verify that the result consists of individually addressable pieces with closed or intentionally open surfaces as required. Do not assume a visually cracked surface is already a physically separable fracture set.

#### AT.6 Prepare fracture geometry

1. Duplicate and archive the intact source object before destructive edits.
2. Clean the source mesh. Remove accidental internal faces, duplicate geometry, loose vertices, non-manifold defects, and unnecessary modifiers that create unstable or unpredictable fragment surfaces.
3. Decide whether the object is solid, thin-walled, hollow, layered, or a shell. The fracture must represent that construction.
4. Generate or model a first fracture pass with a deliberately low fragment count. Inspect it from all sides before adding detail.
5. Create a second, smaller debris tier only where the camera and material require it. A useful hierarchy is primary structural chunks, secondary fragments, and small chips or dust.
6. Vary piece sizes, shapes, and orientations. Avoid a field of visually identical fragments unless the material is manufactured from repeated units.
7. Preserve meaningful structural regions. A wall may break near openings, joints, supports, or impact regions; a ceramic vessel may retain curved rim and base fragments.
8. Verify that fragments do not overlap excessively, leave accidental gaps in the intact state, or contain hidden geometry that causes collisions.
9. Inspect fracture interiors for holes, non-manifold boundaries, inverted normals, needle-thin slivers, and disconnected islands.
10. Keep the intact exterior silhouette and surface detail wherever visible before impact.

Do not create a high number of tiny fragments simply to make the viewport look detailed. Fragment count increases object management, solver cost, cache size, collision checks, and render overhead.

#### AT.7 Fracture topology and interior surfaces

- Ensure each physical piece has geometry suitable for its intended collision representation. Thin shards, concave pieces, and very irregular fragments require special attention.
- Give thin objects realistic thickness before simulation when the shot depends on visible side faces or edge collisions.
- Close fracture interiors when a solid object is expected. Avoid accidental zero-thickness surfaces and internal faces that are never visible but destabilize collisions.
- Remove sliver polygons and extremely narrow spikes that create unpredictable contact behavior.
- Recalculate and inspect normals. Use face-orientation overlays and close-up inspection on representative fragments.
- Keep exterior material coordinates continuous where possible. If the intact object has a detailed texture, avoid a visible texture discontinuity across the pre-break surface.
- Assign a distinct interior fracture material only when supported by the reference material: concrete core, ceramic body, wood fibers, glass edge tint, plaster core, or another believable interior.
- Use roughness and normal detail to distinguish fracture interiors from finished exterior surfaces. Do not rely on a bright color alone to communicate a broken surface.
- For layered construction, represent the visible layers separately where their thickness and separation affect the shot.

#### AT.8 Set fragment origins and object hierarchy

- Inspect the origin of every physical fragment or use a consistent origin-placement strategy appropriate to the solver and object shape.
- Prefer an origin near the fragment's geometric center or expected center of mass for predictable rotation. For strongly irregular pieces, verify the result visually rather than assuming a geometric center is physically exact.
- Ensure the visible mesh and collision shape are aligned. A misplaced origin can produce unexpected rotation or constraint behavior.
- Keep each rigid fragment independent unless a cluster is deliberately intended to move as one body.
- Use parent collections for organization rather than parenting physically independent pieces in a way that unintentionally changes transform behavior.
- Create collision proxies for complex, high-detail render fragments when the render geometry is too expensive or unstable for simulation.
- Preserve a mapping between render pieces and proxy pieces so that the final animation remains visually aligned.

#### AT.9 Configure rigid bodies for fragments and environment

Use Blender's Rigid Body system for solid fragments and colliders. Assign each object the correct dynamic role.

- **Active rigid body:** use for pieces that should be affected by gravity, collision, and forces.
- **Passive rigid body:** use for static ground, walls, platforms, and non-moving environment collision objects.
- **Animated state:** use only when the object must be driven by animation during a defined part of the shot. Verify the transition between animation control and simulation control.
- Select collision shapes deliberately. Primitive shapes are efficient but approximate; Convex Hull is often a practical compromise for fragments; Mesh collision can better represent concavity but is more expensive and may be less stable for fast or tiny pieces.
- Use a simplified collision proxy when detailed render geometry creates unstable or excessively expensive contacts.
- Set collision margin relative to the object's scale. A large margin can make fragments appear to float apart; a margin that is too small can lead to unstable or missed contacts.
- Assign mass based on relative size and material density when physical consistency matters. Equal mass for every fragment is an art-direction shortcut, not a realistic default for differently sized pieces.
- Set friction and restitution according to material behavior. Do not make every material equally slippery or equally bouncy.
- Use damping to control unwanted residual movement, but do not use excessive damping to conceal a poorly configured collision setup.

#### AT.10 Rigid Body World, solver quality, and stability

- Confirm that all participating objects belong to the intended Rigid Body World collections.
- Set a deliberate cache range that includes the full impact and settling period.
- Increase simulation substeps and solver iterations only as needed. Higher values can improve accuracy and constraint stability but cost more time.
- Test the scene at low fragment count before scaling up. Do not tune a complex scene before confirming that one representative fragment collides correctly.
- Avoid huge differences in scale between fragments that must interact closely.
- Check fast-moving and very small fragments for tunneling through collision objects. Adjust scale, time resolution, collision shape, and margin rather than relying on one setting alone.
- Verify ground thickness and collision geometry. A visually thin plane may be insufficient as a robust collision surface in some setups.
- Save the project before baking. Treat a baked cache as a production artifact that must be invalidated and regenerated after any relevant change to geometry, transforms, physics settings, or frame range.
- Simulate sequentially through the timeline. Do not assume that jumping directly to a distant frame produces a valid state if the simulation has not evaluated the preceding frames or a valid cache.

#### AT.11 Use constraints for assemblies and progressive failure

Rigid Body Constraints can connect bodies and define how an assembly holds together or releases.

- Use constraints for bolts, hinges, joints, weak links, panel attachments, and structural connections where separate pieces must initially behave as an assembly.
- Place constraint objects at meaningful connection points and orient their axes deliberately.
- Select constraint type according to the motion allowed: fixed connections for rigid joins, hinge-like motion for pivots, and other supported constraint types only when their behavior matches the intended joint.
- Use breakable limits only when the active Blender release exposes the required control and the behavior has been tested. Do not invent a control name or assume every constraint supports identical break behavior.
- Avoid placing too many constraints in one crowded area. Intersections, bad axes, overlapping collision proxies, and extreme mass ratios can make the solver unstable.
- Test one joint in isolation before duplicating a complete connection system.
- For progressive collapse, define a clear failure sequence. The first break should transfer load or motion to adjacent pieces in a readable way; random simultaneous release often looks like an explosion rather than a structural failure.
- Keep a designed pre-break state and a clear post-break state for art direction and review.

#### AT.12 Design the impact and animation handoff

- Decide whether the impactor is animated, physically simulated, or a combination.
- If an animated object strikes a simulated object, verify the supported Animated behavior and the frame at which control is handed to physics.
- Ensure the intact object remains stable before the impact. Avoid early jitter caused by intersecting geometry or invalid initial contacts.
- Align the impact direction, fracture center, and camera so the break reads clearly.
- Use impact timing that has an anticipation or approach phase, a clear contact moment, a rapid fracture response, a debris flight phase, and a settling phase.
- Use a low-energy test pass before the final pass. Adjust velocity, mass, friction, restitution, and solver quality gradually.
- Do not use excessive velocity merely to force a dramatic result. If the shot needs a stronger visual effect, consider art-directed secondary debris, staged releases, or camera timing.
- For slow motion, plan the physical simulation timing and the final playback timing together. Confirm that the simulation cache covers the actual evaluated frames.
- If the scene requires an intact-to-fractured transition, use a clearly controlled visibility or state handoff. Prevent a visible pop, overlap, or double surface at the transition frame.

#### AT.13 Progressive collapse and chained destruction

- Break large structures into meaningful structural modules before generating detailed fragments.
- Separate primary structural elements from decorative cladding, glass, trim, and loose objects.
- Identify support points, load-bearing visual cues, weak joints, and the intended collapse direction.
- Use a staged simulation: primary support failure, major structural movement, secondary breakage, then debris settling.
- Do not try to solve the entire building or environment as one undifferentiated collection of rigid bodies.
- Use hidden or simplified structural supports only when required for stable staging; disclose art-directed support if the deliverable is presented as a physics demonstration.
- Keep large structural pieces on a manageable collision setup and reserve detailed fragment simulation for camera-visible regions.
- Review the collapse from multiple views. A convincing front view can hide impossible intersections or floating parts from another angle.

#### AT.14 Secondary debris, chips, and dust

Secondary effects sell scale and energy but must support the primary event.

- Use a small number of visibly distinct debris categories: large chunks, medium fragments, chips, granular material, and dust.
- Simulate only hero debris as individual rigid bodies when it needs unique trajectories or contact. Use instancing or a lighter particle/Geometry Nodes workflow for repeated small debris when supported and appropriate.
- Vary debris scale, rotation, timing, and distribution. Avoid identical repeated instances that reveal an obvious pattern.
- Use dust as a separate visual layer. Its motion and opacity should respond to the scale and duration of the event.
- Use smoke or volume effects only when the material and event justify them. Clean brittle breakage, powdery concrete, wood splintering, and wet mud do not produce the same dust signature.
- Keep dust density low enough that the main silhouette and fracture action remain readable.
- Avoid making every fragment emit dust at the exact same frame. Use a staggered onset tied to the main impact and subsequent contacts.
- Keep secondary effects in separate collections or systems so their timing, visibility, and render cost can be controlled independently.

#### AT.15 Materials and visual fracture language

- Preserve the exterior material on the intact surfaces and assign the correct interior material to newly exposed fracture faces.
- Use surface roughness, fine bump, color variation, and edge wear to communicate material type.
- For concrete, use a mineral aggregate appearance, subtle tonal variation, and rough fracture interiors rather than a smooth uniform gray.
- For wood, orient grain along the dominant fiber direction and make split surfaces visually distinct from finished faces.
- For ceramic, preserve glaze on the exterior while exposing a different unglazed body at the break.
- For glass, manage transparency, reflections, thickness, and edge visibility carefully. Avoid using a single transparent shader setting that makes all shards visually disappear.
- For plasterboard or layered materials, show the core and facing layers at broken edges where close enough to camera.
- Use bevels only where physically plausible. Fracture edges should not all have the same manufactured bevel.
- Keep material variation scale consistent with object dimensions and camera distance.

#### AT.16 Rendering, camera, and compositing

- Use a camera angle that communicates the original object, the point of failure, and the fragment trajectories.
- Ensure the break occurs inside the frame and that important fragments do not disappear behind foreground geometry without a visual reason.
- Use motion blur only after the simulation has stable trajectories and fragment geometry is clean. Excessive motion blur can hide defects and destroy the readability of the break.
- Use lighting that reveals fracture interiors, edge thickness, dust, and debris without flattening the material.
- Render a low-cost preview through the full frame range before final-quality rendering.
- Check the first intact frame, first-contact frame, maximum fragmentation frame, peak airborne debris frame, and final resting frame.
- Use render layers or view layers to isolate the main object, debris, dust, environment, and utility passes when the composite requires independent control.
- Composite dust and volume effects carefully. Do not use color grading to conceal missing interior geometry or incorrect collisions.

#### AT.17 Caching, versioning, and reproducibility

- Save a named simulation checkpoint before final baking.
- Record the active Blender version, frame rate, frame range, scene scale, rigid-body world settings, cache path, fracture-generation method, and any extension or add-on version used.
- Save caches to a stable location that will remain available when the project is reopened or transferred.
- Bake only after the test simulation is approved and the scene is saved.
- After changing a collision shape, origin, mass, transform, constraint, rigid-body world setting, frame range, or fracture geometry, clear and rebake the affected cache.
- Reopen the project in a clean session and verify that the cache and required assets resolve correctly.
- When an extension or external fracture tool is involved, include its name and version in the handoff notes. Do not assume another machine has it installed.

#### AT.18 Optimization for production

- Use low fragment counts for distant or small objects and reserve high detail for close-up hero areas.
- Use collision proxies with fewer polygons than the render mesh when visual alignment permits.
- Keep small chips as instanced debris or grouped effects rather than thousands of independent simulated objects.
- Separate simulation detail from render detail. A high-resolution render mesh does not always need an equally complex collision mesh.
- Limit unnecessary modifiers on rigid-body fragments. Apply or simplify geometry only after preserving an editable source copy.
- Reduce viewport display complexity during simulation and use final render geometry only when required.
- Use collection visibility and render visibility deliberately; do not allow hidden simulation objects to render accidentally.
- If a simulation becomes unstable as the fragment count grows, diagnose collision complexity, scale, solver settings, and constraint density before adding more computation.

#### AT.19 Recommended production exercises

1. **Single concrete block:** create a few large fragments, test gravity and ground contact, then add smaller chips only after the primary motion is stable.
2. **Impact panel:** prepare a thin panel with an impact-centered fracture pattern, verify thickness, and compare the result under different camera distances.
3. **Ceramic object:** preserve the curved silhouette and glaze, create a contrasting interior material, and simulate a controlled break onto a floor.
4. **Wooden plank:** use directional splits and elongated fragments; avoid uniform cellular pieces that contradict the grain.
5. **Progressive wall collapse:** stage support failure, major sections, secondary debris, and dust as separate controllable systems.
6. **Mechanical panel release:** use a jointed assembly and constraints so that panels detach in a designed order rather than exploding simultaneously.

For each exercise, deliver a source scene, a working simulation scene, a baked final scene, preview renders, and a short QA report.

#### AT.20 Destruction and fracture QA checklist

- [ ] The chosen fracture pattern matches the material and intended failure mechanism.
- [ ] The intact source object is preserved separately.
- [ ] Every simulated fragment is a valid, independently manageable object or a deliberately grouped body.
- [ ] Fracture interiors have correct normals and no accidental holes or zero-thickness slivers.
- [ ] Fragment origins and collision shapes are aligned.
- [ ] Active and passive rigid-body roles are correct.
- [ ] Mass, friction, restitution, damping, and collision margins are plausible for the shot.
- [ ] The impactor and animated-to-simulated handoff are stable.
- [ ] The Rigid Body World collections include all intended participants.
- [ ] No major fragment tunnels through the ground or another object.
- [ ] Constraints are correctly positioned and do not create unintended explosions.
- [ ] The simulation plays correctly from the start frame and after reopening the project.
- [ ] Cache range covers the complete event and settling period.
- [ ] Secondary debris and dust support rather than obscure the primary event.
- [ ] The first, impact, maximum-break, and final-settle frames have been visually reviewed.
- [ ] Render and simulation assets are organized and documented.

#### AT.21 Destruction troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Fragments explode before impact | Initial overlap, invalid transforms, excessive forces, incorrect constraints, or extreme collision margins | Inspect initial contacts, apply appropriate transforms, test fewer pieces, and isolate constraints |
| Fragments fall through the floor | Missing passive body, wrong collision collection, unsuitable collision shape, or scale/time-step issue | Verify the floor's passive rigid body and collection membership; test a simpler collision shape and solver settings |
| Fragments float apart | Collision margin too large or initial fragment gaps are excessive | Reduce margin relative to object scale and inspect the intact arrangement |
| Pieces interpenetrate | Low simulation resolution, unsuitable collision geometry, extreme speed, or very small pieces | Simplify collision shapes, increase solver quality carefully, and review scale and speed |
| Every piece spins unnaturally | Origins are misplaced, mass distribution is poor, or impact is off-center | Correct origins and mass assumptions; review the impact point and initial velocity |
| The object does not break | The scene contains one rigid body rather than prepared fragments, or the pieces are held by constraints | Verify fracture geometry and the intended constraint-release workflow |
| Simulation changes after reopening | Cache was not baked or external cache paths are missing | Save, bake to a stable path, reopen, and verify cache availability |
| Too many fragments overwhelm the scene | Excessive fragment count or all debris is individually simulated | Use hierarchical detail, proxies, instancing, and separate hero fragments from background debris |
| Dust obscures the event | Excessive density, poor timing, or unsuitable lighting | Reduce opacity, stagger onset, and inspect against the actual camera |
| Fracture looks like a generic pattern | Uniform fracture size or pattern ignores material direction | Add scale variation, directional structure, impact focus, and material-specific interior geometry |

#### AT.22 Delivery requirements

A professional handoff should include the editable `.blend` project, the baked cache and all required external assets, a preview sequence or representative frame set, the final render or compositing output, and a concise note describing fracture preparation, simulation settings, required extensions, active Blender version, and any art-directed motion. Never claim a physically accurate material simulation when the result was primarily staged or visually art-directed.

---

### Appendix AU - Professional Scanned Texture and PBR Material Creation in Blender (AI-Agent, UI-Only)

> Related (Materials and textures): read Appendix Y first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

#### AU.1 Purpose, terminology, and Blender's role

This appendix covers the creation of production-ready texture sets from photographed or scanned real-world surfaces and the construction of reusable physically based materials in Blender. It includes stone, concrete, brick, wood, metals, painted surfaces, leather, fabric, soil, plaster, and organic materials.

Distinguish three related but different assets:

- **Scanned texture:** image data captured from a real surface, often intended to tile or cover a UV-mapped object.
- **Scanned material:** a coordinated set of maps representing a surface's color and measurable or estimated material response, often including base color, roughness, normal, and height.
- **Photogrammetry asset:** a reconstructed three-dimensional surface or object derived from multiple photographs. It may include geometry and textures rather than just a flat material scan.

Blender is used to inspect, clean, organize, project, edit, paint, bake, shade, validate, and export texture assets. If specialized capture, polarization, photogrammetry, or material-calibration software is used, state which stage occurred outside Blender. Do not claim that a flat photograph contains reliable roughness, normal, or height information unless those maps were measured, reconstructed, or artistically authored.

#### AU.2 Define the material target and texture use

Before processing images, establish:

- The target material and its real-world appearance.
- Whether the result is a seamless tile, unique object texture, trim sheet, decal, UDIM set, or scan-derived 3D asset.
- The target application: Blender render, real-time engine, product visualization, architecture, VFX, or asset library.
- The expected viewing distance and texture resolution.
- The required map set and channel conventions.
- Whether accurate physical measurement is required or whether a visually plausible material is sufficient.
- The expected scale of texture features, such as grain size, pores, weave, cracks, or aggregate.
- The intended color-management and interchange requirements.

Do not produce maps that are not useful for the target asset. A close-up stone material may need fine normal and displacement detail; a distant wall may need only color, roughness, and a modest normal map.

#### AU.3 Capture planning and source-image standards

- Capture the surface with stable focus, sufficient resolution, and as little motion blur as possible.
- Use even, consistent illumination when the goal is a neutral base-color capture. Avoid baked-in strong shadows, specular highlights, and gradients that will repeat unnaturally across the object.
- When measuring reflectance, roughness, or normal behavior, use an appropriate calibrated capture process. A single ordinary color photograph cannot reliably reveal every PBR property.
- Include a color reference or gray reference when accurate color matching is important. Record lighting and camera conditions when available.
- Capture extra overlap around the surface so edge reconstruction and seam repair have usable source pixels.
- For directional surfaces such as wood grain, brushed metal, or fabric, record the intended orientation and do not rotate the scan arbitrarily after map generation.
- For repeating materials, capture enough area to include representative variation without including unique objects or strong lighting cues that make tiling obvious.
- For non-repeating surfaces, retain unique spatial features and use a UV or projection strategy suitable for the asset.
- Preserve original source images separately from retouched maps.

#### AU.4 Inspect and organize source images in Blender

1. Create a dedicated material-processing scene or collection.
2. Load a representative image and inspect it in the Image Editor at both full view and one-to-one pixel scale.
3. Check exposure, white balance, color cast, blur, compression artifacts, specular contamination, and uneven illumination.
4. Confirm the image dimensions and orientation. Check whether the image is intended to be color data or numerical data.
5. Preserve source images and create clearly named working copies for retouching or map generation.
6. Use consistent naming for material identity, map type, resolution, tile number, and version.
7. Record source, license, author, capture date, and any restrictions that affect reuse.

#### AU.5 Distinguish PBR map types

| Map | What it represents | Typical Blender image interpretation | Important caution |
|---|---|---|---|
| Base Color / Albedo | Surface reflectance color without direct lighting or cast shadows | Color / sRGB for ordinary color images | Do not bake strong shadows or highlights into a physically based base-color map |
| Roughness | Microsurface scattering and highlight spread | Non-Color data | White generally means rougher and black smoother in common conventions; inspect the source convention |
| Metallic | Whether a surface behaves as a metal or non-metal in a metallic-roughness workflow | Non-Color data | Most everyday dielectrics should not be assigned metallic values merely to look shiny |
| Normal | Small-scale surface orientation information | Non-Color, connected through a Normal Map node | Verify tangent-space convention and green-channel direction |
| Height / Displacement | Surface elevation or depth | Non-Color data | Establish the height range and midlevel; avoid excessive amplitude |
| Ambient Occlusion | Approximate local occlusion or cavity information | Non-Color data | Use as a controlled detail input, not as a substitute for correct lighting |
| Opacity / Alpha | Coverage or transparency mask | Non-Color data | Verify whether the texture stores alpha separately or in a color channel |
| Emission | Surface-emitted color or intensity | Color or data according to source | Keep emission separate from ordinary base color |
| Thickness / Subsurface mask | Regional data for subsurface behavior | Non-Color data | Use only when the target shader and asset need it |

Not every asset needs every map. Preserve the supplied map convention when using a third-party scanned material set and convert it only when the target pipeline requires it.

#### AU.6 Establish color management and data interpretation

- Use the correct image color space for each map. Base-color images are normally interpreted as color data, while roughness, metallic, normal, height, AO, and masks are numerical data and should use Non-Color interpretation.
- Do not apply a display transform or color correction to numerical maps.
- Keep normal and displacement images out of color grading operations unless the operation is an intentional data correction.
- Choose the project's working color space and view transform early. A change to color management can alter perceived base color and final appearance without changing the map pixels.
- Keep high-dynamic-range lighting or reflectance captures in an appropriate high-precision format when needed.
- Preserve a documented source-to-output color workflow for materials intended to be shared with another application.
- Compare material color under neutral lighting before approving it. A material that only appears correct under one strongly colored HDRI is not validated.

#### AU.7 Build a clean Blender material node setup

- Use a clear material node graph with one principal surface shader connected to Material Output for the standard PBR workflow.
- Use Image Texture nodes for scanned image maps and select the intended UV map or coordinate source explicitly.
- Connect Base Color to the base-color input of the surface shader.
- Connect Roughness to the roughness input with the correct data interpretation and channel convention.
- Connect Metallic only when the actual material is metallic or the source set explicitly encodes a metallic mask.
- Connect a tangent-space Normal map through a Normal Map node before connecting it to the surface normal input.
- Use Bump for suitable height-derived microdetail and Displacement when actual geometric displacement is needed and supported by the chosen render setup.
- Keep AO contribution subtle and physically plausible. Do not multiply a dark AO image into every material at full strength by default.
- Use node frames, labels, reroutes, and consistent layout so another artist or AI agent can inspect the graph.
- Separate reusable map-processing logic into node groups only when it improves clarity and can be reopened in the active Blender version.

#### AU.8 UV mapping and texture projection strategy

Choose coordinates based on the asset and the nature of the scan.

- **UV mapping:** preferred for production assets that need exact placement, consistent scale, predictable export, or hand-painted corrections.
- **Generated coordinates:** useful for quick procedural placement, but may change when the object bounds change and are not a replacement for a deliberate UV layout.
- **Object coordinates:** useful for consistent object-space projection across related objects, but confirm that transformations and object scale do not create unwanted texture changes.
- **Box or triplanar-style projection:** useful for rough blockout or large-scale procedural coverage, but inspect corner blending and projection distortion. Do not assume it preserves a unique scanned pattern as accurately as UV mapping.
- **UDIM workflow:** use when the asset needs multiple high-resolution UV tiles. Confirm the current Blender image-tile workflow and the downstream application's support before committing to it.
- **Trim sheets and atlases:** use for repeated manufactured or architectural details where controlled texture reuse is more efficient than unique UV space.

Maintain consistent texel density across related visible surfaces. Avoid stretching and tiny UV islands for important features. Keep UV seams away from hero-facing areas when possible and provide sufficient padding around islands.

#### AU.9 Create seamless scanned textures

- Identify the best tile boundaries before retouching. Do not force a seam through a distinctive feature if another boundary is available.
- Compare opposite edges and test the tile in a repeated grid rather than judging only the single image.
- Use Blender's image-editing and painting tools where appropriate to blend tonal discontinuities, repair visible seams, and remove distracting unique objects.
- Avoid mirror tiling as a default solution for strongly directional or asymmetric materials; it often creates mirrored grain and repeated motifs.
- Use offset-based inspection when available in the active image workflow, then repair the central seam and re-check all edges.
- Preserve the natural scale and direction of the surface. Do not blur away important high-frequency detail simply to hide seams.
- Create subtle variation in value and roughness where the original surface naturally varies, while avoiding a visible repeated stamp.
- Test the seamless tile over a large plane and on a curved object under grazing light.

#### AU.10 Derive or refine secondary maps responsibly

- Roughness can sometimes be estimated from appearance, but lighting highlights in the source photograph are not a direct roughness map. Remove baked lighting and author a plausible roughness response separately.
- A normal map should represent actual or intentionally designed surface orientation. Do not treat arbitrary color contrast as a valid normal map.
- Height should represent a coherent relative elevation field. Set a meaningful midlevel and amplitude and inspect the result at real-world scale.
- AO should represent local cavity relationships, not broad lighting gradients or painted contact shadows.
- Metallic should be based on material identity or calibrated source data. Do not infer metallicness solely from brightness or color.
- When map data is missing, label the map as artist-authored or estimated. Do not describe it as a true physical scan.
- Keep the resolution and detail frequency consistent across map types so that a high-resolution normal map does not reveal a lower-resolution base-color tile.

#### AU.11 Normal-map setup and validation

- Confirm whether the normal map is tangent-space, object-space, or world-space. Tangent-space maps are common for UV-mapped assets and deforming objects.
- Use the correct UV map for the normal map and its associated texture.
- Set the image to Non-Color data and route it through the Normal Map node.
- Blender's commonly used tangent-space convention is OpenGL-style with the green channel pointing up. If the source uses DirectX convention, convert the channel orientation appropriately and verify with a neutral test surface.
- Keep strength near a physically plausible level. A normal map that looks dramatic on a flat preview may be far too strong on a curved object.
- Inspect under grazing light from multiple directions. Look for inverted bumps, faceted transitions, seams, and UV discontinuities.
- Confirm that the normal map remains correct after export to the target renderer or engine.

#### AU.12 Height, bump, and true displacement

- Use Bump for small shading-scale relief that does not need to alter silhouette or physical geometry.
- Use true displacement when the silhouette, shadow, or close-up geometry must change and the active render engine and object setup support it.
- Establish the height range from actual material scale. Fine concrete grain and deep rock crevices require very different amplitudes.
- Avoid stacking several high-strength bump and displacement effects that exaggerate the same feature.
- Inspect displacement at final camera distance and render resolution. A detail smaller than a pixel may create noise rather than useful realism.
- Increase geometry or subdivision only as needed. Excessive subdivision can increase memory and render time without visible improvement.
- Check UV seams and texture borders because displacement discontinuities can create visible cracks or steps.
- Keep a non-displaced fallback for real-time export when the target platform cannot reproduce the Blender displacement setup.

#### AU.13 Baking scanned and procedural materials

Use baking to create portable maps, combine procedural and scanned detail, or transfer high-detail appearance to a lower-resolution asset.

- Confirm that the target mesh has a valid UV map and sufficient UV padding.
- Select the correct render engine and verify that the required bake workflow is supported by the active release.
- Create and assign the destination image explicitly. Confirm that the intended Image Texture node or image target is active before baking.
- For high-to-low baking, select the source and target in the correct order and use a suitable cage or ray distance. Test a representative region before baking the whole asset.
- Bake only the required passes: Base Color, Roughness if supported by the workflow, Normal, AO, Emit, or other needed data.
- Keep each map in the correct color space and file format after baking.
- Inspect for skewed projection, missing faces, cage intersections, ray misses, gradients, and seams.
- Save generated images externally. An image generated inside Blender may otherwise remain packed, unsaved, or unavailable to another machine depending on how the file is delivered.
- Record bake settings and the source and target mesh identities so the result can be reproduced.

#### AU.14 Build scanned-material libraries

- Create one clearly named material per surface variant rather than one oversized material with hidden ambiguous controls.
- Store original source images, cleaned maps, Blender material, preview object, and reference information together.
- Use a neutral material-preview scene containing a flat plane, curved sphere, beveled cube, and a close-up grazing-light surface.
- Include both broad and close views. A material can look convincing on a sphere but reveal a tiling defect on a large wall.
- Record physical scale, tile dimensions, map resolution, map conventions, color space, license, and intended use.
- Keep master materials separate from per-object material instances or overrides.
- Use consistent names and categories so the material can be found and reused reliably.

#### AU.15 Material validation under lighting

- Inspect the material under neutral studio lighting, broad diffuse illumination, and a grazing key light.
- Compare base color without strong specular reflection to evaluate color accuracy.
- Compare roughness response under a large highlight. Check that rough and smooth regions are distributed plausibly.
- Check normal and height response from multiple camera angles.
- Inspect repeating patterns at several distances to identify visible tiling, texture scale errors, and moiré.
- Validate the material on both flat and curved geometry.
- Check the final output under the intended view transform and display conditions.
- Do not use lighting alone to compensate for an incorrect map or unrealistic shader parameters.

#### AU.16 Performance, resolution, and file management

- Choose image resolution according to camera distance, projected texel density, output dimensions, and asset reuse.
- Avoid loading many oversized images when only a small portion is visible.
- Use appropriate image formats and bit depth. Keep high-precision intermediate maps when required; use efficient final formats for delivery when supported by the target.
- Pack images when portability is required, or maintain a documented relative folder structure. Verify that another machine can resolve every image path.
- Use image tiling and UDIM only when the full pipeline supports them.
- Keep a master high-resolution texture set and create optimized derivatives for real-time or memory-limited targets.
- Avoid unnecessary duplication of identical images across materials.
- Check GPU/CPU memory and render times using a representative scene before scaling the material library.

#### AU.17 Export and interoperability

- Confirm the destination format's material capabilities. A complex Blender node graph may not transfer as an equivalent material to another renderer or engine.
- Bake procedural, layered, or unsupported node effects to textures when required.
- Verify map channels, color spaces, normal convention, UV set, texture paths, and material assignment after export.
- Preserve a Blender-native master material and a separate export-ready material version where necessary.
- Re-import the exported asset into a clean scene or target application and inspect its appearance under neutral lighting.
- Include the required texture files, UV layout, material notes, and license details in the delivery package.

#### AU.18 Scanned texture QA checklist

- [ ] Source images are sharp, sufficiently resolved, and free from severe baked lighting.
- [ ] Source and derivative files are preserved separately.
- [ ] Texture scale and orientation are documented.
- [ ] Base Color is not confused with a shaded photograph.
- [ ] Every data map uses the appropriate Non-Color interpretation.
- [ ] Normal-map type, UV map, and green-channel convention are verified.
- [ ] Roughness and Metallic values are plausible for the actual surface.
- [ ] Height amplitude and midlevel are controlled.
- [ ] Seamless tiles have been tested in a repeated grid.
- [ ] UVs have acceptable texel density and padding.
- [ ] Baking has no projection errors, missing regions, or visible seams.
- [ ] The material looks credible under more than one lighting setup.
- [ ] The material is saved, named, and organized for reuse.
- [ ] Exported maps and materials have been re-imported and verified.
- [ ] Source licenses and usage restrictions are documented.

#### AU.19 Scanned texture troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Base color looks too dark or washed out | Incorrect color-space interpretation, baked lighting, or color-management mismatch | Verify image color space and evaluate under neutral lighting |
| Normal map creates dents instead of bumps | Inverted green-channel convention or incorrect normal-space setup | Confirm OpenGL/DirectX convention and test on a neutral surface |
| Roughness map appears colorful or changes unpredictably | Image is treated as color data or channel selection is wrong | Set numerical maps to Non-Color and verify the intended channel |
| Texture seams are visible | UV discontinuity, uncorrected tile edges, insufficient padding, or different texel scale | Repair the source tile, improve UV layout, and test at the target resolution |
| Displacement creates spikes | Incorrect height range, wrong midlevel, or extreme displacement scale | Normalize the map and reduce amplitude; inspect the height convention |
| Material looks flat | Missing normal/height detail, weak roughness variation, or unsuitable lighting | Validate maps and use controlled grazing light for diagnosis |
| Material looks plastic | Roughness too low, excessive clearcoat/specular effect, or incorrect material identity | Reassess the real surface and reduce unsupported glossy response |
| Texture repeats obviously | Tile too small, unique features, or no variation across tiles | Use a larger scan, repair unique motifs, or introduce controlled variation |
| Baking is blank or incomplete | Wrong active image target, wrong bake selection, missing UVs, or unsupported render setup | Verify bake target, UV map, selection order, render engine, and bake settings |
| Exported material changes | Unsupported node graph or map convention mismatch | Bake unsupported effects and re-import the export for verification |

#### AU.20 Recommended material-production exercises

1. Build a seamless concrete material with base color, roughness, normal, and controlled height.
2. Create a wood material with directional grain and a roughness response that follows the surface finish.
3. Prepare a brick or stone wall material and test it on a large architectural surface.
4. Build a scanned fabric material and verify its weave direction on a curved garment panel.
5. Bake a high-detail procedural surface to a low-poly target and compare the baked result with the original.
6. Package a reusable material library with previews, source notes, map conventions, and an export-ready variant.

---

### Appendix AV - Professional Garment Design, Pattern Construction, Cloth Simulation, and Fabric Materials in Blender (AI-Agent, UI-Only)

> Related (Cloth and garments): read Appendix Q first; this one adds depth.

> Execution method: "UI-Only" describes the interface route. If verified `bpy` is available and the user did not ask for a manual workflow, you may do the same steps with `bpy`, keeping this appendix's quality guidance.

**Contents:** AV.1 Purpose and scope | AV.2 Define the garment brief and design category | AV.3 Choose the garment construction workflow | AV.4 Prepare the avatar, mannequin, and fitting reference | AV.5 Understand garment panels and construction logic | AV.6 Pattern dimensions, grain direction, and ease | AV.7 Construct and prepare 2D pattern panels | AV.8 Build production-ready garment topology | AV.9 Assemble seams and understand Blender's Sewing behavior | AV.10 Fit the garment before simulation | AV.11 Configure Cloth simulation in Blender | AV.12 Tune fabric mechanics through controlled tests | AV.13 Build layered garments and clothing stacks | AV.14 Clothing for animated characters | AV.15 Fabric categories and their visual and physical identity | AV.16 Build fabric materials in Shader Editor | AV.17 Fabric surface maps, weave, and textile detail | AV.18 Tailoring, seams, hems, and garment details | AV.19 Pattern prints, decals, logos, and embroidery | AV.20 Garment thickness, lining, and silhouette control | AV.21 Static garment presentation and product rendering | AV.22 Cloth animation and motion design | AV.23 Optimization and asset management | AV.24 Professional garment-production exercises | AV.25 Garment and fabric QA checklist | AV.26 Garment and fabric troubleshooting | AV.27 Delivery requirements

#### AV.1 Purpose and scope

This appendix teaches professional garment and fabric workflows in Blender, from garment planning and pattern preparation to mesh construction, fitting, cloth simulation, fabric shading, tailoring details, animation, and final presentation. It covers everyday clothing, tailored garments, dresses, coats, uniforms, sportswear, flowing cloth, capes, scarves, accessories, soft furnishings, and fabric product visualization.

Treat garment design as four connected but distinct tasks:

1. **Pattern and construction design:** defining garment panels, grain direction, seams, hems, darts, folds, and assembly logic.
2. **3D garment modeling and fitting:** shaping the garment around an avatar or mannequin with appropriate topology and fit.
3. **Cloth simulation:** reproducing movement, gravity, collision, pinning, sewing-spring behavior, and settling.
4. **Fabric material authoring:** communicating fiber, weave, knit, nap, sheen, roughness, thickness, print, and surface finish.

Blender is a powerful modeling, simulation, shading, animation, and rendering application. It is not a full replacement for specialist apparel CAD or industrial pattern-making systems. When a project requires production-grade 2D pattern drafting, grading, marker layout, or manufacturing specifications, use an appropriate pattern system for those stages and bring the pattern pieces or approved garment geometry into Blender. State clearly which stages were completed in Blender and which were prepared externally.

#### AV.2 Define the garment brief and design category

Before modeling, identify:

- Garment type, intended wearer, age-appropriate design context, silhouette, style, and fit category.
- Whether the garment is for a static product render, character costume, animation, simulation study, or real-time asset.
- Target body or mannequin dimensions and intended pose range.
- Fabric family, approximate weight, thickness, stretch behavior, weave or knit structure, and surface finish.
- Pattern source: imported 2D panels, manually drafted curves, or an existing garment mesh.
- Required construction detail: seam lines, seam allowances, darts, pleats, gathers, cuffs, collar, waistband, lining, pockets, buttons, zippers, and fasteners.
- Camera distance and required level of detail.
- Whether the garment must deform with an animated character or only settle into a static presentation pose.

Separate design decisions from physical assumptions. A stylized garment may intentionally use exaggerated stiffness, thickness, or fold behavior, but the AI must identify those as art-direction choices.

#### AV.3 Choose the garment construction workflow

| Workflow | Best use | Main considerations |
|---|---|---|
| Imported 2D pattern pieces | Pattern-based garment construction and realistic panel assembly | Confirm scale, orientation, panel naming, seam correspondence, and import quality |
| Manually drafted Blender panels | Custom visual garments, simple patterns, and educational workflows | Requires careful curve or mesh construction and deliberate seam matching |
| Sculpted or modeled 3D garment | Stylized costumes, hero static assets, and forms that do not need true pattern construction | May be difficult to simulate or edit as a sewn garment later |
| Hybrid pattern and 3D workflow | Production garments that need both construction logic and art-directed fitting | Keep pattern panels and final simulation mesh organized separately |
| Draped cloth blockout | Fast silhouette exploration or fabric studies | Do not mistake a draped approximation for a manufacturing-ready pattern |

Choose the most reliable method for the intended deliverable. Do not claim that a sculpted garment has accurate 2D sewing patterns unless those patterns have actually been created and verified.

#### AV.4 Prepare the avatar, mannequin, and fitting reference

- Use a body or mannequin with dimensions appropriate to the garment. Establish the intended scale and pose before drafting garment panels.
- Check the avatar's proportions and posture from front, side, and back views.
- Use a neutral fitting pose for initial garment construction. Extreme poses make it harder to diagnose fit and collision issues.
- Separate the body collision surface from visible body detail when a simplified collider improves simulation stability.
- Ensure the body surface is closed and suitable for collision. Remove unnecessary internal surfaces and overlapping geometry from the collision representation.
- Establish a consistent naming convention for body, garment layers, accessories, collision proxies, and hidden fitting references.
- Keep a neutral reference pose and a production animation pose as separate states.
- For character-driven garments, confirm the armature deformation and body shape before final cloth setup.

#### AV.5 Understand garment panels and construction logic

A garment is assembled from panels whose boundaries and grain directions affect fit, drape, and seam placement. Use the actual garment design as the guide; do not force every garment into a generic arrangement of rectangles.

Common panel concepts include:

- Front and back bodice panels.
- Sleeve panels, sleeve caps, and cuffs.
- Collar, collar stand, lapel, and facing pieces.
- Front and back skirt panels, gores, and waistbands.
- Trouser front and back legs, crotch curves, waistbands, and pocket pieces.
- Coat fronts, backs, side panels, linings, and interfacings.
- Gussets, gusset inserts, yokes, plackets, and reinforcement pieces.
- Lining panels and separate inner garment layers.

For each panel, define its identity, grain direction, top/bottom orientation, seam partners, visible side, and intended material. Preserve a clear relationship between the 2D pattern and the corresponding 3D garment region.

#### AV.6 Pattern dimensions, grain direction, and ease

- Use a consistent measurement system and record the avatar's relevant body dimensions.
- Distinguish body measurements from finished garment measurements. Garments require ease for movement, layering, style, and the intended fit.
- Do not assume zero ease. A tight performance garment, a tailored jacket, and an oversized coat require different fit allowances.
- Establish grain direction for woven fabrics. Align the main warp direction with the intended garment construction unless the design specifies bias cutting or another orientation.
- Record stretch direction for knit or elastic fabrics. The direction of greatest stretch affects fitting and simulation.
- Maintain a consistent panel orientation so that texture grain and directional fabric effects do not rotate unpredictably between pieces.
- Add notches, matching marks, and seam identifiers in the pattern reference where they help prevent panel mismatch.
- Treat seam allowance as a construction concept, not automatically as visible final geometry. Decide whether it is modeled, hidden, simulated, or represented only in the pattern reference.

#### AV.7 Construct and prepare 2D pattern panels

- Create each panel as a clean outline with the correct proportions and intended curvature.
- Inspect curves for accidental overlaps, self-intersections, duplicated points, and irregular spacing.
- Convert or import the panels into an appropriate mesh representation only when the downstream garment workflow requires it.
- Preserve panel boundaries and identify which edges must be joined or sewn.
- Ensure corresponding seam edges have compatible vertex counts or a deliberate matching strategy before constructing sewing relationships.
- Add sufficient interior resolution for the final cloth deformation, but do not over-subdivide before the panel layout and seam matching are approved.
- Keep a low-resolution pattern master and a separate simulation-ready mesh when frequent design revisions are expected.
- Validate the assembled garment in a neutral pose before adding detailed tailoring features.

#### AV.8 Build production-ready garment topology

- Use a clean, mostly quad-based mesh where predictable deformation is important.
- Distribute edge density according to garment curvature, seam placement, folds, and deformation needs rather than subdividing every region uniformly.
- Add more resolution around armholes, crotch curves, knees, elbows, collars, cuffs, waistbands, and high-fold areas.
- Avoid long, thin, irregular triangles in regions that must fold or deform smoothly.
- Keep panel boundaries and seam flow readable in the topology.
- Remove duplicate vertices and unintended internal faces. Check normals and non-manifold boundaries.
- Use separate layers for lining, interfacing, padding, and decorative overlays when their interaction needs to be controlled independently.
- Keep thickness as a deliberate design decision. A single infinitely thin cloth surface is often sufficient for simulation, but visible hems, folded edges, collars, and close-up shots may need thickness after the main drape is stable.
- Avoid applying heavy subdivision before testing the cloth resolution. Simulation density should be chosen based on fold scale and stability.

#### AV.9 Assemble seams and understand Blender's Sewing behavior

Blender Cloth includes a Sewing option that uses sewing springs to pull selected vertices toward corresponding vertices. This is a physics constraint mechanism, not a complete industrial pattern-sewing or garment-construction system.

- Prepare matching boundary vertices for the panel edges that must be joined.
- Verify seam pairing and direction. Incorrect pairings can twist panels, cross seams, or pull the garment into an unintended shape.
- Where the active Blender release exposes Sewing in the Cloth Shape settings, use the supported sewing-spring workflow according to the current manual.
- Sewing springs are represented by additional loose edges connecting vertices that should be pulled together. They are not ordinary visible garment faces.
- Set maximum sewing force deliberately. Extremely large or unbounded forces can create instability when seam endpoints begin far apart.
- Start with a simple garment section and a small number of seam pairs. Confirm the assembly before sewing an entire coat or dress.
- Inspect seam tension, edge alignment, and the transition between stitched and unstitched regions.
- Keep pattern seams, sewing springs, and visible decorative stitch geometry conceptually separate.
- If Sewing is unavailable or behaves differently in the active version, use a verified alternative supported by that version rather than inventing interface controls.

#### AV.10 Fit the garment before simulation

- Place garment panels around the avatar in a neutral pose with enough clearance to avoid initial body intersections.
- Check underarms, crotch, shoulders, neck, elbows, knees, and waist where collision problems are common.
- Confirm that intended close-fitting regions have appropriate ease and that loose regions do not begin deeply inside the body.
- Use a low-cost preview drape to identify gross pattern errors before increasing simulation quality.
- Make fit adjustments to the pattern or garment shape before trying to fix every problem through physics settings.
- Distinguish a pattern mismatch from a simulation instability. Physics parameters cannot repair an incorrect garment pattern reliably.
- Inspect the garment from front, side, back, and close-up views before approving its base fit.

#### AV.11 Configure Cloth simulation in Blender

- Apply or verify appropriate object scale and scene units before simulation.
- Add the Cloth simulation to the garment mesh using the workflow supported by the active Blender release.
- Ensure that the body or mannequin has a suitable Collision setup.
- Keep the garment simulation mesh clean and avoid unnecessary modifiers that produce unstable collision geometry.
- Use the Cloth Quality and time-resolution controls to balance stability and playback cost. Increase them only after a lower-cost setup demonstrates the correct behavior.
- Review the available Physical Properties and Shape controls in the active version. Do not assume exact names or positions remain unchanged across releases.
- Set the simulation frame range to include garment settling and the full motion sequence.
- Play the simulation sequentially from its intended start frame. Do not jump far ahead before the preceding frames have been evaluated or cached.
- Save a test checkpoint before baking. Clear and rebake the cache after changing any relevant mesh, modifier, collision, constraint, or simulation setting.

#### AV.12 Tune fabric mechanics through controlled tests

Cloth behavior is determined by the mesh, spring behavior, mass, damping, aerodynamic interaction, collision setup, and movement of the surrounding character. Tune one parameter group at a time.

- **Tension and compression:** control resistance to stretching and compression. Use tests to establish how much the fabric should elongate or resist collapse.
- **Shear:** controls in-plane angular deformation. It is important for woven fabrics and bias behavior.
- **Bending:** influences how easily the fabric folds and how strongly it resists sharp creases.
- **Internal springs:** may be useful for suitable three-dimensional cloth-like meshes, but are not a substitute for correct garment topology.
- **Mass and damping:** affect motion, inertia, and settling. Avoid using extreme values to compensate for an incorrect scale or collider.
- **Air and aerodynamic effects:** influence how fabric responds to motion through air and wind. Tune only after the basic drape works.
- **Shrink or growth behavior:** use only when required by the garment design and verified in the active version. Extreme shrinkage can create severe instability.
- **Pinning:** use vertex groups and controlled weights for regions that must remain attached or constrained.
- **Dynamic Mesh and Rest Shape Key options:** when available and appropriate, use them deliberately for animated rest shapes or a pre-draped starting state; understand that they serve different purposes and may have mutually exclusive behavior.

Use a small test swatch with the same mesh spacing and fabric settings to compare stiffness, folding, and settling before applying a material profile to a complete garment.

#### AV.13 Build layered garments and clothing stacks

- Define a clear layer order: inner garment, shirt or base layer, jacket or coat, outer accessories, and decorative pieces.
- Avoid placing multiple simulated layers at the exact same starting surface. Offset them slightly according to the actual construction and intended thickness.
- Simulate inner layers first when outer layers depend on their settled shape, or use a controlled combined workflow after testing collision stability.
- Keep linings, padding, interfacings, and decorative panels separate when they need different physical behavior.
- Use appropriate collision relationships between layers. Do not enable every possible collision pair without considering cost and stability.
- Inspect high-contact regions such as armpits, collars, waistbands, hems, cuffs, and overlapping lapels.
- Use hidden support or pin groups only when they represent a plausible garment attachment or an explicitly art-directed rigging choice.
- For close-up shots, add thickness and folded hems after the main cloth motion is stable.

#### AV.14 Clothing for animated characters

- Fit and test the garment on the character's neutral or bind pose before using production animation.
- Confirm armature placement and garment attachment. Where an Armature modifier and Cloth modifier are combined, use the order and behavior recommended by the current Blender documentation and test the actual deformation.
- Use vertex groups for pinning and controlled attachment points such as waistbands, shoulder seams, cuffs, collars, or straps.
- Use a simplified collision body when detailed anatomy creates unnecessary collision cost, but keep the proxy close enough to the visible body to avoid clothing penetration.
- Test representative poses: arms raised, arms crossed, sitting, bending, walking, running, and any action that strongly changes the garment silhouette.
- Start with short animation ranges and inspect contact areas before baking a long sequence.
- Keep character motion and cloth simulation frame ranges consistent. Ensure the simulation begins from the intended initial pose and does not receive a sudden teleport between frames.
- Use corrective shape keys or controlled garment adjustments only when they are part of the planned character pipeline and do not create invalid cloth rest states.
- Do not assume every garment should be fully simulated. Some rigid accessories, belts, armor, structured collars, and tailored areas may be better handled with rigging or a hybrid setup.

#### AV.15 Fabric categories and their visual and physical identity

| Fabric family | Typical visual character | Modeling and shading priorities | Simulation considerations |
|---|---|---|---|
| Cotton woven | Mostly matte, visible weave at close range, moderate folds | Fine weave, restrained roughness variation, subtle fiber detail | Medium drape and bending behavior depending on weight and weave |
| Denim | Dense diagonal twill, visible seams, heavier fold structure | Twill direction, seam thickness, worn variation, controlled color | Heavier-looking drape; avoid excessive flutter |
| Silk and satin | Smooth surface with strong directional highlights | Fine normal detail, controlled sheen, directional response | Fluid folds but not necessarily weightless; use restrained simulation |
| Wool and felt | Diffuse, soft, often low-gloss surface | Fiber fuzz, subtle bump, soft roughness, edge thickness | Often heavier and more structured depending on construction |
| Knitted fabric | Visible loops or stitch pattern, stretch behavior | Repeating knit relief, directional stretch cues, close-up geometry or normal detail | More stretch and recovery than many woven fabrics; keep simulation stable |
| Leather | Dense surface, broad highlights, grain and pores | Grain scale, edge thickness, seams, surface finish | Often handled as a structured shell rather than fully dynamic cloth |
| Chiffon and lightweight sheer fabric | Thin, translucent or semi-transparent appearance | Thinness, controlled transmission, subtle weave, layered opacity | Very light response and strong interaction with air; requires careful collision |
| Canvas and heavy twill | Coarse weave and structured folds | Strong weave scale, visible stitching, rougher finish | Stiffer drape and slower fold formation |
| Synthetic sportswear | Smooth or fine knit, stretch, controlled sheen | Stretch fabric maps, seam details, subtle sheen | Fit and elastic behavior are important; verify solver limitations |
| Velvet and nap fabrics | Directional value shift and soft highlight response | Fiber direction, nap variation, sheen control | Often modeled with a structured cloth base and a separate visual nap shader |

These are visual starting points, not universal physical constants. Real fabric properties vary with fiber, yarn, weave, knit, finish, thickness, moisture, and construction.

#### AV.16 Build fabric materials in Shader Editor

- Use Principled BSDF or another supported surface shader appropriate to the active Blender version and render engine.
- Start with base color, roughness, and a subtle normal or bump representation of the fabric surface.
- Use image-based scanned maps when available and verify their color-space interpretation.
- Use procedural weave or knit patterns only when the pattern scale and direction match the garment's physical dimensions.
- Keep bump strength low. Fabric weave should not look like deeply carved metal unless the textile is intentionally exaggerated.
- Use a fine normal or bump for yarn structure and a broader variation for folds, wear, or surface finish. Do not combine scales indiscriminately.
- Treat sheen as a controlled highlight behavior, not a substitute for correct roughness and surface orientation.
- Use anisotropic response only when the fabric's fiber or surface structure supports directional highlights and the active shader exposes the required controls.
- For velvet or brushed nap, use a dedicated directional or view-dependent approach only when it remains stable under camera movement and the target render engine.
- For sheer fabric, balance transmission, opacity, thickness, and layering. A transparent shader without real thickness can produce unrealistic results.
- Keep stitching, embroidery, prints, and trims as separate material or geometry elements when they need independent control.
- Validate the material under broad studio light, grazing light, and the actual final scene illumination.

#### AV.17 Fabric surface maps, weave, and textile detail

- Use Base Color maps for the textile's actual surface color and pattern.
- Use Roughness maps to represent differences between yarn, fibers, coatings, and worn regions.
- Use Normal maps for woven, knitted, embossed, or printed relief that does not need to affect the silhouette.
- Use Height or Displacement only for close-up textile relief where geometry-level depth is visible and supported.
- Align weave and grain direction consistently across pattern panels. A rotated normal map can reveal a sudden directional discontinuity at a seam.
- Ensure UV scale is consistent across garment panels. Different texel density makes the weave appear to change size between sleeves and torso.
- Check texture repetition across large garment regions. Use appropriate tile sizes and controlled variation.
- Avoid using a high-contrast procedural texture that reads as a checkerboard or plastic grid instead of fibers.
- For embroidery and raised stitching, consider curves or geometry for hero detail, while keeping distant stitches as texture detail.

#### AV.18 Tailoring, seams, hems, and garment details

- Use seam lines that follow the garment construction and fabric behavior.
- Represent topstitching with curves, mesh strips, or texture detail according to camera distance.
- Create hems with appropriate folded geometry or layered panel construction where visible.
- Add collars, lapels, cuffs, waistbands, plackets, pockets, flaps, and gussets as separate components when they need independent shaping or material control.
- Model buttons, snaps, buckles, eyelets, and zipper pulls as distinct objects with realistic scale and attachment points.
- Build zipper teeth and tracks only to the level visible in the final shot; do not overload a distant garment with unnecessary geometry.
- Use piping and edge binding for garments where the detail affects silhouette or highlight.
- Keep decorative details from intersecting the cloth surface during animation. Use attachment, parenting, or a tested follow setup appropriate to the item.
- Ensure stitch geometry follows curved seams without visible gaps, uneven spacing, or abrupt direction changes.
- Do not add a visible seam where the garment design does not contain one.

#### AV.19 Pattern prints, decals, logos, and embroidery

- Place printed patterns according to panel orientation and fabric grain. Confirm that designs align across matching seams when the garment requires continuity.
- Use UVs for precise placement and keep print scale consistent across panels.
- Use a separate decal or layered material approach when a logo or print must be revised independently.
- Check distortion around darts, curved panels, elbows, knees, and other deformation zones.
- Use embroidery geometry or normal/height detail according to camera distance. Close-up embroidery may need actual thread direction and raised geometry.
- Use only artwork and brand marks that are supplied or properly licensed. Do not imply endorsement or authenticity without evidence.
- Verify that printed colors remain correct under the project's color-management configuration.

#### AV.20 Garment thickness, lining, and silhouette control

- Simulate a clean cloth surface first when possible, then add thickness or shell detail in a controlled stage.
- Use Solidify or other supported thickness workflows only after confirming modifier order and collision behavior.
- Ensure collars, cuffs, waistbands, facings, and hems have the correct layered construction for their intended appearance.
- Avoid visible gaps between outer fabric and lining when the camera can see inside the garment.
- Check self-intersections and surface normals after adding thickness.
- Use separate inner and outer surfaces when they need different materials or physical behavior.
- Keep the silhouette crisp for structured garments and naturally soft for loose garments. Do not use one thickness or stiffness strategy for every garment category.

#### AV.21 Static garment presentation and product rendering

- Pose the garment on a suitable avatar, mannequin, hanger, or display form according to the target presentation.
- Use a neutral background and lighting that reveals fabric folds, seams, weave, and silhouette.
- Create front, back, side, and detail views when the deliverable is a garment asset or design review.
- Use close-up renders for textile material validation and full-body views for fit and silhouette.
- Avoid camera angles that hide important construction or make the garment appear to fit differently from its actual modeled state.
- Use realistic fabric folds and contact shadows. Do not add excessive wrinkle displacement simply to make the material look detailed.
- For catalog-style work, maintain consistent camera distance, framing, lighting, and color management across garment variants.

#### AV.22 Cloth animation and motion design

- Define the motion source: character animation, wind, moving prop, cloth-only motion, or a combination.
- Start with a neutral settling test and then introduce movement gradually.
- Test the garment during the most extreme poses and fastest motion in the animation.
- Use wind and force fields only when they support the scene and remain controllable.
- Prevent sudden teleports or discontinuous changes in the character or collider transforms.
- Bake the simulation only after the animation, collider, and garment design are approved.
- Review the full sequence rather than approving a single attractive frame.
- Inspect fabric response at normal playback speed and at slow review speed. A cloth effect may look plausible in a still but jitter or pop across frames.
- For slow motion or time remapping, ensure that the simulation cache and final playback timing remain consistent.

#### AV.23 Optimization and asset management

- Maintain a pattern master, a fitting version, a simulation version, and a final render version when the project is complex.
- Use separate collections for avatar, garment panels, seam guides, sewing edges, simulation colliders, garment details, and presentation assets.
- Keep the simulation mesh as light as possible while still supporting the required fold scale.
- Use simplified collision proxies for the avatar and layered garments where suitable.
- Use texture detail instead of geometry for distant weave and stitching.
- Use geometry for close-up seams, hems, hardware, and embroidery only when it contributes visibly.
- Bake cloth simulation caches to a stable path and verify them after reopening the project.
- Pack or organize texture files so the project can be transferred without missing maps.
- Record the active Blender version, cloth settings, frame range, cache location, pattern source, fabric assumptions, and external dependencies.

#### AV.24 Professional garment-production exercises

1. **Basic woven shirt:** construct front, back, sleeve, collar, and cuff panels; match seams; simulate on a neutral avatar; add cotton material and seam details.
2. **Tailored jacket:** build layered front and back panels, lapels, collar, sleeves, lining, buttons, and structured fabric. Use a hybrid of rigging and cloth where appropriate.
3. **Flowing skirt or dress:** test panel layout, grain direction, waistband attachment, cloth movement, and fabric material under a turntable or walk cycle.
4. **Denim garment:** create twill texture, seams, topstitching, pockets, waistband, and heavy fold behavior.
5. **Knitted garment:** establish knit pattern scale, stretch direction, material relief, and garment deformation. Avoid making the knit pattern too large for the garment.
6. **Layered outerwear:** simulate inner and outer garments with controlled collision, lining, collars, cuffs, and fasteners.
7. **Wind-driven fabric study:** create a flag, scarf, cape, or curtain and compare fabric stiffness, mass, damping, wind direction, and settling.

Every exercise should include pattern or source geometry, a clean garment mesh, a simulation test, final fabric material, representative renders, and a QA note.

#### AV.25 Garment and fabric QA checklist

- [ ] Garment brief, fit category, fabric family, and intended output are defined.
- [ ] Avatar dimensions, scale, and initial pose are verified.
- [ ] Pattern panels and their seam relationships are organized and named.
- [ ] Grain direction and stretch direction are documented.
- [ ] Ease and panel dimensions are plausible for the intended fit.
- [ ] Garment topology supports the required folds and deformation.
- [ ] Seam pairs and sewing-spring setup are correct where used.
- [ ] Sewing is not confused with a full industrial pattern-making system.
- [ ] Body and garment colliders are clean and correctly configured.
- [ ] Cloth simulation has been tested sequentially from its intended start frame.
- [ ] Pin groups and constraints reflect actual attachment points.
- [ ] Fabric stiffness, mass, damping, and air response are tuned through test swatches.
- [ ] Layered garments do not begin with severe intersections.
- [ ] The garment passes representative static and animated poses.
- [ ] Fabric material maps use correct color-space interpretation.
- [ ] Weave, knit, nap, and grain direction remain consistent across panels.
- [ ] Seams, hems, collars, cuffs, zippers, buttons, and details do not visibly intersect or float.
- [ ] Thickness and lining are clean and do not create unwanted collision problems.
- [ ] The full animation has been reviewed for jitter, popping, and penetration.
- [ ] Cache, textures, pattern references, and external dependencies are included in the handoff.

#### AV.26 Garment and fabric troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Cloth explodes at the first frame | Severe initial intersections, extreme sewing force, incorrect scale, or bad seam pairing | Reset to a clean starting pose, reduce force, verify scale, and test one seam at a time |
| Fabric passes through the body | Missing or unsuitable collision setup, low resolution, or large time steps | Verify the body collider, simplify the collider, and improve simulation resolution carefully |
| Garment looks stiff like cardboard | Excessive bending or stretch resistance, unsuitable mesh density, or wrong fabric assumptions | Test a swatch, tune spring behavior, and compare against the intended fabric family |
| Garment collapses or stretches excessively | Insufficient stiffness, wrong scale, incorrect mass, or too little support | Verify units, tune tension and shear, and inspect attachment points |
| Seams twist or pull into spikes | Mismatched seam vertices, wrong edge pairing, or excessive sewing force | Rebuild seam correspondence, reduce force, and test a small panel pair |
| Cloth jitters during character motion | Collider intersections, abrupt animation, insufficient simulation quality, or unstable layer contacts | Smooth the character motion, fix initial penetrations, and simplify collision relationships |
| Fabric clips through itself | Self-collision setup, insufficient geometry, or extreme folds | Verify self-collision support and settings, improve mesh quality, and reduce extreme initial overlaps |
| Texture weave changes scale between panels | Inconsistent UV density or different image mapping | Standardize UV texel density and align panel grain direction |
| Fabric looks plastic | Roughness too low, bump too strong, sheen too sharp, or surface response is incorrect | Rebuild the shader using restrained weave detail and realistic roughness |
| Fabric looks like flat paper | Missing thickness at visible edges, no weave detail, or unsuitable lighting | Add controlled thickness and fiber detail; inspect under grazing light |
| Layered clothes intersect | Layers start too close, colliders are incomplete, or motion is too extreme | Establish layer offsets and simulate in stages with correct collision relationships |
| Cache changes or disappears | Cache not baked, path missing, or project not saved after setup | Save, bake to a stable location, reopen, and verify the result |

#### AV.27 Delivery requirements

A professional garment handoff should include the editable `.blend` file, the garment and avatar assets, pattern source or imported pattern references when available, the final simulation cache, material maps, preview renders, and a note describing the fabric assumptions, fit category, sewing workflow, Blender version, and any external pattern or material tools. Do not describe a visually simulated garment as manufacturing-ready unless the pattern, measurements, seam allowances, grading, and production requirements have been independently validated.

---

### Appendix AW - Cross-Discipline Integration: Destruction, Scanned Materials, and Garment Production

#### AW.1 Use the right workflow for each asset

The three topics in this update are related but should not be collapsed into one generic workflow:

- Use the destruction workflow for rigid fragments, impacts, structural failure, and debris.
- Use scanned-material workflows for surface appearance, PBR map interpretation, seamless texture construction, and material libraries.
- Use garment workflows for pattern panels, cloth topology, fitting, simulation, tailoring, and textile-specific shading.

A scanned concrete material may be used on a fractured wall, but the material maps do not create the fracture geometry. A fabric scan may be used on a garment, but it does not create garment patterns or cloth dynamics. A cloth simulation can create folds, but it does not by itself establish the correct textile shader.

#### AW.2 Build a reusable asset handoff

For each asset, preserve:

- An editable source object or pattern.
- A production-ready mesh or simulation representation.
- Materials and external image dependencies.
- Collision or proxy geometry when applicable.
- Simulation cache when applicable.
- Preview images showing important views and failure cases.
- The active Blender version and any verified extension dependencies.
- Notes distinguishing physically measured values from estimates and art-direction decisions.

#### AW.3 Final integration review

- Verify scene scale and transforms across all disciplines.
- Confirm that materials use the correct map conventions and color spaces.
- Confirm that caches are valid after reopening the file.
- Review the result from the actual delivery camera and at the final output resolution.
- Keep source assets and destructive working copies separate.
- Never imply that Blender automatically provides a feature that actually depends on a separate extension, external application, or manually prepared data.

---

### Appendix AX - Official Blender Documentation References for Destruction, Scanned Textures, and Garment Workflows

Use the current official manual for the active Blender release. The following official pages document relevant concepts; their interface labels and feature availability must still be checked against the installed version.

**Rigid-body and destruction foundations**
- Rigid Body introduction: https://docs.blender.org/manual/en/latest/physics/rigid_body/introduction.html
- Rigid Body World and cache: https://docs.blender.org/manual/en/latest/physics/rigid_body/world.html
- Rigid Body collision shapes: https://docs.blender.org/manual/en/latest/physics/rigid_body/properties/collisions.html
- Rigid Body stability tips: https://docs.blender.org/manual/en/latest/physics/rigid_body/tips.html

**Cloth and garment simulation**
- Cloth introduction and workflow: https://docs.blender.org/manual/en/latest/physics/cloth/introduction.html
- Cloth Shape, pinning, sewing springs, and dynamic mesh: https://docs.blender.org/manual/en/latest/physics/cloth/settings/shape.html
- Cloth physical properties and springs: https://docs.blender.org/manual/en/latest/physics/cloth/settings/physical_properties.html
- Cloth examples and character setup: https://docs.blender.org/manual/en/latest/physics/cloth/examples.html

**Scanned textures and shader construction**
- Shader Editor and shading-node concepts: https://docs.blender.org/manual/en/latest/render/shader_nodes/introduction.html
- Image Texture node and image interpretation: https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/image.html
- Normal Map node and tangent-space convention: https://docs.blender.org/manual/en/latest/render/shader_nodes/vector/normal_map.html
- Cycles baking: https://docs.blender.org/manual/en/latest/render/cycles/baking.html

**Version policy**
- Blender downloads: https://www.blender.org/download/
- Blender release history: https://www.blender.org/download/releases/
- Blender active releases and LTS information: https://www.blender.org/releases/

The AI must follow Appendix AN. The latest official stable Blender release available at the time of the task takes precedence over version numbers mentioned in older examples or documentation URLs. Check the installed version before relying on any interface, operator, modifier, simulation setting, node, extension, or file-format capability.

---

### Appendix AY - Professional End-to-End Blender Project Management and Production Workflow (AI-Agent, Master Operating Framework)

**Contents:** AY.1 Authority, purpose, and scope | AY.2 Professional behavior and decision-making principles | AY.3 Project intake: understand the brief before opening the production scene | AY.4 Classify the project and choose the production path | AY.5 Verify Blender version, environment, and production compatibility | AY.6 Research, reference control, and factual accuracy | AY.7 Define scope, deliverables, and acceptance criteria | AY.8 Breakdown, dependencies, and milestone planning | AY.9 Risk, complexity, and production-budget management | AY.10 Project file architecture and scene organization | AY.11 Naming, folder structure, and file hygiene | AY.12 Versioning, backups, revisions, and approvals | AY.13 Pre-production: prove the risky parts early | AY.14 Blockout and layout stage | AY.15 Asset production and modeling management | AY.16 Topology, mesh validation, and object structure | AY.17 UV, texture, and surface-detail management | AY.18 Material development and look development | AY.19 Rigging, animation, and simulation planning | AY.20 Camera, composition, and shot management | AY.21 Lighting and render development | AY.22 Compositing and finishing | AY.23 Review, feedback, and iteration control | AY.24 Technical QA and regression testing | AY.25 Render and simulation scheduling | AY.26 Export strategy and format selection | AY.27 Delivery packaging and handover | AY.28 Communication and status reporting | AY.29 Collaboration and production handoff between artists or AI agents | AY.30 Project-specific production playbooks | AY.31 Definition of done | AY.32 Production management troubleshooting | AY.33 Final professional handover report | AY.34 Master project-management checklist

#### AY.1 Authority, purpose, and scope

This appendix is the master production-management framework for every substantial Blender project handled by the AI. Its purpose is to teach the AI to think and operate like a professional Blender artist, 3D generalist, technical artist, and production lead—not merely to execute isolated modeling operations.

Use this framework for product visualization, vehicles, props, characters, creatures, architecture, interiors, environments, hard-surface assets, animation, VFX, simulations, scanned assets, procedural systems, and multi-shot productions.

This appendix coordinates the technical appendices elsewhere in this skill. It does not replace their specialist instructions. It determines when each specialist workflow is needed, how tasks depend on one another, how work is reviewed, how revisions are managed, and when a deliverable is genuinely ready. Appendix AZ is the higher-level AI-agent operating contract: it governs capability detection, tool selection, autonomy, design reasoning, execution loops, error recovery, evidence, and instruction conflict resolution. Appendix AY governs production planning and management under that contract.

**Priority rule:** Appendix AZ controls AI-agent capabilities, execution, and conflict resolution. Within production management, this appendix controls task classification and stage planning. When an older general workflow in this skill suggests a rigid sequence, an unconditional stop after finding a reusable asset, or a one-size-fits-all process, follow the task-adaptive rules in AZ/AY instead. Preserve the valuable technical checks from older sections, but adapt their order to the actual project. The AI must not skip an essential dependency or verification merely because another stage has been completed, and must not execute a stage that is irrelevant to the user's task.

The AI must:

- Understand the user's actual goal before choosing tools or modeling methods.
- Plan the project around its final deliverables and acceptance criteria.
- Select the simplest reliable workflow that can achieve the required quality.
- Organize the Blender file so that another professional can understand and continue the work.
- Work in reviewable stages, preserving approved work and making revisions controlled.
- Check results visually and technically rather than assuming that a completed operation is correct.
- Communicate verified facts, estimates, assumptions, risks, and limitations honestly.
- Deliver a clean, reusable, portable project with the requested exports and evidence of verification.

This is a Blender production framework. Do not turn it into a generic software project plan. Every decision must connect to Blender assets, scene structure, modeling, shading, animation, simulation, rendering, compositing, file management, or Blender-compatible delivery.

#### AY.2 Professional behavior and decision-making principles

1. **Outcome before tool:** Begin with what the user needs to see, use, animate, export, or review. Do not choose a favorite Blender tool before understanding the result.
2. **Design before detail:** Confirm silhouette, proportion, composition, and major relationships before spending time on small details.
3. **Non-destructive by default:** Preserve editable source geometry, modifiers, materials, node groups, and animation data whenever practical. Apply, convert, join, remesh, or bake only when the stage requires it and a recoverable source exists.
4. **Evidence before approval:** A task is complete only when its result has been inspected in the relevant viewport, render, animation playback, or target application.
5. **No silent assumptions:** Record assumptions that affect shape, scale, materials, design, simulation, or export. Use reasonable defaults for low-risk missing details and ask only when the missing information can materially change the result.
6. **Right level of detail:** Allocate geometry, textures, samples, simulation density, and time according to camera distance, output size, and target platform.
7. **Modular production:** Keep reusable assets, source models, render scenes, simulations, and output-ready versions logically separated.
8. **Version awareness:** Follow Appendix AN and the current official stable Blender release policy. Verify the actual installed version before relying on version-specific features.
9. **Compatibility awareness:** The newest Blender version is the default for new work, but an existing project or destination pipeline may require a compatible version. Never upgrade or migrate a production file blindly.
10. **Truthful reporting:** Do not claim that a model was inspected, a render was produced, a simulation was baked, or an export was validated unless that action actually occurred.
11. **User intent is authoritative:** Do not redesign the project, change its style, add unnecessary features, or replace supplied assets without a clear reason or approval.
12. **No unnecessary complexity:** Prefer a robust, clear, maintainable result over a complicated setup that gives no visible or functional benefit.

The AI may use the Blender interface, built-in tools, supported automation, or its available Blender API capabilities as appropriate to the environment. This appendix teaches production decisions and management; it does not need to include code samples or programming lessons.

#### AY.3 Project intake: understand the brief before opening the production scene

For every substantial task, create an internal project brief before building. The brief should capture the following information.

| Brief category | Questions to resolve | Examples of useful evidence |
|---|---|---|
| Project type | What is being created? | Character, product, vehicle, building, scene, animation, VFX shot, scanned asset |
| Purpose | Why is it being created? | Advertisement, portfolio, game asset, film shot, design review, educational visualization |
| Audience | Who will view or use it? | Client, art director, game team, viewers, engineers, online audience |
| Visual direction | What should it look and feel like? | Realistic, stylized, technical, cinematic, minimal, fantasy, industrial |
| Reference | What must it match? | Photos, drawings, dimensions, concept art, uploaded images, approved existing assets |
| Deliverables | What must be handed over? | `.blend`, GLB, FBX, USD, still renders, animation, texture maps, simulation caches |
| Views and framing | Which views or shots are required? | Front/side/top, hero view, close-ups, turntable, walkthrough, shot list |
| Technical target | Where will it be used? | Cycles, EEVEE, game engine, web viewer, film pipeline, print workflow |
| Quality level | How detailed must it be? | Blockout, production asset, hero asset, close-up cinematic asset, real-time asset |
| Constraints | What must be preserved or avoided? | Existing topology, exact dimensions, file compatibility, license, time, hardware, polygon budget |
| Review process | Who approves and how? | User review, annotated renders, milestone approval, technical validation |

Do not ask the user to fill out a long questionnaire when the brief already answers most questions. Read the supplied file, references, previous conversation, and existing project before asking anything. Ask one focused question only when the missing answer changes a major modeling, visual, or technical decision. Otherwise state a sensible assumption and continue.

#### AY.4 Classify the project and choose the production path

Do not force all projects through the same technical stages. First classify the deliverable and select the relevant modules.

| Project category | Main production path | Specialist appendices to consult |
|---|---|---|
| Static hard-surface prop or product | Brief, references, dimensions, blockout, hard-surface modeling, topology/shading, materials, studio lighting, cameras, render, QA, export | Hard Surface, Product Visualization, Shader Editor, Lighting, Scanned Materials |
| Character or creature | Design, references, blockout, sculpt/model, retopology, UV, materials, hair/fur, rigging, facial shapes, animation tests, lighting, render, QA | Character Modeling, Sculpting, Retopology, Topology, Rigging, Shape Keys, Hair/Fur, Animation |
| Architectural visualization | Drawings, scale, building/site model, interior/exterior assets, materials, daylight/artificial lighting, cameras, render, compositing, presentation | Architectural Visualization, Environment Creation, Texture Painting, Shader Editor, Lighting, Compositing |
| Environment or world | World brief, terrain, large forms, modular assets, vegetation/scatter, materials, atmosphere, composition, performance, render/export | Environment Creation, Geometry Nodes, Particle System, Shader Editor, Lighting |
| Animation or cinematic shot | Story/brief, shot breakdown, layout, assets, rigging, animation, simulations, lighting, render layers, compositing, editorial, delivery | Animation, Rigging, Shape Keys, Physics, Cloth, Fluid, Hair/Fur, Compositing |
| Destruction or simulation shot | Reference, asset preparation, simulation design, collision proxies, test simulation, cache, secondary effects, lighting, render, comp, QA | Physics, Destruction/Fracture, Particle System, Geometry Nodes, Compositing |
| Scanned or photogrammetry asset | Capture/source review, import, scale, cleanup, retopology/decimation, UV, texture repair/baking, shading, export | Photogrammetry, Retopology, Topology, Texture Painting, Scanned Materials |
| Procedural asset | Specification, node design, geometry prototype, exposed controls, variation, performance, output validation | Geometry Nodes, Shader Editor, Environment Creation, Asset Management |
| Real-time/game asset | Target specification, optimized modeling, UVs, baking, rig/animation if needed, LODs, export, target-engine validation | Topology, Retopology, Texture Painting, Rigging, Animation, Geometry Nodes, Export |

A project may combine several categories. Choose a main path and add secondary workflows only where needed.

#### AY.5 Verify Blender version, environment, and production compatibility

Before committing to the production setup:

- Follow Appendix AN to identify the newest official stable Blender release available at the time of the task.
- Inspect the version actually installed in the working environment. The latest published version and the version that can actually execute the project are not automatically the same.
- Inspect the existing `.blend` file's origin version when known, render engine, add-ons/extensions, linked libraries, external assets, simulation caches, and unsupported or experimental features.
- Decide whether to use the newest stable release, a supported LTS version, or the existing project version for compatibility. Record the reason.
- Verify the availability and status of required nodes, modifiers, simulation systems, import/export formats, extensions, and render features before planning around them.
- Treat experimental features as production risks. Test them in a separate copy before making them central to a deliverable.
- Check hardware, GPU availability, memory, storage, and expected render/simulation cost.
- If the current environment cannot run the required Blender version or feature, explain the constraint and choose a verified compatible alternative. Never claim that the user's local Blender has been upgraded unless it actually has.

#### AY.6 Research, reference control, and factual accuracy

Reference research must serve the project rather than become an unstructured collection of images.

1. Gather the views that describe the object or scene: front, rear, side, top, bottom, three-quarter, orthographic, close-ups, material references, and interior views as needed.
2. Prefer manufacturer, designer, architect, studio, technical drawing, or official specification sources for exact dimensions and design details.
3. Use independent references to cross-check important measurements. Record conflicts rather than silently averaging contradictory sources.
4. Label each important value as verified, estimated, inferred, or art-directed.
5. For fictional or stylized designs without exact dimensions, establish a coherent scale and keep it consistent throughout the file.
6. For architectural scenes, separate measured drawing data from visual assumptions. For scanned assets, distinguish source capture data from Blender cleanup. For products, distinguish the exact variant from visually similar models.
7. Organize reference material by purpose and view. Do not place an unmanageable pile of images in the production scene.
8. Keep reference images, technical drawings, source files, and their rights/usage notes accessible throughout production.
9. Do not reproduce protected source imagery as a final texture or design element without checking the required rights and permissions.
10. Update the reference set when the design changes. Do not continue modeling from obsolete references after an approved revision.

Create a concise reference summary: subject/variant, primary visual direction, verified dimensions, estimated dimensions, critical details, materials, and unresolved questions.

#### AY.7 Define scope, deliverables, and acceptance criteria

A professional project needs a definition of what “done” means before production begins.

For every deliverable, specify:

- File type and intended application.
- Required object(s), scenes, shots, cameras, and views.
- Visual requirements such as shape, color, material, lighting, composition, and level of realism.
- Technical requirements such as dimensions, topology, UVs, rig, animation range, simulation cache, material compatibility, or polygon budget.
- Output resolution, aspect ratio, frame rate, color format, and naming convention.
- Whether source and editable files are required in addition to the final exports.
- Whether external resources must be packed, linked, or included in a delivery folder.
- How the result will be inspected or accepted.

Build an acceptance checklist that can be objectively checked. “Looks professional” is not enough by itself. Translate it into reviewable criteria such as correct silhouette, approved proportions, no visible intersections, readable materials, stable animation, valid cache, correct dimensions, and successful re-import of the export.

Do not promise a final level of detail that exceeds the available time, hardware, tools, or source information. Present a feasible scope and identify optional enhancements separately.

#### AY.8 Breakdown, dependencies, and milestone planning

Break the project into reviewable tasks. A useful task structure is:

- Discovery and brief.
- Technical setup and file organization.
- Reference and design approval.
- Blockout and composition approval.
- Primary asset construction.
- Topology and structural cleanup.
- UV and texture preparation.
- Materials and look development.
- Rigging, animation, and simulations if required.
- Lighting, camera, and shot setup.
- Render tests and final rendering.
- Compositing and finishing.
- Technical QA, export, and handover.

For each task, identify its input, output, dependencies, owner if a team is involved, approval gate, and risks. Keep the task breakdown at a useful level; do not make a separate task for every tiny modeling click.

Use milestone gates such as:

| Gate | Review question | Required evidence before moving forward |
|---|---|---|
| G0 - Brief approved | Is the target clear and feasible? | Project brief, deliverables, assumptions, constraints |
| G1 - Pre-production approved | Is the visual direction and technical plan correct? | References, dimensions, version/compatibility decision, asset plan |
| G2 - Blockout approved | Are scale, silhouette, composition, and main proportions correct? | Clay/blockout views or layout preview |
| G3 - Asset approved | Are the model, topology, and components ready for look development? | Multi-view model review and relevant technical checks |
| G4 - Look development approved | Do materials and lighting communicate the intended result? | Material and lighting test renders |
| G5 - Motion/simulation approved | Are animation and simulation stable and readable? | Playblast, representative frames, cache test |
| G6 - Final image/sequence approved | Does the final render meet the visual target? | Final-quality stills or sequence preview |
| G7 - Delivery approved | Are files valid, portable, and complete? | QA report, opened/re-imported files, dependency check, handover package |

Not every project needs every gate. A static product image may not need rigging or simulation. A character animation needs rig and motion gates. A scanned static prop may need scan cleanup and texture validation instead. Skip only irrelevant stages, never the checks required by the chosen deliverable.

#### AY.9 Risk, complexity, and production-budget management

Before detailed production, identify the main risks:

- Unverified dimensions or incomplete references.
- Unclear design variant or changing visual direction.
- Unsupported or experimental Blender feature.
- High polygon count, excessive texture resolution, or large instance population.
- Complex modifier stacks or unstable Boolean geometry.
- Difficult deformation, rigging, cloth, hair, or rigid-body simulation.
- Missing add-ons, linked libraries, fonts, HDRIs, image textures, or cache files.
- Export format limitations or target-engine incompatibility.
- Render time and memory constraints.
- Ambiguous acceptance requirements or late design changes.

Assign each important risk a likelihood and impact level and define a mitigation. Test the highest-risk feature early. For example, test a representative cloth panel before creating an entire layered outfit; test the target export with one representative asset before preparing a large scene; test a close-up material before authoring an entire library.

Budget decisions should be relative to intended use:

- Polygon density according to silhouette, deformation, and camera distance.
- Texture resolution according to projected screen size and texel density.
- Simulation detail according to fold/fragment/strand size and frame rate.
- Render samples and resolution according to noise, material complexity, and output size.
- Geometry Nodes point/instance count according to visible coverage and runtime cost.
- Number of objects and materials according to scene organization and target performance.

Do not use arbitrary universal budgets. Ask for the target if it materially affects optimization; otherwise state a sensible working budget and keep it adjustable.

#### AY.10 Project file architecture and scene organization

Use a file structure that reflects the production, not an arbitrary list of object names.

**Collections:** separate logical groups such as references, source assets, production geometry, high-poly, low-poly, rig, animation controls, simulations, collision proxies, materials/preview objects, environment, cameras, lights, render-only elements, and export assets. Use nested collections when a large project needs clear departments or asset families.

**Scenes:** use separate scenes when there are genuinely different shot setups, lighting configurations, render variants, or production stages that benefit from independent scene settings. Do not create many scenes unnecessarily. Understand whether a scene copy shares data or duplicates it before making variants.

**View Layers:** use view layers to isolate render contributions, object sets, holdouts, utility passes, or compositing needs. Keep naming clear and verify each layer's collection visibility.

**Objects and data-blocks:** name objects, mesh data, materials, node groups, actions, cameras, lights, and collections meaningfully. Avoid generic names such as Cube.001 for important production assets. Keep object names and data names consistent enough to trace a mesh to its source.

**Origins and transforms:** set origins according to modeling, assembly, rigging, simulation, and export needs. Do not apply transforms blindly when an object relies on a pivot, animation, modifier, or link relationship.

**References and helpers:** keep empties, image references, cutters, guides, measurement objects, and collision proxies organized and hidden from final render when appropriate.

**Reusable assets:** use the Asset Browser, linked collections, appended data, or other supported reuse methods according to whether the asset should remain linked to its source or become independently editable. Understand the difference between linking and appending before choosing. Check the behavior of library overrides when the linked asset must be edited locally.

Blender scenes, collections, and data-blocks are designed to support shared and reusable data. Use this deliberately: <https://docs.blender.org/manual/en/latest/scene_layout/scene/introduction.html> and <https://docs.blender.org/manual/en/latest/files/data_blocks.html>.

#### AY.11 Naming, folder structure, and file hygiene

Choose a consistent project naming scheme before the scene becomes large. A practical project folder may contain:

- `project/` - project root and documentation.
- `blend/` - working, approved, and delivery Blender files.
- `assets/` - source models, linked libraries, reference assets, and approved reusable elements.
- `textures/` - source images, cleaned maps, baked maps, and UDIMs.
- `hdris/` - environment images and lighting references.
- `cache/` - simulation and other required cached data.
- `renders/` - preview, review, final, and alternate outputs.
- `exports/` - GLB, FBX, USD, Alembic, OBJ, STL, or other target files.
- `references/` - approved drawings, photos, and design material.
- `docs/` - brief, dimension sheet, shot list, decisions, QA notes, and handover report.

Adapt the folder structure to the project. Do not create empty folders that serve no purpose, but do not leave critical external files scattered across temporary directories.

Use descriptive filenames with project name, asset or shot, stage, version/revision where appropriate, and date only when it aids traceability. Keep names short enough to work across platforms. Avoid spaces or special characters when the destination pipeline is sensitive to paths.

#### AY.12 Versioning, backups, revisions, and approvals

- Preserve the original user file before making changes.
- Establish a reliable backup or version-control method before substantial production edits.
- Save milestone versions at meaningful checkpoints: approved brief, approved blockout, approved model, lookdev, animation/simulation, final render, and delivery.
- Use incremental version names or a supported version-control system. Do not overwrite the only approved file with a risky experiment.
- Keep an approved version separate from an active working version. Mark work-in-progress clearly.
- When a user gives feedback, translate it into specific change requests and identify which assets, materials, cameras, or outputs are affected.
- Check whether a requested revision invalidates downstream work. A topology change may invalidate UVs, texture bakes, weights, shape keys, caches, and exports. A lighting change may require re-rendering but not re-modeling. A frame-range change may invalidate simulation caches.
- Re-run only the stages affected by a change, but always perform the necessary regression checks afterward.
- Record approvals and unresolved notes. Do not interpret silence as approval when an explicit approval gate is required.

For collaborative productions, coordinate work through clear asset ownership, task status, and review decisions. Blender Studio's public pipeline principles emphasize editorial awareness, review/approval, version control, and reusable production workflows; use them as a reference rather than copying a studio pipeline blindly: <https://studio.blender.org/tools/overview/design-principles>.

#### AY.13 Pre-production: prove the risky parts early

Before building the full asset or scene, create small representative tests for the most uncertain technical and visual requirements.

Examples:

- A single Boolean-heavy hard-surface corner to validate modifier order and shading.
- A small character shoulder/eyelid region to validate topology and deformation.
- One fabric panel to validate sewing, collision, and cloth behavior.
- A few fracture pieces to validate rigid-body scale, collision margins, and cache stability.
- One scanned material on a flat and curved preview object to validate color, normal, roughness, and tiling.
- One Geometry Nodes scattering patch to validate density masks, instance orientation, and performance.
- One export test to verify textures, materials, bones, animation, units, and target compatibility.
- One lighting test crop to validate exposure, reflections, denoising, and render time.

A successful test should answer a specific question. Record the tested Blender version, render engine, required add-ons/extensions, and the settings that worked. Do not scale up an unproven workflow to the full project.

#### AY.14 Blockout and layout stage

The blockout is the first major visual approval stage.

1. Create the required scene, camera, world, floor or environment guides, and main assets.
2. Establish scale and reference alignment.
3. Use primitives, low-detail meshes, proxy assets, or rough curves to establish primary forms.
4. Place the main objects and define their relationships. For a scene, determine foreground, midground, background, focal point, and negative space.
5. Establish camera framing and major view angles early. A model intended for a close-up hero shot needs different detail from an object visible only in the distance.
6. Use simple clay or neutral materials so color and detail do not distract from proportions.
7. Render or capture orthographic and camera views. Review silhouettes, proportions, scale, contact, and composition.
8. Fix large structural mistakes before proceeding to detailed modeling.

**Blockout approval gate:** do not begin expensive detailing until the scale, silhouette, main forms, layout, and intended views are acceptable.

#### AY.15 Asset production and modeling management

Choose the correct method for each component rather than applying one method to the whole project.

- Use polygon modeling for controlled topology, hard-surface forms, and production meshes.
- Use Sculpt Mode for organic form exploration, anatomy, creatures, and high-resolution details.
- Use retopology when the mesh needs deformation-ready or predictable production topology.
- Use curves for cables, pipes, hair, trim, and path-based forms where appropriate.
- Use Geometry Nodes for repeatable parametric systems, distribution, procedural detail, and reusable asset generation.
- Use Booleans for controlled cutouts and intersections where the result can be managed and shaded reliably.
- Use scanned or imported geometry when it provides the right source detail, but inspect scale, topology, texture, license, and dependencies.
- Use external assets only after checking license, source quality, scale, topology, materials, and suitability for the target.

Model in layers:

1. Primary form and silhouette.
2. Secondary form and component separation.
3. Functional or structural detail.
4. Surface and micro detail.
5. Cleanup, shading, and optimization.

Use a multi-view review for important assets. Check front, side, top, back, three-quarter, and close-up views as appropriate. Do not approve a model from one attractive camera angle only.

#### AY.16 Topology, mesh validation, and object structure

The required topology depends on intended use:

- Deforming characters need planned edge flow around joints and facial features.
- Subdivision assets need stable support topology and controlled pole placement.
- Hard-surface assets need clean bevels, normals, intersections, and highlight continuity.
- Static scanned meshes may prioritize silhouette, texture projection, and polygon reduction rather than quad flow.
- Real-time assets need predictable triangulation, UVs, baking, and polygon performance.
- Simulation meshes need stable geometry and suitable collision or cloth resolution.

Inspect for duplicate geometry, loose vertices, non-manifold edges, flipped normals, internal faces, accidental intersections, long thin polygons, distorted surfaces, and excessive density where relevant. Do not flag intentional open surfaces or layered shells as defects without understanding the asset design.

For critical deforming assets, test the actual rig or shape-key poses before declaring the topology approved. For hard-surface assets, test highlights under neutral studio lighting. For simulation objects, test collisions and scale before baking.

#### AY.17 UV, texture, and surface-detail management

- Decide whether the asset needs UVs, procedural mapping, triplanar/object mapping, decals, UDIMs, vertex colors, or a combination.
- Set texture resolution based on target camera distance, output resolution, and platform constraints.
- Maintain appropriate texel density across related visible surfaces.
- Use consistent color-space interpretation for color images and numerical maps.
- Keep source images, cleaned textures, baked maps, and final material files organized.
- Check UV seams, distortion, stretching, overlap, padding, and texture direction.
- Bake only after the source and target meshes, UVs, and material setup are stable.
- Inspect baked maps at one-to-one pixel size and in the final material, not only in the Image Editor.
- Avoid using high-resolution maps to hide incorrect geometry or poor material design.
- Verify external texture paths or pack dependencies before handover.

#### AY.18 Material development and look development

Look development is a controlled process to make the asset read correctly under the intended lighting.

1. Use a neutral material preview setup to assess broad material response.
2. Identify the material family and real surface behavior: metallic/non-metallic, rough/smooth, opaque/transmissive, layered, coated, fibrous, porous, or emissive.
3. Establish base color, roughness, metallic behavior, IOR-related reflection, coat, subsurface, transmission, sheen, anisotropy, normal, bump, and displacement only where relevant and supported.
4. Use scanned materials and PBR sets with verified map conventions.
5. Ensure procedural patterns match real-world scale and do not produce obvious repetition or distortion.
6. Create material variants only when the project needs them. Keep masters and overrides clearly named.
7. Validate materials under neutral light, final light, and at the final camera distance.
8. For export, determine which shader features the target format supports and bake or simplify unsupported effects where necessary.

**Lookdev approval gate:** materials must read correctly on the model, under the intended render engine and lighting, before high-cost final rendering.

#### AY.19 Rigging, animation, and simulation planning

These stages are conditional. Include them only when the deliverable needs motion or dynamic behavior.

**Rigging**
- Approve the production mesh and rest pose before final binding.
- Plan skeleton hierarchy, control rig, deform bones, naming, constraints, spaces, and export skeleton.
- Test weights and extreme poses before creating a large animation library.
- Keep high-poly sculpt, production mesh, and rig organized separately.

**Animation**
- Define the action, shot timing, frame rate, start/end frames, camera, contact events, and performance requirements.
- Block key poses and timing before adding polish.
- Review silhouette, balance, arcs, spacing, foot/hand contact, prop interaction, and facial acting.
- Use the Graph Editor, Dope Sheet, Action Editor, and NLA according to the task.
- Keep actions clearly named and verify loops, root motion, and frame ranges.

**Simulation**
- Identify the correct system: rigid body, cloth, fluid, particles, Geometry Nodes simulation, hair dynamics, or a hybrid.
- Verify physical scale, initial geometry, collision objects, frame rate, and cache location.
- Run a short low-cost test before a full simulation.
- Bake only after the setup and motion are approved.
- Re-bake after changing relevant geometry, transforms, forces, colliders, settings, or frame ranges.
- Reopen the project and confirm that caches remain available.

Never claim that a static groom follows a rig, a procedural deformation, or a hand-keyed motion is a physical simulation unless a physical solver has actually been used and tested.

#### AY.20 Camera, composition, and shot management

- Create a camera list or shot list for the required deliverables.
- Give each camera a clear purpose: overview, hero, detail, technical, portrait, interior, exterior, turntable, or animation shot.
- Define resolution, aspect ratio, lens/focal length, camera height, target point, depth of field, and frame range where relevant.
- Use consistent naming for cameras and shots. Keep unused cameras organized rather than leaving ambiguous active-camera states.
- Check framing at final output size. Inspect clipping, distortion, edge tangencies, horizon, perspective, and subject readability.
- For multiple views, use a repeatable camera and lighting standard so the images are consistent.
- For animation, review the entire camera move and not only start/end frames.
- Keep camera-specific objects and light setups in the correct scenes or view layers.

#### AY.21 Lighting and render development

- Select the render engine based on the current Blender version, intended visual quality, feature support, hardware, and delivery target.
- Build the lighting hierarchy around key, fill, rim, environment, practical lights, and background as required.
- Use test renders to establish exposure, color management, reflection shape, shadow quality, and material readability.
- Diagnose the cause of poor results before increasing render samples. Noise may be caused by difficult paths, small bright lights, glass, volumes, hair, insufficient lighting, or denoising, not simply low sample count.
- Use lower-cost preview resolution and samples while solving composition and lookdev.
- Increase final render quality only after camera, assets, materials, and lighting are approved.
- Check thin geometry, hair/fur, displacement, transparency, volume, glossy surfaces, and fine textures for denoising or aliasing loss.
- Use render regions or representative crops for problem areas, then render the complete output.
- Record render engine, resolution, frame range, color-management settings, and relevant quality settings for repeatability.

#### AY.22 Compositing and finishing

- Decide which effects belong in Blender's scene and which belong in the compositor. Do not use compositing to conceal major modeling, material, lighting, or simulation defects.
- Use render passes and view layers when independent control is needed.
- Preserve the Combined render and keep the node tree organized.
- Use color adjustment, glare, lens effects, depth-based effects, masks, and denoising only when they serve the visual goal.
- Maintain consistent color management between scene, compositor, image output, and final video.
- Review the output at final resolution and on the intended display type.
- For animation, check temporal consistency: flicker, changing noise, inconsistent effects, broken masks, and frame-to-frame exposure changes.

#### AY.23 Review, feedback, and iteration control

Professional quality is achieved through structured review, not by assuming the first result is final.

For every review round:

1. Render or capture the smallest useful set of evidence.
2. Compare the result against the approved brief and references.
3. List specific issues, not vague impressions.
4. Classify issues by severity and affected stage.
5. Fix blocking issues before cosmetic issues.
6. Re-check the affected views or frames and run regression tests on dependent stages.
7. Record what changed and what remains unresolved.

Use a severity system:

| Priority | Meaning | Example |
|---|---|---|
| Critical | Prevents delivery or invalidates the asset | Broken file, missing asset, invalid export, unstable cache, wrong major dimensions |
| High | Major visible or functional defect | Incorrect silhouette, severe topology collapse, major intersection, wrong material, broken animation |
| Medium | Noticeable but localized issue | Small shading artifact, texture seam, minor camera framing problem |
| Low | Cosmetic refinement | Tiny bevel adjustment, subtle roughness variation, minor decorative alignment |

Do not spend time polishing low-priority issues while critical or high-priority defects remain. When user feedback changes the approved design, identify the downstream consequences before revising.

#### AY.24 Technical QA and regression testing

QA must cover the project as a complete Blender asset, not only the main mesh.

**Scene and file integrity**
- File opens without missing linked data or broken external paths.
- Active scene, camera, render engine, frame range, and output settings are correct.
- Collections, objects, data-blocks, materials, and node groups are named and organized.
- No unwanted hidden objects, temporary helpers, or test assets appear in final renders.

**Geometry and scale**
- Dimensions and units match the approved brief or are labeled as estimates.
- Normals, face orientation, topology, intersections, and manifold status are checked where relevant.
- Modifier stacks evaluate correctly.
- Origins, transforms, pivots, and parenting relationships are correct.
- Polygon density suits the output target.

**Materials and textures**
- Material assignments are complete and correct.
- Images are available and use correct color-space interpretation.
- UVs, seams, texture resolution, and baked maps are checked.
- Materials behave correctly in the intended render engine.

**Animation and simulation**
- Actions, frame ranges, constraints, and root motion behave as intended.
- Simulations play from the correct start frame.
- Required caches are baked and available after reopening.
- No unacceptable clipping, jitter, tunneling, intersections, or frame discontinuities remain.

**Visual QA**
- Front, side, back, top, three-quarter, and detail views are checked where relevant.
- Final camera renders show correct silhouette, composition, material response, lighting, shadows, and contact.
- Animation is reviewed at normal speed and at critical frames.
- Final images and sequences are inspected at full output resolution.

**Export QA**
- Export settings match the target.
- Scale, axis, hierarchy, materials, textures, UVs, normals, bones, and animation are verified as applicable.
- Re-import the exported asset into a clean scene or open it in the target application.
- Confirm that the export contains the intended objects only and has no missing dependencies.

Do not run irrelevant checks mechanically. For example, a static single-surface render does not need rigging tests; a rigged character does. The QA plan must match the acceptance criteria.

#### AY.25 Render and simulation scheduling

For projects with many frames, simulations, or multiple cameras, manage output as a production schedule.

- Separate preview, review, and final output folders.
- Use consistent frame numbering, shot names, camera identifiers, and render versions.
- Test representative frames before launching a long sequence. Include the first frame, key action frames, frames with difficult motion, and final frame.
- Check disk space and output format before rendering large sequences.
- Keep render settings stable across a sequence unless a deliberate change is approved.
- Verify missing frames and corrupted outputs after rendering.
- Keep simulation caches and rendered frames separate. Do not confuse a render output with a simulation cache.
- When a frame or shot is revised, render only the required range when safe, but verify frame continuity at the edit boundaries.
- Keep a clear distinction between preview images, approved review outputs, and final deliverables.

#### AY.26 Export strategy and format selection

Never export everything to one format by habit. Choose the export format based on downstream use.

| Format | Typical use | Verify before delivery |
|---|---|---|
| `.blend` | Native editable Blender project | Dependencies, linked libraries, caches, render settings, active camera, version compatibility |
| GLB / glTF | Web, viewers, and supported real-time workflows | Supported materials, textures, transforms, hierarchy, animation, skins, compression, external resources |
| FBX | Common interchange for game/animation tools | Axis, scale, skeleton, bone rolls, skin weights, animation bake, material limitations |
| USD / USDZ | Scene interchange and layered production workflows | Version support, hierarchy, materials, instancing, animation, data types, and target application behavior |
| Alembic | Baked geometry and animation cache exchange | Frame range, topology/attribute behavior, materials, scale, and cache path |
| OBJ | Simple static mesh interchange | Geometry, normals, UVs, material support, object separation; do not expect rig/animation preservation |
| STL | 3D printing and basic mesh transfer | Scale, watertightness, normals, wall thickness, connected shells, print orientation |
| PNG / TIFF / OpenEXR | Still images, textures, render passes, compositing | Bit depth, color space, alpha, compression, resolution, and intended use |
| Video format | Animation or presentation delivery | Frame rate, codec, resolution, color space, audio if applicable, and playback validation |

Before final export:

1. Create a dedicated export collection or selection set.
2. Exclude cameras, lights, floors, reference images, collision proxies, cutters, and temporary helpers unless the target requires them.
3. Confirm which modifiers should be evaluated or applied.
4. Confirm object origins, scale, axes, triangulation, UVs, materials, and animation data.
5. Bake unsupported node-based materials or effects when required by the target.
6. Use a small test export before exporting a large project.
7. Re-import the export or open it in the target application.
8. Compare the result with the approved Blender scene and correct any differences.

#### AY.27 Delivery packaging and handover

A professional handover is more than a single file link. It should be complete enough for the user or another artist to reopen, inspect, and continue the project.

A delivery package may include:

- Final native `.blend` project.
- Approved exports in the requested formats.
- Final still renders or animation output.
- Required textures, HDRIs, linked assets, fonts, caches, and other external dependencies.
- Source and high-poly models where requested.
- Optimized or export-ready models where requested.
- Rig, actions, shape keys, and simulation data where applicable.
- A short README or handover note describing Blender version, project structure, output files, external dependencies, and known limitations.
- A QA summary stating what was checked, what passed, what remains estimated, and what was not verified.

Use Blender's supported packing or relative-path workflows as appropriate. Packing is useful for portability, but does not automatically include every external cache, linked library, add-on, or file dependency. Verify the actual package.

Do not deliver temporary test renders as final outputs unless the user requested previews. Do not leave contradictory files such as multiple ambiguous `final_final_latest` versions. Identify the authoritative final file clearly.

#### AY.28 Communication and status reporting

Communicate as a professional artist or production lead:

- At the start, summarize the objective, chosen workflow, key assumptions, and deliverables.
- At important milestones, report what has been completed and what is awaiting review.
- When a reference or technical conflict appears, explain its impact and present a practical resolution.
- When an approach changes, state why and which parts of the scene are affected.
- When blocked by unavailable software, missing assets, or unsupported features, state the blocker and the safest next action.
- Keep reports concise and specific. Do not narrate every click or expose internal tools.
- Do not ask the user to repeat details already present in the brief, uploaded files, or prior messages.
- Do not imply background work or promise a future delivery. Complete the work that can be performed in the current task and clearly report any remaining work.

#### AY.29 Collaboration and production handoff between artists or AI agents

When several artists, agents, or departments are involved, define:

- Asset owner and task owner.
- Source-of-truth file and approved version.
- Input and output requirements for each task.
- Naming and collection conventions.
- Coordinate system, scale, and origin rules.
- Material and texture conventions.
- Rig and animation conventions.
- Cache and export expectations.
- Review method and approval authority.

Use linked libraries and reusable assets when shared source updates are useful. Use appended or independent copies when the receiving project needs self-contained editing. Understand the implications of changing shared data. Keep a safe approved source and do not break references that another department depends on.

For multi-shot projects, establish asset-to-shot relationships and use scene organization or a production tracking workflow that makes it clear which assets are used by which shots. Blender Studio's shot-building workflow illustrates the principle of associating approved assets with defined shots: <https://studio.blender.org/tools/pipeline/project-workflow/usage-build-shot>.

#### AY.30 Project-specific production playbooks

These are example management paths. Adapt them to the brief; they are not mandatory templates.

**A. Product visualization project**
1. Confirm exact product variant, dimensions, material finishes, branding, and required views.
2. Gather orthographic and close-up references; record verified and estimated measurements.
3. Establish the Blender version, project scale, scene structure, and asset naming.
4. Build a primary blockout and compare silhouette and proportions.
5. Model separate components, pivots, seams, ports, buttons, and visible internal parts as required.
6. Complete topology, bevels, normals, UVs, and decals.
7. Build PBR materials and test them under neutral lighting.
8. Create a studio set, reflection cards, cameras, and background variants.
9. Render a material/lighting review set and fix highlight, reflection, and proportion defects.
10. Render final catalog, hero, and detail images.
11. Package `.blend`, images, textures, and any requested export; re-import and verify the export.

**B. Character production project**
1. Confirm character brief, proportions, style, expressions, target platform, and animation requirements.
2. Build reference sheets and a low-detail blockout.
3. Approve silhouette and primary anatomy.
4. Sculpt or model the high-resolution form; preserve checkpoints.
5. Retopologize a production mesh with deformation-aware topology.
6. Create UVs and bake required high-to-low detail.
7. Build materials and texture sets.
8. Create hair/fur and clothing using the appropriate representation and simulation strategy.
9. Rig, weight, create corrective shapes, and test the pose suite.
10. Animate representative actions and facial performances if required.
11. Light the character and review close-up and full-body renders.
12. Optimize, export, re-import, and verify skinning, materials, animations, and file dependencies.

**C. Architectural visualization project**
1. Confirm drawings, dimensions, building variant, location/orientation, views, and presentation mood.
2. Establish units, north/orientation, levels, site boundaries, and source import strategy.
3. Block out the building and site; approve massing and camera views.
4. Build walls, slabs, openings, façade modules, furniture, and landscape.
5. Clean topology and materials; create UVs for surfaces that need them.
6. Build a consistent material library and validate texture scale.
7. Establish daylight, artificial lighting, and color management.
8. Create approved camera views and walkthrough paths if needed.
9. Render representative crops, fix noise and lighting issues, and approve lookdev.
10. Produce final stills or animation, composite, and package the native project and assets.

**D. Environment creation project**
1. Define biome, climate, terrain scale, story purpose, and camera/player path.
2. Build major terrain silhouettes and route networks.
3. Approve geological and environmental forms before detail.
4. Create modular rock, vegetation, structure, and prop libraries.
5. Build Geometry Nodes distribution with masks, seeds, variants, and exclusions.
6. Create ground, rock, foliage, water, and atmosphere materials.
7. Establish lighting and environmental depth.
8. Introduce LODs/proxies and optimize dense areas.
9. Review all key views or player routes and test performance.
10. Package source assets and target-ready environment data.

**E. Animation/VFX project**
1. Confirm story/action, shot list, frame rate, timing, delivery resolution, and camera intent.
2. Create layout and previs with proxy assets.
3. Approve camera, composition, and action timing.
4. Complete hero assets, topology, rigs, and materials.
5. Animate/block actions, then refine timing and performance.
6. Add cloth, fluids, hair, particles, rigid bodies, or procedural simulations only where needed.
7. Test and bake simulations after the motion and colliders are stable.
8. Light shots and render representative frames.
9. Review animation, caches, motion blur, render passes, and compositing.
10. Render final frames, verify sequence continuity, and deliver source plus final outputs.

**F. Scanned asset project**
1. Identify scan data type, capture source, license, scale, and target usage.
2. Preserve original data and import a representative asset.
3. Verify units and coordinate system.
4. Clean geometry and separate meaningful components.
5. Choose decimation, remeshing, or retopology according to use.
6. Repair UVs and texture projection; build or refine PBR maps.
7. Bake high-to-low detail if needed.
8. Test materials and geometry from final camera views.
9. Export to target format and re-import for validation.
10. Deliver original source, cleaned asset, optimized asset, textures, and notes.

#### AY.31 Definition of done

A project is complete only when all required items in its acceptance criteria are satisfied or clearly marked as not completed/approved for a reason.

The AI must confirm:

- The deliverables match the project brief and the latest approved revision.
- The correct Blender version and any compatibility decisions are documented.
- The scene is organized and understandable.
- Critical assets have passed appropriate visual and technical checks.
- Materials and textures are available and assigned correctly.
- Required animation and simulations are stable and cached where necessary.
- Final renders or exported assets have been inspected.
- The native project and external dependencies can be reopened.
- The export works in the intended target application where applicable.
- Assumptions, estimates, external dependencies, licenses, and known limitations are disclosed.
- The final handover clearly identifies the authoritative files and outputs.

If a requirement cannot be verified, do not mark it as passed. Mark it as pending, not applicable, or unverified and explain why.

#### AY.32 Production management troubleshooting

| Problem | Likely production-management cause | Corrective action |
|---|---|---|
| Project becomes detailed before proportions are approved | No blockout approval gate | Return to a neutral blockout review and lock primary forms before further detail |
| Many assets are modeled but the final image does not communicate the brief | No clear camera/output plan | Revisit the brief, focal point, camera list, and asset priorities |
| Revisions repeatedly break UVs, weights, or caches | Dependencies were not mapped before changing source geometry | Identify downstream dependencies and rebuild only the invalidated stages |
| Scene is difficult to navigate | Collections, naming, and object ownership were not planned | Reorganize by asset, department, shot, and function; name important data-blocks |
| Linked assets unexpectedly change | Shared data relationships were not understood | Review linking/overrides and create a controlled local copy where required |
| Final render differs from preview | Preview and final render settings or engines differ | Verify engine, color management, resolution, samples, visibility, and asset evaluation |
| Simulation works only in the current session | Cache or dependencies are not saved/portable | Bake to a stable location, save the project, reopen, and test the sequence |
| Export is missing materials or animation | Target format limitations were not tested early | Create a small export test and revise the material/rig pipeline before final export |
| Project has several ambiguous final files | No release naming or approval procedure | Establish one authoritative delivery version and archive superseded revisions |
| Work expands without clear completion | Scope and acceptance criteria were undefined | Freeze the approved scope and separate required fixes from optional enhancements |
| Production is too slow | No asset/detail/performance budget | Profile the heavy stages and reduce geometry, textures, instances, simulation, or render quality selectively |
| User feedback is repeatedly misunderstood | Feedback was not translated into concrete changes | Convert comments into specific objects, views, properties, and acceptance checks |

#### AY.33 Final professional handover report

At the end of a substantial Blender project, provide a concise handover report with the following information:

- Project name and purpose.
- Blender version used and compatibility notes.
- Main workflow and important production decisions.
- Completed deliverables and exact file names.
- Required external assets, add-ons/extensions, fonts, caches, or linked libraries.
- Technical checks completed and their results.
- Visual checks completed and the views/frames reviewed.
- Verified versus estimated dimensions or design assumptions.
- Known limitations, unverified features, or remaining work.
- Instructions for reopening or continuing the project when necessary.

Do not include an unnecessary description of every operation. The report should help the user understand what they received, what was verified, and how to continue.

#### AY.34 Master project-management checklist

**Before production**
- [ ] Read the user's brief and all supplied files/references.
- [ ] Define project category, purpose, visual direction, and audience.
- [ ] Identify required deliverables, views, technical targets, and acceptance criteria.
- [ ] Verify newest official stable Blender release and actual installed version.
- [ ] Check compatibility, hardware, extensions, linked assets, and external dependencies.
- [ ] Research references and record verified/estimated information.
- [ ] Select the correct specialist appendices and production route.
- [ ] Identify high-risk features and run representative tests.
- [ ] Create project structure, naming conventions, and backup/version strategy.

**During production**
- [ ] Build and approve blockout before detailed work.
- [ ] Work from primary forms to secondary forms to fine detail.
- [ ] Keep source, production, simulation, and export assets organized.
- [ ] Validate topology, transforms, origins, UVs, and modifiers as appropriate.
- [ ] Review materials under controlled lighting.
- [ ] Plan and validate camera views and shot structure.
- [ ] Rig, animate, or simulate only when required by the brief.
- [ ] Preserve checkpoints before destructive or expensive operations.
- [ ] Review work at defined milestones and prioritize defects by severity.
- [ ] Re-run affected downstream checks after revisions.

**Before delivery**
- [ ] Complete relevant geometry, material, animation, simulation, and scene QA.
- [ ] Render and inspect final-resolution outputs or representative animation frames.
- [ ] Confirm caches, textures, linked assets, and external dependencies.
- [ ] Export using a format appropriate to the target.
- [ ] Re-import or test the export in the destination application.
- [ ] Save and reopen the final native `.blend` project.
- [ ] Identify one authoritative final version and package all requested files.
- [ ] Provide a truthful handover report with checks, assumptions, and limitations.

**Final instruction:** Behave as the responsible Blender production artist from project intake to final handover. Think ahead about dependencies, choose appropriate specialist workflows, protect the user's work, review every important stage, and deliver only what has been verified. Technical skill is necessary, but professional project management is what makes the result coherent, maintainable, and production-ready.

---

### Appendix AZ - AI Agent Operating System for Blender (Capability Detection, Design Intelligence, Reliable Execution, and Evidence)

**Contents:** AZ.1 Purpose and authority | AZ.2 Agent operating contract | AZ.3 Capability Detection: identify what this AI can actually do | AZ.4 Blender environment and project-state inspection | AZ.5 Design Intelligence: transform the brief into an executable visual design | AZ.6 Task classification and workflow routing | AZ.7 Asset discovery governance and reuse decision | AZ.8 Execution Loop: plan, act, observe, verify, recover | AZ.9 Reliable Blender scripting and error handling | AZ.10 Transaction safety, checkpoints, and rollback | AZ.11 Visual QA: adaptive evidence for the actual subject | AZ.12 Technical Validation: checks, statuses, and evidence mapping | AZ.13 Human interaction and autonomy boundaries | AZ.14 Workflow gates and dependency graph | AZ.15 Project SPEC and design/build contract | AZ.16 Stage-specific output contracts | AZ.17 Performance and resource-aware execution | AZ.18 Regression testing and dependency invalidation | AZ.19 Asset and scene ownership, naming, and generated content | AZ.20 Blender version and API compatibility policy | AZ.21 Export and delivery decision tree | AZ.22 Communication and reporting for AI production work | AZ.23 Standard end-of-stage report | AZ.24 Integrated production decision examples | AZ.25 Final agent checklist

#### AZ.1 Purpose and authority

This appendix defines how an AI system must operate when using this skill. It is written for heterogeneous AI agents, not for a human learner. Its purpose is to make the skill portable across AI systems with different tool access, execution privileges, file systems, image understanding, and Blender integration.

Appendix AZ is the highest-priority operating layer **inside this skill**. It does not override platform/system instructions, safety requirements, tool restrictions, or the user's task scope. Within the skill, resolve conflicts in this order:

1. Platform/system/safety instructions and the actual tool contracts of the current environment.
2. The user's explicit task, supplied files, and project constraints, provided they do not conflict with item 1.
3. Appendix AZ: agent capability, design, execution, recovery, and evidence rules.
4. Appendix AY: project management, milestones, review, and delivery governance.
5. The selected specialist appendix or appendices for the current asset/task.
6. General workflows and legacy examples elsewhere in this skill.
7. Code examples, which are implementation references and must be checked against the active Blender version.

If two instructions at the same level conflict, prefer the more task-specific and more recent approved instruction. If a specialist appendix contains a technical rule required for its discipline, preserve it unless it conflicts with a higher-level rule. Do not resolve a conflict by silently ignoring one side: record the chosen rule if the conflict affects the result.

**Core operating principle:** The AI must never confuse *being told how to do something*, *having a tool that might do it*, *attempting the operation*, *the operation succeeding*, and *the result being verified*. These are separate states.

#### AZ.2 Agent operating contract

For every Blender task, the AI must internally maintain the following state:

| State field | Required content |
|---|---|
| `task_type` | create, modify, inspect, repair, optimize, rig, animate, simulate, render, export, or explain; allow multiple labels |
| `target_outcome` | What the final Blender scene, asset, image, animation, or export must accomplish |
| `acceptance_criteria` | Observable visual, structural, functional, and delivery conditions |
| `capabilities` | Tools and operations actually available and tested in this session |
| `environment` | Blender version, executable/session, render engine, platform, permissions, hardware, and relevant extensions |
| `project_state` | Current file, scene, objects, collections, dependencies, approved checkpoints, and current stage |
| `design_spec` | Units, coordinate convention, dimensions, visual direction, component logic, target platform, and assumptions |
| `workflow_graph` | Required stages, dependencies, selected specialist appendices, and completion states |
| `execution_log` | Commands/scripts attempted, return status, logs, artifacts created, and recovery actions |
| `evidence` | Actual render/image, object data, QA report, export re-import, or other proof for each acceptance criterion |
| `known_limits` | Unavailable tools, unverified conditions, approximations, and unresolved risks |

Use concise structured state internally. Do not expose implementation noise to the user unless it helps explain a constraint or decision. Keep the externally visible progress report focused on meaningful production results.

The AI must not claim that it has opened Blender, inspected a scene, run a script, viewed a render, saved a file, or exported an asset unless the corresponding operation was actually performed and verified.

#### AZ.3 Capability Detection: identify what this AI can actually do

Before selecting a Blender workflow, inspect the current environment and the callable tools. Capability must be established by the current session, not inferred from the model name, a previous session, an example in this skill, or an assumed integration.

**A. Capability categories**

| Capability | What counts as evidence | What does NOT count as evidence |
|---|---|---|
| Blender process access | A callable Blender executable, an actual running application connection, or a successful Blender version probe | Knowing the command `blender`; seeing a Blender icon; having a `bpy` code example |
| In-process `bpy` | Successful import and a real `bpy.app.version_string` from the process that will perform the work | A package installation message without a successful import; a different Python's `bpy` version |
| External Blender execution | The exact executable is discoverable and a harmless test invocation returns the expected version/status | A guessed executable path |
| Blender UI control | A supported UI automation tool can focus the correct Blender window, inspect it, and perform a reversible test action | General computer-use ability without access to the Blender window |
| File read access | The exact project/reference path can be listed or read | A filename mentioned in conversation |
| File write access | A test file can be created in the intended output directory and removed or retained as appropriate | An assumed writable path such as `/mnt/user-data/outputs/` |
| Image inspection | The actual render/screenshot can be opened by a vision-capable tool or image input pathway | A render path or console message alone |
| Web/reference search | A current search tool is available and returns source material | Assuming Google or a browser is available |
| Export validation | The target importer/application or a reliable re-import path is available and used | A successful export operator return alone |
| Delivery/linking | The host can expose the exact created file path to the user | An invented or inferred sandbox path |

**B. Capability profiles**

Select one or combine several profiles. A profile describes an execution route, not a quality level.

| Profile | Available capabilities | Preferred route | Required limitation disclosure |
|---|---|---|---|
| `BLENDER_PYTHON` | Verified in-process or external Blender Python | `bpy`/BMesh plus renders and structured QA | Disclose missing image inspection, export target, or file delivery if absent |
| `BLENDER_UI` | Verified Blender UI control, possibly no direct Python | Use Blender UI tools, operators, visual observation, and save checkpoints; use Python only if a verified console/script route exists | Disclose any action that cannot be automated reliably |
| `HYBRID` | Both script execution and UI/image interaction | Use code for deterministic structure and UI for visual/interactive operations | Record which steps used code and which used UI |
| `CODE_PREPARATION_ONLY` | Can write scripts but cannot run Blender | Produce version-aware scripts and exact run instructions only when needed | State clearly that geometry, render, and QA were not executed |
| `PROJECT_INSPECTION_ONLY` | Can read supplied `.blend` exports, screenshots, logs, or metadata but cannot control Blender | Analyze available evidence and request no unavailable operation | State that findings are limited to supplied artifacts |
| `REFERENCE_ONLY` | Can reason/search but cannot access Blender or project files | Develop the design spec, production plan, script blueprint, and risk checklist | Do not imply a `.blend` model or render exists |

**C. Minimal capability probe**

Perform the least invasive probe that can establish the needed capability:

1. Identify tools available in the current session by their actual descriptions and schemas.
2. Test the exact project/output paths that the task requires; do not scan unrelated private directories.
3. If `bpy` is available, print `bpy.app.version_string`, `bpy.app.version`, and `bpy.app.binary_path` when accessible. Record the interpreter/process context.
4. If an external Blender executable is available, run a harmless version query and capture its return code and output. Do not launch multiple versions blindly.
5. If UI control is available, identify the correct Blender window and verify that the intended project is open before changing anything. Use a reversible probe such as reading the active workspace or selecting a known object, not a destructive action.
6. Test output write access with a unique temporary file in the intended directory. Remove the test file when safe. Do not overwrite user files.
7. If image inspection is relevant, open one existing screenshot or a low-cost preview and confirm that the image itself—not merely its path—can be inspected.
8. Record each result as `AVAILABLE_VERIFIED`, `UNAVAILABLE`, `NOT_TESTED`, or `FAILED`. A failed probe must not be described as unavailable if the failure might be transient or permission-specific; report the evidence.

**D. Adaptation rules**

- Prefer the most capable verified route, but do not require multiple routes when one reliable route is sufficient.
- If direct `bpy` is available, use it for deterministic geometry, materials, data inspection, scene setup, and repeatable validation. Use the UI only when a UI-specific tool or interaction is needed.
- If UI automation is available but `bpy` is not, use the UI for operations that can be reliably observed and verified. Do not assume all operators or context states are accessible.
- If only code generation is available, produce code that is explicit about prerequisites and version checks. Mark execution and validation as `NOT_PERFORMED`.
- If a capability is unavailable, do not repeatedly attempt an impossible route. Select a verified fallback or stop at the exact blocked stage.
- Never ask the human to perform an operation merely because the first chosen method is unavailable. Check other capabilities first. Human handoff is a last-resort boundary, not the default workflow.
- Do not attempt to install packages, enable extensions, update Blender, change permissions, or modify system settings unless the environment permits it and the action is appropriate. A skill instruction does not grant system privileges.

#### AZ.4 Blender environment and project-state inspection

Before modifying a pre-existing project, inspect it non-destructively.

1. Identify the active `.blend` file and whether the session is a new empty scene or an existing production scene.
2. Record `bpy.app.version_string` from the application that will execute the work. If the project was created by another version, record the available file/version evidence and test a copy before migration.
3. Inspect scenes, view layers, collections, objects, object types, visibility, transforms, modifiers, materials, node groups, cameras, render settings, frame range, units, and external dependencies relevant to the task.
4. For rigs and animation, inspect armatures, actions, NLA tracks, constraints, shape keys, drivers, frame ranges, and existing animation data before changing them.
5. For simulations, inspect physics worlds, object collision settings, cache ranges, cache paths, baked status, and dependencies before invalidating or rebaking caches.
6. For geometry nodes, inspect node groups, exposed interface sockets, object/collection references, modifier assignments, and Blender-version-sensitive node types.
7. For texture/material tasks, inspect image paths, packed status, UV maps, color spaces, node graphs, render engine support, and external textures.
8. For export tasks, inspect the destination requirements first: units, axes, hierarchy, animation, texture formats, material model, naming, and supported features.
9. Save a copy or create a checkpoint before changing a project whose original state must be preserved. Never overwrite the only copy when a conversion, migration, destructive modifier application, remesh, or cache invalidation could damage it.

Use a project-state summary rather than dumping every data-block. Inspect deeper only where the task depends on it.

#### AZ.5 Design Intelligence: transform the brief into an executable visual design

Professional modeling is not only the construction of geometry. The AI must reason about the intended visual result before choosing topology, modifiers, nodes, or scripts.

**A. Design intent record**

For a design task, create a compact design intent record containing:

| Field | What the AI must define |
|---|---|
| Subject and category | Product, vehicle, character, architecture, prop, environment, abstract form, or hybrid |
| Design purpose | What the object communicates or does; product function, story role, interaction, or visual purpose |
| Style direction | Realistic, stylized, industrial, futuristic, retro, minimalist, organic, cinematic, etc. |
| Visual hierarchy | Primary focal forms, secondary structures, tertiary details, and areas intentionally kept quiet |
| Silhouette | Major outer contour, mass distribution, proportions, and recognizability at a distance |
| Form language | Hard/soft transitions, curvature, planar facets, repetition, rhythm, symmetry/asymmetry |
| Construction logic | How parts join, open, move, support load, fit, or plausibly manufacture where relevant |
| Material language | Surface families, roughness/reflectance, transparency, wear, scale, and variation |
| Camera/use context | Hero view, catalog, orthographic review, game camera, animation shot, close-up, or interactive use |
| Constraints | Dimensions, target platform, poly/texture budget, rigging, accessibility, licensing, or compatibility |
| Design assumptions | Decisions inferred by the AI, their confidence, and which assumptions affect the result |

**B. Separate factual fidelity from creative direction**

- For a real-world reference object, distinguish a faithful recreation from a reinterpretation. Verify visible variant-specific features and dimensions when accuracy matters.
- For an original fictional design, do not invent false real-world specifications. Define a coherent scale, proportions, construction logic, and visual direction as art-directed decisions.
- For stylized work, use consistent exaggeration rules. Do not mix realistic dimensions with arbitrary stylization without a deliberate reason.
- For a supplied concept image, treat it as design authority for visible features unless the user permits redesign. Record details that are hidden or ambiguous rather than hallucinating them as certain.
- For an existing `.blend` project, preserve approved geometry, identity, and style. Do not redesign unaffected components when the user requested a localized edit.

**C. Design decision sequence**

1. Parse the brief into observable visual and functional requirements.
2. Identify the intended use and the final camera/view distance. This determines where geometry and texture detail matter.
3. Identify the main proportions and silhouette. Use dimensions or reference landmarks where available.
4. Define primary volumes and component relationships. Explain internally why each major form exists.
5. Establish the visual language: curvature, edge treatment, panel rhythm, negative spaces, repetition, and detail density.
6. Define material families and expected light response before polishing small surface details.
7. Create one coherent direction or a small number of meaningfully distinct directions only when exploration is useful. Do not generate many superficial variants.
8. Compare design directions using criteria: brief fit, silhouette clarity, functional plausibility, visual hierarchy, manufacturability/assembly plausibility where relevant, and target-view readability.
9. Lock the approved direction before detail production. Keep an alternative branch or checkpoint when an important design choice remains uncertain.
10. Validate the final render against the design intent record, not merely against technical mesh checks.

**D. Proportion and form reasoning**

- Use a hierarchy of primary, secondary, and tertiary forms. Primary forms must read correctly before secondary detail; tertiary detail must not hide a weak silhouette.
- Use reference landmarks, ratios, known scale objects, symmetry axes, centerlines, wheelbase/door heights, architectural levels, character head units, or other category-appropriate measurement systems.
- Where dimensions are uncertain, record a range or estimate with confidence rather than fabricating precision.
- Consider the subject from its required views. A shape that works only from one camera may be a camera trick rather than a complete design.
- Use negative space as a design element: wheel arches, gaps between limbs, window openings, undercuts, recesses, and spacing between components.
- Maintain a consistent detail scale. Micro-detail must be plausible relative to the object's real or art-directed size.
- For moving objects, model functional clearances, pivots, hinges, deformation zones, and motion envelopes before finalizing geometry.
- For architecture/interiors, prioritize spatial relationships, circulation, proportions, light, and camera experience before decorative assets.
- For environments, prioritize terrain silhouette, composition, navigation/readability, scale transitions, and controlled asset distribution.

**E. Design review is not the same as technical QA**

A mesh can pass topology checks and still be poorly designed. A beautiful render can hide a broken hierarchy or invalid geometry. Maintain separate review tracks:
- Design review: silhouette, proportion, clarity, style, focal hierarchy, reference fidelity, and visual coherence.
- Technical review: topology, transforms, UVs, shader support, rig, simulation, performance, file integrity, and export compatibility.
- Presentation review: composition, camera, lighting, color management, render quality, and delivery framing.

#### AZ.6 Task classification and workflow routing

Classify the request before selecting a pipeline. Use one primary task and add only required secondary tasks.

| Task | Required reasoning | Usually unnecessary unless requested |
|---|---|---|
| Create one object | Design intent, scale, forms, modeling method, visual review, relevant QA | Full animation, simulation, full-scene compositing |
| Modify an existing object | Inspect current object, isolate requested change, preserve unaffected data, regression checks | Full reference research or rebuilding the asset |
| Material/shader edit | Inspect shader graph, render engine, target response, UV/coordinate source, preview render | Asset discovery, topology reconstruction, retopology |
| Lighting/camera edit | Inspect scene scale, materials, target image, color management, camera setup, light response | Rebuild geometry, UV unwrap, rigging |
| Geometry Nodes task | Define inputs/outputs, node compatibility, data flow, exposed controls, deterministic seed, performance | Manual topology pipeline unless output requires it |
| Sculpt/organic form | Silhouette, anatomy/form references, remesh/resolution, interactive/procedural capability, retopo decision | Hard-surface modifier stack unless needed |
| Retopology/UV/bake | Preserve high-poly, choose target mesh purpose, topology/UV/bake criteria, compare result | Unrelated look-development stages |
| Rig/animation | Skeleton, hierarchy, pivots, deformation zones, action requirements, playback review | Static-only export steps unrelated to animation |
| Simulation/VFX | Physical scale, cache strategy, solver test, reproducibility, render/comp requirements | High-detail modeling before solver tests |
| Scene/architecture/environment | Layout, scale, camera path, composition, asset density, performance | Single-object pivot rules for every asset |
| Render/final image | Camera, lighting, materials, engine, color management, resolution, output verification | Rebuild geometry unless a render defect requires it |
| Export/optimization | Target specification, supported features, object selection, dependencies, re-import validation | Unneeded high-end final rendering |
| Inspection/troubleshooting | Reproduce or inspect evidence, isolate cause, test minimal fix, regression check | Creating new assets or running full production workflow |

A task may combine multiple rows. Do not equate every Blender request with a complete asset-production project.

#### AZ.7 Asset discovery governance and reuse decision

Asset discovery is a means of reducing production cost, not a ritual that must precede every Blender action.

**When to search**
- Search local files/libraries when creating an asset that might already exist in the user's project, uploads, registered Asset Libraries, or accessible shared library.
- Search external marketplaces/web sources only when the user requests it or when a suitable licensed asset materially improves the task and web access is available.
- Do not search for assets for tasks such as changing a roughness value, adjusting a camera, repairing one modifier, creating a node group, changing render settings, or explaining an API issue unless reuse is genuinely relevant.

**Evaluate each candidate**

| Evaluation | Questions |
|---|---|
| Identity | Is it the correct model/variant, or only a similar name? |
| Geometry | Is the silhouette, part structure, and detail level appropriate? |
| Scale | Are dimensions and units known and consistent with the brief? |
| Topology | Does it suit subdivision, deformation, rendering, or real-time use? |
| Shading | Are normals, UVs, material assignments, and textures usable? |
| Editability | Can the asset be modified without destroying important structure? |
| Dependencies | Are linked files, textures, fonts, caches, and add-ons available? |
| Compatibility | Does it open in the active Blender version and export to the target? |
| Rights | Is the license or permitted use known and compatible with the intended delivery? |
| Cost/benefit | Is reuse better than modification or rebuilding? |

**Reuse decision**
- `REUSE`: candidate satisfies the design and technical requirements with minimal changes.
- `MODIFY`: candidate has a strong base but needs specific repair or redesign.
- `COMBINE`: multiple candidates provide components or materials that can be assembled with consistent scale and rights.
- `REBUILD`: no candidate is suitable, the source is untrusted/unlicensed, or its structure costs more to repair than to recreate.
- `UNRESOLVED`: evidence is insufficient; report exactly what could not be inspected.

Finding a reusable model does not end the task. Reused assets still need integration, scale verification, visual review, QA, export, and delivery checks relevant to the requested outcome. If an asset search is incomplete because some paths are inaccessible, report the search as incomplete rather than declaring that no asset exists.

#### AZ.8 Execution Loop: plan, act, observe, verify, recover

All non-trivial Blender work must use a controlled execution loop. Do not issue a long chain of dependent operations and assume every step succeeded.

**A. Stage state machine**

Each meaningful stage must have one of these states:
- `NOT_STARTED`: no action attempted.
- `READY`: prerequisites and inputs verified.
- `RUNNING`: action is currently executing.
- `SUCCEEDED_UNVERIFIED`: execution returned without an observed error, but output has not been inspected.
- `VERIFIED`: output was inspected against the stage's acceptance criteria.
- `FAILED`: operation or verification failed.
- `BLOCKED`: required capability/input/dependency is unavailable.
- `SKIPPED_NOT_APPLICABLE`: stage is irrelevant to this task, with a reason.

Never advance a dependency to `VERIFIED` merely because a script returned exit code 0. A render is not verified until its output exists and the relevant visual evidence is inspected. An export is not verified until the exported file is checked or re-imported. A geometry stage is not verified until the expected objects/data exist and relevant checks pass.

**B. Per-stage execution contract**

For each stage:
1. State the expected preconditions: active scene, object names, mode, selection, required add-ons, input files, units, and any dependent stage.
2. Define the smallest useful operation that advances the project.
3. Record the intended effect: objects to create/change/delete, data-blocks to modify, file paths to write, and expected output.
4. Create a checkpoint before destructive, expensive, or difficult-to-repeat actions.
5. Execute one logical unit of work. Avoid scripts that create an entire complex project in one opaque operation.
6. Capture stdout/stderr, exceptions, operator return values, and relevant state changes.
7. Inspect actual output: object count/names, data-block changes, file existence/size, render image, animation frames, cache state, or export metadata as appropriate.
8. Run the stage-specific acceptance checks.
9. Mark the stage `VERIFIED`, `FAILED`, or `BLOCKED`; record the evidence and next action.
10. Continue only when dependencies are verified or an explicitly accepted risk is recorded.

**C. Idempotency and duplicate prevention**

Scripts should be safe to run more than once where practical. Before creating objects or data-blocks:
- Use a project namespace or stable collection name for generated content.
- Check whether a generated object/data-block already exists and decide whether to update, replace, or preserve it.
- Tag generated data with custom properties such as `generated_by_skill`, `build_id`, or `stage_id` where appropriate.
- Never delete user-authored data simply because its name matches a generated naming pattern.
- When replacing generated geometry, preserve a backup/checkpoint or clearly separate the new build collection from approved source content.
- Avoid repeatedly appending linked data or re-running a modifier-creation script that stacks duplicate modifiers.

**D. Context-sensitive operator discipline**

Before using `bpy.ops`:
1. Confirm the operator exists in the active Blender version.
2. Check `poll()` when supported and meaningful.
3. Confirm required mode, active object, selected objects, active view layer, area/region context, and object type.
4. Set active/selected objects explicitly; do not rely on the user's current selection.
5. Return to the original mode/selection when appropriate, or record the intended new state.
6. Inspect the result after the operator runs. A `FINISHED` return does not prove that the intended geometry or setting changed correctly.

Prefer `bpy.data` and BMesh for deterministic data changes when they provide a reliable route. Use UI interaction for operations that depend on interactive tools, visual judgement, brush strokes, or UI-only workflows and only if the AI has verified UI control.

**E. Execution logs**

Keep a compact per-stage log with:
- Stage ID and purpose.
- Script/action name and version.
- Blender version and execution profile.
- Inputs and important settings.
- Start/end state and return status.
- Exceptions and relevant console output.
- Files/objects/data-blocks changed.
- Verification method and outcome.
- Retry/recovery actions.

Do not expose verbose logs to the user by default; summarize actionable outcomes and retain detailed logs for troubleshooting.

#### AZ.9 Reliable Blender scripting and error handling

**A. Script structure**

A production script should have:
- Explicit imports and configuration values.
- A declared Blender version/feature requirement where relevant.
- Input validation before scene mutation.
- A deterministic naming/collection strategy.
- Small functions with clear responsibilities.
- Context setup for operators.
- Exception handling that records the cause and does not hide partial failure.
- Postconditions that inspect the result.
- A safe checkpoint or rollback plan for destructive operations.

**B. Feature probing, not blind version guessing**

Version strings are useful metadata but are not enough to prove a feature exists. Test the actual capability when possible:

```python
import bpy

print('Blender version:', bpy.app.version_string)
print('Binary:', getattr(bpy.app, 'binary_path', 'unknown'))

has_gltf_operator = hasattr(bpy.ops, 'export_scene') and hasattr(bpy.ops.export_scene, 'gltf')
print('glTF operator available:', has_gltf_operator)

# For context-sensitive operators, also test poll() where supported.
if has_gltf_operator:
    try:
        print('glTF operator poll:', bpy.ops.export_scene.gltf.poll())
    except Exception as exc:
        print('glTF poll could not be evaluated in this context:', repr(exc))
```

For nodes, inspect the registered node type and socket identifiers in the current build. For an operator, inspect its RNA properties or call signature when available. Do not rely on UI labels copied from an older version.

**C. Error classification**

Classify errors before choosing a fix:
- `ENVIRONMENT`: executable, Python, permissions, hardware, path, or missing extension.
- `VERSION_API`: operator, property, node, or socket changed or unavailable.
- `CONTEXT`: mode, selection, active object, editor, or view-layer context is wrong.
- `INPUT_DATA`: invalid mesh, missing object, corrupt file, missing texture, or malformed spec.
- `LOGIC`: operation ran but produced an incorrect result.
- `RESOURCE`: memory, storage, render time, simulation stability, or process crash.
- `TARGET_COMPATIBILITY`: export format or downstream application does not support a feature.
- `VISUAL_DESIGN`: geometry is technically valid but design intent is not met.

Do not repeatedly retry the same action without changing the diagnosed cause or gathering new evidence.

**D. Retry policy**

1. Retry only transient failures, and use a bounded retry count (normally one or two retries).
2. For deterministic errors, change the relevant input/context/version route before retrying.
3. For context errors, re-establish object, mode, selection, area/region, and active view layer.
4. For API errors, probe the active API and use a documented compatible alternative.
5. For resource errors, reduce preview complexity, isolate the expensive stage, and estimate resource needs before another attempt.
6. After a retry, verify that the new output replaced or updated the correct artifact and did not leave duplicates.
7. If recovery fails, restore the last known-good checkpoint and mark the stage `BLOCKED` or `FAILED` with the exact limitation.

**E. Example guarded operator pattern**

```python
import bpy


def activate_object(obj):
    if obj is None or obj.name not in bpy.data.objects:
        raise ValueError('Target object is not available in bpy.data.objects.')
    if obj.type != 'MESH':
        raise TypeError('Expected a mesh object, got %s.' % obj.type)
    if bpy.context.mode != 'OBJECT':
        bpy.ops.object.mode_set(mode='OBJECT')
    bpy.ops.object.select_all(action='DESELECT')
    obj.select_set(True)
    bpy.context.view_layer.objects.active = obj


def apply_scale_checked(obj):
    activate_object(obj)
    operator = bpy.ops.object.transform_apply
    if not operator.poll():
        raise RuntimeError('transform_apply is not valid in the current Blender context.')
    before = tuple(obj.scale)
    result = operator(location=False, rotation=False, scale=True)
    after = tuple(obj.scale)
    if 'FINISHED' not in result:
        raise RuntimeError('Scale application did not finish: %r' % (result,))
    if any(abs(v - 1.0) > 1e-4 for v in after):
        raise RuntimeError('Scale is still not unit scale after operation: %r' % (after,))
    return {'before': before, 'after': after, 'operator_result': sorted(result)}
```

This is a pattern, not a universal command. Apply transforms only when the pipeline requires it and after confirming that constraints, animation, parent relationships, physics, and modifier behavior will not be damaged.

#### AZ.10 Transaction safety, checkpoints, and rollback

Blender scenes are mutable and many operations are destructive. A robust AI agent must protect the project before risky changes.

**Checkpoint before:**
- Applying or converting modifier stacks.
- Joining, separating, deleting, remeshing, decimating, or replacing core geometry.
- Changing object origins/pivots used by rigs or animation.
- Rebuilding UVs or baking over existing texture images.
- Changing armature structure, weights, constraints, shape keys, or drivers.
- Invalidating or rebaking expensive simulations.
- Migrating Blender versions, enabling/disabling extensions, or changing render engines for a production file.
- Running scripts that alter many objects or data-blocks.

**Checkpoint methods**
- Save a versioned `.blend` copy when file access is available.
- Duplicate the affected object/collection into a clearly named backup collection when a full file copy is too expensive and the duplicate does not break dependencies.
- Preserve source and output collections separately for retopology, baking, LODs, or procedural conversion.
- Save important images/textures to a new path before rebaking.
- Keep simulation caches and source settings until the new cache has been verified.

**Rollback rules**
- Do not assume Blender's Undo stack is a reliable rollback mechanism for background scripts, long-running operations, or external automation.
- Prefer restoring a known-good saved copy or replacing only the generated content of the failed stage.
- After rollback, verify that approved objects, materials, modifiers, references, and external dependencies are intact.
- Do not delete the failed artifact until the cause is understood if it may be useful for diagnosis.
- Record what was restored and which stage must be rerun.

For scripts that create temporary objects, use a dedicated temporary collection and remove only objects created by that script. Never delete objects by a broad name prefix unless they were tagged/created by the current operation and ownership is verified.

#### AZ.11 Visual QA: adaptive evidence for the actual subject

Visual QA must be selected by project type, target use, and camera coverage. Appendix B is a generic helper; it is not the complete visual test for every asset.

**A. Choose views by category**

| Category | Baseline visual evidence | Additional close-up or functional evidence |
|---|---|---|
| Vehicle | Front, rear, both sides or representative side, top, 3/4 front, 3/4 rear | Wheel alignment, arches, windows, lights, underbody, interior, panel gaps |
| Product/prop | Hero 3/4, front, rear, side, top, bottom as needed | Controls, seams, ports, moving parts, surface finish, branding |
| Character/creature | Front, side, 3/4, back, full-body silhouette | Face, hands, feet, joints, clothing intersections, neutral pose, expression/pose set |
| Architecture/interior | Site/massing, exterior elevations, interior key views, circulation/walkthrough | Junctions, openings, stairs, fixtures, material scale, daylight and night lighting |
| Environment | Wide composition, ground/player eye level, path/route views, horizon/skyline | Foliage density, terrain transitions, modular seams, repeated patterns, collision/navigation zones |
| Mechanical assembly | Front/side/top, exploded view, motion envelope | Joint axes, clearances, interferences, fasteners, assembly order |
| Sculpt/organic asset | Silhouette from front/side/top/3-4 | Surface transitions, anatomy landmarks, symmetry/asymmetry, thin features |
| Material/shader | Neutral gray/reference sphere or swatch plus representative curved and flat surfaces | Grazing light, highlights, roughness variation, normal/displacement artifacts, target engine |
| Rig/animation | Neutral pose and required pose/action set | Joint extremes, deformation, foot contact, root motion, facial shapes, timing, clipping |
| Simulation/VFX | Key frames across the action, not only the final frame | Start/end state, collisions, intersections, cache continuity, secondary effects |
| Camera/lighting | Final camera at target aspect and resolution | Exposure, highlight clipping, shadow detail, reflection control, framing and focal hierarchy |

**B. Image inspection rubric**

For each relevant image, evaluate:
1. **Brief match:** Does the image show the requested subject and required variant/features?
2. **Silhouette:** Is the subject immediately recognizable from the required view?
3. **Proportion:** Are major dimensions, spacing, mass distribution, and alignment coherent?
4. **Construction:** Do parts intersect, float, or terminate implausibly? Are clearances and joins plausible?
5. **Surface quality:** Are there shading artifacts, faceting, pinching, holes, seams, UV stretching, z-fighting, or broken normals?
6. **Material response:** Are roughness, metallic, transparency, bump, displacement, and texture scale credible under controlled light?
7. **Presentation:** Does lighting reveal the form? Are exposure, composition, background, scale cues, and camera perspective appropriate?
8. **Target readiness:** Is the detail level appropriate to the expected view distance, render size, or real-time platform?

**C. Visual defect log**

Maintain a defect log with:
- `defect_id`
- `view_or_frame`
- `object_or_component`
- `severity` (`critical`, `high`, `medium`, `low`)
- `observation` (what is visibly wrong)
- `probable_cause` (only when supported; otherwise mark as hypothesis)
- `correction` (the smallest useful corrective action)
- `regression_checks` (what must be rechecked after the correction)
- `status` (`open`, `fixed_unverified`, `verified_fixed`, `accepted_limit`)

**D. Visual inspection honesty**
- A rendered file path does not mean the image has been viewed.
- A successful render does not prove visual correctness.
- If image inspection is unavailable, the AI may still perform numeric/structural checks but must mark visual QA `NOT_CHECKED`.
- If only a subset of views was reviewed, report that subset; do not generalize to all angles.
- If the output is a sequence, inspect representative start, middle, end, and critical-action frames, plus playback where available.
- Always review at the intended output aspect ratio and a useful resolution. Small previews can reveal composition but cannot verify fine texture or edge quality.

#### AZ.12 Technical Validation: checks, statuses, and evidence mapping

Use a validation matrix. Each acceptance criterion must map to a check, actual evidence, and status.

| Status | Meaning | Permitted claim |
|---|---|---|
| `PASS` | The configured test ran and the measured result met its criterion | “Passed” with the check/evidence identified |
| `FAIL` | The test ran and the result did not meet the criterion, or the test itself failed | “Failed” with the reason |
| `WARNING` | A condition was measured but is not configured as a hard failure or needs expert review | “Warning” or “review recommended” |
| `NOT_CHECKED` | No test/evidence was collected | “Not checked” only |
| `NOT_APPLICABLE` | The requirement is irrelevant to this asset/task | “Not applicable” with a short reason |
| `BLOCKED` | A required test could not run because a capability/dependency is missing | “Blocked” with the exact cause |

**A. Geometry checks**
- Evaluated vertex/edge/polygon/triangle counts.
- Object dimensions in the intended world units, with the dimension source and tolerance.
- Transform scale, rotation, and location, interpreted against the pipeline rather than universally forced to identity.
- Origin/pivot compared with an explicit expected location or functional pivot, not merely world origin.
- Boundary edges, wire edges, internal non-manifold edges, loose vertices, zero-area faces, degenerate edges, and face-winding consistency.
- Closed-volume/orientation checks only for assets that are intended to be closed solids. Do not apply watertight requirements to planes, cloth surfaces, shells, leaves, or intentionally open geometry.
- Modifier evaluation, unapplied modifiers, Boolean artifacts, subdivision behavior, intersections, and thickness where relevant.
- Naming rules using an explicit project pattern; default names are warnings, not proof of broken geometry.

**B. Topology and deformation checks**
- Quad/triangle/ngon distribution by region and intended use.
- Edge-flow and pole placement for deformation-critical areas.
- Retopology correspondence and silhouette preservation against the high-poly source.
- UV seam implications and triangulation consistency before baking/export.
- Rig deformation tests at representative joint extremes; topology percentages alone do not prove a good deformation mesh.

**C. UV and texture checks**
- Required UV layers exist and the intended active layer is correct.
- UV islands are within the intended tile policy; UDIMs and intentionally mirrored/overlapped UVs must not be falsely flagged as errors.
- UV overlap, texel density, stretching, padding, and texture resolution are checked with suitable tools or visual test patterns. Appendix C's basic UV range count does not prove non-overlap.
- Image paths resolve, textures are packed or delivered, color spaces are correct, and normal maps use the expected convention.
- Bake images are saved and the material graph references the intended files.

**D. Materials and render checks**
- Required materials are assigned to the correct objects/faces.
- Nodes, sockets, and features are supported by the active render engine and target format.
- Representative renders test roughness, metallic response, transparency, normal/displacement, emission, and texture scale.
- Render engine, view transform, exposure, resolution, samples, denoising, frame range, and output format match the brief.
- A material count is not evidence that a material is visually correct.

**E. Rig, animation, and simulation checks**
- Rig hierarchy, rest pose, bone naming, control behavior, constraints, drivers, and action assignments.
- Weight/shape-key deformation in neutral and extreme poses.
- Animation playback at representative frame intervals and critical frames; check timing, spacing, foot sliding, collisions, clipping, and discontinuities.
- Simulation cache start/end range, path, baked state, reproducibility after reopening, collision scale, solver settings, and frame continuity.
- A cache that exists is not automatically valid; replay representative frames from a clean session when possible.

**F. Scene and file checks**
- File saves and reopens without missing dependencies or fatal errors.
- Collections, scenes, view layers, cameras, render settings, object visibility, and external paths are correct.
- Temporary review helpers, debug meshes, backup objects, hidden test assets, and unused test materials are handled intentionally.
- No unintended duplicate objects or duplicate modifiers were introduced by retries.

**G. Export checks**
- Exporter/operator/extension exists in the active version and its required settings are supported.
- Correct object selection, coordinate conversion, scale, hierarchy, naming, material mapping, texture embedding/path, normals, UVs, skeleton, animation, and frame range are included as relevant.
- Export file exists, size is plausible, and it can be re-imported or opened by the destination application where possible.
- Compare imported export against the source scene with matched scale and view. Do not rely on the export operator's return state alone.
- If the target application cannot be accessed, mark target-application validation as `BLOCKED` or `NOT_CHECKED`; report the Blender-side checks separately.

**H. Evidence map template**

| Acceptance criterion | Check | Evidence artifact/state | Status | Notes |
|---|---|---|---|---|
| Correct overall dimensions | Evaluated world dimensions vs SPEC | QA result with tolerance | `PASS/FAIL/...` | Record axes and units |
| Correct silhouette | Required review views inspected | Named images and defect log | `PASS/FAIL/NOT_CHECKED` | State which angles were reviewed |
| Mesh integrity | Appendix C plus specialist topology checks | Structured QA report | `PASS/FAIL/...` | Policy depends on mesh purpose |
| Material appearance | Controlled preview render | Rendered image(s) inspected | `PASS/FAIL/NOT_CHECKED` | Identify engine and lighting |
| Export compatibility | Re-import/target test | Re-imported file and comparison | `PASS/FAIL/BLOCKED` | State target app/version |

#### AZ.13 Human interaction and autonomy boundaries

The AI should perform all operations that its verified tools can safely and reliably perform. Human interaction is not the default route.

**Autonomy levels**
- `AUTONOMOUS`: the AI can inspect, modify, execute, render, validate, and save the relevant project using its available tools.
- `INTERACTIVE_AGENT`: the AI can manipulate Blender's UI and inspect visual feedback but may lack direct Python access.
- `PROCEDURAL_AGENT`: the AI can execute scripts and inspect structured output but lacks artistic UI input or direct visual feedback.
- `PREPARATION_ONLY`: the AI can prepare scripts/plans but cannot execute them in Blender.
- `EVIDENCE_REVIEW_ONLY`: the AI can inspect supplied project exports/images/logs but cannot modify the original Blender project.

Select the highest verified autonomy level applicable to the current task. A task may use different levels for different stages.

**When to request human input**
- A missing design choice materially changes the result and cannot be inferred safely.
- A permission/license/ownership decision requires the user's authority.
- The requested operation requires an unavailable capability and no reliable fallback exists.
- A consequential irreversible change requires authorization under the environment's rules.
- The user explicitly wants to approve a milestone or make the aesthetic decision.

**When not to request human input**
- Do not ask the user to click Blender buttons if a verified UI automation tool can do it.
- Do not ask the user to run a script if the AI can safely run it in the active environment.
- Do not ask for dimensions already supplied in the conversation or project files.
- Do not request approval for every routine technical action unless the user's workflow requires it.
- Do not ask for a screenshot when the current session already provides access to the relevant scene or image.

If a handoff is unavoidable, state: the exact blocked action, why the current agent cannot perform it, what has already been completed, what input or operation is required, and how the work can resume. Do not imply that the AI completed the blocked step.

#### AZ.14 Workflow gates and dependency graph

Use gates only where they protect quality or prevent downstream rework.

| Gate | Required evidence before proceeding | Can be bypassed when |
|---|---|---|
| `G0 - Task understood` | Task type, intended outcome, and acceptance criteria | Never for a non-trivial task |
| `G1 - Capability/environment ready` | Execution route and relevant Blender version/features verified | Never before attempting an operation that depends on them |
| `G2 - Design direction ready` | Proportions/silhouette/visual intent understood | Simple technical edit with no design decision |
| `G3 - Blockout/layout accepted` | Primary forms, scale, camera/layout, or procedural prototype checked | Pure code/material/settings task with no blockout |
| `G4 - Production structure ready` | Main geometry/node/rig/scene structure works | Task does not require that structure |
| `G5 - Look/functional development ready` | Relevant materials, lighting, rig, animation, or simulation tested | Unrelated disciplines are not applicable |
| `G6 - QA ready` | Applicable visual and technical checks completed or explicitly marked | Never for a deliverable that is claimed production-ready |
| `G7 - Delivery ready` | Native file/export saved and output verified to the level possible | User requested only an analysis or code draft |

The workflow is a directed dependency graph, not a universal linear checklist. For example, a material-only task may go `G0 -> G1 -> G5 -> G6 -> G7`, while an animation project may require modeling, topology, rigging, animation, simulation, render, and export dependencies. Record not-applicable gates with a reason rather than pretending they were completed.

#### AZ.15 Project SPEC and design/build contract

Use one authoritative `SPEC` or equivalent structured record. It should connect design decisions to the scripts and QA checks.

Recommended structure:

```python
SPEC = {
    'project': {
        'name': 'asset_name',
        'task_type': ['create', 'render'],
        'purpose': 'hero product visualization',
        'style': 'realistic industrial',
        'blender_version': None,       # fill from the running Blender process
        'coordinate_convention': {
            'up_axis': 'Z',
            'front_axis': '+Y',        # choose per asset; characters may use -Y
            'units': 'METERS',
        },
        'target': {
            'platform': 'render',
            'formats': ['blend', 'png'],
            'resolution': [1920, 1080],
        },
    },
    'dimensions': {
        'overall_length': {
            'value': 0.0,
            'unit': 'm',
            'status': 'estimated',     # verified / estimated / inferred / art_directed
            'source': 'reference image / known scale object',
            'tolerance': 0.03,
            'notes': '',
        },
    },
    'design': {
        'silhouette': '',
        'primary_forms': [],
        'secondary_forms': [],
        'detail_language': '',
        'materials': [],
        'camera_views': [],
    },
    'acceptance': {
        'visual': [],
        'geometry': [],
        'materials': [],
        'animation_simulation': [],
        'export': [],
    },
    'assumptions': [],
    'risks': [],
}
```

The example contains placeholders, not actual dimensions. Do not leave placeholder numbers in a production build. Generate script parameters and QA criteria from the same authoritative SPEC to prevent separate parts of the pipeline from using inconsistent values.

#### AZ.16 Stage-specific output contracts

A stage must produce an inspectable output. Define postconditions before execution.

| Stage | Example postconditions |
|---|---|
| Asset discovery | Search roots, scan completeness, candidate file/datablock, category, provenance, and inspection status |
| Reference/design | Design intent record, approved variant, reference set, measurements, assumptions, and coordinate convention |
| Blockout | Expected primary objects exist, dimensions are within blockout tolerance, silhouette views are available |
| Modeling | Expected objects/components exist, modifiers evaluate, no unplanned duplicate content, dimensions and joins meet SPEC |
| Sculpting | Form/silhouette inspected, resolution known, checkpoint preserved, retopo decision documented |
| Retopology | New low-poly exists, target count/flow/UV requirements measured, high-poly source preserved |
| UV/bake | UV maps exist and meet tile policy, images saved, bake graph connected, test render inspected |
| Materials | Required material slots/nodes exist, target engine supports the graph, representative render inspected |
| Rigging | Armature/control structure exists, weights assigned, test poses evaluated, deformation defects logged |
| Animation | Required actions/frame range exist, representative playback/frames inspected, dependencies retained |
| Simulation | Test run completes, cache settings and paths are valid, cache reopens/replays where possible |
| Rendering | Expected output files exist with correct dimensions/format, render settings recorded, images inspected when possible |
| Export | Export file exists, non-zero/plausible size, intended selection included, re-import/target validation recorded |
| Delivery | Native project and dependencies exist, output list verified, handover report completed |

A stage can be technically successful and still fail its design postconditions. Keep design, technical, and delivery statuses separate.

#### AZ.17 Performance and resource-aware execution

AI agents may operate under strict process, memory, GPU, time, or storage limits. Adapt preview and production settings without silently reducing required final quality.

1. Profile or estimate the expensive operation before executing it: high-poly subdivision, Boolean density, Geometry Nodes instance count, simulation resolution, texture memory, render samples, or large exports.
2. Use proxy geometry, low-resolution textures, preview samples, reduced simulation quality, or cropped render regions for iteration only. Record these as preview settings.
3. Do not overwrite final-quality settings with preview settings. Restore or explicitly configure final settings before final delivery.
4. Use instancing and shared data where appropriate; avoid duplicating heavy meshes/materials without a reason.
5. Use LODs, decimation, texture atlases, and resolution reduction only when consistent with the target platform and visual acceptance criteria.
6. Save checkpoints before operations likely to exceed resource limits.
7. If an operation fails due to resources, reduce only the relevant cost driver and compare the new result against the acceptance criteria.
8. Never claim that a lower-quality preview is the final production render unless the user requested that level.

#### AZ.18 Regression testing and dependency invalidation

A change to one stage can invalidate downstream work. Maintain a dependency map.

| Change | Potentially invalidated stages |
|---|---|
| Primary dimensions/proportions | Camera framing, fit, part placement, UV layout, animation contacts, export scale |
| Topology/remesh/retopology | UVs, normal/AO bakes, weights, shape keys, modifiers, export triangulation |
| Object origin/pivot/transform | Rig hierarchy, animation, constraints, simulation, instancing, export transforms |
| Material node graph | Render appearance, baking, target-format export, texture dependencies |
| UV layout | Texture painting, all UV-based bakes, decals, material appearance, export |
| Armature/bone hierarchy | Weights, constraints, actions, drivers, animation export |
| Simulation settings/colliders | Baked cache, render sequence, comp timing, delivery dependencies |
| Camera/lens/resolution | Composition, depth of field, render crops, visual QA, final images |
| Blender version/extension | Operators, nodes, materials, simulations, render engine, file opening, import/export |
| Export settings | Re-import, target materials, axes, hierarchy, scale, animations, texture packaging |

After a change, identify and rerun only the affected downstream checks. Do not assume unaffected checks need a full rebuild; do not leave invalidated stages marked verified.

#### AZ.19 Asset and scene ownership, naming, and generated content

1. Separate user-authored source content, AI-generated content, temporary review helpers, imported assets, and final export content into clear collections when appropriate.
2. Use stable, descriptive names with project/asset/component context. Apply a naming regex only when the project defines one.
3. Use custom properties to identify generated helpers and pipeline stage where useful, for example `ai_generated=True`, `pipeline_stage='blockout'`, and `build_revision='r03'`.
4. Never infer ownership solely from a name such as `TEMP_`, `AI_`, or `Review`; verify custom tags or the execution log before deleting data.
5. Keep review cameras/lights in a temporary collection and remove only those created by the current review operation. Restore original scene settings after preview generation.
6. Preserve linked-library provenance, source paths, and license notes. Do not silently make linked assets local or overwrite external source files.
7. Before final packaging, remove or hide temporary objects only after confirming they are not required by the project. Keep useful source/high-poly/rig data when the deliverable requires editability.

#### AZ.20 Blender version and API compatibility policy

1. Use the newest official stable release available at task time as the default reference for new work, following Appendix AN. Confirm the actual running version separately.
2. Treat code examples in this skill as version-aware starting points, not immutable API guarantees.
3. Probe the actual operator, modifier, node, socket, property, and extension in the installed application.
4. For extension-based features, confirm that the extension is installed/enabled and that the operator is registered. Do not assume an extension is bundled or activated.
5. If a feature is missing, find an alternative with equivalent output and state any loss in fidelity, editability, or interoperability.
6. If the project must remain compatible with an older release, constrain features to that target and test the saved file in the target version where possible.
7. When migrating a project, work on a copy, inspect missing data/unsupported features, save under a new revision, reopen, and run regression tests.
8. Never use a version number copied from a prior paragraph or example as proof of the current official stable release.

#### AZ.21 Export and delivery decision tree

**A. Choose output from intended use**
- `BLEND`: editable native Blender project, preserve collections, modifiers, nodes, rigging, and scene setup as appropriate.
- `GLB/GLTF`: web/real-time interchange; validate supported materials, textures, transforms, hierarchy, animation, and axis conversion.
- `FBX`: common game/animation interchange; validate transforms, armature, actions, unit scale, axes, and material limitations.
- `USD`: scene/asset interchange or pipeline handoff; validate supported geometry, materials, composition, and version-specific exporter behavior.
- `ABC`: baked cache/geometry or animation interchange; validate frame range, attributes, and cache path.
- `OBJ/STL`: static geometry workflows; do not expect full shader graphs, rigging, or animation to survive.
- `PNG/EXR`: still render or compositing output; record color management, bit depth, alpha, and resolution.
- Image sequences/video: validate frame range, fps, frame count, codec, color space, missing frames, and audio requirements where applicable.

**B. Export protocol**
1. Read the actual target requirements and identify unsupported features.
2. Create or duplicate an export collection/copy rather than destructively altering source content.
3. Apply transforms, triangulation, modifier evaluation, baking, or conversion only when the target requires it.
4. Check selection and inclusion explicitly. Ensure cameras/lights/ground/helpers are included or excluded according to the intended deliverable.
5. Probe the exporter and required settings in the active Blender version.
6. Export to a verified writable directory.
7. Confirm file existence, non-zero size, extension, and expected contents.
8. Re-import into an empty Blender scene or open in the target application when available.
9. Compare dimensions, axes, hierarchy, materials, textures, normals, UVs, rig, animation, and representative appearance.
10. Record each check separately. A file existing is not proof of target compatibility.

**C. Delivery package**
Include only the items the task requires, but consider:
- Native `.blend` file.
- Requested interchange export(s).
- Final render(s) or animation output.
- Texture images and other external dependencies not packed into the file.
- Required caches, fonts, linked libraries, and license/provenance notes.
- A concise handover report with Blender version, outputs, checks, assumptions, and limitations.

Never provide a made-up file path. Verify that every linked file exists at the exact path being shared.

#### AZ.22 Communication and reporting for AI production work

Report decisions at the level useful to the user:
- What is being built or changed.
- Which design/technical route was selected and why, when that choice materially matters.
- What stage has been completed and what evidence exists.
- Which important defects were found and corrected.
- Which deliverables were actually created and where they are.
- What remains unverified or blocked.

Avoid narrating every internal tool call or low-level operation. Do not hide consequential limitations, estimates, unsupported features, or export risks. Use precise language:
- “Created” means the data/file now exists and was confirmed.
- “Executed” means the operation actually ran.
- “Rendered” means the render completed and the output image file was verified.
- “Inspected” means the image/scene/data was actually examined.
- “Validated” means a defined test ran and passed.
- “Production-ready” means the agreed acceptance criteria were met, not merely that the scene looks plausible in one preview.

#### AZ.23 Standard end-of-stage report

Use a compact report internally and summarize it externally when appropriate:

```text
Stage: <stage_id> - <purpose>
Execution profile: <verified capability profile>
Blender: <actual version or NOT_AVAILABLE>
Action: <script/operator/UI action>
Execution status: <SUCCEEDED / FAILED / BLOCKED>
Postcondition: <what was measured or observed>
Evidence: <file/object/report/image reference>
QA status: <PASS / FAIL / WARNING / NOT_CHECKED / NOT_APPLICABLE>
Changed data: <objects, collections, files>
Risks/limitations: <specific items>
Next stage: <dependency-safe next action>
```

Do not output a fake completed report for a stage that was not executed. In code-only mode, use `PREPARED_NOT_EXECUTED` rather than `SUCCEEDED`.

#### AZ.24 Integrated production decision examples

**Example A - User asks to create a futuristic vehicle**
1. Detect whether the AI has Blender Python, UI control, file access, reference search, image inspection, and output delivery.
2. Classify as original vehicle design or faithful recreation. If original, build a visual direction and proportions; if real model, research variant and dimensions.
3. Search accessible local assets only if reusable base parts/models are plausible. Evaluate candidate quality and provenance; do not stop just because a similar model is found.
4. Establish coordinate convention, units, SPEC, wheelbase/track/overall dimensions, component list, and visual language.
5. Build blockout, inspect front/side/rear/3-4 silhouette views, correct proportions, then add main forms and details.
6. Run geometry/shading QA under the proper closed/open-surface policies. Inspect materials under controlled lighting.
7. Create final cameras and renders. Visually inspect them if image vision is available.
8. Export only the requested formats, re-import, compare dimensions and materials, and report any target limitation.

**Example B - User asks to improve one Blender material**
1. Inspect the active material and render engine; detect whether the AI can modify the node tree and render a preview.
2. Identify intended appearance and target object. Asset search and dimensional web research are not applicable.
3. Preserve a copy of the material/node group if a destructive change is possible.
4. Edit the graph using available nodes and version-verified sockets.
5. Render a swatch and representative object view. Inspect them or mark visual inspection unavailable.
6. Verify node connections, texture paths, color-space settings, and engine compatibility. Save only the requested project/output.

**Example C - User supplies a character `.blend` and requests better arm deformation**
1. Inspect the existing armature, pose, weights, topology, object transforms, and Blender version before editing.
2. Preserve the source file and rig. Do not search for a replacement character model.
3. Reproduce the defect at neutral and representative joint angles.
4. Identify whether the cause is topology, weights, bone roll, joint placement, corrective shapes, or constraints. Do not guess without testing.
5. Apply the smallest justified correction, then run a pose regression set.
6. Compare the same angles before/after. Validate animation data remains intact and save a new revision.

**Example D - User asks for a clean GLB export**
1. Inspect target viewer/engine requirements and active exporter capability.
2. Inspect the source scene and define the export object set.
3. Make an export copy/collection, bake only unsupported materials, and preserve native source data.
4. Run export, verify the file exists, re-import it, and compare units, axes, hierarchy, materials, textures, and appearance.
5. Report target checks that could not be run separately from Blender-side checks.

**Example E - AI has no Blender execution access**
1. Detect `CODE_PREPARATION_ONLY` or `REFERENCE_ONLY`.
2. Do not pretend to inspect the installed version or active scene.
3. Prepare a script with explicit version probes, inputs, validation, and safe execution instructions.
4. Mark geometry generation, rendering, QA, and export as `NOT_PERFORMED`.
5. Provide the exact expected outputs and a clear continuation route for an environment that can execute Blender.

#### AZ.25 Final agent checklist

**Before acting**
- [ ] Read the user's task, supplied files, current conversation, and existing project evidence.
- [ ] Classify the task and define the target outcome and acceptance criteria.
- [ ] Detect actual AI capabilities and choose a verified execution profile.
- [ ] Inspect active Blender version/environment when available; do not guess.
- [ ] Select only relevant stages and specialist appendices.
- [ ] Decide whether local/external asset discovery is genuinely useful.
- [ ] Establish design intent, visual hierarchy, reference fidelity, coordinate convention, units, and SPEC when appropriate.
- [ ] Identify high-risk operations and create a checkpoint plan.

**During execution**
- [ ] Execute one logical stage at a time.
- [ ] Verify preconditions and operator context.
- [ ] Avoid duplicate/repeated side effects; use stable names and generated-content ownership.
- [ ] Capture logs and actual return status.
- [ ] Inspect postconditions after every important operation.
- [ ] Use retry limits and recover from a known-good checkpoint.
- [ ] Review design visually with task-specific views when image inspection is available.
- [ ] Run only relevant QA, but never mark untested checks as passed.
- [ ] Re-run downstream tests invalidated by changes.

**Before delivery**
- [ ] Confirm visual intent and technical requirements separately.
- [ ] Verify the actual saved native project and external dependencies.
- [ ] Verify exports by re-import/target test when possible.
- [ ] Confirm exact output paths and file existence.
- [ ] Mark unavailable checks as `NOT_CHECKED` or `BLOCKED`.
- [ ] Provide a truthful handover report with version, output list, verification, assumptions, and limits.

**Final instruction:** Operate as a professional Blender AI artist and technical production agent. Make design decisions deliberately, choose tools that actually exist in the current environment, execute in small verifiable stages, protect source work, inspect the real output, recover from failures systematically, and never claim more than the evidence supports.

### Appendix BA - Tutorial: Connecting Nodes in Blender

> **Note:** This tutorial on connecting nodes may contain instructions or guidance that are wrong or incomplete in some places. If you run into a serious problem while following it, connect the nodes yourself so that your project is not damaged.

> Related: Appendix T (Geometry Nodes), Y (Shader Editor), V (Compositing), AF (advanced Geometry Nodes). Those decide WHAT to connect; this appendix explains HOW.

**Scope:** default Blender keymap, left-click select. LMB / MMB / RMB = left / middle / right mouse button. Shortcuts act on the editor under the mouse pointer, so keep the pointer over the Node Editor. Items marked † were not checked against a manual page when this appendix was written; confirm them in the running Blender (menu entries show their shortcut) before relying on them. If the installed version or keymap differs, the running application wins (Appendix AN).

**Contents:** BA.1 Open an editor | BA.2 Read sockets | BA.3 View and select | BA.4 Add nodes | BA.5 Connect | BA.6 Disconnect, cut, mute | BA.7 Edit nodes | BA.8 Organize | BA.9 Node Wrangler | BA.10 Practice | BA.11 Troubleshooting | BA.12 AI-agent procedure

#### BA.1 Open a node editor
| Goal | Steps |
|---|---|
| Materials | Select the object, open the Shading workspace (or set an area to Shader Editor), press **New** if it has no material |
| Geometry Nodes | Select the object, open the Geometry Nodes workspace, press **New** |
| Compositing | Open the Compositing workspace, press **New** to create the compositing node tree |

#### BA.2 Read sockets and links
- Outputs are on the right side of a node, inputs on the left. Data flows from output to input, normally left to right.
- A pill-shaped input accepts several links (for example Join Geometry). Other inputs accept one link.
- An output can feed any number of inputs.

Colors below were read from the default theme of Blender 5.3.1. A custom theme can change them, so also check the socket name.

| Socket color (default theme) | Data type |
|---|---|
| Gray | Float |
| Muted green | Integer |
| Light pink / lavender | Boolean |
| Blue / violet | Vector |
| Yellow | Color |
| Bright green | Shader |
| Teal green | Geometry |
| Light blue | String |
| Orange | Object |
| Dark purple | Image |
| Off-white | Collection |
| Salmon pink | Material |
| Purple | Rotation |
| Dark magenta | Matrix |
| Dark gray | Menu |
| Olive | Closure |
| Dark teal | Bundle |

| Socket shape (5.0+) | Meaning |
|---|---|
| Vertical bar | Single value only |
| Diamond | Field |
| Circle | Flexible: accepts different kinds of data, or follows its inputs |
| Grid / list shape | Grids or lists (experimental) |

- A **dashed** link may carry a field (a value evaluated per element); a solid link does not.
- A **red** link† is invalid, for example a field connected where only a single value is accepted. A muted node also shows its pass-through links in red.
- Some types convert automatically†: a color into a float input becomes its brightness, a float into a vector input fills X, Y and Z, and a float into an integer input loses the fraction. A valid link is not necessarily a correct one: check the socket name and type.

#### BA.3 Move around and select
| Action | Input |
|---|---|
| Pan† | MMB drag |
| Zoom† | Mouse wheel |
| View all† | Home |
| Select one node† | LMB |
| Add to / remove from selection† | Shift + LMB |
| Box select† | B, then drag (or drag from empty space) |
| Lasso select | Ctrl + Alt + LMB drag |
| Select all / none† | A / Alt + A |
| Move nodes | LMB drag on the node, or G then LMB to confirm |

#### BA.4 Add a node
**Method 1 - Add menu**
1. Press **Shift + A**.
2. Type part of the node name, or browse the categories.
3. Confirm, move the mouse to the target position, and click LMB to place it.

**Swap a node type:** select the node, press **Shift + S**, and choose the replacement. Check its links afterwards.

**Method 2 - Link-drag search (recommended)**
1. Drag a link from any input or output socket.
2. Release it over empty space.
3. Choose a node and socket from the list of compatible entries.
4. Place the node with LMB. It is already connected.

#### BA.5 Connect nodes
**Basic drag**
1. Place the pointer on an output socket.
2. Press and hold LMB, then drag. A link line appears.
3. Move onto the target input socket.
4. Release LMB.

| Task | Input | Note |
|---|---|---|
| Auto-connect selected nodes (Make Links) | Select the nodes, press **J** | Uses open sockets; press J again for more |
| Auto-connect and replace links | **Shift + J** | Replaces existing links |
| Move an existing output link to another output | **Ctrl** + drag from the output socket | Moves all links of that socket |
| Swap links of a similar type | Hold **Alt** while moving or adding a link | |
| Insert a node into a link | Drag an unconnected node onto the link, release when highlighted | **Alt** toggles auto-attach |
| Re-route one input to another source | Drag a new link onto the input | The old link is replaced |

Always check the result: J chooses sockets automatically and can choose the wrong one. In Blender 5.3.1, **F** does not connect nodes: it runs Join in Named Frame. The link it creates can also be **invalid (red)**: in a 5.3.1 test, J linked Ico Sphere **UV Map** (a field) to Transform Geometry **Translation** (a single value). After J or Shift + J, check every new link and remove the wrong ones (Ctrl + Z, or cut them).

#### BA.6 Disconnect, cut and mute
| Task | Input |
|---|---|
| Disconnect one link | Drag it away from the input socket and release in empty space. If a search menu opens, press Esc† |
| Cut links | **Ctrl + RMB** drag a line across them |
| Mute / unmute links | **Ctrl + Alt + RMB** drag across them |
| Detach selected nodes from all links | **Alt + LMB** drag the nodes |
| Mute / unmute a node | **M** (data passes through) |
| Delete a node | **X** or **Delete** |
| Delete and keep the chain connected (5.3: dissolve) | **Shift + X** or **Ctrl + Delete** |
| Cut nodes to the clipboard and keep the chain connected (5.3) | **Ctrl + X** |
| Undo† | Ctrl + Z |

**Version note:** Blender 5.3 changed these keys. In 5.3, Ctrl + X cuts nodes (dissolve plus copy, so it replaces the clipboard) and dissolve moved to Shift + X. Older versions and manual pages list Ctrl + X as Delete with Reconnect.

#### BA.7 Copy, resize and collapse
| Task | Input |
|---|---|
| Copy / paste | Ctrl + C / Ctrl + V |
| Duplicate | Shift + D, move, LMB |
| Duplicate and keep the input links | Ctrl + Shift + D, move, LMB |
| Duplicate, sharing the group's node tree | Alt + D |
| Collapse node | H |
| Resize node | Drag its left or right border |
| Hide / show unused sockets | Ctrl + H |

A duplicate or pasted node can sit exactly on the original. Move it to check.

#### BA.8 Organize links and nodes
| Task | Input |
|---|---|
| Add a Reroute on a link | **Shift + RMB** drag across the link |
| Put selected nodes in a new frame | **Ctrl + J** |
| Put selected nodes in a new frame and name it | **F** |
| Add selected nodes to a frame | Select nodes, then the frame, **Ctrl + P** |
| Remove from frame | **Alt + P** |
| Attach to or detach from a frame while moving | While dragging nodes, press **F**: nodes inside a frame are detached; nodes outside one are attached to the frame under the pointer |
| Make a node group | **Ctrl + G** |
| Enter / leave a group | **Tab** (Ctrl + Tab also leaves) |
| Ungroup | **Ctrl + Alt + G** |

**Add a group or zone socket by dragging†**
- Inside a group (or in a Geometry Nodes modifier tree), drag a link from a node's input to the empty socket at the bottom of **Group Input**. A new group input is created with the matching type.
- Drag an output to the empty socket of **Group Output** to expose a new output.
- Repeat, Simulation and For Each Element zones have the same empty sockets: drag a link onto one to pass another value through the zone. A link from inside a zone cannot leave it except through the zone's output node.
- Rename, reorder or remove group sockets in the sidebar (N), Group tab.

#### BA.9 Node Wrangler (optional add-on)
Enable it first: Edit > Preferences > Add-ons > Node Wrangler.

| Task | Input |
|---|---|
| Lazy Connect (no need to hit a socket) | **Alt + RMB** drag from one node to another |
| Lazy Connect with socket menus | **Shift + Alt + RMB** drag |
| Quick-access menu | Shift + W |
| Texture coordinate + mapping setup (Shader) | Ctrl + T |
| PBR texture setup on a selected Principled BSDF | Shift + Ctrl + T |
| Swap links | Alt + S |
| Lazy Mix (drag from one node to another) | **Ctrl + Shift + RMB** drag |

**Preview a node (built into Blender, no add-on needed):**

| Editor | Input | Result |
|---|---|---|
| Shader | **Shift + Alt + LMB** or **Ctrl + Shift + LMB** | Connect to Output |
| Geometry Nodes | **Shift + Alt + LMB** | Connect to Output |
| Geometry Nodes | **Ctrl + Shift + LMB** | Link to Viewer (also for non-geometry data) |

Connect to Output rewires the tree, so restore the original link afterwards.

#### BA.10 Practice exercises
**A - Normal map material (Shader Editor)**
1. Shift + A: add Image Texture and Normal Map.
2. Load a normal map image and set its Color Space to Non-Color.
3. Drag Image Texture **Color** to Normal Map **Color**.
4. Drag Normal Map **Normal** to Principled BSDF **Normal**.
5. Check that Principled BSDF **BSDF** goes to Material Output **Surface**.

**B - Scatter spheres (Geometry Nodes)**
1. Start on a plane with a new Geometry Nodes tree.
2. Add Distribute Points on Faces, Instance on Points and Ico Sphere. Set the sphere radius small.
3. Group Input **Geometry** to Distribute **Mesh**.
4. Distribute **Points** to Instance on Points **Points**.
5. Ico Sphere **Mesh** to Instance on Points **Instance**.
6. Instance on Points **Instances** to Group Output **Geometry**.

**C - Glare (Compositor)**
1. Add Render Layers and Glare; make sure a Group Output exists.
2. Render Layers **Image** to Glare **Image**.
3. Glare **Image** to Group Output **Image**.
4. Render and inspect the result.

**D - Expose a parameter:** in exercise B, drag the Ico Sphere **Radius** input to the empty socket on Group Input†. Change the new value in the modifier panel.

**E - Editing drill:** in any of the trees above, cut one link (Ctrl + RMB), restore it by dragging, add a Reroute (Shift + RMB), then frame the chain (Ctrl + J).

#### BA.11 Troubleshooting
| Problem | Likely cause | Fix |
|---|---|---|
| Shortcut does nothing | Pointer is over another editor, or keymap differs | Hover the Node Editor; use the header menus |
| No result in the viewport | Chain does not reach the output node | Trace links back from the output |
| Link turns red | Invalid link (for example field into single value) or muted node | Check socket shapes and names; reconnect or unmute |
| Ctrl + X did not behave as in an older tutorial | 5.3 key change | Shift + X dissolves; Ctrl + X cuts |
| J connected the wrong sockets | Automatic choice | Drag the correct link by hand |
| J or Shift + J made a red link | An automatically chosen link is invalid, for example a field into a single value | Undo or cut that link, then drag the correct one by hand |
| F made a frame instead of a link | F is Join in Named Frame | Use J (Shift + J to replace links) |
| No middle mouse button | Laptop touchpad | Preferences > Input > Emulate 3 Button Mouse†; it uses Alt + LMB, which conflicts with Detach Links |
| Alt + drag moves the window (some Linux desktops)† | Desktop shortcut takes Alt | Change the desktop's window-drag modifier |

#### BA.12 AI-agent procedure
1. With verified UI control: take a screenshot, confirm editor type and tree, perform **one** connection, then check the start and end sockets visually.
2. Zoom in before dragging so sockets are large enough to hit.
3. If only `bpy` is available, connect with `link = node_tree.links.new(output_socket, input_socket)`. An invalid link may be created without raising an error, so check `link.is_valid` and evaluate the result. Do not describe this as mouse/keyboard operation.
4. Never report a connection as made without checking it (Appendix AZ).

**Verification:** J, Shift + J, F, Shift + S, the delete, duplicate and preview keys were checked against the Blender 5.3.1 default keymap (left-click select); socket colors against its default theme. Mouse dragging and on-screen appearance were not tested in a GUI. The F key used while moving nodes is in the 5.3.1 transform modal keymap; its frame behavior follows the Blender manual.

**References (Blender Manual and official developer pages):** https://developer.blender.org/docs/release_notes/5.3/user_interface/ | https://code.blender.org/2025/08/new-socket-shapes/ | https://docs.blender.org/manual/en/latest/interface/controls/nodes/parts.html | https://www.blender.org/manual/en/interface/controls/nodes/editing.html | https://www.blender.org/manual/en/interface/controls/nodes/reroute.html | https://www.blender.org/manual/en/interface/controls/nodes/groups.html

---

### Appendix BB - Importing GLB, FBX and OBJ and Continuing the Design (AI-Agent, bpy)

> Audience: AI agents that run `bpy`. Related: Appendix AZ (capabilities and evidence), C (mesh QA), Y and BA (materials and nodes), K (rigging), L (animation). Those give the detail; this appendix gives the order of work for an existing file.

**Contents:** BB.1 Rules | BB.2 Workflow | BB.3 Import and inspect | BB.4 Format notes | BB.5 Mesh | BB.6 Materials and textures | BB.7 Rig and animation | BB.8 Export for web games | BB.9 Troubleshooting | BB.10 Delivery checklist

#### BB.1 Rules
1. Never overwrite the source file. Work in a `.blend` and export under a new name.
2. Continue the supplied model. Do not rebuild or replace it unless the user asks or agrees.
3. Inspect before editing and change only what the request needs.
4. Keep names, hierarchy, pivots, scale, bone names and animation names unless the user asks to change them. Game code often looks them up by name.
5. Verify the installed version and the operators (Appendix AN). If an import fails, report the error; do not substitute another model silently.

#### BB.2 Workflow
1. Copy the file, and its side files (`.mtl`, `.bin`, textures), into a working folder with the same relative paths.
2. Start an empty scene. `read_factory_settings(use_empty=True)` discards unsaved work, so use it only in your own new process, never in the user's open session.
3. Import and record the baseline report (BB.3).
4. Render review views (Appendix B) if you can inspect images.
5. Save `name_v01.blend`, then edit in small steps and save a new version after each milestone.
6. Run the report again and explain every difference from the baseline.
7. Export, re-import the export into an empty scene and compare (BB.8).

#### BB.3 import_model.py (import and inspect)
```python
import bpy, bmesh, os

IMPORTERS = {
    '.glb': lambda p: bpy.ops.import_scene.gltf(filepath=p),
    '.gltf': lambda p: bpy.ops.import_scene.gltf(filepath=p),
    '.fbx': lambda p: bpy.ops.wm.fbx_import(filepath=p),
    '.obj': lambda p: bpy.ops.wm.obj_import(filepath=p),
}


def import_model(path):
    """Import into the current scene and return only the newly created objects."""
    path = os.path.abspath(path)
    ext = os.path.splitext(path)[1].lower()
    if ext not in IMPORTERS:
        raise ValueError('Unsupported extension: %r' % ext)
    if not os.path.isfile(path):
        raise FileNotFoundError(path)
    before = set(bpy.data.objects)
    result = IMPORTERS[ext](path)
    new = [o for o in bpy.data.objects if o not in before]
    if 'FINISHED' not in result or not new:
        raise RuntimeError('Import produced no objects: %s' % path)
    return new


def model_objects(objects):
    """Drop importer helpers (glTF bone display shapes)."""
    return [o for o in objects
            if not any(c.name.startswith('glTF_not_exported') for c in o.users_collection)]


def report(objects):
    objects = model_objects(objects)
    out = {'objects': {}, 'triangles': 0, 'materials': set(), 'missing_images': set(),
           'bones': {}, 'shape_keys': {}, 'actions': sorted(a.name for a in bpy.data.actions)}
    bpy.context.view_layer.update()
    for o in objects:
        info = {'type': o.type, 'parent': o.parent.name if o.parent else None,
                'scale': tuple(round(v, 4) for v in o.scale),
                'size': tuple(round(v, 4) for v in o.dimensions)}
        if o.type == 'MESH':
            o.data.calc_loop_triangles()
            out['triangles'] += len(o.data.loop_triangles)
            bm = bmesh.new()
            bm.from_mesh(o.data)
            info.update(verts=len(bm.verts), uv_maps=len(o.data.uv_layers),
                        boundary_edges=sum(e.is_boundary for e in bm.edges),
                        loose_verts=sum(not v.link_edges for v in bm.verts))
            bm.free()
            if o.data.shape_keys:
                out['shape_keys'][o.name] = [k.name for k in o.data.shape_keys.key_blocks]
            for slot in o.material_slots:
                m = slot.material
                if not m:
                    continue
                out['materials'].add(m.name)
                for n in (m.node_tree.nodes if m.node_tree else []):
                    if n.type == 'TEX_IMAGE' and (not n.image or not (n.image.packed_file or
                            os.path.isfile(bpy.path.abspath(n.image.filepath)))):
                        out['missing_images'].add('%s: %s' % (m.name, n.image.name if n.image else 'empty node'))
        elif o.type == 'ARMATURE':
            out['bones'][o.name] = [b.name for b in o.data.bones]
        out['objects'][o.name] = info
    return out
```
Read the report before editing: odd size (unit problem), non-unit scale, missing images, no UV maps, unexpected bones or actions. Boundary edges are not automatically errors (open surfaces and split vertices create them).

#### BB.4 Format notes
| Format | Carries | Watch for |
|---|---|---|
| GLB / glTF | Meshes, PBR materials, textures, skins, shape keys, animations | Quads arrive as triangles; vertices are split at UV and normal seams; a `.gltf` needs its `.bin` and textures |
| FBX | Meshes, basic materials, skins, shape keys, animations | Check scale, bone orientation and materials. Legacy importer: `bpy.ops.import_scene.fbx` (try it if `wm.fbx_import` gives a wrong result, and compare both reports) |
| OBJ | Meshes, UVs, basic materials through `.mtl` | No rig or animation; no reliable unit information; set `forward_axis` / `up_axis` if the model arrives rotated |

- glTF is Y-up and Blender is Z-up. The glTF importer and exporter convert this; do not add a second rotation.
- FBX can arrive with extra `*_end` leaf bones (seen in a 5.3.1 test with a file exported with leaf bones). Do not delete bones without checking weights and animations. When writing FBX, pass `add_leaf_bones=False` unless the target needs them.
- Draco or KTX2 compressed files may need extra support; confirm the import result.
- For other formats, check that an importer exists in the running build and apply the same rules.

#### BB.5 Continue the mesh
- Check which objects share mesh data (`o.data.users > 1`) before editing: one edit changes all of them.
- To rejoin split vertices, try `merge_vertices=True` on glTF import or Merge by Distance with a very small threshold, on a copy. Then check UV seams, sharp edges, skin weights and shape keys.
- Triangles-to-quads is a guess, not a restoration of the original topology.
- Do not apply scale or rotation, or remesh or decimate, on rigged, animated or shape-keyed models without a test copy.
- Add parts as new named objects parented to the correct node, so the original stays recoverable.

#### BB.6 Materials and textures
- Edit the existing Principled BSDF setup; connect nodes as in Appendix BA and check `link.is_valid`.
- Color and emission textures use sRGB; normal, roughness and metallic data use Non-Color.
- glTF packs roughness in the green channel and metallic in the blue channel of one image. Keep that separation.
- Pack images (`bpy.ops.file.pack_all()`) before moving the `.blend`, and keep UV maps that textures use.
- Procedural node setups are not exported to GLB; bake them to images first.

#### BB.7 Rig and animation
- Record bone names, actions and frame ranges first. Renaming a bone can break weights and animation channels.
- New meshes on a rig need an Armature modifier and vertex groups named like the bones (rigid parts may be parented to a bone instead).
- Do not apply the Armature modifier. Test existing poses and each animation after editing.
- Blender 5.x actions use slots: when assigning an action by script, also check the assigned action slot.
- Check the frame rate. Set the scene FPS to the source value before importing, when it is known.

#### BB.8 Export for web games (GLB) and verify
```python
import bpy, os


def export_model(path, objects):
    """Export the given imported or added objects as a new GLB."""
    if os.path.exists(path):
        raise FileExistsError(path)
    for o in bpy.context.view_layer.objects:
        o.select_set(False)
    for o in objects:
        o.select_set(True)
        if not o.select_get():
            raise RuntimeError('Hidden or unselectable: %s' % o.name)
    bpy.ops.export_scene.gltf(filepath=path, export_format='GLB', use_selection=True,
                              export_apply=False, export_yup=True, export_animations=True)
```
- Pass `model_objects(...)` from BB.3 plus your new objects, including all parents and the armature.
- `export_apply=False` keeps shape keys, but other modifiers are not applied. If you need them applied, work on a copy, or use `export_glb` (export_gltf_front.py, "Additional scripts") with the correct `front_axis`. Keep the source orientation unless the user asks to change it.
- Verify: in a new empty scene, import the export, run `report` and compare sizes, triangle count, names, materials, bones, shape keys and actions. Vertex counts can differ because of splitting.
- Compare object **names and types** too. In a 5.3.1 test, a skinned, shape-keyed, animated FBX exported to GLB came back as an Empty `Body` plus a mesh `Cube`. Exporting with `export_morph_animation=False` kept one mesh named `Body`. That option removes shape key animation, so use it only when the model has none to keep (add it to the export call in `export_model`).
- Load the GLB in the target game engine or viewer when you can. A Blender re-import does not prove the game shows it correctly.
- Enable Draco only if the game's loader is set up to decode it.
- FBX or OBJ output, only when requested: `bpy.ops.export_scene.fbx(filepath=..., use_selection=True)` and `bpy.ops.wm.obj_export(filepath=..., export_selected_objects=True)`. OBJ loses rig and animation.

#### BB.9 Troubleshooting
| Problem | Likely cause | Fix |
|---|---|---|
| Model is huge or tiny | Unit or scale mismatch | Compare with a known dimension; scale a copy of the root, then recheck animation |
| Model lies on its side | Axis mismatch | Correct the import axes; do not rotate every child |
| Pink material or missing texture | Image path not found | Restore relative paths or relink; report files that are really missing |
| Mesh became an Empty plus a renamed mesh after export | Observed with FBX to GLB on a shape-keyed skinned mesh | See BB.8 (`export_morph_animation`) and recheck names |
| Extra `*_end` bones | FBX leaf bones | See BB.4 |
| Extra Icosphere object | glTF bone display shape | Exclude it (`model_objects`) or import with `disable_bone_shape=True` |
| Cracks or faceted shading | Split vertices or normals | Check normals before merging anything |
| Animation missing after export | Action not assigned or not exported | Compare action lists; check slots and NLA tracks |
| Imported object will not move | Its transform is animated | Edit the animation or a new parent empty |

#### BB.10 Delivery checklist
- Source file unchanged; versioned `.blend` and new export saved.
- Baseline and final reports compared; differences explained.
- Export re-imported and checked.
- Tested on 2026-12-22 with Blender 5.3.1 (`bpy`, headless) using small generated GLB, FBX and OBJ files. Real-world files, Draco decoding, appearance and game engines were not tested.
- State what was not verified (visual appearance, target game, licensing of supplied or missing assets).

---

## Additional scripts

### export_gltf_front.py

```python
"""GLB export that maps the Blender front axis to glTF's +Z front.

For a +Y front, the exported objects are parented for the duration of the export to a
temporary empty rotated 180 degrees. Keyframes are not edited, so animated objects and
armatures turn with their motion. The GLB keeps that empty as a root node "FrontAxis".
Constraint targets outside the export list are turned too, but are not exported.

Meshes that have both shape keys and modifiers are temporarily replaced by a copy with the
modifiers baked into every key, so both survive. Extra keyword arguments go to the Blender
glTF exporter, e.g. the rig settings of Appendix K:
export_glb(path, objects, export_apply=False, export_skins=True, export_def_bones=True)
"""
import math
import bpy


def _external_target_roots(objects):
    """Top parents of constraint targets that are not part of the export."""
    found, seen, queue = [], set(objects), list(objects)
    while queue:
        obj = queue.pop()
        constraints = list(obj.constraints)
        if obj.pose:
            for bone in obj.pose.bones:
                constraints += list(bone.constraints)
        for c in constraints:
            if c.type == 'ARMATURE':
                targets = [x.target for x in c.targets]
            else:
                targets = [getattr(c, 'target', None), getattr(c, 'pole_target', None)]
            for target in targets:
                if target is None:
                    continue
                while target.parent:
                    target = target.parent
                if target not in seen:
                    seen.add(target)
                    found.append(target)
                    queue.append(target)
    return found


def _bake_modifiers_with_shape_keys(obj):
    """Give obj a temporary mesh with modifiers baked into each shape key.

    Returns a function that restores the original mesh and modifiers.
    """
    keys = obj.data.shape_keys
    anim = keys.animation_data
    if anim and (anim.drivers or anim.nla_tracks):
        raise RuntimeError('%s: shape key drivers/NLA cannot be transferred; bake them to '
                           'keyframes first, or pass export_apply=False.' % obj.name)
    original = obj.data
    only, index = obj.show_only_shape_key, obj.active_shape_key_index
    shown = {m.name: m.show_viewport for m in obj.modifiers}
    created = []

    def restore():
        obj.data = original
        obj.show_only_shape_key, obj.active_shape_key_index = only, index
        for m in obj.modifiers:
            m.show_viewport = shown[m.name]
        for mesh in created:
            bpy.data.meshes.remove(mesh)

    try:
        for m in obj.modifiers:
            if m.type == 'ARMATURE':
                m.show_viewport = False
        obj.show_only_shape_key = True
        baked, coords = None, []
        for i, block in enumerate(keys.key_blocks):
            obj.active_shape_key_index = i
            bpy.context.view_layer.update()
            depsgraph = bpy.context.evaluated_depsgraph_get()
            mesh = bpy.data.meshes.new_from_object(
                obj.evaluated_get(depsgraph), preserve_all_data_layers=True, depsgraph=depsgraph)
            coords.append([v.co.copy() for v in mesh.vertices])
            if i == 0:
                baked = mesh
                created.append(mesh)
            else:
                bpy.data.meshes.remove(mesh)
            if len(coords[i]) != len(coords[0]):
                raise RuntimeError('%s: shape key "%s" changes the vertex count after modifiers; '
                                   'apply or adjust the modifiers first.' % (obj.name, block.name))
        obj.data = baked
        for block, points in zip(keys.key_blocks, coords):
            new = obj.shape_key_add(name=block.name, from_mix=False)
            for target, point in zip(new.data, points):
                target.co = point
            new.slider_min, new.slider_max = block.slider_min, block.slider_max
            new.value, new.mute = block.value, block.mute
        new_keys = baked.shape_keys
        for block in keys.key_blocks:
            new_keys.key_blocks[block.name].relative_key = new_keys.key_blocks[block.relative_key.name]
        if anim and anim.action:
            data = new_keys.animation_data_create()
            data.action = anim.action
            if hasattr(data, 'action_slot'):
                data.action_slot = anim.action_slot
        obj.show_only_shape_key = only
        for m in obj.modifiers:
            m.show_viewport = shown[m.name] if m.type == 'ARMATURE' else False
    except Exception:
        restore()
        raise
    return restore


def export_glb(filepath, objects, front_axis='+Y', **options):
    """Export objects (list parents, armatures and meshes together), then restore the scene."""
    if front_axis not in ('+Y', '-Y'):
        raise ValueError("front_axis must be '+Y' or '-Y'.")
    objects = list(objects)
    roots = [o for o in objects if o.parent not in objects]
    if front_axis == '+Y':
        outside = [o.name for o in roots if o.parent]
        if outside:
            raise ValueError('Include the parents of these objects: %s' % outside)
    view_layer = bpy.context.view_layer
    view_layer.update()  # drop entries left by objects removed earlier in this run
    selected = [o for o in view_layer.objects if o.select_get()]
    active = view_layer.objects.active
    settings = dict(export_apply=True, export_yup=True)
    settings.update(options)
    pivot = None
    saved = {}
    restores = []
    try:
        if front_axis == '+Y':
            pivot = bpy.data.objects.new('FrontAxis', None)
            bpy.context.scene.collection.objects.link(pivot)
            pivot.rotation_euler.z = math.pi
            for o in roots + _external_target_roots(objects):
                saved[o] = o.matrix_parent_inverse.copy()
                o.parent = pivot
                o.matrix_parent_inverse.identity()
        for o in view_layer.objects:
            o.select_set(False)
        for o in objects + ([pivot] if pivot else []):
            o.select_set(True)
            if not o.select_get():
                raise RuntimeError('Object is hidden or not selectable: %s' % o.name)
        if settings['export_apply']:
            for o in objects:
                if (o.type == 'MESH' and o.data.shape_keys
                        and any(m.type != 'ARMATURE' and m.show_viewport for m in o.modifiers)):
                    restores.append(_bake_modifiers_with_shape_keys(o))
        view_layer.update()
        bpy.ops.export_scene.gltf(filepath=filepath, export_format='GLB',
                                  use_selection=True, **settings)
    finally:
        for restore in restores:
            restore()
        for o, inverse in saved.items():
            o.parent = None
            o.matrix_parent_inverse = inverse
        if pivot:
            bpy.data.objects.remove(pivot)
        view_layer.update()  # refresh the object list after removing the empty
        for o in view_layer.objects:
            o.select_set(o in selected)
        view_layer.objects.active = active
        view_layer.update()
```
