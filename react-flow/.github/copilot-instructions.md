# React Flow Best Practices

When working with React Flow (`@xyflow/react`), follow these guidelines.

## Setup Checklist
- [ ] Import from `@xyflow/react`
- [ ] Import CSS: `import '@xyflow/react/dist/style.css'`
- [ ] Parent container has width and height

## Critical Rules

### DO
- Define `nodeTypes`/`edgeTypes` outside components
- Create new objects when updating state (immutable)
- Add `className="nodrag"` to inputs and interactive elements
- Use `memo()` on custom node/edge components
- Use unique `id` props for multiple handles of same type

### DON'T
- Mutate node/edge objects directly
- Use `display: none` on handles (use `visibility: hidden`)
- Create nodeTypes/edgeTypes inside components

## Detailed Rules Directory

For comprehensive guidance, see `.rules/`:

| File | Topic |
|------|-------|
| `01-setup-and-basics.md` | Setup, node/edge structure |
| `02-state-management.md` | State patterns, Zustand |
| `03-custom-nodes.md` | Custom nodes |
| `04-custom-edges.md` | Custom edges |
| `05-handles.md` | Handles |
| `06-performance.md` | Optimization |
| `07-typescript.md` | TypeScript |
| `08-subflows-and-grouping.md` | Parent-child nodes |
| `09-common-errors.md` | Troubleshooting |
| `10-advanced-patterns.md` | Advanced patterns |

## Quick Patterns

### Basic Setup
```jsx
import { ReactFlow } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

<div style={{ width: '100vw', height: '100vh' }}>
  <ReactFlow nodes={nodes} edges={edges} />
</div>
```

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

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Edges not showing | Import CSS, add handles |
| "zustand provider" error | Wrap with `<ReactFlowProvider>` |
| "nodeTypes object" warning | Define outside component |
| Input not editable | Add `className="nodrag"` |
