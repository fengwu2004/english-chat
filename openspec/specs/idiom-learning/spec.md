# Idiom Learning Specification

## Purpose

Activate the original 50 common idioms through staged practice and review.

## Fixed learning list

These are the original 50 expressions in their original order. The number in
this table is the learning-list number. The historical ID links evidence in
the [idiom log](../../../progress/idiom-log.md) and entries in the
[reference catalogue](../../../vocabulary/idioms.md). I033 is the reference
entry for the variant “get straight to the point.” For items 10 and 15, use
the exact expression and its learning-list number when recording new evidence.

| List number | Expression | Historical ID |
|---:|---|---|
| 1 | a piece of cake | I047 |
| 2 | no big deal | I005 |
| 3 | under the weather | I056 |
| 4 | on the fence | I057 |
| 5 | up in the air | I043 |
| 6 | a long shot | I042 |
| 7 | out of the blue | I041 |
| 8 | once in a blue moon | I095 |
| 9 | around the clock | I096 |
| 10 | at the last minute | — |
| 11 | break the ice | I051 |
| 12 | hit it off | I052 |
| 13 | see eye to eye | I053 |
| 14 | be on the same page | I031 |
| 15 | get the wrong end of the stick | — |
| 16 | beat around the bush | I089 |
| 17 | get straight to the point | I033 |
| 18 | read between the lines | I086 |
| 19 | take something with a grain of salt | I087 |
| 20 | give someone the benefit of the doubt | I088 |
| 21 | get the ball rolling | I060 |
| 22 | learn the ropes | I061 |
| 23 | get the hang of something | I022 |
| 24 | be back to square one | I065 |
| 25 | be on the right track | I032 |
| 26 | hit a wall | I066 |
| 27 | cut corners | I063 |
| 28 | go the extra mile | I062 |
| 29 | be on the ball | I064 |
| 30 | call it a day | I039 |
| 31 | have a lot on your plate | I036 |
| 32 | be in over your head | I067 |
| 33 | bite off more than you can chew | I068 |
| 34 | be in the same boat | I046 |
| 35 | be in hot water | I069 |
| 36 | be on thin ice | I100 |
| 37 | be a pain in the neck | I048 |
| 38 | get cold feet | I071 |
| 39 | bite the bullet | I072 |
| 40 | the last straw | I070 |
| 41 | cost an arm and a leg | I090 |
| 42 | break the bank | I091 |
| 43 | make ends meet | I092 |
| 44 | a rule of thumb | I040 |
| 45 | play it by ear | I073 |
| 46 | cross that bridge when you come to it | I116 |
| 47 | the ball is in your court | I074 |
| 48 | be easier said than done | I045 |
| 49 | be a blessing in disguise | I106 |
| 50 | be the tip of the iceberg | I107 |

## Requirements

### Requirement: Fixed learning list

The coach SHALL use the exact 50 expressions above as the scope for idiom
lessons and SHALL use the list numbers above whenever referring to an item by
number. The order is the original teaching order.

#### Scenario: Preparing an idiom lesson

- **WHEN** the learner requests idiom practice
- **THEN** the coach SHALL read this specification and `progress/idiom-log.md`
- **AND** select targets by matching the expression and any mapped historical ID
- **AND** SHALL use `vocabulary/idioms.md` as a supplementary reference for
  meanings, examples, and historical IDs
- **AND** SHALL change the fixed learning list only at the learner's explicit request

### Requirement: Review eligibility

The coach SHALL select review targets only from the fixed list with recorded
learner attempts from a learning session or assessed practice. Reading a list,
receiving an explanation, and first exposure SHALL count only as exposure.

#### Scenario: Requested review count exceeds the practiced set

- **WHEN** the learner requests more previously studied idioms than the log
  supports within the fixed list
- **THEN** the coach SHALL state how many are eligible and start with those
- **AND** SHALL treat list entries without qualifying evidence as new learning
- **AND** SHALL begin new material only if the learner requests it

### Requirement: Staged learning within the fifty

The coach SHALL start with list items 1–30 and then unlock 31–40 and 41–50 in
order, unless the learner explicitly changes the session scope. Historical
practice on matching expressions SHALL count toward the current stage.

#### Scenario: Completing and expanding a stage

- **GIVEN** the learner has attempted every item in the current stage
- **AND** previously missed items have been used correctly on independent review
- **AND** each item has evidence of correct natural use and a later retrieval
  check in a changed context without showing the English expression
- **AND** a short response with no named targets has been assessed
- **WHEN** the learner continues to new material
- **THEN** the coach SHALL report stage totals and record the next group before
  presenting exercises
- **AND** SHALL stop adding targets at item 50
- **AND** SHALL accept natural free responses regardless of how many idioms appear

### Requirement: Batches and complete passes

The coach SHALL use five Chinese-to-English exercises per batch, or the
remaining number when fewer than five remain. The complete-pass, correction,
and spaced-review rules in `lesson-management` SHALL also apply to idioms,
using idiom status instead of the phrasal-verb pools.

#### Scenario: Assessing a batch

- **WHEN** the learner completes an idiom batch
- **THEN** the coach SHALL assess meaning, grammar, fixed wording, register,
  and naturalness, accepting natural inflections and conventional variants
- **AND** update idiom status and append evidence before continuing the next batch
- **AND** SHALL NOT formally retest a missed item until the entire pass finishes
- **AND** SHALL NOT introduce deferred targets during wrong-answer review

#### Scenario: Repair and later review

- **WHEN** a missed idiom is corrected
- **THEN** an immediate repetition SHALL count only as repair practice
- **AND** later independent checks SHALL vary the context and normally occur
  approximately 2, 4, and 7 days after the relevant attempt
- **AND** a review due before pass completion SHALL wait until the pass finishes
- **AND** the next eligible review date SHALL be recorded

### Requirement: Independent retrieval and spontaneous transfer

The coach SHALL withhold English targets during oral retrieval unless hints
are requested, and SHALL progress toward short connected writing and speech
without forcing idioms into unsuitable contexts.

#### Scenario: Classifying evidence

- **WHEN** production is assessed
- **THEN** the coach SHALL use the prompted/spontaneous/repair distinctions in
  `progress-tracking`
- **AND** explicitly identify controlled meaning-cued recall versus target-free
  spontaneous use in the activity field
- **AND** SHALL NOT infer spontaneous conversation ability from translation alone
- **AND** an acceptable synonym SHALL be recognized as good communication but
  SHALL NOT count as successful target recall in a controlled retrieval task

### Requirement: Separate auditable state

The coach SHALL maintain idiom status and evidence in `progress/idiom-log.md`,
preserve catalogue IDs, and keep all phrasal-verb and collocation state intact.

#### Scenario: Updating idiom results

- **WHEN** an idiom response is assessed
- **THEN** the coach SHALL update the stage status table and counts in the idiom log
- **AND** append date, ID, activity, learner evidence, result, prompting mode,
  error type when applicable, and next review date when applicable
- **AND** append batch totals and the next action to `progress/session-log.md`
- **AND** append writing or speaking detail to the applicable specialized log
- **AND** SHALL NOT move idioms into the phrasal-verb vocabulary files
- **AND** SHALL NOT erase historical attempts

#### Scenario: Preparing the plan without practice

- **WHEN** the learner approves the staged idiom plan
- **THEN** the coach SHALL initialize the catalogue and stage state
- **AND** record zero attempts and no mastery claims
- **AND** SHALL NOT start exercises until the learner requests practice
