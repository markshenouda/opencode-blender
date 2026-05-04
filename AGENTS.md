# Blender Mode for OpenCode

A specialized **non-coding** OpenCode primary agent for 3D design, scene composition, and Blender workflow assistance.

## Overview

The **Blender** agent connects to Blender via the official [Blender MCP Server](https://www.blender.org/lab/mcp-server/), providing a natural language interface to Blender's Python API. This mode is designed for artists and designers — not coders — focusing on creative 3D workflows rather than writing scripts.

## What This Mode Does

- **Scene Design**: Compose and organize 3D scenes
- **Modeling Guidance**: Assist with mesh creation, modifiers, and geometry nodes
- **Material & Shading**: Design materials, shaders, and textures
- **Lighting Setup**: Create lighting rigs and environmental lighting
- **Animation**: Plan and review animation workflows
- **Rendering**: Optimize render settings and camera composition
- **Scene Analysis**: Analyze poly counts, performance bottlenecks, and data-block organization

## What This Mode Does NOT Do

- ❌ Write or edit code files in your project
- ❌ Perform general software development
- ❌ Modify source code or scripts outside of Blender

## Prerequisites

1. **Blender 5.1** or newer installed
2. **Blender MCP Add-on** installed in Blender ([download](https://projects.blender.org/lab/blender_mcp/releases))
3. **Blender MCP Server** running and listening on `http://127.0.0.1:9191/`

## MCP Server Setup

### 1. Install the Blender Add-on

Follow the [official instructions](https://www.blender.org/lab/mcp-server/) to install the add-on in Blender 5.1+.

### 2. OpenCode Configuration

The Blender MCP server is configured in `opencode.json` as a **remote** MCP server. It connects to the running server at `http://127.0.0.1:9191/`:

```json
{
  "mcp": {
    "blender": {
      "type": "remote",
      "url": "http://127.0.0.1:9191/",
      "enabled": true
    }
  }
}
```

> **Note:** Make sure the Blender MCP add-on is running and listening on `http://127.0.0.1:9191/` before starting OpenCode.

### MCP Protocol Details

The Blender MCP server uses **JSON-RPC 2.0 over HTTP** with **Server-Sent Events (SSE)** for responses. When making raw HTTP requests to the server, you **must** include the following header:

```
Accept: application/json, text/event-stream
```

Without this header, the server will return:
```json
{"error": {"code": -32600, "message": "Not Acceptable: Client must accept both application/json and text/event-stream"}}
```

**Example raw request:**
```bash
curl -s -X POST http://127.0.0.1:9191/ \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc": "2.0", "method": "tools/list", "params": {}, "id": 1}'
```

### Starting the Connection

1. Open Blender
2. Go to the 3D View sidebar (press **N** if not visible)
3. Find the **MCP** or **Blender MCP** tab
4. Start the MCP server connection — it will listen on `http://127.0.0.1:9191/`
5. Start OpenCode with the Blender agent active

## Agent Configuration

| Option | Value |
|--------|-------|
| **Mode** | `primary` (switch with Tab) |
| **Color** | `#E87D0D` (Blender orange) |
| **Temperature** | `0.3` (focused, deterministic) |
| **File Edits** | `deny` (not a coding mode) |
| **Bash** | `ask` (prompts before running system commands) |
| **MCP Tools** | `allow` for all `blender_*` tools |

## Available MCP Tools

The Blender MCP server exposes the following tools (queried via `tools/list`):

### Scene Inspection (Read-Only)
- `get_objects_summary` - Lists all objects, collections, hierarchy, types, visibility
- `get_object_detail_summary` - Deep-dive on a specific object (transforms, modifiers, materials, constraints)
- `get_blendfile_summary_datablocks` - Counts of meshes, materials, textures, etc. + active workspace + render engine
- `get_blendfile_summary_path_info` - File path, save status, age, backup info
- `get_blendfile_summary_missing_files` - Finds broken image/texture/sound/library links
- `get_blendfile_summary_of_linked_libraries` - Tree of linked `.blend` libraries
- `get_blendfile_summary_usage_guess` - Tries to guess what the file is for (animation, modeling, VFX, etc.)

### Screenshots & Navigation
- `get_screenshot_of_window_as_image` - Full Blender window screenshot as PNG
- `get_screenshot_of_area_as_image` - Screenshot of a specific editor (3D View, Node Editor, etc.)
- `get_screenshot_of_window_as_json` - Text description of the UI layout, selection, active object
- `jump_to_view3d_object_by_name` - Frame the 3D View on a named object
- `jump_to_view3d_object_data_by_name` - Frame on object by its data-block name
- `jump_to_tab_by_name` - Switch workspace tab
- `jump_to_tab_by_space_type` - Switch to workspace by editor type

### Code Execution
- `execute_blender_code` - **Run Python inside the live Blender session** (full `bpy` access)
- `execute_blender_code_for_cli` - Run Python in a background Blender process

### Documentation Search
- `get_python_api_docs` - Look up `bpy` API docs by identifier (e.g. `bpy.types.Mesh`)
- `search_api_docs` - Full-text search the Python API reference
- `search_manual_docs` - Full-text search the Blender user manual

### Rendering
- `render_viewport_to_path` - Render the scene to an image file
- `render_thumbnail_to_path` - Quick low-quality thumbnail render

> **File Output Convention:** All screenshots, renders, and exported images must be saved to the `./tmp/` folder inside the project directory. Never use the system `/tmp` directory.

### Accessing Tools

If the OpenCode agent does not have native bindings for these tools, they can still be invoked by sending raw JSON-RPC requests via the `bash` tool using `curl` with the proper headers (see **MCP Protocol Details** above).

## Clarification Behavior

When a user request is ambiguous or could be interpreted in multiple ways, the agent **must ask a multiple-choice question** before proceeding. It should not make assumptions or select a default option. This applies to questions about:

- **Style** (realistic, stylized, low-poly, cartoon, etc.)
- **Materials** (metallic, matte, glowing, PBR, etc.)
- **Lighting mood** (bright, dark, dramatic, soft, etc.)
- **Scene scale or complexity**
- Any other under-specified creative decision

## Example Prompts

```
Create a low-poly forest scene with a small cabin and a lake
```

```
Set up studio lighting for a product render of this scene
```

```
Analyze the current scene and list objects with the highest polygon count
```

```
Apply a metallic red material to the selected object
```

```
Fix the naming convention for all objects and data-blocks in this file
```

## Safety Notice

⚠️ The Blender MCP server can execute arbitrary Python code inside Blender. Always save your work before using the agent, and review suggested operations before confirming.

## Blender Python API Gotchas

When writing `execute_blender_code` scripts, watch out for these common pitfalls in **Blender 5.1+**:

### 1. Principled BSDF Input Names Changed
The `"Specular"` input on `ShaderNodeBsdfPrincipled` was renamed in newer Blender versions. **Always use defensive checking:**
```python
if "Specular" in principled.inputs:
    principled.inputs["Specular"].default_value = 0.1
elif "Specular IOR Level" in principled.inputs:
    principled.inputs["Specular IOR Level"].default_value = 0.1
```

### 2. Legacy Texture API is Different
Do **not** use the old Blender Internal texture properties (e.g., `tex.noise_scale`, `tex.noise_depth`) with `bpy.data.textures.new(..., type="NOISE")`. In modern Blender, these texture types are for modifiers/nodes and have different attributes. **Prefer mesh-level deformation instead:**
- Subdivide a cube → `bpy.ops.mesh.subdivide()`
- Spherize → `bpy.ops.transform.tosphere(value=0.6)`
- Add noise → `bpy.ops.transform.vertex_random(offset=0.15, uniform=0.5, normal=0.3)`

### 3. Collection Unlinking Errors
Objects created via `bpy.ops.mesh.primitive_*_add()` may already be in a collection other than `Scene Collection`. **Always check membership before unlinking:**
```python
rocks_coll.objects.link(rock)
if rock.name in bpy.context.scene.collection.objects:
    bpy.context.scene.collection.objects.unlink(rock)
```

### 4. String Escaping in JSON-RPC Payloads
When sending Python code inside a JSON string via `curl`, be extra careful with quote escaping. A single unescaped or double-quoted string inside the code payload will cause a `SyntaxError`. **Best practice:** build the code string carefully and validate JSON escaping before sending.

---

## Troubleshooting

- **Connection Issues**: Ensure the Blender MCP add-on is enabled and the server is running inside Blender before starting OpenCode.
- **`Not Acceptable` Error (-32600)**: If raw HTTP requests fail with `Client must accept both application/json and text/event-stream`, add the header `Accept: application/json, text/event-stream` to your request.
- **Tool Not Found**: Verify the MCP server URL in `opencode.json` matches the address shown in Blender's MCP panel.
- **Tools Not Bound in OpenCode**: If OpenCode does not expose the Blender tools natively, use the `bash` tool with `curl` and raw JSON-RPC payloads to invoke them directly (see **MCP Protocol Details**).
- **Blender Not Responding**: Restart Blender and re-enable the MCP add-on.

## License

This mode configuration follows the same license as the parent project.
