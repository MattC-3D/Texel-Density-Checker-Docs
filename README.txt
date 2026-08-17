========================================================
 TEXEL DENSITY CHECKER
 Documentation
========================================================

Visualise texture resolution across your level. Each material
slot is shown with a colour coded checker matching the resolution
of its base colour texture, so inconsistencies are obvious at a
glance.

This is an editor only plugin. It is excluded from packaged
builds and has no runtime cost.

Supports Unreal Engine 5.6, 5.7 and 5.8. Windows only.


--------------------------------------------------------
 CONTENTS
--------------------------------------------------------

 1. Installation
 2. Quick start
 3. Reading the results
 4. Settings
 5. Customising the config
 6. How detection works
 7. Per material overrides
 8. Non destructive by design
 9. Supported mesh types
10. Troubleshooting
11. Known limitations
12. Support


--------------------------------------------------------
 1. INSTALLATION
--------------------------------------------------------

FROM FAB
  Install through the Epic Games Launcher, then enable the
  plugin under Edit > Plugins > Editor > Texel Density
  Checker. Restart the editor.

MANUAL
  Copy the TexelDensityChecker folder into your project's
  Plugins directory, creating it if it does not exist.
  Restart the editor.


--------------------------------------------------------
 2. QUICK START
--------------------------------------------------------

  1. Select some mesh actors in the viewport.
  2. Click the Texel Density button in the level editor
     toolbar.

Your selection turns into colour coded checkers. Click the
button again to revert, or use the Revert button on the
notification.

IMPORTANT
  The tool applies to your selection by default. If nothing
  is selected, nothing happens and you will see a prompt
  saying so. To scan the whole level instead, untick
  "Selection Only" in Project Settings. See section 4.

The same command is available under Tools > Texel Density,
and can be bound to a keyboard shortcut in Editor
Preferences > Keyboard Shortcuts.


--------------------------------------------------------
 3. READING THE RESULTS
--------------------------------------------------------

Each colour corresponds to a resolution bucket defined in
the config asset. By default these are 512, 1024, 2048,
4096 and 8192.

A detected resolution snaps to the nearest bucket within a
half to double window. Anything outside that range shows
the Unknown material instead of being forced into a bucket
it does not belong to. A 128px texture will not masquerade
as 512.

The Unknown material also appears when no resolution could
be determined at all, for example on an emissive material
with no colour texture.


--------------------------------------------------------
 4. SETTINGS
--------------------------------------------------------

Found under Project Settings > Plugins > Texel Density
Checker.

ACTIVE CONFIG
  The config asset holding buckets, detection rules and
  overrides. Defaults to the one bundled with the plugin.

SELECTION ONLY
  When on (the default), applies to selected actors only.
  When off, scans the entire level.

VERBOSE LOGGING
  Logs the detected resolution and matching rule for every
  material slot. Useful when a result looks wrong.


--------------------------------------------------------
 5. CUSTOMISING THE CONFIG
--------------------------------------------------------

The plugin ships with a default config asset.

Duplicate it into your own content folder before editing,
then point Active Config at your copy. If you edit the
bundled asset directly, a plugin update will overwrite your
changes.

Open the config asset to edit the following.

  BUCKETS
    Resolution values and the checker material shown for
    each.

  UNKNOWN MATERIAL
    Shown when detection fails or the resolution is out of
    range.

  PARAMETER NAME PATTERNS
    Texture parameter names to look for, most specific
    first.

  TEXTURE NAME PATTERNS
    Texture asset name patterns, used when no parameter
    matched.

  FALLBACK TO LARGEST SRGB
    When nothing matches, use the largest sRGB texture
    rather than giving up.

  RESOLUTION SOURCE
    Effective (after the Maximum Texture Size clamp, the
    default) or Imported (the source art size).

  MATERIAL OVERRIDES
    Explicit per material resolutions. See section 7.

Clearing Active Config returns you to the bundled defaults.


--------------------------------------------------------
 6. HOW DETECTION WORKS
--------------------------------------------------------

For each material slot the following rules are tried in
order. The first match wins.

  1. EXPLICIT OVERRIDE
     If the material appears in the overrides map, that
     value is used.

  2. TEXTURE PARAMETER NAME
     Each pattern is matched case insensitively as a
     substring against the material's texture parameter
     names.

  3. TEXTURE ASSET NAME
     The same matching applied to texture asset names.

  4. LARGEST SRGB TEXTURE
     A fallback guess, if enabled.

Pattern order matters. Matching is deliberately loose, so
specific patterns should come before general ones. Put
"_Albedo" before "_C", for example, since "_C" means cavity
at some studios and colour at others. Drag entries in the
array to reorder them.

Turn on Verbose Logging to see which rule fired for each
slot.


--------------------------------------------------------
 7. PER MATERIAL OVERRIDES
--------------------------------------------------------

When detection cannot infer the right answer, add an entry
to Material Overrides in the config asset. Pick the
material, then enter its texture resolution in pixels, for
example 2048.

Overrides are keyed by material, so a single correction
applies everywhere that material is used across your
project.


--------------------------------------------------------
 8. NON DESTRUCTIVE BY DESIGN
--------------------------------------------------------

Materials are swapped on mesh components in memory only.
Your assets and levels are never modified.

The plugin automatically restores original materials
before:

  - Saving, including One File Per Actor and World
    Partition workflows
  - Entering Play In Editor or Simulate
  - Deleting actors
  - Changing level
  - Closing the editor

Material overrides you have set on actors in the level are
preserved exactly, including the distinction between an
inherited material and an explicitly overridden one.


--------------------------------------------------------
 9. SUPPORTED MESH TYPES
--------------------------------------------------------

  - Static meshes
  - Skeletal meshes
  - Instanced static meshes (ISM)
  - Hierarchical instanced static meshes (HISM)
  - Painted foliage
  - Blueprint actors and grouped actors

Landscape components are not currently supported.


--------------------------------------------------------
10. TROUBLESHOOTING
--------------------------------------------------------

CLICKING THE BUTTON DOES NOTHING
  Nothing is selected. Select some mesh actors, or untick
  Selection Only in Project Settings to scan the whole
  level.

MESHES TURN GREY INSTEAD OF SHOWING A CHECKER PATTERN
  If you are using custom checker materials, check their
  Usage flags include "Used with Skeletal Mesh" and "Used
  with Instanced Static Meshes" as appropriate.

A MATERIAL SHOWS THE UNKNOWN COLOUR
  Either no colour texture could be identified, or its
  resolution falls outside your defined buckets. Turn on
  Verbose Logging to see what was detected, then either add
  a matching pattern or set an explicit override.

A RESOLUTION LOOKS WRONG
  Turn on Verbose Logging and check which rule matched. A
  "fallback" result means no pattern matched and the
  largest sRGB texture was used as a guess. Adding an
  appropriate pattern usually fixes it.

ACTORS THAT STREAMED IN ARE NOT AFFECTED
  The tool applies to what is loaded at the time you
  activate it. Toggle it off and on again after streaming
  completes.


--------------------------------------------------------
11. KNOWN LIMITATIONS
--------------------------------------------------------

  - Visualises by texture resolution, not UV based texels
    per unit. Two meshes with the same texture resolution
    can have very different real texel density depending on
    their UV layout and world size.

  - Blueprints whose construction scripts spawn mesh
    components may lose the visualisation if the
    construction script re-runs while the view is active.
    Toggle off and on to restore it.

  - Landscape components are not supported.


--------------------------------------------------------
12. SUPPORT
--------------------------------------------------------

Please get in touch through the support link on the product
page.

========================================================