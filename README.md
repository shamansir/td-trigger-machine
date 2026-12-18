# Contents

* [About](#about)
* [The Spec](#the-spec)
* [The Story](#the-story)
* [Applied](#applied)
* [Screenshots](#screenshots)
* [Videos from TD](#videos-from-td)
* [Features](#features)
* [See Also](#see-also)

# About

*What if a music tracker concept would also be used to compose visuals, but not only music?*

![Tracker in action with everything expanded](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-in-action-everything-expanded.png?raw=true)
![Anchor Editor with anchor selected](https://github.com/shamansir/td-trigger-machine/blob/main/screens/anchor-editor-anchor-selected.png?raw=true)

See more [screenshots](#screenshots) below.

Created with the help of Claude.

# The Spec

* Trigger Machine

    * Inputs
        * Cue Table: Main script (DAT Table) with the sequence of time positions and value paths or event IDs.
        * Event map (optional): A mapping of event IDs to actual paths for values in the project, to make the script look friendlier.
        * Audio or Video File (optional): The audio we are aligning our timings to.
    * Outputs
        * CHOP with the all the possible data about the current event;
        * A DAT table with the list of current events and values with current time and notes if IDs are resolved;
        * A DAT table with all the current values for all the paths referenced in a script / cue table, accompanied by the list of events that change values at this particular path;

* Anchor Editor

    * Inputs
        * Audio or Video File (optional): The audio we are aligning our timings to;
        * Trigger machine (optional): To sync events and timings with; As well as playing controls;
        * Cue table: To sync events and timings with;
    * Outputs
        * Just a visual representation of anchors aligned over the audio spectre;
        * Also can modify cue table indirectly;

Cue Table support special syntax to ease writing the script and to help visually control what's happening, see [Features](#features) section below.

# The Story

I am making live visuals for musicians for a few years now.

This time it wasn't live. Well, as the base I took what *was* performed live with Zeuge at Digital/Analogue festival in Munich, 45-minute set. In September. But then later, Zeuge asked me to create visuals for his new particular track called Archive. And again I faced the problem that struggled me last time being live, as well as several times before.

My usual approach is mixing some of the effects I have already built and collected through time: some are taken from my previous performances and some are made by following the tutorials, some are both. But I don’t use them just as they are: I try to find a new approach for every new visual scene, and I rather use them as primitive blocks and build from there. And yeah, they are reacting to live audio, each in a different way, in the end — isn’t that what TouchDesigner is made for. But, some switches and triggers have to happen on random but in a fitting moment — that things I did by hand and it works good when I can react as fast as a musician playing beside me, and also adds some human touch, I suppose… But reacting quickly is not always the case, especially it can be hard with hard-to-predict music like modular synthesised breakcore I hear happening fresh-composed aside me. Even though in 70-80% of cases I feel it and do it (almost) exactly when needed, I can break something that I forgot to lock in the complex scene.

I want to trigger particular effects in particular moments of the audio, especially when it changes. I have been tired of doing so many things manually and in parallel. Also I still want to leave some very minor controls for live performances, to keep the aforementioned human touch, but it has to be reliable. It is quite easy to bind something to LFO and expect it to match the track tempo or to bind source to MIDI controller and yet again expect to turn that knob in the right time.

I needed more time-bound predictibility without giving away a freedom to add some hand-made random wierdness without breaking something accidentally.

Now I am able to reference specific Composition Modes and Switch layers and not only.

It is pretty possible that I don’t know some huge part about TouchDesigner yet, but I think even in this case, the components I made could be useful for you.

# Applied

[https://youtu.be/yDF6lxGz1jk] . ZEUGE. Archive. 2026

![ZEUGE. Archive. Screen 01](https://github.com/shamansir/td-trigger-machine/blob/main/screens/youtube-zeuge-1.png?raw=true)
![ZEUGE. Archive. Screen 02](https://github.com/shamansir/td-trigger-machine/blob/main/screens/youtube-zeuge-2.png?raw=true)

[https://youtu.be/MEETLw6JwYo] . ZEUGE. Archive. 2026 (High Contast version)

![ZEUGE. Archive. High Contrast. Screen 01](https://github.com/shamansir/td-trigger-machine/blob/main/screens/youtube-zeuge-hc-1.png?raw=true)
![ZEUGE. Archive. High Contrast. Screen 02](https://github.com/shamansir/td-trigger-machine/blob/main/screens/youtube-zeuge-hc-2.png?raw=true)
![ZEUGE. Archive. High Contrast. Screen 03](https://github.com/shamansir/td-trigger-machine/blob/main/screens/youtube-zeuge-hc-3.png?raw=true)

# Screenshots

<!-- (https://github.com/shamansir/td-trigger-machine/blob/main/screens/group-geometry-00.png?raw=true) -->

![Tracker in action with events expanded](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-in-action-4-events-expanded.png?raw=true)

![Altogether when not playing](https://github.com/shamansir/td-trigger-machine/blob/main/screens/trigger-machine-and-anchor-editor-when-not-playing.png?raw=true)

![Anchor Editor with anchor selected](https://github.com/shamansir/td-trigger-machine/blob/main/screens/anchor-editor-anchor-selected.png?raw=true)

![CHOP output overview](https://github.com/shamansir/td-trigger-machine/blob/main/screens/chop-output-overview.png?raw=true)

![Cue table script example](https://github.com/shamansir/td-trigger-machine/blob/main/screens/cue-table-script-example.png?raw=true)

![Event map example](https://github.com/shamansir/td-trigger-machine/blob/main/screens/event-map-example-with-tracker-in-sight.png?raw=true)

![Inputs overview](https://github.com/shamansir/td-trigger-machine/blob/main/screens/inputs-overview.png?raw=true)

![Outputs overview](https://github.com/shamansir/td-trigger-machine/blob/main/screens/outputs-overview-with-tracker-in-sight.png?raw=true)

![Tracker in horizontal mode](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-horizontal-mode.png?raw=true)

![Tracker configuration 1](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-expand-event-ids-configuration.png?raw=true)

![Tracker configuration 2](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-showing-values-configuration.png?raw=true)

![Anchor editor configuration](https://github.com/shamansir/td-trigger-machine/blob/main/screens/anchor-editor-configuration.png?raw=true)

![Tracker in action](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-in-action.png?raw=true)
<!-- ![Tracker in action with everything expanded](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-in-action-everything-expanded.png?raw=true)
![Tracker in action with events IDs](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-in-action-2.png?raw=true) -->
![Tracker in action with events expanded](https://github.com/shamansir/td-trigger-machine/blob/main/screens/tracker-in-action-3-events-expanded.png?raw=true)

More screenshots in [./screens](https://github.com/shamansir/td-trigger-machine/blob/main/screens/) directory.

# Videos from TD

Demonstration videos are in the works and soon to come.

# Features

* Cue Table:
    * Supports putting `+` in the time column to quickly reference the last referenced timing;
    * Supports all kinds of easings;
    * Supports labeling a time position with prefixing label with `_`;
    * Supports comments by prefixing `__`;
* Values paths:
    * Works with named menu values or value lists, like composition modes or layers in Switch components;
* Tracking machine:
    * Highlight event IDs that point to a wrong value path;
    * Switching steps manually;
    * Shows labels for the steps in a nice way;
    * Playing controls;
    * Vertical and horizontal modes;
    * Fixing to a section of the script;
    * Showing current / past / future values at the paths;
    * Expand current / past / future event IDs to paths;
* Anchor editor:
    * Dragging anchors;
    * Putting new anchors at playhead;
    * Modifying anchor positions' in the preferences;

# See Also

Check out my [OJack Hydra set of TD components](https://github.com/shamansir/ojack-hydra-td)

![Hydra Project](https://github.com/shamansir/ojack-hydra-td/blob/main/screens/hydra_project.png?raw=true)

![Python sources](https://github.com/shamansir/touchdesigner/tree/main/assets/scripts/cues) used to generate Tracker Machine and Anchor Editor, written by Claude.