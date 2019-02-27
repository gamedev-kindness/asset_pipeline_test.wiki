# Multi character animation pipeline

This document should be updated when animation format is changed.

Whole animation set of the sequence is put into single .blend file. All animations are exported to .escn files.
Each such file is getting attached importer script, which handles saving animations to files, creating AnimationTree resources and creating .json files to find animations.

All animation names should be named according to the following. The importer script should create
special AnimationStatemachine which can be loaded into per-character state machine.
By **action** I call complex animation sequences involving several animations played at the same time
and concerning multiple entities. Single animations are currently handled in different way.

Each animation as part of action sequence is put into BlendTree with ability to control playback speed of animation.
This entity can be edited after generation for something else to be added.

## Animation names:

Animation name consists of multiple parts, separated by underscore character "_".

### First part: **action name**
Sets name of sequence. If current sequence contains subsequences, their names are separated by "@" character.

### Second part: **seqence part**

Names can be:

**start** - Starting animation - plays when sequence starts. Required.

**end** - Ending animation. Supposed to be played when sequence ends. Should recover character state.

**end-failed** - Ending animation. Supposed to be played when sequence fails to start. Should recover character state.

**loop** - If exists, it is main part animation which plays when **start** sequence finishes.

**walk-front** - If this animation exists, characters can move during this action. TBD.

**walk-back** - If this animation exists, characters can move during this action. Depends on **walk-front**. TBD.

**walk-turn-left** - If this animation exists, characters can move during this action. Depends on **walk-front**. Using animation to turn instead of rotations. TBD.

**walk-turn-right** - If this animation exists, characters can move during this action. Using animation to turn instead of rotations. Depends on **walk-front**. TBD.


**random** - If exists, this sequence is played randomly *TBD*

**oneshot** - If exists, this sequence is played once then returned to **loop** *TBD*

**struggle** - If exists, it is used when character is not obvously able to pass check to have immediate success or failure starting the sequence

Other names for second part set "oneshot" sequence which plays once and then returns to **loop**.

### Third part: **parameter part**
This part can be anything for all animations except ones which have **second** part as:

**random** Sets probability for animation to be played as oneshot

### Action playback

All actions can be played by player using GUI or by AI. As requirements are different for each case, different mechanisms are used to handle these actions.

* All action names are put into json-format file in hierarchical manner, allowing UI to select actions depending on current action. This json file also contains manually-created states, like Navigate, Stand, etc. and not only multi-character actions. The selected entity sets what is to be done, i.e. play SM states, but can also have other things like methods to execute. This file also configures checks needed to consider this action to be executed.
This file is to be edited using GraphNode based editor to have it easier to do in single place. This editor also edits conditions to allow states to be executed. TBD.

* AI does have interface to action configuration file to be able to play the action, handling all the conditions necessary using behavior tree. Special BT nodes to check conditions and play actions are to be implemented. GraphNode BT editor should be implemented. TBD.

# TBD:
* Best way to mix-in randomization and breathing into actions? Special symbol?
