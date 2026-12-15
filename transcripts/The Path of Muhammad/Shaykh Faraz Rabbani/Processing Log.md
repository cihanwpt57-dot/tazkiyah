# Processing Log: The Path of Muhammad: Birgivi's Manual of Taqwa Explained (at-Tariqa al-Muhammadiyya)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: YouTube playlist (SeekersGuidance), mp3 via yt-dlp. The playlist lists the videos newest first; downloaded with `--playlist-reverse`, so no. 1 is the teacher's lesson 01; nos. 209-220 were added to the playlist later.
- Whisper large-v3 (faster-whisper 1.2.1), beam 5, word timestamps, `condition_on_previous_text` off, no VAD, no hotwords, language `auto` (English teaching with Arabic text read aloud).
- Machines: local GTX 1070 Ti (`int8_float32`, 35 lessons, among them lessons that local and Runpod both started) and Runpod community cloud (RTX 4090 and 3090, `float16`, two Whisper processes per GPU; about 1.5 USD for 224 h of audio). Results of all machines land in `Whisper`; `runs.jsonl` records machine and compute type.
- Language repair: with `auto`, Whisper sometimes writes English speech as Arabic. `repair_language.py` (language detected again per 10-s piece, English pieces transcribed again as English, on the local GPU), then `review_language.py --apply` (puts back passages where the teacher really read Arabic), then `consolidate_whisper.py`.
- Second runs for lessons with in-line loops: Kaggle T4, `int8_float16` (the first runs were float16), merged word by word with `merge_whisper.py`, then the language repair again on the merged text.

## Timeline
- 2026-12-13 18:09 (local): Whisper locally (GTX 1070 Ti, int8_float32, large-v3, no VAD), lessons 1-3; then Runpod (community cloud, float16, two processes on one GPU), lessons 4-74: all imported.
- 2026-12-13 20:32 (local): Lessons 148-220 on a Runpod RTX 4090 (community, 80.6 min, about 0.46 USD). Lessons 1-74: language repair (repair_language, review_language --apply: 39 passages reverted; 16 lessons consolidated). Flagged after validation: 56, 135, 213, 215 (in-line word loops); second runs on Kaggle (int8_float16).
- 2026-12-13 20:41 (local): Lessons 75-147 on a Runpod RTX 3090 (community, 167 min, about 0.61 USD). All 220 lessons transcribed; 4 flagged (56, 135, 213, 215).
- 2026-12-13 23:35 (local): Language repair for 75-220 (review_language --apply) consolidated. Second runs merged for 56, 135, 213, 215; only 213 stays flagged (a 6x 'He said, no.' inside a hadith narration, probably real repetition). Their language repair is run again afterwards.
- 2026-12-14 00:32 (local): Language repair for the merged 56, 135, 213, 215 consolidated. Only 213 flagged (see Problems).

## Problems and Findings

- Validation flagged 4 lessons (56, 135, 213, 215) with in-line word loops; after merging with a second run only 213 stays flagged: a 6x 'He said, no.' at 4.2 min inside a hadith narration in which the man answers 'no' several times, probably real repetition, partly a loop.
- Rough content check (2026-12-13): sampled passages of lessons 10, 100, 160, 190 match their titles; Arabic quotations of the text are in Arabic script, the explanation in English.
- Where the teacher reads the Arabic text, Whisper's Arabic is often fully vowelled and not always correct. Not checked by a person.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (int8_float16): 4 lessons, 2026-12-13 to 2026-12-13, mean runtime 3.6 min
- Whisper on **local** (int8_float32): 35 lessons, 2026-12-13 to 2026-12-13, mean runtime 2.4 min
- Whisper on **runpod-3090** (float16): 62 lessons, 2026-12-13 to 2026-12-13, mean runtime 4.1 min
- Whisper on **runpod-4090** (float16): 119 lessons, 2026-12-13 to 2026-12-13, mean runtime 2.6 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 220 transcripts in the text folder, 256 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 36 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 4 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 62 min |  | 2026-12-13 14:59, without VAD | 17.8 min | 6425 | 103 | 0.94 | OK |  |  |
| 2 | 69 min |  | 2026-12-13 15:27, without VAD | 28.1 min | 6746 | 97 | 0.94 | OK |  |  |
| 3 | 82 min |  | 2026-12-13 15:46, without VAD | 17.9 min | 8678 | 105 | 0.93 | OK |  |  |
| 4 | 70 min |  | 2026-12-13 15:16, without VAD, runpod-4090 | 3.1 min | 6916 | 99 | 0.94 | OK |  |  |
| 5 | 56 min |  | 2026-12-13 15:15, without VAD, runpod-4090 | 2.7 min | 6022 | 107 | 0.94 | OK |  |  |
| 6 | 60 min |  | 2026-12-13 18:13, without VAD | 0.7 min | 6220 | 103 | 0.93 | OK |  |  |
| 7 | 39 min |  | 2026-12-13 15:17, without VAD, runpod-4090 | 1.7 min | 4298 | 111 | 0.93 | OK |  |  |
| 8 | 47 min |  | 2026-12-13 15:21, without VAD, runpod-4090 | 2.2 min | 5096 | 109 | 0.94 | OK |  |  |
| 9 | 59 min |  | 2026-12-13 15:20, without VAD, runpod-4090 | 2.6 min | 5495 | 93 | 0.94 | OK |  |  |
| 10 | 51 min |  | 2026-12-13 15:23, without VAD, runpod-4090 | 2.4 min | 5719 | 112 | 0.93 | OK |  |  |
| 11 | 64 min |  | 2026-12-13 15:23, without VAD, runpod-4090 | 3.2 min | 7112 | 111 | 0.94 | OK |  |  |
| 12 | 38 min |  | 2026-12-13 18:14, without VAD | 0.2 min | 4177 | 110 | 0.93 | OK |  |  |
| 13 | 49 min |  | 2026-12-13 15:25, without VAD, runpod-4090 | 2.5 min | 5435 | 111 | 0.93 | OK |  |  |
| 14 | 39 min |  | 2026-12-13 15:27, without VAD, runpod-4090 | 1.7 min | 4179 | 107 | 0.95 | OK |  |  |
| 15 | 69 min |  | 2026-12-13 15:29, without VAD, runpod-4090 | 3.1 min | 6522 | 95 | 0.93 | OK |  |  |
| 16 | 19 min |  | 2026-12-13 15:28, without VAD, runpod-4090 | 1.0 min | 2421 | 128 | 0.94 | OK |  |  |
| 17 | 74 min |  | 2026-12-13 15:32, without VAD, runpod-4090 | 3.4 min | 7198 | 97 | 0.93 | OK |  |  |
| 18 | 51 min |  | 2026-12-13 15:30, without VAD, runpod-4090 | 2.2 min | 5623 | 110 | 0.93 | OK |  |  |
| 19 | 45 min |  | 2026-12-13 15:34, without VAD, runpod-4090 | 2.1 min | 4628 | 103 | 0.95 | OK |  |  |
| 20 | 77 min |  | 2026-12-13 15:34, without VAD, runpod-4090 | 3.7 min | 8661 | 112 | 0.94 | OK |  |  |
| 21 | 64 min |  | 2026-12-13 15:37, without VAD, runpod-4090 | 3.4 min | 7770 | 121 | 0.92 | OK |  |  |
| 22 | 45 min |  | 2026-12-13 15:36, without VAD, runpod-4090 | 2.0 min | 4914 | 110 | 0.93 | OK |  |  |
| 23 | 49 min |  | 2026-12-13 15:40, without VAD, runpod-4090 | 2.4 min | 5381 | 110 | 0.93 | OK |  |  |
| 24 | 61 min |  | 2026-12-13 18:17, without VAD | 0.4 min | 6582 | 108 | 0.94 | OK |  |  |
| 25 | 108 min |  | 2026-12-13 15:45, without VAD, runpod-4090 | 5.7 min | 11924 | 111 | 0.93 | OK |  |  |
| 26 | 113 min |  | 2026-12-13 15:44, without VAD, runpod-4090 | 5.1 min | 11645 | 103 | 0.93 | OK |  |  |
| 27 | 90 min |  | 2026-12-13 15:50, without VAD, runpod-4090 | 4.3 min | 9258 | 103 | 0.94 | OK |  |  |
| 28 | 88 min |  | 2026-12-13 15:48, without VAD, runpod-4090 | 3.9 min | 8388 | 96 | 0.94 | OK |  |  |
| 29 | 79 min |  | 2026-12-13 15:54, without VAD, runpod-4090 | 4.0 min | 7334 | 93 | 0.92 | OK |  |  |
| 30 | 100 min |  | 2026-12-13 15:53, without VAD, runpod-4090 | 4.7 min | 9532 | 95 | 0.94 | OK |  |  |
| 31 | 60 min |  | 2026-12-13 15:57, without VAD, runpod-4090 | 3.0 min | 5372 | 90 | 0.94 | OK |  |  |
| 32 | 74 min |  | 2026-12-13 15:57, without VAD, runpod-4090 | 3.6 min | 8466 | 114 | 0.93 | OK |  |  |
| 33 | 52 min |  | 2026-12-13 15:59, without VAD, runpod-4090 | 2.7 min | 5369 | 103 | 0.94 | OK |  |  |
| 34 | 39 min |  | 2026-12-13 15:58, without VAD, runpod-4090 | 1.8 min | 4468 | 116 | 0.92 | OK |  |  |
| 35 | 56 min |  | 2026-12-13 16:02, without VAD, runpod-4090 | 2.8 min | 5857 | 104 | 0.94 | OK |  |  |
| 36 | 78 min |  | not recorded | not recorded | 8588 | 110 | 0.94 | OK |  |  |
| 37 | 68 min |  | 2026-12-13 16:05, without VAD, runpod-4090 | 3.3 min | 6956 | 103 | 0.93 | OK |  |  |
| 38 | 98 min |  | 2026-12-13 16:07, without VAD, runpod-4090 | 5.0 min | 11989 | 123 | 0.93 | OK |  |  |
| 39 | 59 min |  | 2026-12-13 18:22, without VAD | 0.4 min | 6375 | 109 | 0.94 | OK |  |  |
| 40 | 84 min |  | 2026-12-13 16:11, without VAD, runpod-4090 | 4.0 min | 8908 | 106 | 0.93 | OK |  |  |
| 41 | 97 min |  | 2026-12-13 16:13, without VAD, runpod-4090 | 5.0 min | 11058 | 114 | 0.93 | OK |  |  |
| 42 | 61 min |  | 2026-12-13 16:14, without VAD, runpod-4090 | 3.1 min | 6183 | 102 | 0.92 | OK |  |  |
| 43 | 67 min |  | 2026-12-13 16:17, without VAD, runpod-4090 | 3.3 min | 7030 | 106 | 0.93 | OK |  |  |
| 44 | 102 min |  | not recorded | not recorded | 10941 | 107 | 0.94 | OK |  |  |
| 45 | 84 min |  | 2026-12-13 16:21, without VAD, runpod-4090 | 4.5 min | 8388 | 100 | 0.93 | OK |  |  |
| 46 | 84 min |  | 2026-12-13 16:23, without VAD, runpod-4090 | 4.4 min | 7502 | 89 | 0.93 | OK |  |  |
| 47 | 55 min |  | 2026-12-13 18:27, without VAD | 0.7 min | 5948 | 107 | 0.93 | OK |  |  |
| 48 | 83 min |  | not recorded | not recorded | 7420 | 90 | 0.92 | OK |  |  |
| 49 | 67 min |  | 2026-12-13 16:27, without VAD, runpod-4090 | 3.1 min | 6079 | 90 | 0.93 | OK |  |  |
| 50 | 88 min |  | 2026-12-13 16:31, without VAD, runpod-4090 | 4.1 min | 8679 | 99 | 0.93 | OK |  |  |
| 51 | 70 min |  | 2026-12-13 16:31, without VAD, runpod-4090 | 3.4 min | 6590 | 94 | 0.93 | OK |  |  |
| 52 | 72 min |  | 2026-12-13 16:34, without VAD, runpod-4090 | 3.2 min | 7770 | 108 | 0.91 | OK |  |  |
| 53 | 86 min |  | 2026-12-13 16:34, without VAD, runpod-4090 | 3.5 min | 8217 | 96 | 0.91 | OK |  |  |
| 54 | 86 min |  | 2026-12-13 16:38, without VAD, runpod-4090 | 3.4 min | 8272 | 96 | 0.91 | OK |  |  |
| 55 | 40 min |  | 2026-12-13 16:36, without VAD, runpod-4090 | 1.6 min | 3990 | 99 | 0.90 | OK |  |  |
| 56 | 68 min |  | not recorded | not recorded | 8138 | 119 | 0.93 | OK |  |  |
| 57 | 56 min |  | 2026-12-13 16:38, without VAD, runpod-4090 | 2.4 min | 6291 | 111 | 0.92 | OK |  |  |
| 58 | 80 min |  | 2026-12-13 16:44, without VAD, runpod-4090 | 3.5 min | 8627 | 108 | 0.91 | OK |  |  |
| 59 | 102 min |  | 2026-12-13 16:43, without VAD, runpod-4090 | 4.7 min | 10649 | 104 | 0.90 | OK |  |  |
| 60 | 66 min |  | 2026-12-13 18:32, without VAD | 0.3 min | 6644 | 100 | 0.91 | OK |  |  |
| 61 | 57 min |  | 2026-12-13 16:46, without VAD, runpod-4090 | 3.0 min | 6020 | 106 | 0.93 | OK |  |  |
| 62 | 35 min |  | 2026-12-13 16:49, without VAD, runpod-4090 | 1.7 min | 3838 | 109 | 0.95 | OK |  |  |
| 63 | 74 min |  | 2026-12-13 16:50, without VAD, runpod-4090 | 3.5 min | 7864 | 107 | 0.94 | OK |  |  |
| 64 | 44 min |  | 2026-12-13 18:34, without VAD | 0.3 min | 4737 | 107 | 0.93 | OK |  |  |
| 65 | 61 min |  | 2026-12-13 16:52, without VAD, runpod-4090 | 2.9 min | 5791 | 95 | 0.92 | OK |  |  |
| 66 | 67 min |  | 2026-12-13 18:35, without VAD | 0.8 min | 5956 | 88 | 0.93 | OK |  |  |
| 67 | 83 min |  | 2026-12-13 18:35, without VAD | 0.7 min | 7807 | 94 | 0.93 | OK |  |  |
| 68 | 42 min |  | 2026-12-13 16:56, without VAD, runpod-4090 | 1.9 min | 3752 | 88 | 0.93 | OK |  |  |
| 69 | 84 min |  | 2026-12-13 18:36, without VAD | 0.2 min | 9124 | 108 | 0.94 | OK |  |  |
| 70 | 91 min |  | 2026-12-13 17:01, without VAD, runpod-4090 | 4.5 min | 10116 | 111 | 0.94 | OK |  |  |
| 71 | 54 min |  | 2026-12-13 17:03, without VAD, runpod-4090 | 2.9 min | 6264 | 116 | 0.95 | OK |  |  |
| 72 | 86 min |  | not recorded | not recorded | 9906 | 116 | 0.94 | OK |  |  |
| 73 | 114 min |  | 2026-12-13 17:09, without VAD, runpod-4090 | 5.6 min | 13553 | 119 | 0.94 | OK |  |  |
| 74 | 80 min |  | 2026-12-13 17:09, without VAD, runpod-4090 | 4.1 min | 8725 | 109 | 0.94 | OK |  |  |
| 75 | 80 min |  | 2026-12-13 16:26, without VAD, runpod-3090 | 4.2 min | 8457 | 105 | 0.94 | OK |  |  |
| 76 | 63 min |  | not recorded | not recorded | 6468 | 103 | 0.95 | OK |  |  |
| 77 | 77 min |  | 2026-12-13 16:31, without VAD, runpod-3090 | 4.7 min | 8418 | 109 | 0.94 | OK |  |  |
| 78 | 92 min |  | 2026-12-13 23:18, without VAD | 1.4 min | 10057 | 109 | 0.94 | OK |  |  |
| 79 | 78 min |  | 2026-12-13 16:35, without VAD, runpod-3090 | 4.5 min | 7974 | 102 | 0.93 | OK |  |  |
| 80 | 79 min |  | 2026-12-13 16:35, without VAD, runpod-3090 | 4.5 min | 8399 | 107 | 0.94 | OK |  |  |
| 81 | 57 min |  | not recorded | not recorded | 5219 | 92 | 0.94 | OK |  |  |
| 82 | 57 min |  | 2026-12-13 16:38, without VAD, runpod-3090 | 3.0 min | 4407 | 78 | 0.93 | OK |  |  |
| 83 | 52 min |  | 2026-12-13 16:41, without VAD, runpod-3090 | 2.8 min | 5271 | 102 | 0.92 | OK |  |  |
| 84 | 109 min |  | 2026-12-13 16:44, without VAD, runpod-3090 | 6.2 min | 10905 | 100 | 0.94 | OK |  |  |
| 85 | 87 min |  | 2026-12-13 16:46, without VAD, runpod-3090 | 5.2 min | 8961 | 103 | 0.94 | OK |  |  |
| 86 | 81 min |  | 2026-12-13 16:48, without VAD, runpod-3090 | 3.9 min | 6869 | 85 | 0.93 | OK |  |  |
| 87 | 94 min |  | 2026-12-13 16:52, without VAD, runpod-3090 | 5.4 min | 10090 | 108 | 0.94 | OK |  |  |
| 88 | 111 min |  | 2026-12-13 16:55, without VAD, runpod-3090 | 6.7 min | 12626 | 114 | 0.94 | OK |  |  |
| 89 | 93 min |  | 2026-12-13 16:57, without VAD, runpod-3090 | 5.5 min | 11294 | 121 | 0.95 | OK |  |  |
| 90 | 87 min |  | 2026-12-13 23:21, without VAD | 0.2 min | 11594 | 133 | 0.95 | OK |  |  |
| 91 | 78 min |  | 2026-12-13 17:02, without VAD, runpod-3090 | 4.7 min | 9070 | 116 | 0.94 | OK |  |  |
| 92 | 65 min |  | 2026-12-13 17:04, without VAD, runpod-3090 | 3.9 min | 7873 | 121 | 0.94 | OK |  |  |
| 93 | 90 min |  | 2026-12-13 17:07, without VAD, runpod-3090 | 5.1 min | 8981 | 100 | 0.94 | OK |  |  |
| 94 | 57 min |  | 2026-12-13 17:08, without VAD, runpod-3090 | 3.3 min | 5781 | 102 | 0.95 | OK |  |  |
| 95 | 73 min |  | 2026-12-13 17:11, without VAD, runpod-3090 | 4.2 min | 8080 | 111 | 0.95 | OK |  |  |
| 96 | 73 min |  | 2026-12-13 17:12, without VAD, runpod-3090 | 4.4 min | 8143 | 111 | 0.93 | OK |  |  |
| 97 | 72 min |  | 2026-12-13 17:15, without VAD, runpod-3090 | 4.3 min | 9018 | 126 | 0.95 | OK |  |  |
| 98 | 71 min |  | 2026-12-13 17:16, without VAD, runpod-3090 | 4.5 min | 8958 | 127 | 0.95 | OK |  |  |
| 99 | 62 min |  | 2026-12-13 23:22, without VAD | 0.5 min | 7485 | 121 | 0.94 | OK |  |  |
| 100 | 79 min |  | 2026-12-13 17:21, without VAD, runpod-3090 | 4.4 min | 8827 | 112 | 0.94 | OK |  |  |
| 101 | 71 min |  | 2026-12-13 17:22, without VAD, runpod-3090 | 3.6 min | 7074 | 99 | 0.94 | OK |  |  |
| 102 | 82 min |  | 2026-12-13 17:26, without VAD, runpod-3090 | 4.7 min | 9628 | 117 | 0.94 | OK |  |  |
| 103 | 63 min |  | not recorded | not recorded | 7051 | 111 | 0.94 | OK |  |  |
| 104 | 75 min |  | 2026-12-13 17:30, without VAD, runpod-3090 | 4.4 min | 9057 | 120 | 0.94 | OK |  |  |
| 105 | 66 min |  | 2026-12-13 17:30, without VAD, runpod-3090 | 4.0 min | 7681 | 117 | 0.94 | OK |  |  |
| 106 | 55 min |  | 2026-12-13 17:33, without VAD, runpod-3090 | 3.1 min | 6294 | 115 | 0.94 | OK |  |  |
| 107 | 70 min |  | 2026-12-13 17:34, without VAD, runpod-3090 | 4.1 min | 7979 | 113 | 0.94 | OK |  |  |
| 108 | 59 min |  | 2026-12-13 17:36, without VAD, runpod-3090 | 3.3 min | 6580 | 112 | 0.94 | OK |  |  |
| 109 | 21 min |  | 2026-12-13 23:24, without VAD | 0.2 min | 2510 | 118 | 0.94 | OK |  |  |
| 110 | 36 min |  | 2026-12-13 17:38, without VAD, runpod-3090 | 2.0 min | 3969 | 109 | 0.94 | OK |  |  |
| 111 | 53 min |  | 2026-12-13 17:38, without VAD, runpod-3090 | 3.1 min | 6206 | 117 | 0.94 | OK |  |  |
| 112 | 53 min |  | 2026-12-13 17:42, without VAD, runpod-3090 | 3.1 min | 6161 | 116 | 0.94 | OK |  |  |
| 113 | 67 min |  | 2026-12-13 17:42, without VAD, runpod-3090 | 3.8 min | 7796 | 116 | 0.94 | OK |  |  |
| 114 | 51 min |  | 2026-12-13 17:44, without VAD, runpod-3090 | 2.9 min | 6131 | 119 | 0.94 | OK |  |  |
| 115 | 71 min |  | 2026-12-13 17:46, without VAD, runpod-3090 | 4.0 min | 7413 | 105 | 0.93 | OK |  |  |
| 116 | 71 min |  | 2026-12-13 17:49, without VAD, runpod-3090 | 4.2 min | 7627 | 107 | 0.93 | OK |  |  |
| 117 | 78 min |  | 2026-12-13 17:51, without VAD, runpod-3090 | 4.4 min | 9079 | 117 | 0.94 | OK |  |  |
| 118 | 80 min |  | 2026-12-13 17:53, without VAD, runpod-3090 | 4.5 min | 8382 | 104 | 0.94 | OK |  |  |
| 119 | 82 min |  | 2026-12-13 17:55, without VAD, runpod-3090 | 4.6 min | 9900 | 121 | 0.94 | OK |  |  |
| 120 | 68 min |  | 2026-12-13 17:57, without VAD, runpod-3090 | 3.9 min | 8698 | 128 | 0.96 | OK |  |  |
| 121 | 92 min |  | 2026-12-13 18:00, without VAD, runpod-3090 | 5.2 min | 10502 | 114 | 0.94 | OK |  |  |
| 122 | 88 min |  | 2026-12-13 18:02, without VAD, runpod-3090 | 5.0 min | 9832 | 112 | 0.94 | OK |  |  |
| 123 | 85 min |  | 2026-12-13 18:05, without VAD, runpod-3090 | 4.6 min | 9667 | 114 | 0.94 | OK |  |  |
| 124 | 85 min |  | 2026-12-13 18:07, without VAD, runpod-3090 | 4.6 min | 9714 | 115 | 0.94 | OK |  |  |
| 125 | 83 min |  | 2026-12-13 18:10, without VAD, runpod-3090 | 4.8 min | 9361 | 112 | 0.94 | OK |  |  |
| 126 | 79 min |  | 2026-12-13 18:11, without VAD, runpod-3090 | 4.4 min | 8688 | 111 | 0.94 | OK |  |  |
| 127 | 40 min |  | 2026-12-13 18:12, without VAD, runpod-3090 | 2.4 min | 4374 | 108 | 0.93 | OK |  |  |
| 128 | 67 min |  | 2026-12-13 18:15, without VAD, runpod-3090 | 4.3 min | 8313 | 124 | 0.94 | OK |  |  |
| 129 | 67 min |  | 2026-12-13 18:17, without VAD, runpod-3090 | 4.4 min | 8302 | 124 | 0.94 | OK |  |  |
| 130 | 74 min |  | 2026-12-13 18:20, without VAD, runpod-3090 | 4.4 min | 8092 | 110 | 0.94 | OK |  |  |
| 131 | 66 min |  | 2026-12-13 18:20, without VAD, runpod-3090 | 3.9 min | 7384 | 111 | 0.93 | OK |  |  |
| 132 | 89 min |  | 2026-12-13 18:25, without VAD, runpod-3090 | 5.0 min | 10349 | 116 | 0.94 | OK |  |  |
| 133 | 76 min |  | 2026-12-13 18:25, without VAD, runpod-3090 | 4.6 min | 8880 | 117 | 0.93 | OK |  |  |
| 134 | 55 min |  | 2026-12-13 18:28, without VAD, runpod-3090 | 3.3 min | 6437 | 117 | 0.94 | OK |  |  |
| 135 | 47 min |  | not recorded | not recorded | 5867 | 126 | 0.95 | OK |  |  |
| 136 | 60 min |  | 2026-12-13 18:32, without VAD, runpod-3090 | 3.4 min | 6806 | 113 | 0.94 | OK |  |  |
| 137 | 53 min |  | not recorded | not recorded | 6396 | 120 | 0.94 | OK |  |  |
| 138 | 53 min |  | 2026-12-13 23:32, without VAD | 0.6 min | 6390 | 120 | 0.94 | OK |  |  |
| 139 | 85 min |  | 2026-12-13 18:36, without VAD, runpod-3090 | 5.2 min | 10580 | 125 | 0.94 | OK |  |  |
| 140 | 70 min |  | 2026-12-13 18:39, without VAD, runpod-3090 | 3.9 min | 7953 | 113 | 0.93 | OK |  |  |
| 141 | 11 min |  | 2026-12-13 18:37, without VAD, runpod-3090 | 0.7 min | 1261 | 115 | 0.94 | OK |  |  |
| 142 | 81 min |  | 2026-12-13 18:44, without VAD, runpod-3090 | 4.8 min | 9370 | 115 | 0.93 | OK |  |  |
| 143 | 73 min |  | 2026-12-13 18:41, without VAD, runpod-3090 | 4.4 min | 9005 | 123 | 0.93 | OK |  |  |
| 144 | 73 min |  | 2026-12-13 18:48, without VAD, runpod-3090 | 4.3 min | 8977 | 123 | 0.93 | OK |  |  |
| 145 | 63 min |  | 2026-12-13 18:45, without VAD, runpod-3090 | 3.8 min | 8076 | 129 | 0.93 | OK |  |  |
| 146 | 62 min |  | 2026-12-13 18:50, without VAD, runpod-3090 | 2.6 min | 7929 | 128 | 0.94 | OK |  |  |
| 147 | 65 min |  | 2026-12-13 23:35, without VAD | 0.6 min | 7300 | 112 | 0.93 | OK |  |  |
| 148 | 60 min |  | 2026-12-13 16:52, without VAD, runpod-4090 | 3.2 min | 6680 | 111 | 0.93 | OK |  |  |
| 149 | 57 min |  | 2026-12-13 16:51, without VAD, runpod-4090 | 2.3 min | 5897 | 103 | 0.94 | OK |  |  |
| 150 | 57 min |  | 2026-12-13 16:54, without VAD, runpod-4090 | 2.3 min | 5833 | 102 | 0.95 | OK |  |  |
| 151 | 81 min |  | 2026-12-13 16:55, without VAD, runpod-4090 | 3.6 min | 9491 | 117 | 0.94 | OK |  |  |
| 152 | 83 min |  | 2026-12-13 16:58, without VAD, runpod-4090 | 3.7 min | 9663 | 117 | 0.94 | OK |  |  |
| 153 | 45 min |  | 2026-12-13 16:57, without VAD, runpod-4090 | 2.2 min | 5030 | 112 | 0.93 | OK |  |  |
| 154 | 45 min |  | 2026-12-13 17:00, without VAD, runpod-4090 | 2.1 min | 4982 | 111 | 0.93 | OK |  |  |
| 155 | 37 min |  | 2026-12-13 16:59, without VAD, runpod-4090 | 1.8 min | 4263 | 116 | 0.94 | OK |  |  |
| 156 | 6 min |  | 2026-12-13 17:00, without VAD, runpod-4090 | 0.3 min | 602 | 104 | 0.94 | OK |  |  |
| 157 | 42 min |  | 2026-12-13 17:00, without VAD, runpod-4090 | 2.0 min | 4840 | 115 | 0.94 | OK |  |  |
| 158 | 66 min |  | 2026-12-13 17:03, without VAD, runpod-4090 | 3.1 min | 7828 | 119 | 0.92 | OK |  |  |
| 159 | 3 min |  | 2026-12-13 17:01, without VAD, runpod-4090 | 0.2 min | 407 | 125 | 0.94 | OK |  |  |
| 160 | 66 min |  | 2026-12-13 17:06, without VAD, runpod-4090 | 3.3 min | 7727 | 118 | 0.92 | OK |  |  |
| 161 | 48 min |  | 2026-12-13 17:03, without VAD, runpod-4090 | 2.1 min | 5530 | 116 | 0.94 | OK |  |  |
| 162 | 32 min |  | 2026-12-13 17:08, without VAD, runpod-4090 | 1.4 min | 3414 | 107 | 0.94 | OK |  |  |
| 163 | 80 min |  | 2026-12-13 17:06, without VAD, runpod-4090 | 3.4 min | 8954 | 113 | 0.94 | OK |  |  |
| 164 | 80 min |  | 2026-12-13 17:11, without VAD, runpod-4090 | 3.6 min | 8736 | 109 | 0.93 | OK |  |  |
| 165 | 7 min |  | 2026-12-13 20:35, without VAD | 0.1 min | 808 | 119 | 0.97 | OK |  |  |
| 166 | 90 min |  | not recorded | not recorded | 9972 | 111 | 0.94 | OK |  |  |
| 167 | 38 min |  | 2026-12-13 17:08, without VAD, runpod-4090 | 1.5 min | 3973 | 103 | 0.93 | OK |  |  |
| 168 | 47 min |  | 2026-12-13 17:17, without VAD, runpod-4090 | 1.9 min | 4600 | 97 | 0.94 | OK |  |  |
| 169 | 70 min |  | 2026-12-13 20:38, without VAD | 0.8 min | 8075 | 115 | 0.94 | OK |  |  |
| 170 | 67 min |  | 2026-12-13 17:20, without VAD, runpod-4090 | 2.8 min | 6838 | 103 | 0.93 | OK |  |  |
| 171 | 65 min |  | 2026-12-13 17:14, without VAD, runpod-4090 | 2.9 min | 6856 | 105 | 0.94 | OK |  |  |
| 172 | 65 min |  | 2026-12-13 17:23, without VAD, runpod-4090 | 2.6 min | 6707 | 104 | 0.95 | OK |  |  |
| 173 | 83 min |  | 2026-12-13 17:18, without VAD, runpod-4090 | 3.5 min | 8885 | 108 | 0.95 | OK |  |  |
| 174 | 63 min |  | 2026-12-13 17:26, without VAD, runpod-4090 | 2.7 min | 7115 | 113 | 0.94 | OK |  |  |
| 175 | 64 min |  | 2026-12-13 17:21, without VAD, runpod-4090 | 2.8 min | 7087 | 111 | 0.95 | OK |  |  |
| 176 | 68 min |  | 2026-12-13 17:28, without VAD, runpod-4090 | 2.6 min | 6776 | 100 | 0.94 | OK |  |  |
| 177 | 62 min |  | 2026-12-13 17:23, without VAD, runpod-4090 | 2.6 min | 6751 | 108 | 0.94 | OK |  |  |
| 178 | 8 min |  | 2026-12-13 17:29, without VAD, runpod-4090 | 0.4 min | 991 | 122 | 0.96 | OK |  |  |
| 179 | 51 min |  | 2026-12-13 17:26, without VAD, runpod-4090 | 2.4 min | 6124 | 120 | 0.95 | OK |  |  |
| 180 | 54 min |  | 2026-12-13 17:31, without VAD, runpod-4090 | 2.3 min | 6320 | 118 | 0.95 | OK |  |  |
| 181 | 14 min |  | 2026-12-13 17:26, without VAD, runpod-4090 | 0.5 min | 1442 | 103 | 0.96 | OK |  |  |
| 182 | 39 min |  | 2026-12-13 17:33, without VAD, runpod-4090 | 1.8 min | 4263 | 110 | 0.93 | OK |  |  |
| 183 | 79 min |  | 2026-12-13 17:30, without VAD, runpod-4090 | 3.8 min | 8946 | 113 | 0.94 | OK |  |  |
| 184 | 13 min |  | 2026-12-13 20:41, without VAD | 0.1 min | 1417 | 107 | 0.94 | OK |  |  |
| 185 | 79 min |  | 2026-12-13 17:34, without VAD, runpod-4090 | 3.7 min | 9860 | 125 | 0.94 | OK |  |  |
| 186 | 66 min |  | 2026-12-13 17:36, without VAD, runpod-4090 | 3.0 min | 7368 | 112 | 0.94 | OK |  |  |
| 187 | 65 min |  | 2026-12-13 20:42, without VAD | 1.0 min | 8055 | 124 | 0.93 | OK |  |  |
| 188 | 73 min |  | 2026-12-13 17:40, without VAD, runpod-4090 | 3.5 min | 9710 | 133 | 0.94 | OK |  |  |
| 189 | 69 min |  | 2026-12-13 17:40, without VAD, runpod-4090 | 3.5 min | 9415 | 136 | 0.92 | OK |  |  |
| 190 | 9 min |  | 2026-12-13 17:40, without VAD, runpod-4090 | 0.4 min | 1220 | 135 | 0.95 | OK |  |  |
| 191 | 62 min |  | 2026-12-13 20:43, without VAD | 0.3 min | 8061 | 130 | 0.94 | OK |  |  |
| 192 | 83 min |  | 2026-12-13 17:44, without VAD, runpod-4090 | 3.9 min | 10243 | 124 | 0.92 | OK |  |  |
| 193 | 83 min |  | 2026-12-13 17:48, without VAD, runpod-4090 | 4.0 min | 10240 | 124 | 0.93 | OK |  |  |
| 194 | 64 min |  | 2026-12-13 17:47, without VAD, runpod-4090 | 3.0 min | 7714 | 121 | 0.94 | OK |  |  |
| 195 | 7 min |  | 2026-12-13 17:48, without VAD, runpod-4090 | 0.4 min | 891 | 120 | 0.95 | OK |  |  |
| 196 | 27 min |  | 2026-12-13 17:48, without VAD, runpod-4090 | 1.4 min | 3084 | 116 | 0.95 | OK |  |  |
| 197 | 10 min |  | 2026-12-13 17:48, without VAD, runpod-4090 | 0.6 min | 1188 | 114 | 0.94 | OK |  |  |
| 198 | 17 min |  | 2026-12-13 17:49, without VAD, runpod-4090 | 0.8 min | 2099 | 122 | 0.93 | OK |  |  |
| 199 | 5 min |  | 2026-12-13 17:49, without VAD, runpod-4090 | 0.3 min | 616 | 114 | 0.91 | OK |  |  |
| 200 | 9 min |  | 2026-12-13 17:50, without VAD, runpod-4090 | 0.5 min | 1201 | 127 | 0.94 | OK |  |  |
| 201 | 16 min |  | 2026-12-13 17:50, without VAD, runpod-4090 | 0.9 min | 1983 | 121 | 0.95 | OK |  |  |
| 202 | 8 min |  | 2026-12-13 17:50, without VAD, runpod-4090 | 0.5 min | 1099 | 130 | 0.95 | OK |  |  |
| 203 | 31 min |  | 2026-12-13 17:51, without VAD, runpod-4090 | 1.7 min | 3708 | 119 | 0.93 | OK |  |  |
| 204 | 26 min |  | 2026-12-13 17:52, without VAD, runpod-4090 | 1.4 min | 2895 | 110 | 0.91 | OK |  |  |
| 205 | 18 min |  | 2026-12-13 17:52, without VAD, runpod-4090 | 1.0 min | 2195 | 121 | 0.93 | OK |  |  |
| 206 | 8 min |  | 2026-12-13 17:52, without VAD, runpod-4090 | 0.5 min | 925 | 115 | 0.93 | OK |  |  |
| 207 | 31 min |  | 2026-12-13 17:54, without VAD, runpod-4090 | 1.6 min | 3772 | 122 | 0.93 | OK |  |  |
| 208 | 9 min |  | 2026-12-13 17:53, without VAD, runpod-4090 | 0.4 min | 1052 | 115 | 0.95 | OK |  |  |
| 209 | 50 min |  | 2026-12-13 17:56, without VAD, runpod-4090 | 2.1 min | 5549 | 110 | 0.94 | OK |  |  |
| 210 | 45 min |  | 2026-12-13 17:55, without VAD, runpod-4090 | 2.0 min | 4921 | 109 | 0.94 | OK |  |  |
| 211 | 40 min |  | 2026-12-13 17:58, without VAD, runpod-4090 | 1.6 min | 4020 | 100 | 0.93 | OK |  |  |
| 212 | 39 min |  | 2026-12-13 17:56, without VAD, runpod-4090 | 1.6 min | 3995 | 102 | 0.92 | OK |  |  |
| 213 | 27 min |  | not recorded | not recorded | 2547 | 96 | 0.91 | FLAGGED: 3-word loop 6x at 4.2 min |  |  |
| 214 | 10 min |  | 2026-12-13 17:57, without VAD, runpod-4090 | 0.5 min | 932 | 90 | 0.91 | OK |  |  |
| 215 | 60 min |  | not recorded | not recorded | 7242 | 121 | 0.91 | OK |  |  |
| 216 | 39 min |  | 2026-12-13 17:58, without VAD, runpod-4090 | 1.7 min | 4625 | 120 | 0.94 | OK |  |  |
| 217 | 38 min |  | 2026-12-13 18:03, without VAD, runpod-4090 | 1.2 min | 4299 | 114 | 0.93 | OK |  |  |
| 218 | 38 min |  | 2026-12-13 18:00, without VAD, runpod-4090 | 1.8 min | 4334 | 113 | 0.94 | OK |  |  |
| 219 | 40 min |  | 2026-12-13 18:04, without VAD, runpod-4090 | 1.4 min | 4650 | 117 | 0.95 | OK |  |  |
| 220 | 15 min |  | 2026-12-13 18:01, without VAD, runpod-4090 | 0.9 min | 2031 | 134 | 0.94 | OK |  |  |
<!-- TABLE END -->
