# Digraph Sound Shifter

Open `index.html`. Each round contains **30 different words**, mixed from **130 practice cards using 65 familiar words**. Each word has two short sentence contexts; a round never repeats a word. The bank includes consonant digraphs, ew, ay, ea, oa, and both common ow and oo sounds. The words are single syllables of three to five letters, with familiar child-friendly meanings. Each has a 3D picture. Eighteen new everyday-word illustrations replace harder vocabulary. Contexts use short sentences such as “Ben is a ___.” and “I can say ___.”

The student reads the large word before its picture is shown. Move **each** sound shifter to the right twice and let both recordings finish. A tap, short drag, cancelled drag, interrupted recording or repeated key held down does not complete a sound. Right Arrow, Enter and Space provide keyboard access. Each shifter starts teal, changes to gold for its first sound and orange for its second. Later practice uses another colour. Stopped recordings return to the last earned colour.

Words with multiple taught sounds have separate shifters. **Chain** has ch and ai; **beach** has ea and ch. Both shifters must reach 2/2 before the picture appears. The active set avoids ph, r-controlled air and irregular ea examples. The ai/ay recording was replaced with a new isolated **ay** sound. Whole words and answers remain silent.

When the picture is revealed, the ready spinning lock appears. **Lock & save** commits the answer and opens the next question. Future questions stay disabled. Saved questions retain their orange gem/tick and can be revisited. Shuffle can choose a new set before work begins; after a round starts, students finish the assessment and call the teacher before starting again.

After all 30 words are locked, the student completes a **30-item cloze assessment** using those same words. Five visible pages each show six sentences, six required gaps and seven mixed word tiles, including one extra word. Drag tiles into the visible gaps; tapping and keyboard placement also work. Filled tiles can be moved or swapped. Each page enables Lock & save when all six gaps are filled. Responses can be incorrect: this is an assessment, and marks are shown in the teacher report. The final cloze save opens **Call your teacher**.

Teacher code **259** opens free preview navigation, optional directions, PDF downloads, CSV progress and the new-round action. Finish preview returns to the first unfinished required page. Voice directions start disabled and read only the directions. The teacher checks the work before starting a new round.

Downloads use the actual round's words and responses:

- Student assessment PDF: five readable pages, six cloze items per page, mixed word banks, name/date fields, /6 page marks and support notes. Every word-bank card has a raised two-step rightward shifter for each taught sound (two for beach or chain). Trace the teal knob to gold 1 and orange 2, saying only the sound. Both positions are interactive PDF checkboxes and can also be marked on paper. These are practice markers; sound playback and saved listening evidence remain in the HTML activity.
- Teacher key PDF: two pages containing all 30 expected words and full completed sentences. Award one mark per taught word; the teacher can accept a suitable grammatical alternative.
- Detailed report PDF: eight pages with a /30 automatic score, teacher final-score field, all 30 original sentences, student responses, expected words, per-item marks, and every sound count and word-save record.

When this simpler vocabulary edition is first opened, earlier work is archived with its original sentences. Listening and saved progress for retained words carry forward; the new cloze uses the simpler sentences. Earlier completed rounds remain available through the teacher report-round selector. Starting a new round archives the previous answers and cloze, then resets the new round's reveal counts. IndexedDB stores the work, with local storage as a fallback. Earlier local-storage attempts are migrated; completed listens are retained and incomplete old locks reopen. Twenty picture IDs save separately.

Printing a current word or cloze page keeps it on one printed page. The same module is included in All Adventures / Word & Reading Skills, the current Story Workshop and its runtime mirror.

Artwork was generated with built-in imagegen. Final pictures are in `assets/pictures/`. The original prompt sets, atlases, crop boundaries and generation paths are retained in `.build/digraph-shifter-dec15/` and `.build/digraph-shifter-dec16/`, plus `.build/digraph-shifter-emerging-dec16/` in the workspace. Audio build settings, the pronunciation review and browser/PDF verification are in `.build/digraph-shifter-dec16/`. No external audio or images are needed at runtime.

The ow sound in cow, owl and down uses a corrected single blended /aʊ/ recording (December 16). The speech engine previously split raw IPA a+ʊ into two vowels. Explicit native SAPI aw produces one diphthong. All twelve active sound families were checked through emitted phoneme events; the other eleven match and retain their recordings. Audio URLs have a revision tag to avoid the older cached file. Saved listening counts and answers are preserved. Evidence: `.build/digraph-ow-fix-dec16/`.
