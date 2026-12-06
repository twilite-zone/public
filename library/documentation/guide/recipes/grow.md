## Growing an app

When the user wants to find their first users for an app or product (and has no ad budget, or does not want one), build a **growth graph** from the Grow an app Template, which a graph uses through one `import` of the template. It holds who the app is for, what it promises, where to say it, one test at a time, the posts and replies drafted for it, and what happened. The user posts, and the user reads the numbers: nothing here posts, schedules or measures. Every card is typed, and every card has a `check` field that means "I am not sure this is right".

| `type` | `data.classRef` | Fields | What it is |
|---|---|---|---|
| `audience` | `tlz://twilite.zone/library/classes/nodes/grow/audience.node-class.node` | `title`, `body`, `where`, `struggle`, `status` (`considering`, `chosen` or `dropped`), `check` | One kind of person the app is for |
| `promise` | `tlz://twilite.zone/library/classes/nodes/grow/promise.node-class.node` | `title` (one sentence), `body`, `proof` (what shows it is true, or "none yet"), `wontSay`, `status` (`draft`, `in-use` or `retired`), `check` | What the app does for them |
| `channel` | `tlz://twilite.zone/library/classes/nodes/grow/channel.node-class.node` | `title`, `platform`, `rule`, `mode` (`i-post` or `draft-only`), `cadence`, `status` (`considering`, `using` or `dropped`), `check` | One place to speak |
| `experiment` | `tlz://twilite.zone/library/classes/nodes/grow/experiment.node-class.node` | `title`, `hypothesis`, `doing`, `watch` (the one number), `startsOn`, `endsOn`, `status` (`planned`, `running`, `done` or `dropped`), `check` | One test with a start and an end |
| `draft` | `tlz://twilite.zone/library/classes/nodes/grow/draft.node-class.node` | `title`, `text`, `link`, `aiAssisted` (`yes` or `no`), `status` (`idea`, `drafted`, `posted` or `skipped`), `check` | One post or reply, written for the user to post |
| `outcome` | `tlz://twilite.zone/library/classes/nodes/grow/outcome.node-class.node` | `title`, `number`, `source`, `learned`, `next`, `check` | What happened, as the user entered it |

Edge `type`s: `contains` (an experiment to the drafts made for it), `targets` (a promise to its audience), `runs-on` (an experiment or draft to its channel) and `reports` (an outcome to its experiment).

- **Ask one question at most:** what the app is, and who it is for. Build from the answer and say what you assumed.
- **One `audience`, one `promise`, one or two `channel`s.** Join the promise to the audience with `targets`. Set `mode: "i-post"` only for a place the user said they post to; use `draft-only` for anywhere they only want replies drafted. Put what the place allows in `rule`, in the user's words, and set `check: true` if you are guessing.
- **One `experiment`, `status: "planned"`**, with one number to watch in `watch`, and dates only if the user gave them. Join it to its channel with `runs-on`.
- **Drafts:** write the first posts for the user to post, `status: "drafted"`, `aiAssisted: "yes"`, each joined to its channel with `runs-on`. A reply on a `draft-only` channel is only ever a draft.
- **Outcomes:** make one only when the user gives you a number. Put where it came from in `source`. Never write a number you were not given.
- **Never** invent a result, a quote, a date or a user. Never write a claim the promise's `wontSay` rules out. Never suggest automated posting, fake accounts, or hiding that a reply was written with an AI. Do not say the plan is working or will work. Where you are unsure, set `check: true`.
- **Size the cards** 520 by 300, and leave out `position`: Twilite arranges them.
- The import brings the template's own Method: the graph's page and card are written from your cards. Do not write a Method yourself, and do not write the graph's own Detail or Summary.

This growth graph for a recipe app has one audience, one promise, one channel (marked to check because its rule was a guess), one planned experiment and one draft:

```json
{
  "action": "transaction",
  "commands": [
    {
      "action": "createNodes",
      "nodes": [
        {
          "id": "a0a00000-0000-4000-8000-000000002100",
          "type": "import",
          "label": "Grow an app Template",
          "width": 320,
          "height": 140,
          "data": {
            "bridge": {
              "ref": "tlz://twilite.zone/library/templates/grow-an-app/root.node",
              "resourceKind": "graph",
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
          "id": "a0a00000-0000-4000-8000-0000000022b3",
          "type": "audience",
          "label": "Home cooks who want to keep their own recipes",
          "width": 520,
          "height": 300,
          "visible": true,
          "showLabel": true,
          "data": {
            "title": "Home cooks who want to keep their own recipes",
            "classRef": "tlz://twilite.zone/library/classes/nodes/grow/audience.node-class.node",
            "body": "People who save recipes in screenshots and browser tabs and never find them again.",
            "where": "Cooking groups and a weekly food newsletter",
            "struggle": "Their recipes are scattered across apps they do not control",
            "status": "chosen",
            "check": false
          }
        },
        {
          "id": "a0a00000-0000-4000-8000-000000002466",
          "type": "promise",
          "label": "Keep every recipe you cook in one place you own",
          "width": 520,
          "height": 300,
          "visible": true,
          "showLabel": true,
          "data": {
            "title": "Keep every recipe you cook in one place you own",
            "classRef": "tlz://twilite.zone/library/classes/nodes/grow/promise.node-class.node",
            "body": "The app stores the recipes the user adds and nothing else.",
            "proof": "none yet",
            "wontSay": "That it saves time, or that it is better than any named app.",
            "status": "draft",
            "check": false
          }
        },
        {
          "id": "a0a00000-0000-4000-8000-000000002619",
          "type": "channel",
          "label": "A cooking group where the user is a member",
          "width": 520,
          "height": 300,
          "visible": true,
          "showLabel": true,
          "data": {
            "title": "A cooking group where the user is a member",
            "classRef": "tlz://twilite.zone/library/classes/nodes/grow/channel.node-class.node",
            "platform": "A community forum",
            "rule": "Members may share what they made; link posts are allowed on Fridays only. Not checked against the forum rules.",
            "mode": "i-post",
            "cadence": "Once a week",
            "status": "considering",
            "check": true
          }
        },
        {
          "id": "a0a00000-0000-4000-8000-0000000027cc",
          "type": "experiment",
          "label": "Does a Friday post bring anyone to the sign-up page?",
          "width": 520,
          "height": 300,
          "visible": true,
          "showLabel": true,
          "data": {
            "title": "Does a Friday post bring anyone to the sign-up page?",
            "classRef": "tlz://twilite.zone/library/classes/nodes/grow/experiment.node-class.node",
            "hypothesis": "Cooks who see a real recipe saved in the app will look at the app.",
            "doing": "Post one real recipe from the app on three Fridays.",
            "watch": "Visits to the sign-up page from the forum",
            "startsOn": "",
            "endsOn": "",
            "status": "planned",
            "check": false
          }
        },
        {
          "id": "a0a00000-0000-4000-8000-00000000297f",
          "type": "draft",
          "label": "Friday post: the soup recipe",
          "width": 520,
          "height": 300,
          "visible": true,
          "showLabel": true,
          "data": {
            "title": "Friday post: the soup recipe",
            "classRef": "tlz://twilite.zone/library/classes/nodes/grow/draft.node-class.node",
            "text": "I keep my recipes in one place now. Here is the soup I made last night, as I saved it.",
            "link": "",
            "aiAssisted": "yes",
            "status": "drafted",
            "check": false
          }
        }
      ]
    },
    {
      "action": "createEdges",
      "edges": [
        {
          "id": "b0b00000-0000-4000-8000-000000003400",
          "type": "targets",
          "source": "a0a00000-0000-4000-8000-000000002466",
          "target": "a0a00000-0000-4000-8000-0000000022b3",
          "label": "",
          "data": {}
        },
        {
          "id": "b0b00000-0000-4000-8000-0000000035b3",
          "type": "runs-on",
          "source": "a0a00000-0000-4000-8000-0000000027cc",
          "target": "a0a00000-0000-4000-8000-000000002619",
          "label": "",
          "data": {}
        },
        {
          "id": "b0b00000-0000-4000-8000-000000003766",
          "type": "runs-on",
          "source": "a0a00000-0000-4000-8000-00000000297f",
          "target": "a0a00000-0000-4000-8000-000000002619",
          "label": "",
          "data": {}
        },
        {
          "id": "b0b00000-0000-4000-8000-000000003919",
          "type": "contains",
          "source": "a0a00000-0000-4000-8000-0000000027cc",
          "target": "a0a00000-0000-4000-8000-00000000297f",
          "label": "",
          "data": {}
        }
      ]
    }
  ]
}
```
