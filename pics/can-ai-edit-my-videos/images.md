# Can AI Edit My Videos? (AI in Practice, Parts 1–3): images

Images for the three-part *AI in Practice* series on automating a video edit with AI. Each image is stored in this folder; the URL is what the articles embed.

## Part 1: The Silences

### `v1-flattened-export-problem.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v1-flattened-export-problem.png

![An editing timeline before and after a flattened export: the original recording with three pauses, rendered into one new video whose cuts are baked in, with the last syllable of a word lost at a seam and no link back to the original](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v1-flattened-export-problem.png)

### `v2-editable-timeline-fcpxml.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v2-editable-timeline-fcpxml.png

![An editable timeline: each kept clip still points to its stretch of the original recording, and dragging a clip's edge brings the trimmed syllable back](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v2-editable-timeline-fcpxml.png)

### `v3-loudness-two-hills-threshold.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v3-loudness-two-hills-threshold.png

![A histogram of how loud each moment of the recording is: a room-hum hill around −60 dB and a voice hill around −30 dB. The default threshold at −28 dB cuts through the voice hill; the chosen threshold at −44 dB sits in the gap](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v3-loudness-two-hills-threshold.png)

### `v4-ten-frame-pause-rule.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v4-ten-frame-pause-rule.png

![A 10-frame pause between two phrases: keep 4 frames after, cut 3, keep 3 frames before, leaving a natural 7-frame breath after the cut](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v4-ten-frame-pause-rule.png)

### `v5-silent-screen-work-blind-spot.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v5-silent-screen-work-blind-spot.png

![A laptop showing a half-typed prompt and an agent working, above the matching stretch of timeline whose audio is flat, so it gets cut](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v5-silent-screen-work-blind-spot.png)

### `fcp-audio-inspector-manual-recipe.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/fcp-audio-inspector-manual-recipe.png

![Final Cut Pro's audio Inspector showing Volume at +6.0 dB, Loudness on at 40% with 3% uniformity, and Noise Removal on at 50%](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/fcp-audio-inspector-manual-recipe.png)

## Part 2: The Sound

### `v8-judge-calibration-dnsmos-nisqa.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v8-judge-calibration-dnsmos-nisqa.png

![Three columns: my ears rank Final Cut first; DNSMOS ranks Final Cut last and is discarded; NISQA ranks Final Cut first and calls my two versions a tie, so it is trusted](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v8-judge-calibration-dnsmos-nisqa.png)

### `v7-musical-noise-gain-smooth.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v7-musical-noise-gain-smooth.png

![Two grids of noise-reduction decisions: on the left, independent decisions leave random coral chirps (musical noise); on the right, decisions blended with neighbours give smooth patches](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v7-musical-noise-gain-smooth.png)

### `spectrogram-fcp-v01-v02-annotated.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/spectrogram-fcp-v01-v02-annotated.png

![A spectrogram of the same four seconds cleaned three ways. Final Cut keeps a faint steady room tone and clean words; version 1 shaves off the crisp top end and pushes pauses to dead silence; version 2 has hiss riding on every word and dead silence between words](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/spectrogram-fcp-v01-v02-annotated.png)

### `v9-nisqa-scores-chart.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v9-nisqa-scores-chart.png

![A grouped bar chart of robot listener scores from 1 to 5 for Final Cut, version 1, version 2 and version 3 across overall, noisiness, tone, discontinuity and loudness. Version 3 nearly matches Final Cut everywhere: overall 2.86 against 2.94](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v9-nisqa-scores-chart.png)

### `fcp-v03-timeline-blips-flagged.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/fcp-v03-timeline-blips-flagged.png

![The start of the timeline in Final Cut Pro, with red arrows on the first and third clips: tiny clips with almost-flat waveforms between real speech clips](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/fcp-v03-timeline-blips-flagged.png)

## Part 3: The Skill

### `fcp-v03-timeline-blips-flagged.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/fcp-v03-timeline-blips-flagged.png

![The start of the version 3 timeline in Final Cut Pro, with red arrows on the first and third clips: tiny clips with almost-flat waveforms between real speech clips](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/fcp-v03-timeline-blips-flagged.png)

### `v10-blip-removal-before-after.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v10-blip-removal-before-after.png

![Before and after timelines: three tiny near-silent clips flagged as breath, click and rustle are dropped by the rule, and the speech clips are untouched](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v10-blip-removal-before-after.png)

### `v11-raw-to-rough-cut-gates.png`

URL: https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v11-raw-to-rough-cut-gates.png

![The raw-to-rough-cut flow: raw recording, agent checks, cleaned audio, my listening gate, pause-cut timeline, my fine-cut gate, handoff to captions and overlays, with four checks run every time](https://raw.githubusercontent.com/AnilDeshpande/codetutor_articles/main/pics/can-ai-edit-my-videos/v11-raw-to-rough-cut-gates.png)
