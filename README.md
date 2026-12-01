# Prompt List

English | [简体中文](./README.zh.md)

A ComfyUI custom node pack for handling a **prompt list**. Under the hood it is a plain Python `list[str]`, and it travels through the graph as *one value*: build it once, edit it in place, read single items out of it by index, and flatten it back into one prompt line at the end.

## What a list is good for

The length of the list and the meaning of the indices are determined by you. Here are the two common usage scenarios that the author frequently employs:

**Slots.** Give each index a job, and let every stage of the workflow fill in or swap only the slots it cares about:

| Index | Slot |
| --- | --- |
| 0 | identity (who the character is) |
| 1 | hair / face |
| 2 | outfit |
| 3 | expression |
| 4 | action |

You can customize them as you wish, for example by making more detailed divisions: shirts, jackets, pants, socks, shoes (similar to the Kisekae plugin, but with stronger and more flexible customization capabilities. You don't have to pay attention to those categories that you don't use)

A character is described once, then "change the outfit" or "change the expression" becomes an extra stage that edits one or two slots — nothing gets re-typed, and any stage can be muted to see its effect. The [tutorial canvas](#the-tutorial-canvas) is built exactly this way.

**A prompt bank.** The index is just "which variant I want": type a set of prompts once, keep them on the canvas, and let `Get Item` hand one of them to the text encoder.

## Two kinds of "list" in ComfyUI

ComfyUI already has list execution, where an input list makes downstream nodes run once per item. This pack does something else entirely, and mixing the two up is the usual source of confusion:

| | ComfyUI list execution | `STRING_PYLIST` (this pack) |
| --- | --- | --- |
| What travels on the wire | one item per run | the whole array, one value |
| Downstream nodes run | once per item | once |
| Socket type | the item type (`STRING`, `IMAGE`, …) | `STRING_PYLIST` |
| Good for | generating N variants of one graph | composing one prompt out of slots, or keeping a prompt bank |

`STRING_PYLIST` is a socket type defined by this pack, so it only connects to nodes from this pack. The value inside is a plain `list[str]`.

## Installation

1. Install [ComfyUI](https://docs.comfy.org/get_started).
2. Recommended: install [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager) and search for this extension there.
3. Manual alternative — clone the repository into `ComfyUI/custom_nodes`:

   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/LincZero/comfyui-prompt-list.git
   ```

4. Restart ComfyUI.

All nodes are registered under the **Prompt List** category.

## Start with the tutorial

The demo canvas ships as a ComfyUI template, so the quickest way to learn the pack is to open it:

1. Click **Templates** in the ComfyUI interface.
2. In the left panel of the Templates window, scroll down to `prompt-list` and click it.
3. Choose `prompt-list-demo`.

The canvas is split into four numbered areas and carries its own notes; the [walkthrough](#walkthrough-a-character-in-slots) below follows area ③ line by line. If your frontend does not list the pack there yet, see [the tutorial canvas](#the-tutorial-canvas) for the direct way to open the file.

## What you can do with it

| Goal | Node |
| --- | --- |
| Create a list | one of the five create nodes — see below |
| Read one item | `PromptList GetItem` |
| Read the whole list | `PromptList Show` (JSON preview) |
| Edit many items at once | a create node with `prompt_list` connected (template syntax) |
| Edit a single item | `PromptList SetItem` |
| Flatten back into one string | `PromptList JoinToString` — or the `joined_text` output the create nodes already have |

## Nodes

### Create From Upstream (Auto) — `PromptList CreateFromUpstream`

Collects whatever strings are wired into it into one list. Each connected input becomes one item, in port order.

- Ports grow and shrink the usual way: connect the last one and another appears, disconnect it and it goes away (1–100).
- Values are stripped of surrounding whitespace.
- A connected but empty input is kept as an empty item, not skipped.
- Connect the single `prompt_list` input and these same strings become templates for that list instead — see *Editing with templates* below.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | Optional single socket. Connected = the strings below are templates for that list |
| `text0`, `text1`, … | `STRING` | Multiline, auto-growing ports, 1–100 |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | One item per connected port |
| `joined_text` | `STRING` | Those items joined with a fixed `,` (no space), ready for a text encoder |

For stacking several lists in one go, see `Create From Lists (Chain)` below.

### Create From Lists (Chain) — `PromptList CreateFromLists`

Lays several lists on top of each other as a pipeline: the first list (or the `prompt_list` you wire in) sets the items, and every following list is one layer of templates applied in port order. This is the "parallel → series" node — keep each layer in its own parallel branch, then stack them here with a single node.

- Ports grow and shrink like the auto-grow node above (1–100).
- One layer = one list: position *n* of the layer edits item *n* of the result, so `{{item}}` keeps that value and plain text overwrites it.
- A layer shorter than the result leaves the remaining items alone; a longer one appends its extra items, empty ones included.
- A port carrying an empty list changes nothing.
- Outputs are the same two as the other create nodes: the list itself, and its `,`-joined text.

With `["111", "222"]` and `["{{item}}", "333"]` wired in, the result is `["111", "333"]`: the first list builds, the second keeps item 0 and replaces item 1.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | Optional single socket. Connected = start from this list instead of the first input |
| `list0`, `list1`, … | `STRING_PYLIST` | Auto-growing ports, 1–100. Port order is also the layer order |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | The result after all layers |
| `joined_text` | `STRING` | That list joined with a fixed `,` (no space), ready for a text encoder |

### Create From Strings — `PromptList CreateFromStrings`

One single-line box per item. With nothing connected it creates a list; with `prompt_list` connected the same boxes act as templates that edit that list item by item.

The number of boxes comes from the `inputcount` widget (1–100, default 2). Change it, then click **Update Inputs** on the node to rebuild the ports; loading a workflow rebuilds them automatically.

Every box defaults to `{{item}}`, which means "leave this item alone". Each box can also be driven by an upstream `STRING` instead of being typed into.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `inputcount` | `INT` | 1–100, default 2. How many boxes |
| `text_0` … `text_N-1` | `STRING` | One box per item, default `{{item}}` |
| `prompt_list` | `STRING_PYLIST` | Optional. Connected = edit that list, empty = create |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | The new or edited list |
| `joined_text` | `STRING` | That list joined with a fixed `,` (no space), ready for a text encoder |

Both outputs come from the same list. `joined_text` joins it with a fixed `,`, dropping empty items and collapsing repeated commas along the way, so an empty slot leaves no doubled comma behind.

### Create From Strings (Multi) — `PromptList CreateFromStringsMulti`

Same node with multiline boxes and the same two outputs, for slots whose content is a paragraph rather than a phrase.

### Create From String — `PromptList CreateFromString`

Splits one multiline text box into items, one per line.

- Blank lines are kept as empty items, so line *n* always maps to item *n*.
- Each line is stripped.
- An empty text box creates an empty list.
- With `prompt_list` connected, each line is a template — so one text box can edit many items at once.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `text` | `STRING` | Multiline, default empty. One item per line |
| `prompt_list` | `STRING_PYLIST` | Optional. Connected = edit that list, empty = create |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | The new or edited list |
| `joined_text` | `STRING` | That list joined with a fixed `,` (no space), ready for a text encoder |

### Show — `PromptList Show`

An output node that renders the list as indented JSON in a read-only box on the node, and passes the list through unchanged so it can sit anywhere in the chain. Non-ASCII text is shown as-is.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | Required |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | The same list, unchanged |

### Get Item — `PromptList GetItem`

Reads one item. The index is 0-based. An index outside `0 … length-1` stops the run with an error that reports both the index and the list length; it never clamps or wraps.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | Required |
| `index` | `INT` | 0–9999, default 0. Can be driven by an upstream `INT` |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `string` | `STRING` | The selected item |

### Set Item — `PromptList SetItem`

Replaces one item and outputs the edited list. The index must already exist: this node replaces, it never appends.

It is the single-slot tool — "same list, but the camera is different now" — as opposed to a create node, which edits many slots from one row of boxes.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | Required |
| `index` | `INT` | 0–9999, default 0. Must be within the list |
| `new_value` | `STRING` | Multiline replacement text |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | A copy with one item replaced |

### Join To String — `PromptList JoinToString`

Flattens the list into one string, in list order, with a separator (default `", "`). Empty items are skipped and repeated commas are collapsed — a stray `,,` is an empty tag, which only adds noise and weakens the tags next to it.

Every item is trimmed first and loses commas at its edges, so `"a,"` and `", a"` both behave like `"a"`.

Every create node already returns a `joined_text` output that joins with a fixed `,`, so this node is only needed when you want another separator, or when the list was edited after it was created.

**Inputs**

| Name | Type | Notes |
| --- | --- | --- |
| `prompt_list` | `STRING_PYLIST` | Required |
| `separator` | `STRING` | Single-line, default `", "` |

**Output**

| Name | Type | Notes |
| --- | --- | --- |
| `joined_text` | `STRING` | All items in one string |

## Editing with templates

All five create nodes share one rule set. Only where the inputs come from differs — text boxes (`Create From Strings` and its `(Multi)` twin), the lines of one text box (`Create From String`), the connected strings (`Create From Upstream`), or each connected list applied as one layer (`Create From Lists`) — and merging works exactly the same. Without an upstream list every input simply becomes an item; with an upstream list each input is a template for the item at the same index:

```text
result = list(prompt_list)                 # empty when nothing is connected
for index, template in enumerate(inputs):
    if index < len(result):
        # {{item}} → the item's current text; no {{item}} at all → overwrite the item
        result[index] = template.replace("{{item}}", result[index])
    else:
        # an input beyond the list length appends a new item, even if it comes out empty
        result.append(template.replace("{{item}}", ""))
# items the inputs do not reach are left untouched
```

So the whole "追加 / 替换 / 清空" vocabulary is just what you write in the input:

| You want | Type this | Effect |
| --- | --- | --- |
| keep the slot | `{{item}}` | untouched (this is the default value) |
| append | `{{item}}, best quality` | text added after the item |
| prepend | `masterpiece, {{item}}` | text added before the item |
| replace | `silver hair` | item overwritten |
| clear | *(empty box)* | item becomes an empty string |
| leave the rest alone | write fewer inputs | untouched items keep their value |

Text inputs — boxes, lines and connected strings — are stripped before merging, so spaces at their edges are dropped; put the spacing after the placeholder if you need it. Items that arrive through `Create From Lists` are used verbatim. An input may contain `{{item}}` more than once; every occurrence is replaced.

Some concrete results:

| Upstream list | Inputs | Result |
| --- | --- | --- |
| `["one", "two", "three"]` | `{{item}}` in every box | unchanged |
| `["one", "two"]` | `{{item}}, masterpiece`, `best quality, {{item}}` | `["one, masterpiece", "best quality, two"]` |
| `["one", "two"]` | `red`, *(empty)* | `["red", ""]` |
| `["one", "two", "three"]` | `A` | `["A", "two", "three"]` |
| `["one"]` | `a`, `b`, *(empty)* | `["a", "b", ""]` |
| none | `{{item}}`, `{{item}}` | `["", ""]` |
| none | `cat`, `dog` | `["cat", "dog"]` |

## Walkthrough: a character in slots

This is area **③** of the tutorial canvas, end to end. Five slots — identity, hair, outfit, expression, action — and five nodes.

### Stage 0 — a standalone annotation node

A `Create From Strings (Multi)` whose five boxes are only comments, deliberately left unconnected:

```text
box 0  这是一个角色卡
       小技巧是，你可以在初始节点之前放一个纯注释节点来解释每一项。
box 1  注释-头发和面部
box 2  注释-服装
box 3  注释-表情
box 4  注释-动作（后一个节点为空，表示暂时不需要补充动作，后面有需要了再补充）
```

Nothing from this node is used anywhere. It exists so the canvas documents itself: whoever opens the workflow can read what each index means without hunting for another node.

### Stage 1 — base settings

The real list starts in another `Create From Strings (Multi)`, with five plain boxes:

```text
box 0  角色的身份
box 1  角色的头发
box 2  角色的服装
box 3  角色的表情
box 4  (empty)          ← the action slot is deliberately left empty for now
```

```text
list → ["角色的身份", "角色的头发", "角色的服装", "角色的表情", ""]
```

### Stage 2 — change a single slot

`Set Item`, index `3`, value `再更换为表情2`. Only the expression changes; the other four slots are not touched.

```text
list → ["角色的身份", "角色的头发", "角色的服装", "再更换为表情2", ""]
```

### Stage 3 — a template layer that edits several slots

A third `Create From Strings (Multi)` receives that list. Only the slots that change get a real box:

```text
keep       box 0  {{item}}                                     → 角色的身份
keep       box 1  {{item}}                                     → 角色的头发
append     box 2  {{item}}, 服装的基础上新增一些小细节, 或新增墨镜和帽子啥的
overwrite  box 3  再把原来的表情删掉更换成表情3
clear      box 4  (empty)                                      → the action slot stays empty
```

```text
list → ["角色的身份",
        "角色的头发",
        "角色的服装, 服装的基础上新增一些小细节, 或新增墨镜和帽子啥的",
        "再把原来的表情删掉更换成表情3",
        ""]
```

This is the "batch edit" half of the workflow: one row of boxes edits several slots at once, so the slots do not need a chain of `Set Item` nodes.

### Stage 4 — feed the joined text back in as one item

The layer's `joined_text` is wired into `text_2` of a fourth `Create From Strings (Multi)`, which assembles the outer prompt:

```text
box 0  质量
box 1  主体, 1girl, 1boy, 相拥，左边的女孩
box 2  ← joined_text of the wardrobe layer
box 3  右侧的男孩, 男孩的细节
box 4  场景, 画质收束，自然语言
```

```text
list → ["质量",
        "主体, 1girl, 1boy, 相拥，左边的女孩",
        "角色的身份,角色的头发,角色的服装, 服装的基础上新增一些小细节, 或新增墨镜和帽子啥的,再把原来的表情删掉更换成表情3",
        "右侧的男孩, 男孩的细节",
        "场景, 画质收束，自然语言"]

joined_text → 质量,主体, 1girl, 1boy, 相拥，左边的女孩,角色的身份,角色的头发,角色的服装, 服装的基础上新增一些小细节, 或新增墨镜和帽子啥的,再把原来的表情删掉更换成表情3,右侧的男孩, 男孩的细节,场景, 画质收束，自然语言
```

That last move is the one worth copying: a whole character card becomes **one item** of a bigger list, so the outer structure (quality / subject / character / second character / scene) stays readable while the card keeps being edited by its own chain. It is the prompt-list version of `[...角色卡]` from the design notes.

### What this buys you

- **One stage per idea.** "Base character", "different expression", "extra outfit detail" are separate nodes, so each can be muted, bypassed or duplicated without re-typing anything.
- **Only the changing slots get written.** `{{item}}` and a missing box both mean "leave it", so a stage is as small as it needs to be.
- **Bulk and single both available.** A create node with `prompt_list` edits many slots from one row of boxes; `Set Item` edits exactly one.
- **The list is inspectable.** Drop a `PromptList Show` anywhere to see the JSON, and put a core `Preview Any` on the joined text.

## The tutorial canvas

[`examples/prompt-list-demo.json`](./examples/prompt-list-demo.json) is one canvas covering everything above, split into four numbered areas that match the notes drawn on it:

| Area | Teaches | What you should see |
| --- | --- | --- |
| ① Node basics | `Create From String` on `1`–`5`, both of its outputs, then `Show`, `Get Item`, `Set Item`, `Join To String` | `Show` renders `["1","2","3","4","5"]`; `Get Item` index 1 gives `2`; `Set Item` index 1 → `22222` gives `["1","22222","3","4","5"]`; `Join To String` gives `1, 2, 3, 4, 5`; two `Preview Any` nodes compare `prompt_list` with `joined_text` |
| ② The create nodes | the remaining three create nodes (`Create From String` already had its turn in ①) | `Create From Strings` with `666 / 555 / 666` → `["666","555","666"]`; `Create From Strings (Multi)` with `7777 / 8888` → `["7777","8888"]`; two `Primitive String` nodes (`aaa`, `bbb`) into `Create From Upstream` → `["aaa","bbb"]` |
| ③ The wardrobe | the walkthrough above, from the annotation node to feeding `joined_text` back in | the lists printed in the walkthrough |
| ④ Notes | nothing to run — a note comparing the idea with KJNodes' `Join String Multi` | — |

Everything runs on core ComfyUI plus this pack; no third-party nodes are needed.

If your frontend does not list the pack under Templates yet, open the file directly: drag it onto the ComfyUI canvas, or use *Workflow → Open*.

## Related nodes

- **`Join String Multi`** (KJNodes) collects several `STRING` inputs into one string. It solves the input side; this pack's `Join To String` solves the value side — the list it joins may have been edited by any number of nodes in between. Its implementation was a useful reference while building this one.
- **`Preview Any`** and **`Primitive String`** (core) are handy companions: the former to look at a single output, the latter to feed strings into `Create From Upstream`.
- Development idea reference: KJNodes (Join String Multi), ComfyUI-List-Utils, Kisekae

## Limits and notes

- Up to 100 boxes or inputs per node, and an index up to 9999. Those limits belong to the widgets; `Show`, `Get Item`, `Set Item` and `Join To String` handle lists of any length.
- Only strings live inside the list.
- There is no "delete item" node yet — shorten a list by rebuilding it, or empty the slot you no longer need (empty items are dropped when joining).
- Empty items are dropped when joining, so `["a", "", "b"]` becomes `a, b` from `Join To String`, and `a,b` from a create node's `joined_text`.
- The list is one value, so it does not trigger per-item execution. To run a graph N times, drive an index from a counter or use ComfyUI's own list nodes.
- Node descriptions and tooltips inside the pack are currently written in Chinese only.
