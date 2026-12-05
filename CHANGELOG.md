# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3] - 2026-12-05

- readme: tested with a BITSI 2018 sound key in the Builder GUI on Debian trixie (the demo hung after the first beep on one of two computers); not confirmed on Windows; PsychoPy Studio only installs plugins from PsychoPy's plugin index
- demo: diagnostics from Psychtoolbox's status of each beep (ptb_start_delay, latency_from_ptb_start, ptb_predicted_latency, ptb_xruns), and a hamming choice in the info dialog
- fixed: demo: the end screen showed the text "$summary_text" instead of the summary
- changed: demo: audio_latency is measured from the play() call of the beep (was: from the flip, latency_from_flip now), with play_to_flip, ptb_start_after_play and sync; with sync off it was negative
- changed: the error for a COM number of 10 or more on a port of an unknown box, and the warnings when the port settings can't be read (BITSI 2015 and 2018 on Windows: the registry key; BITSI 2015 on Linux: the latency timer), have the same layout as the port settings error: what is wrong or could not be read, the settings it should have, and where to check or set them (on Linux the commands to set the latency timer). Message text only; the same text as opensesame-plugin-radboudbox 7.1.4
- readme: the warnings when the port settings can't be read

## [0.1.2] - 2026-11-23

- fixed: demo: without a device 'soundkey' in Device Manager the demo stopped with an AttributeError; it now says which device to set up
- fixed: Device Manager showed the settings of a Radboud Buttonbox device folded away under "Device" (with a black page); they are now on the device's page, as for PsychoPy's own devices

## [0.1.1] - 2026-11-23

- fixed: the Builder window did not open with the plugin installed (IndexError in psychopy_app's ComponentIcon): the component icons are now in a folder per Builder theme (light, dark, classic), 48 and 96 px, made by `tools/make_icons.py`

## [0.1.0] - 2026-11-22

- first version: device backends for PsychoPy's own Button Box component (buttons A-H are buttons 0-7, press and release) and Sound Sensor component (sound or voice key), and the components Radboud Buttonbox Trigger and Radboud Buttonbox Control, ported from opensesame-plugin-radboudbox 7.0.1 (through RuSocSci)
- hardware classes for Code components and Coder scripts; one reader thread per box timestamps each character when it arrives (the box sends no times, and a component reads only once per frame)
- the port settings checks of the OpenSesame plugin (latency timer, COM port number, FIFO buffers, ModemManager)
- while a box is open, Python's switch interval is 0.5 ms instead of 5 ms (for the whole process; restored when the last box is closed), so the reader thread timestamps within 1 ms also while the frame loop runs Python code
- Radboud Buttonbox Control without a stop time finishes once it has sent its command (its Routine never ended)
- demo experiment `demo/radboudbox_latency_audio_tester.psyexp` (the audio latency tester with the default sampler of the lab-validation-toolbox)
- changelog: links to the versions
- `tools/build_demo.py` builds the demo experiment

[Unreleased]: https://github.com/dev-jam/psychopy-radboudbox/compare/0.1.3...HEAD
[0.1.3]: https://github.com/dev-jam/psychopy-radboudbox/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/dev-jam/psychopy-radboudbox/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/dev-jam/psychopy-radboudbox/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/dev-jam/psychopy-radboudbox/releases/tag/0.1.0
