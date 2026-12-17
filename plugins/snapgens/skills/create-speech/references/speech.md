# Speech notes

## Voice choice

- Filter `list_voices` by `model_id` so every voice offered works with the quote.
- Match the voice's `language` to the text. If the text mixes languages, tell the user the voice may read the other
  language with an accent.
- Describe voices with their catalog fields (display name, language, gender, accent, tags). Do not promise qualities
  the catalog does not state.
- B1 voices are stock voices only. Designed or cloned voices are not available.

## Pronunciation tactics

| Problem | Write it as |
|---|---|
| Numbers, dates, prices in the script | Words, the way they should be read |
| Acronyms read letter by letter | Letters separated by spaces or hyphens |
| Acronyms read as a word | The word, in normal case |
| Unusual names | A simple phonetic spelling, confirmed with the user |
| Pauses | Commas, full stops, or a new paragraph |

Keep the user's original script so you can show both versions.

## Limits to tell the user about

- Exact intonation is not guaranteed; the user may need another take, which is a new quote.
- You cannot hear the output unless the host plays it to you.
