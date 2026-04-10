# Speaker Diarization for Zoom Recordings

## Overview

The `voicetag diarize` command runs speaker diarization on audio files using
pyannote.audio. It identifies when different speakers start and stop talking,
without requiring speaker enrollment or name matching. This is useful for
Zoom session recordings captured with QuickTime in `.m4a` format.

When paired with the `--vtt` option, it annotates an existing WebVTT transcript
with speaker labels (`SPEAKER_00`, `SPEAKER_01`, etc.) by matching VTT cue
timestamps against diarization segments.

## Prerequisites

Complete these steps before installation.

- ffmpeg installed via Homebrew (`brew install ffmpeg`) for audio decoding
- A HuggingFace account and API token
- Accept the gated model licenses for all three pyannote repositories
  (click "Agree and access repository" on each page while logged in):
  1. https://huggingface.co/pyannote/speaker-diarization-3.1
  2. https://huggingface.co/pyannote/segmentation-3.0
  3. https://huggingface.co/pyannote/speaker-diarization-community-1

This is a one-time setup. The token and license agreements are required
because pyannote distributes their models as gated models on HuggingFace Hub.

Create a token at https://huggingface.co/settings/tokens and set it in
your environment:

```bash
export HF_TOKEN="hf_your_token_here"
```

## Installation

```bash
cd voicetag
uv pip install -e .
uv pip install pyannote.audio
export PATH="${PATH}:.venv/bin/"
```

To make the PATH change permanent, add the export line to your shell profile
(`~/.zshrc` or `~/.bashrc`).

## GPU Acceleration

By default, diarization runs on CPU which is very slow. On Apple Silicon Macs,
use the `--device mps` flag to run on the GPU via Metal Performance Shaders.
On systems with NVIDIA GPUs, use `--device cuda` instead.

## Usage

### Timeline only

```bash
voicetag diarize recording.m4a --device mps
```

Outputs a table showing speaker turns with start, end, and duration times.

### Annotate a VTT transcript with speaker labels

```bash
voicetag diarize recording.m4a --vtt recording.vtt --device mps
```

Writes `recording_diarized.vtt` alongside the original VTT file. Each cue
is prefixed with the speaker label that has the most temporal overlap.

### Save diarization as JSON

```bash
voicetag diarize recording.m4a -o diarization.json --device mps
```

## Workflow with transcript-critic

[transcript-critic](https://github.com/jftuga/transcript-critic) is a Claude
Code skill that transcribes audio via whisper.cpp and generates a structured
critical analysis. It does not perform speaker diarization. The following
workflow combines both tools to produce speaker-attributed analysis.

### Step 1: Transcribe the audio

Use the `/transcribe` skill in Claude Code:

```
/transcribe recording.m4a
```

This produces `recording.vtt` (among other files) via whisper.cpp.

### Step 2: Run speaker diarization and annotate the VTT

```bash
voicetag diarize recording.m4a --vtt recording.vtt --device mps
```

This produces `recording_diarized.vtt` with speaker labels:

```
WEBVTT

00:00:00.000 --> 00:00:05.000
SPEAKER_00: So the main concern with that approach is the latency.

00:00:05.500 --> 00:00:10.000
SPEAKER_01: Right, we saw the same thing in the benchmarks last week.
```

### Step 3: Analyze the annotated transcript

```
/transcribe recording_diarized.vtt
```

The analysis will now attribute statements, arguments, and logical fallacies
to specific speakers (e.g., "SPEAKER_02 commits an appeal to authority at
12:34") rather than treating the transcript as a monologue.
