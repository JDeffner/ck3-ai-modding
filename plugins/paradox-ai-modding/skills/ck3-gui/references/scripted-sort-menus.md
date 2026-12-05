# Script-backed sort menus

Verified in Custom Name Lists on CK3 1.19.0.6, 24 September 2026. Joel confirmed that the final menu highlights on hover, closes on selection, updates the saved label, and reorders houses. This recipe applies to a small, fixed set of choices in an independent scripted window. Keep native controller-backed dropdowns when their existing selection API fits the task.

## Use explicit actions for fixed choices

Use the native dropdown textures on normal buttons. Let a UI variable control whether the option menu is open. Each option passes its own literal flag to the scripted GUI. Read the closed selector's label from the saved sort variable, so the label reports the applied setting.

Execute actions in this order:

1. Apply the selected flag and prepare the data refresh.
2. Refresh the displayed data.
3. Clear the menu-open UI variable.

For example, put these callbacks on the Living Members option, whose text is localized separately:

```pdx
onclick = "[GetScriptedGui( 'mymod_choose_sort' ).Execute( GuiScope.SetRoot( GetPlayer.MakeScope ).AddScope( 'sort', MakeScopeFlag( 'mymod_sort_members' ) ).End )]"
onclick = "[PdxGuiTriggerAllAnimations( 'mymod_collect_items' )]"
onclick = "[GetVariableSystem.Clear( 'mymod_sort_open' )]"
```

The scripted GUI must declare the passed `sort` scope and validate it against the permitted options. The refresh animation here is project-specific, not a built-in sort command. Replace it with the actual refresh path. When using a reusable option type, put the overridable action block before the shared refresh and close callbacks so expansion preserves this order.

## Match the native appearance without disabling input

Read the current definitions in `game/gui/shared/buttons.gui`. In the verified build, both `button_drop` and `button_dropdown` inherit `button_normal` but set `button_trigger = none`. That suits the native `dropDown` controller, which owns selection. Do not inherit that disabled trigger for an independently clickable option.

For an independent selector, start from `button_normal` and copy the visual properties:

| Part | Texture | Frame size | State frames |
|---|---|---|---|
| Closed selector | `gfx/interface/buttons/button_drop_down.dds` | `225 33` | up 1, over 2, down 3, disabled 4 |
| Option | `gfx/interface/buttons/button_interaction_menu.dds` | `317 30` | up 1, over 2, down 3, disabled 1 |

Both use `gfxtype = framedbuttongfx` and `effectname = "NoHighlight"`. The native option uses `shaderfile = "gfx/FX/pdxgui_pushbutton.shader"`. The closed selector uses `spriteType = Corneredtiled` and `spriteborder = { 75 11 }`. Use the native checkbox click sound. Preserve hover and pressed frames instead of substituting a standard list-row skin.

Give the button text a full-size text area. Use `align = left|vcenter|nobaseline` to explicitly centre it vertically. Reserve space for the arrow: the working selector uses a 15px left inset and 25px right inset. Option text uses a 10px left inset.

## Overlay structure and hit testing

Place the option menu after the main content and dismissal button in the owning window. A menu nested inside the earlier selector row rendered behind later house rows in this reproduction. Adding `layer = top` to that nested window did not fix the overlap.

Use a full-size `margin_widget` for an overlay with `Window_Margins`. Do not apply that template to a plain `widget`. CK3 rejected its individual `margin_left`, `margin_right`, `margin_top`, and `margin_bottom` properties and logged an error while setting up the container. The result could still appear on screen while failing to receive hover and clicks. Tiger did not catch this engine error.

The verified owning-window structure is:

```pdx
# Main content, including the selector and scrollbox, comes first.

# Dismiss a menu when clicking elsewhere within this window.
button = {
    size = { 100% 100% }
    visible = "[GetVariableSystem.Exists( 'mymod_sort_open' )]"
    onclick = "[GetVariableSystem.Clear( 'mymod_sort_open' )]"
}

# Last child: draw and hit-test options above content and dismissal button.
margin_widget = {
    size = { 100% 100% }
    using = Window_Margins
    widget = {
        position = { 15 93 }
        size = { 212 128 }
        visible = "[GetVariableSystem.Exists( 'mymod_sort_open' )]"
        using = Background_DropDown
        vbox = {
            # Four normal option buttons, each 212 x 32.
        }
    }
}
```

Derive the position from the actual layout. In this window, x was the 10px selector inset plus the 5px menu inset; y was the 56px native header plus a 5px gap and the 32px selector height. These offsets are relative to `Window_Margins`, not the screen. Recalculate them if the header or controls change. Clear the open variable when hiding the owning window. This dismissal button covers the companion window only, not the whole map.

## Diagnose with engine evidence

Read fresh `gui_warnings.log` and `error.log` after reproducing the failure, before trying another callback variation. In this session:

- `button_trigger = left` and `presstop` were rejected by the engine despite clean Tiger results. Do not infer accepted property values from binary strings or static validation alone.
- `PdxGuiWidget.GetIndexInDataModel` returned `-1` in the custom selection callback, while a separately tested scripted GUI validity check returned true. A native caller using that accessor did not establish the custom callback's context.
- A label bound to the active flag could change without updating the saved sort. A creation callback retained the initial flag and did not rerun on each selection. Animation forwarding and visibility-based callbacks did not resolve this reproduction. Do not treat these observations as universal limits of native dropdowns.
- Explicit option commands and the correctly sized `margin_widget` overlay were confirmed working together. Remove temporary probes before delivery.

Check hover, menu closing, the saved label, and actual list order separately. Use several items with different values. A click sound only proves that some control received input. Static tests and Tiger remain useful, but neither detected the rejected margin properties here.

The `.gui` edits in this debug session reloaded live; closing and reopening the window exposed them without restarting. Confirm reload through a visible change or fresh log entry. Do not extend that observation to scripted GUI, effect, localization, or registration changes without checking their own reload behavior.
