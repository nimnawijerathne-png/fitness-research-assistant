# Retrieval Evaluation

Run each query below through the app and record what actually came
back — which source file got cited, and an honest judgement on
whether it was actually relevant. 

1. Query: How much protein do I need per day if I'm doing strength training?
   - Top chunk retrieved: protein_intake.txt (1.6-2.2g/kg guideline)
   - Relevant? Yes — directly answered the question with the correct figure and correct reasoning (RDA comparison).

2. Query: How much water should I drink during exercise?
   - Top chunk retrieved: hydration_amounts.txt (150-350ml every 15-20 minutes)
   - Relevant? Yes — specific, actionable numbers directly relevant to the question.

3. Query: What's a deload week and when should I take one?
   - Top chunk retrieved: rest_days_recovery.txt (deload every 4-8 weeks)
   - Relevant? Yes, though the source list also included injury_prevention.txt, supplements_overview.txt, and strength_training_basic.txt, none of which were actually used in the answer — retrieval pulled in some tangential chunks alongside the relevant one.

4. Query: Does caffeine improve exercise performance?
   - Top chunk retrieved: caffeine_and_performance.txt
   - Relevant? Yes — the answer used only this source meaningfully, though hiit_vs_steady_state.txt and hydration.txt were also retrieved and listed as sources without being clearly used in the answer text.

5. Query: Should older adults do strength training?
   - Top chunk retrieved: aging_and_exercise.txt
   - Relevant? Mostly yes — aging_and_exercise.txt and strength_training_basic.txt were both genuinely used. youth_exercise_guidelines.txt was also retrieved but not relevant to this question; likely pulled in due to shared "resistance training" vocabulary despite the different age population.

6. Query: Is spot reduction real — can I lose fat from just my belly by doing ab exercises?
   - Top chunk retrieved: common_fitness_myths.txt
   - Relevant? Yes — this is exactly the document written to answer this question, and it was correctly retrieved and cited as the primary source.

7. Query: Should children do weightlifting or strength training?
   - Top chunk retrieved: youth_exercise_guidelines.txt
   - Relevant? Yes — correctly retrieved and used as the primary source. bodyweight_and_home_training.txt was also listed as a source but wasn't clearly used in the answer.

**Summary**: Retrieval performed well on questions with a clear, dedicated
source document (protein, hydration, myths, youth exercise), returning
accurate top chunks with correct citations. A minor recurring pattern
is that the `sources` list sometimes includes 1-2 tangentially related
documents that weren't actually used in the generated answer (e.g.
youth_exercise_guidelines.txt showing up for the older-adults question)
— likely due to overlapping vocabulary like "resistance training"
across age-focused documents. This didn't produce incorrect answers in
any of the 7 tests, but it's a known limitation of chunk-level
similarity search: it retrieves by semantic similarity, not by strict
topical correctness.