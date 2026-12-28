## 0.51.1

- Uploads now tell the server which Content-Type each file is sent with, so the upload link only accepts that type. Nothing changes for callers

## 0.51.0

- Add `use_split_screen` to `create_evaluator()` and `create_evaluator_from_template_json()`. When it is True, evaluators answer each question on its own screen and listen to the audio again each time. Every screen counts as a query in the price. The default is False. `RANKING` and `RANKING_REF` cannot use it
- When the server refuses to create an evaluation, the `HTTPError` now carries the status code and the reason from the response body, for example why a ranking evaluation cannot use `use_split_screen`. Nothing is uploaded

## 0.50.0

- Add Russian (`ru-ru`), Cantonese (`yue-hk`), Vietnamese (`vi-vn`), Greek (`el-gr`), and Tagalog (`fil-ph`) to the supported evaluation languages

## 0.49.0

- Raise `EvaluationSetupError` when `close()` with `auto_start=True` is refused because the evaluation's setup needs a change, such as question text that is not in the evaluation's language. It subclasses `HTTPError`, so existing handlers still catch it. The message is no longer cut at 200 characters, so a refusal for more than one reason keeps every reason, and it says that nothing was charged and the evaluation stays a draft. Create a new evaluation with the change, or contact the Podonos team if the setup is intended

## 0.48.1

- Stop prepending the clip letter to `COMPARISON` anchor labels in `create_evaluator_from_template` and `create_from_template_json`. The evaluation form, the Overview page, and the report already write "A " and "B " in front of the labels, so a label given as `"is much better"` was shown as "A A is much better". Pass the label without the letter; labels already stored with one are cleaned up by the backend

## 0.48.0

- Add Bengali (`bn-in`), Gujarati (`gu-in`), Marathi (`mr-in`), and Telugu (`te-in`) to the supported evaluation languages
- Derive the evaluation-language allow-list from the `Language` enum, removing a duplicate hand-maintained list in `config.py`

## 0.47.0

- Report evaluation progress from `get_evaluation_list()`. Each row now carries `progress` (0 to 100), `started_time` and `ended_time`, so a finished evaluation can be detected from the SDK instead of the web app. All three are None when the backend does not report them, so guard before comparing
- Add `get_evaluation_progress(evaluation_id)`, which reads one evaluation's status and progress without listing the whole workspace. It raises `EvaluationNotFoundError` when the id is not in the API key's workspace, keeps a bad or revoked key as an `HTTPError`, and needs a backend that serves the endpoint. Requests are limited to 60 per minute per API key across all evaluation ids, so poll N evaluations no faster than every N seconds
- Completion is `status == "COMPLETED"`, never `progress >= 100`. Progress is capped at 90 while an evaluation runs and during report review, so gate automation on the status and use progress for display

## 0.46.1

- Fix `resume_evaluator()`, which has raised `HTTPError` on every call since 0.41.0. It read the evaluation through an endpoint that API keys cannot access, so an API key could never resume an interrupted upload. It now reads the evaluation from the workspace evaluation list, and raises `EvaluationNotFoundError` when the id is not in the workspace

## 0.46.0

- Honor `auto_start`. When `auto_start=True`, `close()` now waits for the uploaded files to finish processing and then starts the evaluation, **which charges your workspace balance**, raising if it cannot. Pair it with `resume_upload=True` so a failed start can be recovered. The flag has been accepted and ignored since 2025-01; evaluations created with it sat in draft with no error
- Add `start_timeout`, the number of seconds `close()` waits when `auto_start` is True. Default 1800. Tune it down in CI, where a blocking `close()` costs runner time
- Send `auto_start` when creating an evaluation from a template, so `create_evaluator_from_template(auto_start=True)` can actually start
- Raise a `ValueError` naming the cause when `close()` is called with no files added, instead of a bare `AssertionError`

## 0.45.0

- Add `RANKING_REF`, a ranking evaluation where each group carries one reference stimulus. Pass the reference to `add_ranking_set()` with `is_ref=True` alongside at least two stimuli; it is sorted to the last `order_in_group` internally, so its argument position may vary between calls
- Accept `RANKING_REF` in `CustomType` and in the `SPEECH_RANKING_REF` template mapping
- Roll back the whole group when `add_ranking_set()` fails partway, so retrying after a transient error is no longer rejected for disagreeing with a group that was never added
- Log the resolved ranking `type` and `batch_size` on successful upload

## 0.44.0

- Store a stable `order_in_group` per `model_tag` in comparative evaluations. Passing the two stimuli to `add_files()` in a different order between groups no longer splits one model across two positions, which the platform rejected at checkout
- Store the reference last for `CMOS` and `DMOS` regardless of argument order, matching `CSMOS`
- Declare `natsort` as a runtime dependency; it was used but only listed in `requirements.txt`

## 0.43.0

- Add Dutch (`nl-nl`) and Swedish (`sv-se`) to `Language` enum

## 0.42.0

- Register uploaded file metadata exactly once across retries and resumed uploads, preventing duplicate registration of the same file

## 0.41.0

- Harden resumable upload recovery so interrupted large-file uploads resume reliably

## 0.40.4

- Add Sinhala (`si-lk`), Arabic - Egypt (`ar-eg`), Arabic - UAE (`ar-ae`), and Arabic - Saudi Arabia (`ar-sa`) to `Language` enum

## 0.40.3

- Align Hindi locale support with the rest of the language matrix

## 0.40.2

- Reject corrupted audio files before upload to prevent failed evaluations

## 0.40.1

- Add Sinhala (`si-lk`), Tamil (`ta-in`), Kannada (`kn-in`), and Malayalam (`ml-in`) to `Language` enum

## 0.40.0

- Add `script_tags` support to `File` class and evaluation API for tag-based script management

## 0.39.0

- Add `category` parameter to `flash_eval()` to support noise_quality scoring
- `FlashEvalResult` now exposes both `naturalness` and `noise_quality` fields;
  the field populated depends on the requested category (default: naturalness)
- Backward compatible: existing `flash_eval()` calls continue to return
  naturalness scores; `result.noise_quality` is `None` for naturalness requests

## 0.38.1

- Improve performance of silent audio detection using numpy vectorized operations

## 0.38.0

- Add client-side silent audio detection before upload
- Add colored log output for improved debugging experience

## 0.37.0

- Add `language` parameter to `flash_eval()` for Spanish (es-es) naturalness scoring support
- Supported languages: `en-us` (default), `es-es`

## 0.36.0

- Fix missing `filetype` dependency in pyproject.toml
- Remove unused `Pygments` package dependency

## 0.35.0

- Release `RANKING` evaluation type for public use
- Add Indonesian language support (`id-id`)
- Drop Python 3.8 and 3.9 support (documented; already requires-python >= 3.10)

## 0.34.0

- **Breaking**: Replace `FlashFileInfo` with `File` class in `FlashEvalResult` (`result.files` → `result.file`)
- Expose original `file_path` via `result.file.path` and server-assigned evaluation ID via `result.id`
- Add `__repr__` to `File` class for readable output

## 0.33.2

- Add `flash_eval` API for instant audio naturalness scoring

## 0.29.0

- Add `RANKING` evaluation type support
- Add `add_ranking_set` method to `Evaluator` for ranking evaluations
- Add validation for ranking files (unique model_tags, consistent group size, no reference files)
- Support `RANKING` in `create_evaluator_from_template_json` and template-based evaluation creation

## 0.28.0

- Add runtime parameter validation via `validate_args`/`Rules` across core and services
- Introduce `File.meta_data` (optional, JSON-primitive only) and propagate in upload payloads

## 0.27.0

- Support multiple reference files for instruction questions (max 3 files)
- Deprecate `reference_file` field in favor of `reference_files` for instruction questions
- Add `EXAMPLE` instruction category for providing examples to evaluators
- Update file type validation to use `audio`, `reference`, `target` (consistent with server)
- Add `upload_reference_files_by_url_and_file_paths` method to TemplateService for uploading multiple reference files

## 0.26.0

- Add support for pt-br (Portuguese Brazil) language and fr-ca (French Canada) in evaluations
- Add log when Audio length is under 500ms
- Add file type validation (via content detection) to block mismatched extensions (e.g., .wav file containing MP4); supported formats: wav, mp3, flac.

## 0.25.0

- Add support for pt-pt (Portuguese Portugal) language in evaluations

## 0.24.0

- Add support for en-in (Indian English) language in evaluations
- Add comprehensive test coverage for en-in language support
- Improve Python 3.8+ compatibility with proper type hints

## 0.23.0

- Add `Retry` logic into every API calls
- The number of files: 460
- 100 ms latency / 10% packet loss: 4m 41s
- 100 ms latency / 20% packet loss: 10m 42s
- 100 ms latency / 30% packet loss: 21m 22s

## 0.21.0

- Add `Retry` logic when calling API

## 0.20.0
- Add `auto_start` to create_from_template
- Add `get_eval_template_info()`

## 0.19.0

- Support `CMOS` evaluation type

## 0.18.0

- Support `use_auto_analysis` option in evaluator

## 0.17.0

- Implement data collection feature
- Support Create evalautor from CSMOS template

## 0.16.0

- Get evaluation files by `download_evaluation_files_by_evaluation_id`

## 0.15.0

- Select the `related_model` when creating `Evaluation` in `template`

## 0.14.0

- Remove `download_stats_csv_by_id`
- Rename `get_stats_dict_by_id` into `get_stats_json_by_id`

## 0.13.0

- Add `group_by` option in `get_stats_dict_by_id`

## 0.12.0

- Support `CSMOS` for evaluation
- Add `num_eval`'s default value in `create_evaluator_from_template`


## 0.11.0

- Fix the bug of `get_stats_by_evaluator` (`OTHER` is not included in the stats)
- Add `anchor_label` in `create_evaluator_from_template_json`

## 0.10.0

- Remove `use_annotation` option in `create_evaluator_from_template`

## 0.9.0

- Create `TemplateService` for interacting template
- Change interface of JSON used in `create_evaluator_from_template_json`

## 0.8.1

- Handle the error of `get_audio_info` when using `soundfile` library

## 0.8.0

- Change the API key verification method
- Remove `SingleStimlusEvaluator` and `DoubleStimlusEvaluator`
- Create `EvaluationService` class for managing evaluations

## 0.7.0

- Fix the bug of `get_stats_dict_by_id` and `download_stats_csv_by_id`
- Add `use_loudness_normalization` option in `create_evaluator` and `create_evaluator_from_template`
- Create evaluator from template JSON `create_evaluator_from_template_json`

## 0.6.0

- `create_evaluator_from_template`: Creating evaluation from template's unique code
- `create_evaluator`: The CUSTOM_SINGLE and CUSTOM_DOUBLE are supported

## 0.5.0

- Remove the duplicate tags

## 0.4.0

- Split the audio's list into several chunk per 500

## 0.3.0

- Remove `set_question` because the custom query is done in web
- Fix the auto_start option in evaluation

## 0.2.2

- Removed `add_file_pair` and `add_file_set`. Added `add_files` instead.
- Made the file upload 6x faster by putting an API call into threads.

## 0.2.0

- Add `set_question` for custom question and description
- Increase the speed of uploading files
- Add `type` (A, B) field into `get_stats_dict_by_id` 

## 0.1.19

- Add `script` into `File`
- Remove coloring text
- Add `META` type for non audio file
- Add `order_in_group` for finding the order of files in a query

## 0.1.18

- Create `random_uuid_path` of `file` before uploading `file`

## 0.1.17

- Create `Preference` type for evaluation
- Support `mp3` format

## 0.1.16

- Add `soundfile` library
- Support only `wav` format

## 0.1.13

- Fix bug when initializing `Evaluator`

## 0.1.12

- Create `File` object for containing `path`, `tags`
- Make `tags` field as a list of string
- Replace arguments(`path`, `tags`) of `add_file` into `file` (`File` Object)
- Fix bugs in Similarity MOS by `add_file_set`
- Change the return key of `get_stats_by_id` into [`files`, `mean`, `median`, `std`, `ci_90`, `ci_95`, `ci_99`]
- Change the column of `download_stats_csv_by_id` into [`name`, `tags`, `median`, `std`, `ci_90`, `ci_95`, `ci_99`]

## 0.1.11

- Store the duration of file
- Add more languages like mandarin, italian, japan, french, german

## 0.1.10

- Allow accessing the evaluation results.
- Ensure more stability.
- Add more unit tests. Reached 70% of test coverage.
- Fix bugs.

## 0.1.6

- Fix duplicate upload bug.

## 0.1.5

- Access all the evaluations and their details.
- Support multiple English languages.

## 0.1.1

- Add evaluation notifications.

## 0.1.0

- Support Similarity MOS
- Fix timestamp format issue.
