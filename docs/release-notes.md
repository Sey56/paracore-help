# Release Notes

A short, plain-language history. Technical details for each version are on the [GitHub release page](https://github.com/Sey56/Paracore/releases).

## 4.9.1 — December 2026

**A patch that makes scripts give more accurate answers and clearer errors.** Most of this update is to the engine, the Revit add-in and the desktop app. A smaller part updates Paracore-Gen, the server AI assistants use.

### Numbers and filters you can trust

- Asking a number for an ElementId parameter (such as a Wall's "Base Constraint") or a text parameter used to give you a made-up `0` that looked real. Now Paracore tells you the value is not a number and points you to the right accessor.
- If you filter by a value that does not exist in your project — a level name that is not a real level, for example — Paracore now says so instead of silently returning zero: `WhereParam: no value "Blah" exists for parameter "Level" in this project — check the real values in your model.` A value that is real but simply has no matching elements still correctly returns zero.
- The parameter list now respects what you are looking at. `GetElements<Floor>().First().CombinedParams().Table()` shows the Floor's own (instance) parameters plus native properties; `GetElements<FloorType>().First().CombinedParams().Table()` shows the type's parameters plus native properties, and no instance parameters. Previously it showed both scopes for everything — duplicating every row on a type and mixing a floor's `Thickness` with its type's `Default Thickness`. Native properties appear in both because they belong to neither scope.
- A plain table of elements no longer fails on a Room. `GetElements("Rooms").Table()` used to raise because a Room has no Family or Type parameter; it now shows `Id | Name | Area (m²) | Category` — the area in your project's area unit. Other elements without Family/Type values keep `Id | Family | Type | Category` with blank Family/Type cells (elements that declare an Area, such as Rooms and Areas, get the Name and Area columns). Reads of native properties are also much faster, so large parameter tables no longer freeze Revit.
- Asking a parameter for a number with no unit now gives it in **your project's unit**, the same unit the string accessor uses. `GetNum("Area")` used to return square feet while `GetStr("Area")` returned square metres for the same room. Pass a unit (like `"ft2"`) to override, and the number stays exact unless you ask for a number of decimals.
- Tables show the full value — no more silent cut-off at 12 digits — and the default `Area` column is labelled with its unit, such as `Area (m²)`.
- A table you build yourself also labels its columns: if a column's number came from a unit (your project's unit, or one you asked for like `"m2"`), the header says so — `Area (m²)` — and the cells stay plain numbers you can sum and compare. The unit appears only in the header; a cell shows just the number (or text).
- When you edit a number in a table cell, what you type is read in the unit that column was shown in. If the column is in your project's units, type project units; if it was shown with a unit like `cm`, type that.
- Print statements and tables now come back in the order you wrote them, instead of all the text being moved to the top.
- The `Pipeline:` line now includes narrowing steps such as `.Take(2)` and `.Skip(3)` — `GetElements("Walls").Select(w => new { w.Id }).Take(2).Table()` shows `198 → 2 → table`. Sorting and projection steps stay quiet, and the same calls on an ordinary list do not report.
- A line that is only a statement — one ending in a semicolon, or a declaration such as `var w = GetElements("Walls");` — prints nothing, as in C#. The last line's value is shown when you leave off the semicolon (`GetElements("Walls").Count()`); use `Println(...)` to print from a statement, and `.Table()` to display a list of rows. The REPL no longer adds explanatory hint text to empty output; that guidance lives in the docs and help.
- `Println(...)` of a list now shows the same readable rows as leaving the list bare — one item per line (`01 - …`, `02 - …`) — instead of a technical type name.
- The built-in parameter list now shows `Category` once instead of twice.
- `x.GetType().Name` works again to get an element's type name as text. The rest of .NET reflection stays blocked.

### Errors point at your line, and failures are honest

- Compile errors now report the column in **your** code, not a column offset by Paracore's hidden setup lines.
- An error is no longer printed twice with two cross marks.
- When a script fails, it now names the work it already committed instead of a misleading "partial result". A failed transaction still rolls everything back; earlier successful ones are reported honestly.
- The REPL and the Gallery now behave the same way — one engine, one result. A script that writes is no longer wrapped in an all-or-nothing group in one channel but not the other.
- Dry runs count each transaction once, instead of counting the undo as a second change.

### Loading families and working with files in the REPL

- You can load a family by name in the REPL again — placing a door or a structural section no longer hits a file-access refusal.
- Agent scripts can now create, read, edit and delete files inside a configurable set of allowed folders, with no prompt for each operation. Raw `System.IO` and raw Revit file calls stay blocked, and protected system folders and the Revit Addins folder are always refused. Family files (`.rfa`) can be opened and saved inside the allowed folders.
- Code completion in the REPL reads from metadata, so it works with Revit closed.

### Dynamo export

- Exporting a gallery script to Dynamo no longer needs Revit to be open — the export is a compile step, and it now runs through the desktop app's own service.
- Graph export now works for Revit 2026 and 2027 as well as 2025, and correctly reads version numbers written in build form (such as `27.1.0.45`).
- Parameter descriptions written as `///` comments, `<summary>` blocks or `[Unit("mm")]` now appear as labels in the exported graph.
- In element-picker parameters, `[Select]` on a list now lets you pick several elements in one Revit session.

### The desktop app

- The welcome screen's three feature cards now open the help guide for that feature — the **REPL**, the **Gallery**, or the **Sentinels** — ordered REPL first, then Gallery, then Sentinels. The text is shorter, the false "Engine ready" pulse is gone, the overlay is opaque so the Run button no longer shows through, and the screen fits a small window.
- Copying or exporting a table now gives you the rows you filtered to, not every row.
- The configurator resolves parameter availability once, so a gated parameter no longer blocks Run with a false "Required" error.
- Gallery search is literal again — a word like `Active` no longer matches unrelated scripts.
- The script Builder (Visual Query Builder) now works without Revit open. Categories and parameters fall back to the last ones you saw in Revit, or a built-in list of common categories and their standard parameters, so you can build a query and generate its script while Revit is closed. Generation already ran locally; only the lists needed Revit. It also no longer shows a misleading green "System Ready" status.
- **Tab in the REPL playground always indents.** The editor had a hidden mode, switched by `Ctrl+M`, where Tab moves focus out of the editor instead of indenting — the cursor simply vanished and Tab did nothing. In the desktop app Tab now always indents (and `Shift+Tab` outdents), and `Ctrl+M` no longer changes that.

> **Already installed the earlier 4.9.1 desktop app?** If pressing Tab in the playground makes the cursor disappear instead of indenting, press **Ctrl+M** once to switch Tab back to indenting — or download and install the desktop app again. Only the desktop installer (`Paracore_4.9.1_x64.msi`) changed; the add-in, the VS Code extension and Paracore-Gen are the same files.

### When a delete does nothing, it now tells you

If you ran a bulk delete and every element was skipped — for example because the elements were pinned — Paracore used to report success. Now it tells you plainly how many elements were deleted and how many were skipped, and why — for example `Delete: 0 element(s), 3 skipped (3 pinned …)` with the unpin instruction. A delete that genuinely fails gives you the reason.

### Exporting a view will not quietly show you the wrong one

Revit can have several views with the same name — a ground floor plan might exist as both a floor plan and a ceiling plan. If you asked to export one by name, Paracore used to grab the first match. Now, if a name is ambiguous, it lists the choices and asks you to add the view type, like `02 - Ground Floor Plan (FloorPlan)`. And when a view template stops Paracore hiding dimensions and tags, the image comes back **with a warning** instead of looking clean when it is not.

### For AI assistant users (Paracore-Gen)

This patch also updates the MCP server, now at **version 2.1.4**:

- Charts now come back with their **actual numbers and totals** in the chat, instead of a note telling you to look in a tab that an AI assistant does not have.
- View export follows the same unambiguous naming rule described above.
- The server now tells an AI assistant up front what it is not allowed to do (certain low-level reflection calls), so it spends less time trying things that will be refused.

### Downloads

Everything is on the [v4.9.1 release page](https://github.com/Sey56/Paracore/releases/tag/v4.9.1) in one place: the desktop app, the Revit add-in, the VS Code extension, and Paracore-Gen. Install the desktop app and add-in together; the extension and Paracore-Gen are optional. The VS Code extension is unchanged in this patch (it was last changed in 4.8.4) and is simply repackaged so all four carry matching versions.

## 4.9.0 — November 2026

**Write code without opening Revit, get useful suggestions while you type, and export your scripts to Dynamo.**

### IntelliSense no longer goes through Revit

Completion, hover help and error hints in the REPL now work with **Revit closed**. Revit is no longer asked to answer a completion request on every keystroke, so it is free for the work only Revit can do. You can write and explore scripts in the REPL playground without opening a Revit session.

Two completion gaps are now closed, and they matter most in day-to-day scripting:

- **Category names inside `GetElements("…")`.** As you type inside the quotes, the categories themselves are suggested — `Walls`, `Doors`, `Rooms` and the rest — instead of an empty string you had to fill in from memory.
- **Parameter names inside `.WhereParam("…")`.** The suggestions are now the parameters of the category you selected. For walls you get Revit's real name **Unconnected Height**, not a guessed `Height`; doors suggest door parameters, rooms suggest room parameters, and so on. The raw Revit API and Paracore's own DSL both get completion at the same time.

**For these two blocks, type them manually in the REPL playground to see IntelliSense.** Keep this page open beside the REPL and enter each line yourself: first the raw Revit API version, then the Paracore DSL version. Watch the suggestions as you type — category names inside `GetElements("…")`, real wall parameters such as **Unconnected Height** inside `.WhereParam("…")`, and Revit API names in the first block. You can type with Revit closed; running the finished code needs Revit and the add-in. The first prints to the History tab; the second renders a table in the Analytics tab.

:::note[Only these two are typing exercises]
Copying and running these blocks still works. The instruction to type them applies only here, because pasting skips the IntelliSense behaviour these blocks are here to show. Every other snippet in the help, including the tutorials, is meant to be copied and run so you can see the result.
:::

```csharp
// Walls shorter than 2 m — raw Revit API, printed in the History tab
FilteredElementCollector col = new(Doc);
col.OfCategory(BuiltInCategory.OST_Walls);
col.WhereElementIsNotElementType();
List<Wall> walls = col.Cast<Wall>().ToList();
foreach (Wall wl in walls)
{
    double wallLength = wl.GetNum("Length", "mm");
    if (wallLength < 2000)
    {
        Println($"{wl.Id} {wl.Name} {wl.GetNum("Length", "mm", 0)}");
    }
}
```

```csharp
// Walls with unconnected height under 2 m — Paracore DSL, table in the Analytics tab.
// IntelliSense knows the category here and offers "Unconnected Height", not "Height".
GetElements("Walls")
.WhereParam("Unconnected Height", "<", 2000, "mm")
.Select(sw => new {
    sw.Id,
    sw.Name,
    Unconnected_Height = sw.GetNum("Unconnected Height", "mm", 0),
    Comments = sw.GetVal("Comments")
})
.Table()
```

### The Analytics table now follows Revit

There was a stale-cache bug in the table. If you changed a wall's **Top Constraint** from `Level 2` to `Level 3` in the table and then undid the change in Revit, running the script again still showed `Level 3`. Now every **Run** clears the table first, so it reads the model again and shows `Level 2`.

### Dynamo export

In the gallery, select a script and click **Export Dynamo**. If the logic you export is **pure .NET** — no Revit or Paracore helper calls — you can export it as either:

- a **Method** node that appears in Dynamo's library, with inputs you wire yourself, or
- a **Graph** that opens ready-made with inputs connected to the script's logic.

What you export runs in Dynamo without Paracore installed. If a script cannot be exported, the message names the exact part that is the problem. Short, version-marked sample scripts for both kinds are in `Paracore-Examples/V4_9_Dynamo` — load that folder as the script source, not the repository root. Walk through both in [Export to Dynamo](./tutorials/dynamo-export.md).

### Downloads

Only two downloads changed: the **desktop app**, now 33 MB (previously 45.7 MB), and the **Revit add-in**, which is unchanged. The VS Code extension and Paracore-Gen keep their earlier versions.

Both new installers are on the [v4.9.0 release page](https://github.com/Sey56/Paracore/releases/tag/v4.9.0).

## 4.8.4 — November 2026

**More accurate answers, and a configurator that is easier to use.**

- Asking for one category now returns only that category — no tags, heads, mullions or neighbouring categories mixed into the result.
- If a parameter name belongs to a different category, Paracore now says so instead of quietly giving you `0`.
- Numbers keep their real value unless you ask Paracore to round them.
- The desktop interface now uses bundled fonts and icons instead of web-hosted ones.
- Slider numbers can be selected and replaced in one go, the step arrows are back and snap to the step, preset buttons show their tooltips again, and the presets dropdown uses a normal down-arrow.
- VS Code shows each compile error once instead of twice.
- **Paracore-Gen 2.1.3** is a separate product for the AI assistant / MCP server. It has its own section on the release page, where its dialog, advisory and safety improvements are listed — they are not add-in features.

All four installers are on the [v4.8.4 release page](https://github.com/Sey56/Paracore/releases/tag/v4.8.4).

## 4.8.3 — November 2026

**Revit 2027, and everything in one place.**

- Paracore now works in **Revit 2025, 2026 and 2027**. One add-in installer covers all three — tick the versions you have. There is no separate 2027 download.
- All four downloads are together on one release page: the desktop app, the Revit add-in, the VS Code extension and Paracore-Gen.
- Clearer messages when something goes wrong, and file access kept in one safe place.
- **Paracore-Gen 2.1.2** is updated and included there too.

## 4.8.2 — October 2026

**It tells you instead of guessing.**

- A failed script now undoes everything it changed. Either the whole run happened, or none of it did.
- Operations that could not be carried out now say so, instead of reporting success.
- A runaway script can no longer take Revit down with it.

## 4.8.1 — October 2026

- Code completion inside the REPL editor.
- Checkpoints and batch operations for longer scripts.
- A confirmation step before an AI-assisted run.

## 4.8.0 — October 2026

- One engine behind the REPL, Gallery scripts and AI assistants — the same C# everywhere.
- Background model checks (Sentinels) included in the free platform.

---

Older versions and full technical notes: [github.com/Sey56/Paracore/releases](https://github.com/Sey56/Paracore/releases).
