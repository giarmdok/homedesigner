# Graph Report - homedesigner  (2026-08-02)

## Corpus Check
- 125 files · ~755,116 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 571 nodes · 924 edges · 69 communities (47 shown, 22 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `eb43f6c5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- vision-adapter.ts
- model.ts
- package.json
- geometry.ts
- App.tsx
- opsx-onboard.md
- PalettePanel.tsx
- compilerOptions
- projectMemory.ts
- compilerOptions
- Combined Product Reference Image
- openspec-onboard/SKILL.md
- plugin
- graphify.js
- Measured Room Editor Spec
- Photo: Chests and Armoire against wall
- tsconfig.json
- MockCanvas
- Furniture Units Documentation
- Skill: opsx-apply
- Dimensioned Floor Plan
- openspec-explore/SKILL.md
- Agents Documentation
- Feature Work README
- Feature Template
- AI Palette Surface Colors Design
- opsx-explore.md
- Focused Color Regions Design
- Reload-Safe Room Detection Design
- Detection Result Preview Design
- Reset Room Design
- Global Constraints
- Global Constraints
- Global Constraints
- MemoryStorage
- Global Constraints
- Global Constraints
- Skill: opsx-archive
- Skill: opsx-propose
- AI Room and Furniture Import Spec
- Project Save Load Spec
- Room Designer Foundation Spec
- Scaled Furniture Placement Spec
- Synchronized 3D View Spec
- Photo: Storage Ottoman Detail
- D. Nightstand
- Farmhouse Furniture Catalog
- Isometric Room View
- Top-Down Room Layout with Wall Labels
- Home Designer README

## God Nodes (most connected - your core abstractions)
1. `App()` - 27 edges
2. `meters()` - 21 edges
3. `VisionAdapter` - 16 edges
4. `compilerOptions` - 15 edges
5. `replace()` - 14 edges
6. `ProjectSnapshot` - 13 edges
7. `MockAiAdapter` - 12 edges
8. `id()` - 11 edges
9. `Id` - 11 edges
10. `ImageInput` - 10 edges

## Surprising Connections (you probably didn't know these)
- `2D Room Plan Diagram` --conceptually_related_to--> `Measured Room Editor Spec`  [INFERRED]
  raw_resources/035a3d2c-d267-4a03-bf53-97721211e197.png → openspec/specs/measured-room-editor/spec.md
- `Skill: opsx-apply` --references--> `OpenSpec Config`  [INFERRED]
  .opencode/commands/opsx-apply.md → openspec/config.yaml
- `UI Accessibility Tree Snapshot` --conceptually_related_to--> `Measured Room Editor Spec`  [INFERRED]
  .playwright-mcp/page-2026-07-31T15-45-07-886Z.yml → openspec/specs/measured-room-editor/spec.md
- `Photo: Tower Humidifier` --references--> `EXH-01 Tower Humidifier`  [EXTRACTED]
  raw_resources/20260730/20260726_101053.jpg → raw_resources/20260730/existing.md
- `Combined Product Reference Image` --references--> `EXH-01 Tower Humidifier`  [EXTRACTED]
  raw_resources/20260730/5c937a90-688b-4fcf-ade0-a224f0831114.png → raw_resources/20260730/existing.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **OpenSpec Core Capabilities** — openspec_specs_room_designer_foundation_spec, openspec_specs_measured_room_editor_spec, openspec_specs_scaled_furniture_placement_spec, openspec_specs_project_save_load_spec, openspec_specs_synchronized_3d_view_spec, openspec_specs_ai_room_and_furniture_import_spec [EXTRACTED 1.00]
- **OPSX Command Suite** — opencode_commands_opsx_apply, opencode_commands_opsx_archive, opencode_commands_opsx_propose [EXTRACTED 1.00]
- **Master Suite Furniture Inventory** — raw_resources_20260730_existing_exh_01, raw_resources_20260730_existing_exo_01, raw_resources_20260730_existing_exd_01, raw_resources_20260730_existing_left_chest, raw_resources_20260730_existing_armoire, raw_resources_20260730_existing_nightstand, raw_resources_20260730_existing_king_bed [EXTRACTED 1.00]

## Communities (69 total, 22 thin omitted)

### Community 0 - "vision-adapter.ts"
Cohesion: 0.06
Nodes (41): AiRuntimeConfig, getAiRuntimeConfig(), redactSecrets(), Window, MockAiAdapter, result(), image, Confidence (+33 more)

### Community 1 - "model.ts"
Cohesion: 0.06
Nodes (34): Asset, Color, Door, Furniture, Id, MeasuredPhoto, PaletteSource, Project (+26 more)

### Community 2 - "package.json"
Cohesion: 0.06
Nodes (35): jsdom, dependencies, react, react-dom, three, typescript, vite, @vitejs/plugin-react (+27 more)

### Community 3 - "geometry.ts"
Cohesion: 0.13
Nodes (30): createFurniture(), diagnoseFurniture(), FurnitureDiagnostic, moveFurniture(), overlap(), resizeFurniture(), rotateFurniture(), addDoor() (+22 more)

### Community 4 - "App.tsx"
Cohesion: 0.11
Nodes (26): createVisionAdapterIfConfigured(), removePaletteEntry(), validateRoom(), ProjectRepository, pendingAcceptedSaves, persistAcceptedProject(), resetProject(), restoreProject() (+18 more)

### Community 5 - "opsx-onboard.md"
Cohesion: 0.10
Nodes (19): Codebase Analysis, Graceful Exit Handling, Guardrails, Phase 10: Archive, Phase 11: Recap & Next Steps, Phase 1: Welcome, Phase 2: Task Selection, Phase 3: Explore Demo (+11 more)

### Community 6 - "PalettePanel.tsx"
Cohesion: 0.08
Nodes (48): createPaletteEntry(), createPaletteEntryFromHex(), Material, PaletteEntry, averagePixels(), CanvasContext, canvasToPngFile(), clampChannel() (+40 more)

### Community 7 - "compilerOptions"
Cohesion: 0.10
Nodes (20): DOM, DOM.Iterable, ES2022, src, compilerOptions, allowJs, allowSyntheticDefaultImports, esModuleInterop (+12 more)

### Community 8 - "projectMemory.ts"
Cohesion: 0.24
Nodes (10): Feature: Project memory status check, createLocalRepository(), configure(), NoteDetail, notePaths(), PMState, resetForTests(), status() (+2 more)

### Community 9 - "compilerOptions"
Cohesion: 0.18
Nodes (10): node, vite.config.ts, compilerOptions, allowSyntheticDefaultImports, composite, module, moduleResolution, skipLibCheck (+2 more)

### Community 10 - "Combined Product Reference Image"
Cohesion: 0.25
Nodes (8): Photo: Raised Dog Bed in Corner, Photo: Tower Humidifier, Photo: Bedroom Overview with Bed and Ottoman, Combined Product Reference Image, EXD-01 Raised Dog Bed, EXH-01 Tower Humidifier, EXO-01 Storage Ottoman, E. King Bed

### Community 11 - "openspec-onboard/SKILL.md"
Cohesion: 0.10
Nodes (19): Codebase Analysis, Graceful Exit Handling, Guardrails, Phase 10: Archive, Phase 11: Recap & Next Steps, Phase 1: Welcome, Phase 2: Task Selection, Phase 3: Explore Demo (+11 more)

### Community 12 - "plugin"
Cohesion: 0.40
Nodes (4): plugin, $schema, .opencode/plugins/graphify.js, superpowers@git+https://github.com/obra/superpowers.git

### Community 14 - "Measured Room Editor Spec"
Cohesion: 0.67
Nodes (3): Measured Room Editor Spec, UI Accessibility Tree Snapshot, 2D Room Plan Diagram

### Community 15 - "Photo: Chests and Armoire against wall"
Cohesion: 0.67
Nodes (3): Photo: Chests and Armoire against wall, B. Armoire, A. Left Chest

### Community 17 - "MockCanvas"
Cohesion: 0.16
Nodes (3): MockCanvas, MockCanvasContext, MockImage

### Community 22 - "openspec-explore/SKILL.md"
Cohesion: 0.18
Nodes (10): Check for context, Ending Discovery, Guardrails, Handling Different Entry Points, OpenSpec Awareness, The Stance, What You Don't Have To Do, What You Might Do (+2 more)

### Community 26 - "AI Palette Surface Colors Design"
Cohesion: 0.20
Nodes (9): AI Palette Surface Colors Design, Components, Error Handling, Extraction Contract, Goal, Normalization, Scope Boundaries, User Flow (+1 more)

### Community 27 - "opsx-explore.md"
Cohesion: 0.20
Nodes (9): Check for context, Ending Discovery, Guardrails, OpenSpec Awareness, The Stance, What You Don't Have To Do, What You Might Do, When a change exists (+1 more)

### Community 28 - "Focused Color Regions Design"
Cohesion: 0.22
Nodes (8): Components, Error Handling and Concurrency, Extraction Flow, Focused Color Regions Design, Goal, Region Selection, Scope Boundaries, Verification

### Community 29 - "Reload-Safe Room Detection Design"
Cohesion: 0.22
Nodes (8): Components, Detection Consistency, Error Handling, Goal, Persistence Behavior, Reload-Safe Room Detection Design, Scope Boundaries, Verification

### Community 30 - "Detection Result Preview Design"
Cohesion: 0.25
Nodes (7): Behavior, Components, Detection Result Preview Design, Error Handling, Goal, Scope Boundaries, Verification

### Community 31 - "Reset Room Design"
Cohesion: 0.25
Nodes (7): Behavior, Components, Error Handling, Goal, Reset Room Design, Scope Boundaries, Verification

### Community 32 - "Global Constraints"
Cohesion: 0.29
Nodes (6): AI Palette Surface Colors Implementation Plan, Global Constraints, Task 1: Extend Palette Proposal Types, Task 2: Prompt, Parse, and Normalize AI Palette Results, Task 3: Verify Existing Palette Workflow, Task 4: Final Review

### Community 33 - "Global Constraints"
Cohesion: 0.29
Nodes (6): Focused Color Regions Implementation Plan, Global Constraints, Task 1: Define Region Geometry and Crop Utilities, Task 2: Build the Zoomable Region Selector, Task 3: Integrate Regions With Regular and AI Palette Extraction, Task 4: Full Verification and Review

### Community 34 - "Global Constraints"
Cohesion: 0.29
Nodes (6): Global Constraints, Reload-Safe Room Detection Implementation Plan, Task 1: Add Persistence Test Coverage, Task 2: Restore and Auto-Save Accepted Projects, Task 3: Make Gemini Room Detection Deterministic and Stricter, Task 4: Full Verification and Review

### Community 36 - "Global Constraints"
Cohesion: 0.33
Nodes (5): Detection Result Preview Implementation Plan, Global Constraints, Task 1: Add Proposal Preview Rendering, Task 2: Style the Preview Responsively, Task 3: Final Verification

### Community 37 - "Global Constraints"
Cohesion: 0.33
Nodes (5): Global Constraints, Reset Room Implementation Plan, Task 1: Add Repository Clear and Lifecycle Reset Coverage, Task 2: Wire Confirmed Reset Into App, Task 3: Full Verification and Manual Refresh Check

## Knowledge Gaps
- **232 isolated node(s):** `The Stance`, `What You Might Do`, `Check for context`, `When no change exists`, `When a change exists` (+227 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **22 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `meters()` connect `geometry.ts` to `vision-adapter.ts`, `App.tsx`?**
  _High betweenness centrality (0.013) - this node is a cross-community bridge._
- **Why does `ProjectSnapshot` connect `model.ts` to `projectMemory.ts`, `App.tsx`?**
  _High betweenness centrality (0.012) - this node is a cross-community bridge._
- **Why does `MemoryStorage` connect `MemoryStorage` to `geometry.ts`?**
  _High betweenness centrality (0.011) - this node is a cross-community bridge._
- **What connects `The Stance`, `What You Might Do`, `Check for context` to the rest of the system?**
  _232 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `vision-adapter.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.05875251509054326 - nodes in this community are weakly interconnected._
- **Should `model.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.05764411027568922 - nodes in this community are weakly interconnected._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.05555555555555555 - nodes in this community are weakly interconnected._