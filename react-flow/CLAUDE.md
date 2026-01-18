# React Flow Best Practices

This file provides AI coding assistants with best practices for React Flow (`@xyflow/react`).

## Quick Reference

```jsx
import { ReactFlow } from '@xyflow/react';
import '@xyflow/react/dist/style.css';  // REQUIRED!

<div style={{ width: '100vw', height: '100vh' }}>
  <ReactFlow nodes={nodes} edges={edges} />
</div>
```

## Critical Rules

1. **Import CSS** - `import '@xyflow/react/dist/style.css'`
2. **Parent needs dimensions** - width and height on container
3. **nodeTypes/edgeTypes outside component** - prevents re-render warnings
4. **Never mutate** - always create new node/edge objects
5. **Utility classes** - `nodrag`, `nopan`, `nowheel` on interactive elements
6. **Hide handles** with `visibility: hidden`, never `display: none`
7. **Multiple handles** need unique `id` props
8. **Parent nodes** must appear before children in array

## Detailed Rules

For comprehensive guidance, reference these files from `.rules/`:

| File | Topic |
|------|-------|
| `.rules/01-setup-and-basics.md` | Initial setup, node/edge structure, built-in types |
| `.rules/02-state-management.md` | Controlled/uncontrolled flows, Zustand, ReactFlowProvider |
| `.rules/03-custom-nodes.md` | Custom node components, handles, utility classes |
| `.rules/04-custom-edges.md` | Custom edge components, EdgeLabelRenderer |
| `.rules/05-handles.md` | Handle configuration, multiple handles, dynamic handles |
| `.rules/06-performance.md` | Memoization, selectors, optimization |
| `.rules/07-typescript.md` | Type definitions, type guards, typed hooks |
| `.rules/08-subflows-and-grouping.md` | Parent-child nodes, groups |
| `.rules/09-common-errors.md` | Troubleshooting guide |
| `.rules/10-advanced-patterns.md` | SSR, data flow, theming, viewport |

## Common Patterns

### Controlled Flow
```jsx
const [nodes, setNodes] = useState(initialNodes);
const [edges, setEdges] = useState(initialEdges);
const onNodesChange = useCallback((changes) => setNodes((nds) => applyNodeChanges(changes, nds)), []);
const onEdgesChange = useCallback((changes) => setEdges((eds) => applyEdgeChanges(changes, eds)), []);
const onConnect = useCallback((params) => setEdges((eds) => addEdge(params, eds)), []);
```

### Custom Node
```jsx
const CustomNode = memo(({ data }) => (
  <>
    <Handle type="target" position={Position.Top} />
    <div>{data.label}</div>
    <Handle type="source" position={Position.Bottom} />
  </>
));

const nodeTypes = { custom: CustomNode }; // Outside component!
```

### ReactFlowProvider
```jsx
<ReactFlowProvider>
  <FlowComponent />  {/* useReactFlow works here */}
</ReactFlowProvider>
```

## Common Errors

| Error | Fix |
|-------|-----|
| "zustand provider" warning | Wrap with `<ReactFlowProvider>` |
| "nodeTypes object" warning | Define nodeTypes outside component |
| "Node type not found" | Ensure type string matches key exactly |
| "Parent needs dimensions" | Add width/height to container |
| Edges not showing | Import CSS, add handles to custom nodes |
