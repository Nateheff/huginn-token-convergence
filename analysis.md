# Huginn token convergence pilot

Completed 40 of 40 examples.

Prediction JS threshold 0.001 nats; hidden relative threshold 0.01; confirmation window 5 recurrences.

Mean unconfirmed fraction across examples: 2.5%. Median within-response IQR of capped settling scores: 12.8 loops.

Answer-parser outcomes: {'unparsed': 39, 'incorrect': 1}. Truncated responses: 6. All eligible tokens are analyzed regardless of answer outcome.

## Interpretation

Settling means agreement with the loop-64 endpoint and small consecutive steps for the entire remaining observed suffix, with at least five observations. A finite trajectory cannot establish asymptotic convergence. Depths 61–64 cannot meet this confirmation rule; they remain unconfirmed.

Capped scores assign unconfirmed tokens 65 for descriptive correlations and regression. They are not measured convergence times. Check threshold_sensitivity.csv and late-step metrics before interpreting group differences.

Model-generated responses use greedy decoding at 64 loops with full native KV caches. Replay uses the exact saved initialization at every position, full causal context, and no KV cache. Prediction token i is decoded from position i-1 through the trained coda. Representation token i uses its own core state. Results describe global prefix refinement as depth increases; they do not isolate computation performed locally at one token.

## Difficulty and role

Early entropy and early surprisal are proxies for predictive uncertainty. Loop-64 surprisal is an endogenous endpoint measure and is secondary. Numeric/operator/final-answer labels are lexical heuristics. Token roles do not establish causal importance. Numeric strings may span multiple tokens.

## Evidence from this run

- entropy_1: mean within-example Spearman rho 0.192, example-bootstrap 95% interval [0.157, 0.227]. Direction positive.

- position: mean within-example Spearman rho -0.070, example-bootstrap 95% interval [-0.110, -0.032]. Direction negative.

- surprisal_1: mean within-example Spearman rho 0.414, example-bootstrap 95% interval [0.389, 0.437]. Direction positive.

- surprisal_64: mean within-example Spearman rho 0.899, example-bootstrap 95% interval [0.891, 0.906]. Direction positive.

## Hypotheses to carry forward

If early uncertainty predicts later settling across examples and the association survives the descriptive position/role controls, test the hypothesis that uncertain next-token decisions require more recurrence. If the relation disappears after controls, prioritize position and lexical-role explanations. If hidden states keep moving after predictions stabilize, test whether late updates primarily affect directions with little influence on the readout. Each is an observational hypothesis until interventions are run.

## Limits

Forty questions are the independent sampling units; thousands of tokens do not provide thousands of independent questions. Bootstrap resamples questions. Fixed-effects coefficients use a capped outcome, observed sample token frequency, and exploratory controls; they are descriptive and can be unstable for rare roles. The final number parser requires ####; missing parses are reported separately. Truncated answers are retained and flagged. Compare complete answers separately before claiming an answer-correctness effect. One initialization per example cannot separate token effects from initialization variability. BF16 has a finite numerical floor. Neither endpoint agreement nor early stable argmax establishes correctness.

All per-token statistics and saved BF16 states remain available for new thresholds and plots without another model run. Raw hidden_states.npz holds [64, response_tokens+1, width], with predictor states [:,:-1] and representation states [:,1:]. Decode its bf16 field with decode_bf16().

This run supports an exploratory positive uncertainty–settling association. Inspect the fixed-effects table and threshold sensitivity before adopting this as the next hypothesis.

## Descriptive position and role controls

                 feature  coefficient       low      high  within_example_sd  nonzero_examples
               entropy_1     1.603387  1.156559  2.041469           1.495938                40
                position    -0.814690 -1.330772 -0.332685           0.290271                40
             token_chars     2.355188  1.846638  2.935431           2.372703                40
  log_observed_frequency     0.331540 -0.033568  0.712629           1.454556                40
             role_number     0.264732 -0.231305  0.701155           0.390281                40
           role_operator     0.356775 -0.022768  0.779610           0.238975                40
role_final_answer_number     0.344541  0.000000  0.359644           0.014765                 1
        role_punctuation     0.530114  0.162952  0.933325           0.336173                40

Coefficients are loops per within-example standard deviation of each feature. Rare roles, rank deficiency, and capped outcomes limit interpretation; bootstrap intervals are exploratory.