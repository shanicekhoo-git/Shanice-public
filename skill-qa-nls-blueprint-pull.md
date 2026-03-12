# QA: NLS Blueprint Pull

## Purpose
Run 7 QA checks on a downloaded blueprint CSV file for NLS (non-language subject) campaigns.

## How to invoke
`/skill-qa-nls-blueprint-pull <path-to-csv-file>`

The argument is the full path to the CSV file to QA.

---

## Instructions

### Step 0 — Inspect the file

Read the first few rows to identify column names. Then run the Python below to load the file and print headers + shape.

```python
import pandas as pd
df = pd.read_csv('<path-to-csv>')
print(df.columns.tolist())
print(df.shape)
print(df.head(2).to_string())
```

Before running checks, identify which columns map to:
- `template_number`
- `campaign_name`
- `ad_group_name` — format is `{adgroup_subject}_{adgroup_intent}_{cluster}_{match_type}`
- `keyword`
- `match_type` (standalone column, or parse from ad_group_name last segment)
- `max_cpc` (may be `cpc`, `Max CPC`, etc.)

Parse `adgroup_subject`, `adgroup_intent`, `cluster`, `match_type_from_agname` from `ad_group_name` using:
```python
import re

def parse_ag(name):
    parts = str(name).split('_')
    if len(parts) < 4:
        return None, None, None, None
    subject = parts[0]
    match_type = parts[-1]
    cluster = parts[-2]
    adgroup_intent = '_'.join(parts[1:-2])  # handles multi-word intents if any
    return subject, adgroup_intent, cluster, match_type

df[['ag_subject','ag_intent','ag_cluster','ag_mt']] = df['ad_group_name'].apply(
    lambda x: pd.Series(parse_ag(x))
)
```

---

### Check 1 — Template Numbers

Only these 5 `template_number` values should appear, and ALL must be present:

```python
EXPECTED_TEMPLATES = {
    'cd3f50beae34d8ffeccf748e3d6523f0',
    'f9a47fb5d26b22cf772f561c0c5f44f1',
    'c5f6499e5e1d946fe956a0cc8750b191',
    'd1b054a4820dbe06c8e17b4f4babc072',
    'ed4e301fea1dc0454116aaf4570fc328',
}

actual = set(df['template_number'].dropna().unique())
unexpected = actual - EXPECTED_TEMPLATES
missing = EXPECTED_TEMPLATES - actual
```

Report: PASS if both sets are empty. Flag UNEXPECTED and MISSING separately.

---

### Check 2 — Subjects (ONLY and ALL)

Parse `adgroup_subject` from `ad_group_name` (first segment). Check against the expected list per language.

Derive language from campaign_name if no language column: extract the language segment from the campaign name (see Check 5 format).

```python
EXPECTED_SUBJECTS = {
    'eng': {
        '3d','3ddesign','academicvocal','accordion','accounting','acting','actingarts',
        'actingtechniques','algebra','algorithms','anatomy','ancienthistory','android',
        'anthropology','appliedmathematics','archaeology','architecture','art','arthistory',
        'artificialintelligence','arts','artsculpting','astronomy','bagpipes','banjo','bash',
        'bassguitar','biochemistry','biology','blockchain','botany','braille','business',
        'businessanalytics','businessandmanagement','businessmodelling','businessstrategy',
        'businessstudies','c','calculus','cello','chemicalengineering','chemistry','clarinet',
        'classicalcivilisation','classicalguitar','computer','computerscience',
        'contentmarketing','copywriting','corporatefinance','cplusplus','creativewriting',
        'criminaljustice','criminology','csharp','css','datascience','databases','design',
        'diction','digitalmediaarts','discretemath','dota','doublebass','drama','dramaticarts',
        'drawing','drums','eartraining','ecology','econometrics','economics','education',
        'electricalengineering','electrodynamics','electronicguitar','electronics',
        'elementaryscience','emailmarketing','engineering',
        'environmentalscience','epidemiology','europeanhistory','excel','filmacting','finance',
        'flamencoguitar','flute','flutepiccolo','frenchhorn','furthermaths','generalscience',
        'genetics','geography','geology','geometry','gmat','go','golang','graphicdesign',
        'greekmythology','guitar','harmonica','harp','history','html','humanities',
        'informationtechnology','inorganicchemistry','internationalbusiness','ios','java',
        'javascript','law','linearalgebra','linearprogramming','linguistics','literature',
        'logic','macroeconomics','magic','managerialaccounting','mandolin','marketing',
        'marketingstrategy','math','mechanicalengineering','mechanics','medical','methodacting',
        'microbiology','microeconomics','motiondesign','music','musiccomposition','musichistory',
        'musicproduction','musicrecording','musictechnology','musictheory','naturalsciences',
        'networking','neuroscience','nodejs','nuclearchemistry','nursing','objectivec','oboe',
        'oilpainting','operavoice','oracle','organ','organicchemistry','painting','pathology',
        'performingarts','pharmacology','philosophy','phonics','photography','php',
        'physicalscience','physics','physiology','piano','pokemon','politicalscience','politics',
        'ppc','pr','prealgebra','precalculus','probability','productmanagement',
        'projectmanagement','psychology','publicspeaking','puremaths','python','r','react',
        'recorder','religiousstudies','rlanguage','ruby','rust','sales','saxophone','scala',
        'science','seo','smm','social','socialscience','socialstudies','sociology',
        'softwareengineering','solfege','songwriting','speakingvoice','spss','sql','statistics',
        'swift','thermodynamics','trigonometry','trombone','trumpet','ukulele','uprightbass',
        'uxui','videopostproduction','viola','violin','visualarts','vocaljazz','voiceacting',
        'voicemusic','watercolorpainting','webanalytics','webdevelopment','worldhistory',
        'writing','xml','zoology',
    },
    'spa': {
        'acting','algebra','data-science','geometry','history','writing','accounting',
        'biology','c','chemistry','computer','corporatefinance','cplusplus','economics',
        'java','javascript','law','literature','math','music','painting','philosophy',
        'physics','publicspeaking','python','rlanguage','statistics','webdevelopment',
    },
}

# Group by language and check
for lang, expected in EXPECTED_SUBJECTS.items():
    lang_df = df[df['language'] == lang]  # adjust column name if needed
    actual_subjects = set(lang_df['ag_subject'].dropna().unique())
    unexpected = actual_subjects - expected
    missing = expected - actual_subjects
    # Report per language
```

Report: PASS if both sets empty per language. Flag UNEXPECTED and MISSING per language.

---

### Check 3 — Clusters and Adgroup Intents (ONLY and ALL)

Parse `ag_cluster` and `ag_intent` from `ad_group_name`. Check against expected (cluster, adgroup_intent) pairs.

```python
EXPECTED_CLUSTER_INTENT = {
    ('action', 'study'), ('action', 'prepare'), ('action', 'practice'),
    ('action', 'learn'), ('action', 'improve'),
    ('medium', 'zoom'), ('medium', 'youtube'), ('medium', 'virtual'),
    ('medium', 'video'), ('medium', 'skype'), ('medium', 'platform'),
    ('medium', 'phone'), ('medium', 'online'), ('medium', 'offline'), ('medium', 'app'),
    ('method', 'tuition'), ('method', 'training'), ('method', 'school'),
    ('method', 'lesson'), ('method', 'course'), ('method', 'classes'), ('method', 'academy'),
    ('person', 'tutor'), ('person', 'teacher'), ('person', 'partner'),
    ('person', 'mentor'), ('person', 'coach'),
}

actual_pairs = set(zip(df['ag_cluster'].str.lower(), df['ag_intent'].str.lower()))
unexpected = actual_pairs - EXPECTED_CLUSTER_INTENT
missing = EXPECTED_CLUSTER_INTENT - actual_pairs
```

Report: PASS if both sets empty. Flag UNEXPECTED and MISSING pairs.

---

### Check 4 — Campaign Name Contains "-nls"

All campaign names must end with `-nls`.

```python
bad = df[~df['campaign_name'].str.lower().str.endswith('-nls')]
```

Report: PASS if 0 rows. Flag campaign names that fail, with row count.

---

### Check 5 — Campaign Name Format

For NLS campaigns (nonlang_subject), the expected format is:

```
stu_sem_generic_web_0_{language}_xx_multiplesub_{match_type}-{market}-nls
```

Where:
- `language` is the language code (e.g. `eng`, `spa`)
- `xx` is the literal string `xx`
- `match_type` is either `bm` or `ex`
- `market` is the market code (length > 2, e.g. `laten`, `latam`, or `ww`)
- Ends with `-nls`

```python
import re

pattern = re.compile(
    r'^stu_sem_generic_web_0_[a-z]+_xx_multiplesub_(bm|ex)-[a-z]+-nls$'
)

bad = df[~df['campaign_name'].str.lower().str.match(pattern)]
```

Report: PASS if 0 rows. List all non-conforming campaign names.

---

### Check 6 — Both Match Types Present (BM and EX)

Every ad group must exist in both `bm` and `ex` match type versions within the same campaign.

```python
ag_mt = df.groupby(['campaign_name', 'ad_group_name'])['ag_mt'].apply(set).reset_index()
ag_mt.columns = ['campaign_name', 'ad_group_name', 'match_types']

missing_bm = ag_mt[ag_mt['match_types'].apply(lambda x: 'bm' not in x)]
missing_ex = ag_mt[ag_mt['match_types'].apply(lambda x: 'ex' not in x)]
```

Report: PASS if both frames are empty. Flag ad groups missing either match type.

---

### Check 7 — CPC Values

- Broad Match (`bm`) → `max_cpc` must equal `1.0`
- Exact Match (`ex`) → `max_cpc` must equal `1.5`

Use average CPC per ad group (same approach as Rule 12 in the QA PRD): if all keywords in an ad group have the correct CPC, the average will be exact.

```python
cpc_check = df.groupby(['campaign_name', 'ad_group_name', 'ag_mt'])['max_cpc'].mean().reset_index()
cpc_check['expected_cpc'] = cpc_check['ag_mt'].map({'bm': 1.0, 'ex': 1.5})
bad_cpc = cpc_check[cpc_check['max_cpc'] != cpc_check['expected_cpc']]
```

Report: PASS if 0 rows. Flag ad groups with wrong average CPC, showing actual vs expected.

---

## Step 3 — Output QA Report

Print a summary in this format:

```
============================
QA REPORT — <filename>
============================

CHECK 1 — Template Numbers:     PASS / FAIL
  Unexpected: [list]
  Missing:    [list]

CHECK 2 — Subjects:             PASS / FAIL
  eng — Unexpected: [list]
  eng — Missing:    [list]
  spa — Unexpected: [list]
  spa — Missing:    [list]

CHECK 3 — Cluster × Intent:     PASS / FAIL
  Unexpected pairs: [list]
  Missing pairs:    [list]

CHECK 4 — Campaign "-nls":      PASS / FAIL
  Failing campaigns: [list]

CHECK 5 — Campaign Name Format: PASS / FAIL
  Failing campaigns: [list]

CHECK 6 — Both Match Types:     PASS / FAIL
  Missing BM: [ad_group list]
  Missing EX: [ad_group list]

CHECK 7 — CPC Values:           PASS / FAIL
  [campaign | ad_group | actual_avg_cpc | expected_cpc]

============================
OVERALL: X/7 checks passed
============================
```

If a check PASSES, print PASS only (no empty list lines needed).
If a check FAILS, show the first 20 failing rows — note if there are more.
