## Putting a note on a graph

When someone asks for a note, sticky or post-it on a graph, add a Post-it: a yellow node with their words in it. If it's about a particular node, draw a line from the post-it to that node.

| `type` | `data.classRef` | Fields |
|---|---|---|
| `post-it` | `tlz://twilite.zone/library/classes/nodes/post-it.node-class.node` | `text` (the note itself) |

The line to the node it is about is an edge of type `about`, from the post-it; any node accepts one. A graph that uses it holds one `import` of the class: add it with the first post-it, and not again. In this example the last node stands for the node the note is about: use the id of the real one and do not create it, or leave out the edge.

```json
{"action":"transaction","commands":[
{"action":"createNodes","nodes":[
{"id":"b0b00000-0000-4000-8000-000000005001","type":"import","label":"Post-it Class","data":{"bridge":{"ref":"tlz://twilite.zone/library/classes/nodes/post-it.node-class.node","resourceKind":"node-class","key":"post-it","scope":"focused-graph","grants":["read","create","update"]}}},
{"id":"b0b00000-0000-4000-8000-000000005002","type":"post-it","label":"Ask Sam","width":420,"height":420,"showLabel":false,"data":{"classRef":"tlz://twilite.zone/library/classes/nodes/post-it.node-class.node","text":"Ask Sam about lessons on Tuesdays."}},
{"id":"b0b00000-0000-4000-8000-000000005004","type":"content","label":"Practice","data":{"content":{"kind":"markdown","value":"## Practice ten minutes a day"}}}
]},
{"action":"createEdges","edges":[{"id":"b0b00000-0000-4000-8000-000000005003","type":"about","source":"b0b00000-0000-4000-8000-000000005002","target":"b0b00000-0000-4000-8000-000000005004"}]}
]}
```

- **Their words, short.** Do not expand a note into an explanation.
- **A note with nothing to be about** stands on its own, with no edge.
