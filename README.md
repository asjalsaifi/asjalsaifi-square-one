# Square One: Mohammad Asjal Saifi, 260122038
Task 1: predict White and Black Elo from the moves.
- Cleaning: removed duplicate game_ids, normalised 21 spellings of the result and rebuilt missing results from checkmate, fixed fake missing values, kept provisional Elo ("1500?") without the "?", dropped impossible Elo, recomputed move counts from UCI.
- Features: per-colour counts of captures, checks, castling and piece moves; material-balance "blunder" features from replaying games; opening theory depth and out-of-fold opening ratings.
- Model: LightGBM (MAE objective), seed 42, 80/20 validation. Validation MAE 172.7 vs 246.4 for a median baseline. Kaggle public leaderboard 173.3.
- No external game or rating lookups were used.