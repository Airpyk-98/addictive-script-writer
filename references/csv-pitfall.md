# Pitfall: malformed CSV for video pipelines

When exporting segmented scripts as CSV for downstream video generation (e.g., with Remotion, Kokoro TTS, or AI image/video tools), ensure the CSV has a proper header row with exact column names: `Serial number`, `image prompt`, `video prompt`, `voice over prompt`. Missing or misnamed headers will cause key errors when reading with `csv.DictReader`, leading to crashes or incorrect data mapping. Additionally, each row must contain exactly four fields corresponding to those columns; extra commas within quoted fields must be properly escaped.

## The fix
After generating the CSV, validate it by reading it back with `csv.DictReader` and checking that each row has the expected keys. If the user provides raw notes or a malformed CSV, either regenerate it using the skill’s export rules or manually insert the correct header and verify row structure before proceeding.