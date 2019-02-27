# Multi character animation pipeline

This document should be updated when animation format is changed.

Whole animation set of the sequence is put into single .blend file.

All animation names should be named according to the following. The importer script should create
special AnimationStatemachine which can be loaded into per-character state machine.

## Animation names:

Animation name consists of multiple parts, separated by underscore character "_".

### First part: **action name**
Sets name of sequence. If current sequence contains subsequences, their names are separated by "@" character.

### Second part: **seqence part**

Names can be:

**start** - Starting animation - plays when sequence starts. Required.

**end** - Ending animation. Supposed to be played when sequence ends. Should recover character state.

**loop** - If exists, it is main part animation which plays when **start** sequence finishes.

**random** - If exists, this sequence is played randomly *TBD*

**oneshot** - If exists, this sequence is played once then returned to **loop** *TBD*

Other names for second part set "oneshot" sequence which plays once and then returns to **loop**.
