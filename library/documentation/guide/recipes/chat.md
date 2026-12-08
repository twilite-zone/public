## Recording a chat

When the user asks you to record, save or keep this conversation in Twilite, add one **Chat** card to their graph and join it to what the conversation produced. The user may give you either or both of two addresses: the chat's own, copied from the browser while it is open (`chatUrl`), which takes them back to it; and a share link made with the chat's Share button, for the whole chat and not a single reply (`link`), which lets others read it.

| `type` | `data.classRef` | Fields |
|---|---|---|
| `chat` | `tlz://twilite.zone/library/classes/nodes/chat.node-class.node` | `title` (what it was about), `assistant` (which AI you are), `date`, `body` (a few lines), `chatUrl`, `link`, `sharedOn`, `check` |

A graph that uses it holds one `import` of that class. The edge `type` is `produced`, from the chat to each card it produced.

- **One chat card for one conversation.** If this conversation already has a card in the graph, update it instead of making another.
- **`body` is a few plain lines:** what was talked over, what was settled and what is still open. Not a transcript.
- **What came out of it** is cards of the kinds the graph already uses: decisions, ideas, open questions, tasks. Make one only for something the conversation actually reached, and join it with `produced`. A handful is plenty; do not make a card for each message.
- **Never invent an address.** You do not know your own chat's address or share link. Use what the user gave you, exactly, each in its own field; otherwise leave it empty and say they can add it.
- **Do not copy private details** (passwords, keys, personal information about others) into the card.
- **Settled means settled.** Where the user did not agree to something, record it as open, and set `check: true` on anything you are unsure of.
- The Chat card goes above what it produced: leave out `position` and Twilite arranges them.

This records a conversation about a garden, with one thing settled and one still open:

```json
{
  "action": "transaction",
  "commands": [
    {
      "action": "createNodes",
      "nodes": [
        {
          "id": "c0c00000-0000-4000-8000-000000002100",
          "type": "import",
          "label": "Chat Class",
          "width": 320,
          "height": 140,
          "data": {
            "bridge": {
              "ref": "tlz://twilite.zone/library/classes/nodes/chat.node-class.node",
              "resourceKind": "node-class",
              "key": "chat",
              "scope": "focused-graph",
              "grants": [
                "read",
                "create",
                "update"
              ]
            }
          }
        },
        {
          "id": "c0c00000-0000-4000-8000-0000000022b3",
          "type": "chat",
          "label": "Planning the garden beds",
          "width": 500,
          "height": 360,
          "visible": true,
          "showLabel": true,
          "data": {
            "title": "Planning the garden beds",
            "classRef": "tlz://twilite.zone/library/classes/nodes/chat.node-class.node",
            "assistant": "Claude",
            "date": "7 December 2026",
            "body": "We laid out where the beds go and settled on raised beds. Where the water comes from is still open.",
            "chatUrl": "",
            "link": "",
            "sharedOn": "",
            "check": false
          }
        },
        {
          "id": "c0c00000-0000-4000-8000-000000002466",
          "type": "content",
          "label": "Raised beds",
          "width": 420,
          "height": 220,
          "visible": true,
          "showLabel": true,
          "data": {
            "content": {
              "kind": "markdown",
              "value": "## Raised beds\n\nSettled: the beds are raised, because the soil drains badly."
            }
          }
        },
        {
          "id": "c0c00000-0000-4000-8000-000000002619",
          "type": "content",
          "label": "Open: where does water come from?",
          "width": 420,
          "height": 220,
          "visible": true,
          "showLabel": true,
          "data": {
            "content": {
              "kind": "markdown",
              "value": "## Open question\n\nWhere does the water come from?"
            }
          }
        }
      ]
    },
    {
      "action": "createEdges",
      "edges": [
        {
          "id": "d0d00000-0000-4000-8000-000000003400",
          "type": "produced",
          "source": "c0c00000-0000-4000-8000-0000000022b3",
          "target": "c0c00000-0000-4000-8000-000000002466",
          "label": "",
          "data": {}
        },
        {
          "id": "d0d00000-0000-4000-8000-0000000035b3",
          "type": "produced",
          "source": "c0c00000-0000-4000-8000-0000000022b3",
          "target": "c0c00000-0000-4000-8000-000000002619",
          "label": "",
          "data": {}
        }
      ]
    }
  ]
}
```
