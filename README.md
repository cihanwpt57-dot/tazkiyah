# Tazkiya – Transkripte

Läuterung der Seele (Tazkiya): automatisch erzeugte Transkripte (überwiegend Whisper large-v3) von Unterrichtsreihen.
Übernommen am 15.12.2026 aus einer Proton-Drive-Sammlung („YouTube Transcripts“).

| Reihe | Lehrer | Sprache | Lektionen | Hauptfassung | Playlist |
|---|---|---|---|---|---|
| The Book of Assistance (Risālat al-Muʿāwana) | Shaykh Yahya Rhodus | Englisch | 36 | `transcripts/The Book of Assistance/Shaykh Yahya Rhodus/Whisper/` | https://www.youtube.com/playlist?list=PLMD65DMBWQG5W2sH9hPyt5LUo3ShGvUDL |
| The Path of Muhammad: Birgivi's Manual of Taqwa Explained (at-Tariqa al-Muhammadiyya) | Shaykh Faraz Rabbani | Englisch | 220 | `transcripts/The Path of Muhammad/Shaykh Faraz Rabbani/Whisper/` | https://www.youtube.com/playlist?list=PL4mTEQpP9b5EMc7mB7IKIum1PG4RcpNCB |

## Aufbau

- `transcripts/<Werk>/<Lehrer>/<Fassung>/<NNN> - <Thema> [Video-ID].md` – eine Lektion pro Datei, jeder Absatz beginnt mit `[mm:ss]`.
- Fassungen: `Whisper` (Whisper large-v3), `Merged` (aus mehreren Quellen korrigiert; wo vorhanden die beste Fassung),
  `Jais-ASR`, `Gemini`, `Qwen` (Vergleichstranskripte), `Arqadhi` (redigierte Mitschriften von Freiwilligen).
- `overview.json` (Angaben zur Reihe, Themen je Lektion), `renames.json` (falls vorhanden: Original-YouTube-Titel mit
  Video-ID in `[…]`), `Processing Log.md`, `<Fassung>/Raw Data/` (Rohdaten).

## Hinweise zu den Reihen

### The Book of Assistance (Risālat al-Muʿāwana) – Shaykh Yahya Rhodus

English course: Shaykh Yahya Rhodus reading and explaining The Book of Assistance (Risālat al-Muʿāwana) of Imām ʿAbdallāh ibn ʿAlawī al-Ḥaddād, a work of tazkiyah, in the English translation of Mostafa al-Badawi. 36 recordings, about 34 hours.

- Recordings from a SeekersGuidance course folder (Talip), moved on 2026-11-29 from `#Durūs/#SEEKERSGUIDANCE/The Book of Assistance` to `Video (original)` in the recordings folder; the numbered mp3s were extracted from them (renames-from-seekersguidance.json in the recordings folder lists the original names). The videos were deleted on 2026-12-08 at Talip's request to save space (29 GB); only the mp3s are kept. Lesson number = the teacher's own number 1-36.
- Imām al-Ḥaddād was Shafiʿi (Talip, 2026-11-29), but this is a work of tazkiyah, not fiqh: do not cite it, or the lessons on it, for the position of the Shafiʿi school.
- 34 of the 36 lessons are also in the YouTube playlist (its titles carry the same numbers; 20 and 21 are missing there). Their durations match the local files to within 1 second, so the timestamps link to the YouTube video. Lessons 20 and 21 exist only as local mp3 files and have no links.
- Page numbers in the lesson titles ("page 7") are the printed pages of the Fons Vitae translation that is in this repo as tazkiyah/books/Shaykh Abdallah ibn Alawi al-Haddad/The Book of Assistance (checked against its contents page on 2026-11-29).
- Whisper large-v3, without VAD and without hotwords, language auto (English lessons with Arabic quotations). Unreviewed machine output.
- Topics are suggestions made by DeepSeek from samples of each unreviewed transcript (2026-11-29). File names of lessons 19-27, 29-31 and 33 (originally only numbered) name the book's chapters they cover, matched from these samples and the book's order; the other names come from the course files.

### The Path of Muhammad: Birgivi's Manual of Taqwa Explained (at-Tariqa al-Muhammadiyya) – Shaykh Faraz Rabbani

English course (YouTube channel SeekersGuidance) by Shaykh Faraz Rabbani on Imam al-Birgivi's at-Tariqa al-Muhammadiyya, a manual of taqwa and the treatment of the heart and the tongue. 220 videos, about 224 h.

- The teacher is Hanafi, and al-Birgivi wrote as a Hanafi: fiqh remarks in this course are Hanafi positions, not a Shafi'i source. The course is mainly about taqwa, character and the sins of the heart and limbs.
- The playlist lists the videos newest first; they were downloaded in reverse order (2026-12-13), so lesson numbers are positions in the reversed playlist: no. 1 is the teacher's lesson 01. Some videos were added to the playlist later and stand at the end (about nos. 209-220: lessons 26-31 on knowledge and 160-164). The teacher's own lesson number is at the start of each topic.
- Two pairs of videos have the same title and length (148a; 118) and are probably the same lesson uploaded twice; both are kept. Several other numbers appear twice with different lengths (parts of one session).
- Whisper large-v3, without VAD and without hotwords, language auto (English with Arabic terms). Unreviewed machine output.
- Topics are the video titles without the course name (2026-12-13).
