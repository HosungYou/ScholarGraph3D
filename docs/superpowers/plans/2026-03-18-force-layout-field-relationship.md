# Force-Directed Layout + Field Relationship View

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** (1) Replace fixed UMAP positions with force-directed simulation that uses UMAP as initial positions, adding cluster gravity so fields form natural "islands." (2) Replace the 3D Gap Arc visualization with a data-driven Field Relationship View in the sidebar that shows how two fields connect and why they are separate.

**Architecture:**
Task 1 removes `fx/fy/fz` from node creation (unlocking physics simulation), adds a custom cluster gravity force via `fgRef.current.d3Force`, and tunes `cooldownTicks` so the simulation runs long enough to settle. UMAP `x/y/z` remain as starting positions so layout is reproducible and semantically seeded.
Task 2 simplifies `updateGapArc` to camera-only (removes Arc, void, brief card) and adds a `FieldRelationshipView` component inside `GapSpotterPanel` that renders when a gap is expanded, showing connection type, strength bars, semantic distance, temporal context, and bridge paper citation evidence.

**Tech Stack:** React, Three.js (raw), react-force-graph-3d (d3-force-3d), Zustand, Tailwind CSS

---

## File Map

| File | Action | What changes |
|------|--------|-------------|
| `frontend/components/graph/ScholarGraph3D.tsx` | Modify | Remove fx/fy/fz, add cluster gravity useEffect, tune cooldownTicks |
| `frontend/components/graph/graphEffects.ts` | Modify | Strip updateGapArc to camera fly-to only (remove Arc, void, brief card, foundation group) |
| `frontend/components/graph/GapSpotterPanel.tsx` | Modify | Add FieldRelationshipView inline when gap expanded; remove setHighlightedClusterPair trigger |
| `frontend/components/graph/ScholarGraph3D.tsx` | Modify | Remove updateGapArc call and its refs (foundationGroupRef, gapArcRef, gapArcGlowRef, gapVoidRef are no longer needed for 3D) |
| `frontend/hooks/useGraphStore.ts` | Modify | Remove foundationPaperIds (no longer needed) |

---

### Task 1: Force-Directed Layout

**Files:**
- Modify: `frontend/components/graph/ScholarGraph3D.tsx`

The key insight: currently every node has `fx/fy/fz` set to UMAP coordinates, which freezes them. The force simulation runs but nodes cannot move. Removing `fx/fy/fz` lets physics work while `x/y/z` provides the UMAP starting position. Adding cluster gravity (nodes pulled toward their cluster centroid) causes same-cluster papers to cohere into islands, while different-cluster papers repel via the existing charge force.

- [ ] **Step 1: Remove fx/fy/fz from node creation**

In `forceGraphData` useMemo (around line 274-288), remove the three fixed-position fields:

```typescript
// BEFORE (lines ~274-288):
return {
  id: paper.id,
  name: `${authorName} ${paper.year || ''}`,
  val: size,
  color,
  opacity,
  paper,
  citationPercentile,
  x: paper.x * CS,
  y: paper.y * CS,
  z: paper.z * ZS,
  fx: paper.x * CS,   // ← REMOVE
  fy: paper.y * CS,   // ← REMOVE
  fz: paper.z * ZS,   // ← REMOVE
};

// AFTER:
return {
  id: paper.id,
  name: `${authorName} ${paper.year || ''}`,
  val: size,
  color,
  opacity,
  paper,
  citationPercentile,
  x: paper.x * CS,
  y: paper.y * CS,
  z: paper.z * ZS,
};
```

- [ ] **Step 2: Tune simulation parameters**

Find the ForceGraph3D JSX props (around line 715-718) and change:

```tsx
// BEFORE:
warmupTicks={100}
cooldownTicks={0}
d3VelocityDecay={0.9}

// AFTER:
warmupTicks={50}
cooldownTicks={150}
d3VelocityDecay={0.4}
```

- `cooldownTicks={150}` — let simulation run 150 ticks so clusters settle
- `d3VelocityDecay={0.4}` — lower friction = more movement, clusters spread out more

- [ ] **Step 3: Add cluster gravity force via useEffect**

After the `setupInitialCamera` useEffect (around line 582-585), add a new useEffect that registers a custom d3 cluster force once fgMounted is true:

```typescript
// Cluster gravity: nodes pulled toward their cluster centroid
useEffect(() => {
  if (!fgRef.current || !graphData?.clusters?.length || !fgMounted) return;

  const CS = 15;
  const ZS = 10;

  // Compute cluster centroids from UMAP coordinates (fixed reference points)
  const clusterCentroids = new Map<number, { x: number; y: number; z: number }>();
  graphData.clusters.forEach((cluster) => {
    if (cluster.centroid) {
      clusterCentroids.set(cluster.id, {
        x: cluster.centroid[0] * CS,
        y: cluster.centroid[1] * CS,
        z: cluster.centroid[2] * ZS,
      });
    } else {
      // Fallback: arithmetic mean of cluster nodes
      const clusterNodes = graphData.nodes.filter(n => n.cluster_id === cluster.id);
      if (clusterNodes.length === 0) return;
      const avg = clusterNodes.reduce(
        (sum, n) => ({ x: sum.x + n.x * CS, y: sum.y + n.y * CS, z: sum.z + n.z * ZS }),
        { x: 0, y: 0, z: 0 }
      );
      clusterCentroids.set(cluster.id, {
        x: avg.x / clusterNodes.length,
        y: avg.y / clusterNodes.length,
        z: avg.z / clusterNodes.length,
      });
    }
  });

  // d3-force cluster gravity: pull each node toward its cluster centroid
  const clusterForce = () => {
    return (alpha: number) => {
      (forceGraphData.nodes as any[]).forEach((node) => {
        const clusterId = (node.paper as any)?.cluster_id;
        if (clusterId === undefined || clusterId < 0) return;
        const centroid = clusterCentroids.get(clusterId);
        if (!centroid) return;

        const strength = 0.08; // gentle pull — strong enough to group, weak enough to preserve structure
        node.vx = (node.vx || 0) + (centroid.x - (node.x || 0)) * strength * alpha;
        node.vy = (node.vy || 0) + (centroid.y - (node.y || 0)) * strength * alpha;
        node.vz = (node.vz || 0) + (centroid.z - (node.z || 0)) * strength * alpha;
      });
    };
  };

  try {
    fgRef.current.d3Force('cluster', clusterForce());
    // Reheat simulation so the new force takes effect
    fgRef.current.d3ReheatSimulation();
  } catch {
    // fgRef not ready
  }
}, [fgMounted, graphData, forceGraphData.nodes]);
```

- [ ] **Step 4: Also update umapPositionsRef to use actual UMAP (not force positions)**

The `umapPositionsRef` stores UMAP positions for camera focus. It currently uses `paper.x * CS`. This is already correct — it doesn't use force positions. No change needed here.

- [ ] **Step 5: Verify lint passes**

```bash
cd "/Volumes/External SSD/Projects/Research/ScholarGraph3D/frontend" && npx next lint --quiet
```
Expected: No errors

- [ ] **Step 6: Commit**

```bash
git add frontend/components/graph/ScholarGraph3D.tsx
git commit -m "feat: force-directed layout — UMAP as seed, cluster gravity, free simulation"
```

---

### Task 2: Strip updateGapArc to camera-only

**Files:**
- Modify: `frontend/components/graph/graphEffects.ts`
- Modify: `frontend/components/graph/ScholarGraph3D.tsx`

The 3D Arc, brief card, void particles, and foundation highlights will all be removed. The only 3D action that remains is the camera fly-to between the two cluster centroids, which gives spatial orientation.

- [ ] **Step 1: Replace updateGapArc with a minimal camera-only version**

In `graphEffects.ts`, replace the entire `updateGapArc` function and `GapArcParams` interface with this minimal version:

```typescript
// ─── Gap camera fly-to (replaces full gap arc) ────────────────────

export interface GapCameraParams {
  fgRef: React.MutableRefObject<any>;
  highlightedClusterPair: [number, number] | null;
  graphData: GraphData | null;
}

export function updateGapArc({
  fgRef,
  highlightedClusterPair,
  graphData,
}: GapCameraParams): void {
  if (!fgRef.current || !highlightedClusterPair || !graphData) return;

  const [cidA, cidB] = highlightedClusterPair;
  const clusterA = graphData.clusters.find((c) => c.id === cidA);
  const clusterB = graphData.clusters.find((c) => c.id === cidB);
  if (!clusterA?.centroid || !clusterB?.centroid) return;

  const CS = 15;
  const ZS = 10;
  const centA = new THREE.Vector3(
    clusterA.centroid[0] * CS,
    clusterA.centroid[1] * CS,
    clusterA.centroid[2] * ZS,
  );
  const centB = new THREE.Vector3(
    clusterB.centroid[0] * CS,
    clusterB.centroid[1] * CS,
    clusterB.centroid[2] * ZS,
  );

  const lookAt = new THREE.Vector3(
    (centA.x + centB.x) / 2,
    (centA.y + centB.y) / 2,
    (centA.z + centB.z) / 2,
  );
  const dist = Math.max(centA.distanceTo(centB), 150);
  fgRef.current.cameraPosition(
    { x: lookAt.x + dist * 0.3, y: lookAt.y - dist * 0.6, z: lookAt.z + dist * 1.8 },
    { x: lookAt.x, y: lookAt.y, z: lookAt.z },
    1000
  );
}
```

Also delete the `computeClusterFoundations` helper and the `FoundationPaper` interface (they were only used by the old updateGapArc).

- [ ] **Step 2: Update GapArcParams import/type in ScholarGraph3D.tsx**

In `ScholarGraph3D.tsx`, the `updateGapArc` useEffect currently passes many refs that no longer exist in the new signature. Replace it:

```typescript
// Gap camera fly-to when gap pair selected
useEffect(() => {
  updateGapArc({
    fgRef,
    highlightedClusterPair,
    graphData,
  });
}, [highlightedClusterPair, graphData, fgMounted]);
```

- [ ] **Step 3: Remove now-unused refs from ScholarGraph3D.tsx**

Remove these refs that were for the old 3D gap visualization:

```typescript
// REMOVE these lines:
const gapArcRef = useRef<THREE.Line | null>(null);
const gapArcGlowRef = useRef<THREE.Sprite | null>(null);
const gapVoidRef = useRef<THREE.Group | null>(null);
const foundationGroupRef = useRef<THREE.Group | null>(null);
```

Also remove `gapArcRef`, `gapArcGlowRef`, `gapVoidRef` from the `cleanupGraph` call.

- [ ] **Step 4: Remove foundationPaperIds from store and renderer**

In `useGraphStore.ts`, remove:
```typescript
foundationPaperIds: new Set<string>(),
setFoundationPaperIds: (ids: Set<string>) => set({ foundationPaperIds: ids }),
```
And the interface entries for them.

In `ScholarGraph3D.tsx`, remove `setFoundationPaperIds` and `foundationPaperIds` from the store destructuring and from the `useGraphRenderer` call.

In `useGraphRenderer.ts`, remove the `foundationPaperIds` parameter from the interface and function, and remove its usage in the opacity calculation and label condition.

- [ ] **Step 5: Verify lint + build pass**

```bash
cd "/Volumes/External SSD/Projects/Research/ScholarGraph3D/frontend" && npx next lint --quiet && npx next build 2>&1 | tail -5
```
Expected: No errors, build succeeds.

- [ ] **Step 6: Commit**

```bash
git add frontend/components/graph/graphEffects.ts frontend/components/graph/ScholarGraph3D.tsx frontend/hooks/useGraphStore.ts frontend/components/graph/useGraphRenderer.ts
git commit -m "refactor: strip gap arc to camera-only, remove foundation 3D overlays"
```

---

### Task 3: Field Relationship View in GapSpotterPanel

**Files:**
- Modify: `frontend/components/graph/GapSpotterPanel.tsx`

Replace the current Bridge Papers + Research Questions expanded section with a rich Field Relationship View. This view interprets the gap data and presents it as a meaningful "how are these two fields related?" answer.

**Relationship type classification (4 patterns):**
```
similarity high (>0.65) + density low (<0.05)  → "Unknown Neighbors" — most actionable gap
similarity high (>0.65) + density medium         → "Emerging Bridge"
similarity low (<0.40) + density low             → "Different Fields"
density high (>0.15)                             → "Well Connected"
```

**Evidence Detail note:** `evidence_detail` and `gap_score_breakdown` are already sent from the backend in the gap response. Verify they arrive in `StructuralGap`. If missing, they default to undefined — handle gracefully.

- [ ] **Step 1: Remove highlightedClusterPair trigger from gap card click**

The gap card should no longer trigger the 3D arc. Remove `setHighlightedClusterPair` from the click handler (but keep the store action for camera fly-to):

In `GapCard` onClick:
```typescript
onClick={() => {
  const newExpanded = !expanded;
  setExpanded(newExpanded);
  // Camera fly-to (camera-only, no 3D overlay)
  if (newExpanded) {
    setHighlightedClusterPair([gap.cluster_a.id, gap.cluster_b.id]);
  } else {
    setHighlightedClusterPair(null);
  }
}}
```
(Keep this as-is — camera fly-to is still useful. Just ensure no 3D overlay fires.)

- [ ] **Step 2: Replace the expanded body with FieldRelationshipView**

Replace the entire `{expanded && (...)}` block in GapCard with a new component call:

```tsx
{expanded && (
  <FieldRelationshipView
    gap={gap}
    graphData={graphData}
    selectPaper={selectPaper}
    setPanelSelectionId={setPanelSelectionId}
    setHighlightedClusterPair={setHighlightedClusterPair}
  />
)}
```

- [ ] **Step 3: Implement FieldRelationshipView component**

Add this component at the bottom of `GapSpotterPanel.tsx`:

```tsx
// ─── Field Relationship View ────────────────────────────────────────

interface FieldRelationshipViewProps {
  gap: StructuralGap;
  graphData: NonNullable<ReturnType<typeof useGraphStore.getState>['graphData']>;
  selectPaper: (paper: Paper) => void;
  setPanelSelectionId: (id: string | null) => void;
  setHighlightedClusterPair: (pair: [number, number] | null) => void;
}

type RelationshipType = 'unknown-neighbors' | 'emerging-bridge' | 'different-fields' | 'well-connected';

function classifyRelationship(
  similarity: number,
  density: number,
): RelationshipType {
  if (density > 0.15) return 'well-connected';
  if (similarity > 0.65 && density < 0.05) return 'unknown-neighbors';
  if (similarity > 0.65 && density < 0.15) return 'emerging-bridge';
  if (similarity < 0.40) return 'different-fields';
  return 'emerging-bridge';
}

const RELATIONSHIP_LABELS: Record<RelationshipType, { label: string; color: string; description: string }> = {
  'unknown-neighbors': {
    label: 'Unknown Neighbors',
    color: '#D4AF37',
    description: 'Semantically close but rarely cite each other. High potential for cross-pollination.',
  },
  'emerging-bridge': {
    label: 'Emerging Bridge',
    color: '#51CF66',
    description: 'Some connections exist. Research integration is underway.',
  },
  'different-fields': {
    label: 'Different Fields',
    color: '#999999',
    description: 'Low semantic overlap and low citation density. Genuinely separate domains.',
  },
  'well-connected': {
    label: 'Well Connected',
    color: '#4DA6FF',
    description: 'Fields actively cite each other. Gap may be overstated.',
  },
};

function FieldRelationshipView({
  gap,
  graphData,
  selectPaper,
  setPanelSelectionId,
  setHighlightedClusterPair,
}: FieldRelationshipViewProps) {
  const evidence = gap.evidence_detail;
  const breakdown = gap.gap_score_breakdown;
  const temporal = gap.temporal_context;

  const density = evidence
    ? evidence.actual_edges / Math.max(1, evidence.max_possible_edges)
    : 0;
  const similarity = evidence?.centroid_similarity ?? breakdown?.relatedness ?? 0;

  const relType = classifyRelationship(similarity, density);
  const relMeta = RELATIONSHIP_LABELS[relType];

  const bridgePapers = gap.bridge_papers.filter(
    (bp) => (bp.cited_by_a_count ?? 0) > 0 || (bp.cited_by_b_count ?? 0) > 0
  );
  const semanticOnlyBridges = gap.bridge_papers.filter(
    (bp) => (bp.cited_by_a_count ?? 0) === 0 && (bp.cited_by_b_count ?? 0) === 0
  );

  return (
    <div className="mt-3 space-y-3">

      {/* Relationship type badge */}
      <div
        className="rounded-lg p-3"
        style={{ borderLeft: `2px solid ${relMeta.color}`, background: 'rgba(255,255,255,0.015)' }}
      >
        <div className="flex items-center gap-2 mb-1">
          <span className="text-[11px] font-semibold font-mono" style={{ color: relMeta.color }}>
            {relMeta.label}
          </span>
        </div>
        <p className="text-[10px] font-mono text-[#999999]/60 leading-relaxed">
          {relMeta.description}
        </p>
      </div>

      {/* Quantitative evidence */}
      {evidence && (
        <div className="space-y-2">
          <span className="hud-label text-[#999999]/40 block">Evidence</span>

          {/* Citation density bar */}
          <div>
            <div className="flex items-center justify-between mb-1">
              <span className="text-[9px] font-mono text-[#999999]/50">Citation density</span>
              <span className="text-[9px] font-mono text-[#999999]/70">
                {evidence.actual_edges} / {evidence.max_possible_edges}
              </span>
            </div>
            <div className="h-1 bg-[rgba(255,255,255,0.04)] rounded-full overflow-hidden">
              <div
                className="h-full rounded-full transition-all"
                style={{
                  width: `${Math.min(100, density * 1000)}%`,
                  backgroundColor: density > 0.1 ? '#51CF66' : density > 0.03 ? '#D4AF37' : '#FF6B6B',
                }}
              />
            </div>
          </div>

          {/* Semantic similarity bar */}
          <div>
            <div className="flex items-center justify-between mb-1">
              <span className="text-[9px] font-mono text-[#999999]/50">Semantic similarity</span>
              <span className="text-[9px] font-mono text-[#999999]/70">
                {Math.round(similarity * 100)}%
              </span>
            </div>
            <div className="h-1 bg-[rgba(255,255,255,0.04)] rounded-full overflow-hidden">
              <div
                className="h-full rounded-full bg-[#4DA6FF]"
                style={{ width: `${similarity * 100}%` }}
              />
            </div>
          </div>

          {/* Temporal context */}
          {temporal && temporal.year_range_a[0] > 0 && temporal.year_range_b[0] > 0 && (
            <div className="flex items-center gap-2 text-[9px] font-mono text-[#999999]/40 pt-1">
              <span style={{ color: CLUSTER_COLOR_A }}>
                {gap.cluster_a.label.slice(0, 12)}: {temporal.year_range_a[0]}–{temporal.year_range_a[1]}
              </span>
              <span className="text-[rgba(255,255,255,0.1)]">·</span>
              <span style={{ color: CLUSTER_COLOR_B }}>
                {gap.cluster_b.label.slice(0, 12)}: {temporal.year_range_b[0]}–{temporal.year_range_b[1]}
              </span>
              {temporal.overlap_years > 0 && (
                <>
                  <span className="text-[rgba(255,255,255,0.1)]">·</span>
                  <span>{temporal.overlap_years}yr overlap</span>
                </>
              )}
            </div>
          )}
        </div>
      )}

      {/* Bridge papers with citation evidence */}
      {bridgePapers.length > 0 && (
        <div>
          <div className="flex items-center gap-1.5 mb-1.5">
            <span className="hud-label">Bridge Papers</span>
            <span className="text-[9px] font-mono text-[#999999]/30 ml-auto">cited by both</span>
          </div>
          <div className="space-y-1">
            {bridgePapers.slice(0, 5).map((bp) => {
              const fullPaper = graphData.nodes.find((n) => n.id === bp.paper_id);
              return (
                <button
                  key={bp.paper_id}
                  onClick={() => {
                    if (fullPaper) {
                      setHighlightedClusterPair(null);
                      selectPaper(fullPaper);
                      setPanelSelectionId(fullPaper.id);
                    }
                  }}
                  className="w-full text-left px-2 py-1.5 rounded border border-transparent hover:bg-[rgba(255,255,255,0.04)] hover:border-[rgba(255,255,255,0.06)] transition-colors"
                >
                  <div className="text-[10px] font-mono text-[#999999]/80 leading-snug line-clamp-1 hover:text-[#D4AF37]/80 transition-colors">
                    ⬡ {bp.title}
                  </div>
                  <div className="flex items-center gap-2 mt-0.5">
                    <span className="text-[9px] font-mono text-[#D4AF37]/50">
                      A: {bp.cited_by_a_count ?? 0}
                    </span>
                    <span className="text-[rgba(255,255,255,0.1)]">·</span>
                    <span className="text-[9px] font-mono text-[#4DA6FF]/50">
                      B: {bp.cited_by_b_count ?? 0}
                    </span>
                  </div>
                </button>
              );
            })}
          </div>
        </div>
      )}

      {/* Semantic-only bridges (lower confidence) */}
      {semanticOnlyBridges.length > 0 && (
        <div>
          <span className="hud-label text-[#999999]/30 block mb-1">
            Semantic candidates (no citation evidence)
          </span>
          <div className="space-y-0.5">
            {semanticOnlyBridges.slice(0, 3).map((bp) => {
              const fullPaper = graphData.nodes.find((n) => n.id === bp.paper_id);
              return (
                <button
                  key={bp.paper_id}
                  onClick={() => {
                    if (fullPaper) {
                      setHighlightedClusterPair(null);
                      selectPaper(fullPaper);
                      setPanelSelectionId(fullPaper.id);
                    }
                  }}
                  className="w-full text-left px-1.5 py-1 rounded hover:bg-[rgba(255,255,255,0.03)] transition-colors"
                >
                  <span className="text-[10px] font-mono text-[#999999]/40 leading-snug line-clamp-1">
                    {bp.title}
                  </span>
                </button>
              );
            })}
          </div>
        </div>
      )}
    </div>
  );
}
```

**Note:** `CLUSTER_COLOR_A` and `CLUSTER_COLOR_B` need to come from the gap's cluster data. Add these two constants just inside `FieldRelationshipView`:
```typescript
const clusterAData = graphData.clusters.find(c => c.id === gap.cluster_a.id);
const clusterBData = graphData.clusters.find(c => c.id === gap.cluster_b.id);
const CLUSTER_COLOR_A = clusterAData?.color ?? '#D4AF37';
const CLUSTER_COLOR_B = clusterBData?.color ?? '#4DA6FF';
```

- [ ] **Step 4: Verify lint passes**

```bash
cd "/Volumes/External SSD/Projects/Research/ScholarGraph3D/frontend" && npx next lint --quiet
```
Expected: No errors.

- [ ] **Step 5: Commit**

```bash
git add frontend/components/graph/GapSpotterPanel.tsx
git commit -m "feat: Field Relationship View — connection type, evidence bars, bridge citation counts"
```

---

### Task 4: Build, push, verify

- [ ] **Step 1: Full build check**

```bash
cd "/Volumes/External SSD/Projects/Research/ScholarGraph3D/frontend" && npx next build 2>&1 | tail -8
```
Expected: Build succeeds, no TypeScript errors.

- [ ] **Step 2: Push and wait for deployment**

```bash
cd "/Volumes/External SSD/Projects/Research/ScholarGraph3D" && git push origin main
```

Wait ~60s, then get deployment URL:
```bash
gh api repos/HosungYou/ScholarGraph3D/deployments --jq '.[0] | .id' | xargs -I{} gh api repos/HosungYou/ScholarGraph3D/deployments/{}/statuses --jq '.[0].environment_url'
```

- [ ] **Step 3: Browser verification checklist**

Navigate to the deployment URL + a paper_id. Verify:

1. **Force layout**: Clusters form visible "islands" that separate from each other. Nodes within same cluster cluster together. Takes ~5-10s to settle.
2. **No 3D artifacts**: No Arc, no brief card, no foundation glow rings, no void question mark visible.
3. **Camera fly-to**: Clicking a gap card moves camera to between the two clusters.
4. **Field Relationship View**: Clicking a gap card expands to show: relationship type badge, citation density bar, semantic similarity bar, temporal context, bridge papers with A/B counts.
5. **Bridge paper click**: Clicking a bridge paper closes gap, opens PaperDetailPanel, camera focuses.
6. **Node labels**: Still visible for high-citation nodes.

- [ ] **Step 4: Tag release**

```bash
cd "/Volumes/External SSD/Projects/Research/ScholarGraph3D" && git tag -a v4.3.0 -m "v4.3.0: force-directed layout + field relationship view" && git push origin v4.3.0
```
