# Grammar Scoring Engine

Short summary of what was executed in `Grammar_Scoring_Engine.ipynb`.

**Summary**
- **Data:** 409 training samples, 197 test samples.
- **Transcription:** transcription features were skipped in this run (no transcriptions produced).
- **Feature extraction:** grammar error counts, perplexity (GPT-2), reading-ease, word/sentence counts, and error density were computed where available. Note: LanguageTool reported a missing Java installation during the run.
- **Models:** trained and compared `GradientBoostingRegressor`, `XGBRegressor`, and `RandomForestRegressor` — gradient boosting showed the strongest performance in this run.
- **Output:** predictions for the test set were written to [submission.csv](submission.csv) (197 rows).

**Notes & Next Steps**
- To enable grammar-rule detection with LanguageTool, install Java on the system and re-run the notebook.
- To include transcription-derived features, enable the transcription step (Whisper) and re-run feature extraction.

**Key Files**
- [Grammar_Scoring_Engine.ipynb](Grammar_Scoring_Engine.ipynb) — main notebook with the full pipeline and analysis.
- [submission.csv](submission.csv) — final test predictions (filename,label).
- dataset/ — audio files and CSV metadata.

This `readme.md` was updated to reflect the notebook's actual run and outputs.
-  Generated predictions within the valid 0-5 range
-  Created visualizations showing feature importance and error distribution

## Files in This Repository

- `Grammar_Scoring_Engine.ipynb` - Main notebook with complete pipeline and analysis
- `submission.csv` - Final predictions for test set (filename, score)
- `dataset/` - Audio files and CSV data
- `readme.md` - This file