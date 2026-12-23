# Video collection CSV

Edit `videos.csv` in Excel and save it as **CSV UTF-8 (delimited by semicolons)**. Add new videos as new rows and keep the header row. Every row in this file is public on the website after it is uploaded.

## Fields

- `youtube_video_id`: the 11-character YouTube ID. Required; the website can also derive it from `youtube_url`.
- `youtube_url`: full YouTube link.
- `catalogue_title`: title shown in both languages when no Spanish title is supplied.
- `catalogue_title_es`: optional Spanish title.
- `original_youtube_title`: original title from YouTube.
- `description` / `description_es`: optional descriptions in English and Spanish.
- `channel_name`, `channel_id`, `thumbnail_url`: channel and image details.
- `category_en` / `category_es`: category labels in both languages.
- `language`: spoken language code, for example `en`, `es`, or `fr`; it becomes a filter option.
- `event_en` / `event_es`: event name in its original language; keep the same original-language name in both columns instead of translating it.
- `youtube_upload_timestamp`: YouTube upload date/time in ISO 8601 format, for example `2025-06-06T09:19:56Z`.
- `catalogue_added_at`: exact UTC date and time the video first appeared on the website, in ISO 8601 format. The local uploader fills this automatically for new videos; leave it blank when preparing a row.
- `tags_en`, `tags_es`, `keywords_en`, `keywords_es`: optional terms; separate several with `|`.

Do not remove or rename the header columns. Excel may quote fields containing semicolons or line breaks; that is expected. Save the completed file as CSV UTF-8 with semicolons, then upload `videos.csv` to the `main` branch of this repository. Each row becomes part of the public collection after GitHub Pages deploys.


## AWVA identifiers

The uploader assigns `awva_id` automatically in website publication order, using input row order within each batch. Leave it blank for new entries. For corrections, enter `AWVA 327` or `327` in `awva_id` and fill only the fields to change. You may leave the YouTube ID and URL blank. If provided, they must match. Updates using only `youtube_video_id` still work. Editing titles or sorting rows never changes the assigned number. Retired identifiers remain reserved for their original videos.
