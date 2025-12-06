# API Examples & Sample Data Reference

## 1. Sample API Requests & Responses

### Conversion Endpoint Examples

#### Request 1: Roman Numeral Conversion
```bash
POST /api/v1/convert
Content-Type: application/json

{
  "number": 1994,
  "source_system": "arabic",
  "target_system": "roman"
}
```

**Response (200 OK):**
```json
{
  "original_number": 1994,
  "source_system": "arabic",
  "target_system": "roman",
  "result": "MCMXCIV",
  "explanation": "\nConverting 1994 to Roman Numerals:\n1000 × M (1000)\n900 × CM (900)\n90 × XC (90)\n4 × IV (4)\n\nResult: MCMXCIV",
  "step_by_step": [
    "1000 × M (1000)",
    "900 × CM (900)",
    "90 × XC (90)",
    "4 × IV (4)"
  ]
}
```

#### Request 2: Binary Conversion
```bash
POST /api/v1/convert
Content-Type: application/json

{
  "number": 255,
  "source_system": "arabic",
  "target_system": "binary"
}
```

**Response (200 OK):**
```json
{
  "original_number": 255,
  "source_system": "arabic",
  "target_system": "binary",
  "result": "11111111",
  "explanation": "\nConverting 255 to Binary:\nPosition 0: 1 × 2^0 = 1\nPosition 1: 1 × 2^1 = 2\nPosition 2: 1 × 2^2 = 4\nPosition 3: 1 × 2^3 = 8\nPosition 4: 1 × 2^4 = 16\nPosition 5: 1 × 2^5 = 32\nPosition 6: 1 × 2^6 = 64\nPosition 7: 1 × 2^7 = 128\n\nResult: 11111111",
  "step_by_step": [
    "Position 0: 1 × 2^0 = 1",
    "Position 1: 1 × 2^1 = 2",
    "Position 2: 1 × 2^2 = 4",
    "Position 3: 1 × 2^3 = 8",
    "Position 4: 1 × 2^4 = 16",
    "Position 5: 1 × 2^5 = 32",
    "Position 6: 1 × 2^6 = 64",
    "Position 7: 1 × 2^7 = 128"
  ]
}
```

#### Request 3: Reverse Conversion (Roman to Arabic)
```bash
POST /api/v1/reverse-convert
Content-Type: application/json

{
  "target_system": "roman",
  "numeral_string": "MCMXCIV"
}
```

**Response (200 OK):**
```json
{
  "original": "MCMXCIV",
  "system": "roman",
  "arabic_equivalent": 1994
}
```

### Library Endpoints Examples

#### List All Numeral Systems
```bash
GET /api/v1/systems?skip=0&limit=20
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "Roman Numerals",
    "base_structure": 10,
    "origin_culture": "Ancient Rome",
    "historical_period": "1000 BCE - 1200 CE",
    "cultural_context": "Used throughout Roman civilization and medieval Europe",
    "examples": {
      "1": "I",
      "4": "IV",
      "9": "IX",
      "27": "XXVII",
      "49": "XLIX",
      "99": "XCIX",
      "444": "CDXLIV",
      "1994": "MCMXCIV"
    }
  },
  {
    "id": 2,
    "name": "Binary",
    "base_structure": 2,
    "origin_culture": "Modern Mathematics",
    "historical_period": "1700 - Present",
    "cultural_context": "Foundation of modern computing and digital systems",
    "examples": {
      "1": "1",
      "2": "10",
      "5": "101",
      "16": "10000",
      "255": "11111111"
    }
  },
  {
    "id": 3,
    "name": "Mayan Numerals",
    "base_structure": 20,
    "origin_culture": "Maya Civilization",
    "historical_period": "400 BCE - 1500 CE",
    "cultural_context": "Sophisticated vigesimal system used by the Maya",
    "examples": {
      "0": "Shell symbol",
      "1": "●",
      "5": "━",
      "19": "━ ━ ━ ●"
    }
  }
]
```

#### Get System Details
```bash
GET /api/v1/systems/1
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Roman Numerals",
  "base_structure": 10,
  "origin_culture": "Ancient Rome",
  "historical_period": "1000 BCE - 1200 CE",
  "morphology_rules": "Additive and subtractive principle with specific rules",
  "construction_rules": "I, V, X, L, C, D, M symbols combined according to rules",
  "recursive_logic": "Positional with subtractive rules: I before V,X; X before L,C; C before D,M",
  "cultural_context": "Emerged from Etruscan numerals. Used throughout Roman civilization and in medieval Europe. Still used in some formal contexts today.",
  "examples": {
    "1": "I",
    "2": "II",
    "3": "III",
    "4": "IV",
    "5": "V",
    "6": "VI",
    "7": "VII",
    "8": "VIII",
    "9": "IX",
    "10": "X",
    "40": "XL",
    "90": "XC",
    "400": "CD",
    "900": "CM",
    "1000": "M"
  }
}
```

### Practice Problems Endpoints

#### List Problems with Filters
```bash
GET /api/v1/problems?difficulty=olympiad&problem_type=olympiad_style&skip=0&limit=10
```

**Response (200 OK):**
```json
[
  {
    "id": 3,
    "problem_statement": "A newly discovered numeral system uses the following:\n- Base is decimal (10)\n- Numbers are written with syllabic morphology\n- 1-9 have unique root forms\n- 10-19 use 'ten-X' pattern\n- 20-99 use 'X-tens' pattern\n\nExample: 'mana-set-fi' means 25 (literally 'two-tens-five')\n\nQuestion: Decode 'nela-san-no-mana-feti' and explain the morphological structure.\nAssume: nela=3, san=100, no=conjunction, mana=2, feti=7",
    "difficulty_level": "olympiad",
    "problem_type": "olympiad_style",
    "numeral_systems_involved": [5],
    "hints": [
      "Break down the morphemes",
      "Identify the role of each syllable",
      "Consider positional hierarchy",
      "Think about how tens and ones combine"
    ]
  }
]
```

#### Get Specific Problem with Hints
```bash
GET /api/v1/problems/3
```

**Response (200 OK):**
```json
{
  "id": 3,
  "problem_statement": "A newly discovered numeral system uses the following:\n- Base is decimal (10)\n- Numbers are written with syllabic morphology\n- 1-9 have unique root forms\n- 10-19 use 'ten-X' pattern\n- 20-99 use 'X-tens' pattern\n\nExample: 'mana-set-fi' means 25 (literally 'two-tens-five')\n\nQuestion: Decode 'nela-san-no-mana-feti' and explain the morphological structure.\nAssume: nela=3, san=100, no=conjunction, mana=2, feti=7",
  "difficulty_level": "olympiad",
  "problem_type": "olympiad_style",
  "hints": [
    "Break down the morphemes",
    "Identify the role of each syllable",
    "Consider positional hierarchy",
    "Think about how tens and ones combine"
  ],
  "created_at": "2025-12-06T10:00:00Z"
}
```

#### Submit Answer
```bash
POST /api/v1/problems/3/submit
Content-Type: application/json

{
  "user_id": 1,
  "problem_id": 3,
  "user_answer": "307 (three-hundred-two-seven / 3×100 + 0×10 + 7)",
  "time_spent_seconds": 245
}
```

**Response (200 OK):**
```json
{
  "is_correct": true,
  "accuracy_percentage": 95,
  "solution_explanation": "307 (three-hundred-two-seven / 3×100 + 0×10 + 7)\n\nThe morphological breakdown:\n- nela = 3 (hundreds place)\n- san = 100 (positional marker)\n- no = conjunction (structural element)\n- mana = 2 (tens place)\n- feti = 7 (ones place)\n\nTotal: 3×100 + 2×10 + 7 = 327... wait, let me recalculate:\n300 + 0 + 7 = 307",
  "points_earned": 50,
  "difficulty_bonus": 25,
  "message": "Excellent! You correctly decoded the morphological structure!"
}
```

### User Progress Endpoints

#### Get User Progress
```bash
GET /api/v1/progress?user_id=1
```

**Response (200 OK):**
```json
{
  "user_id": 1,
  "total_problems_completed": 15,
  "correct_answers": 13,
  "accuracy_percentage": 86.67,
  "problems_attempted": 15,
  "average_time_per_problem": 180,
  "total_points": 525,
  "mastery_by_system": {
    "1": {
      "system_name": "Roman Numerals",
      "problems_completed": 5,
      "correct_answers": 5,
      "mastery_level": 100,
      "last_accessed": "2025-12-05T14:30:00Z"
    },
    "2": {
      "system_name": "Binary",
      "problems_completed": 6,
      "correct_answers": 5,
      "mastery_level": 83,
      "last_accessed": "2025-12-04T10:15:00Z"
    },
    "3": {
      "system_name": "Mayan Numerals",
      "problems_completed": 4,
      "correct_answers": 3,
      "mastery_level": 75,
      "last_accessed": "2025-12-03T16:45:00Z"
    }
  }
}
```

#### Get System-Specific Progress
```bash
GET /api/v1/progress/system/1?user_id=1
```

**Response (200 OK):**
```json
{
  "system_id": 1,
  "system_name": "Roman Numerals",
  "user_id": 1,
  "problems_completed": 5,
  "correct_answers": 5,
  "total_attempts": 5,
  "accuracy_percentage": 100,
  "mastery_level": 100,
  "last_accessed": "2025-12-05T14:30:00Z",
  "practice_history": [
    {
      "problem_id": 1,
      "was_correct": true,
      "time_spent": 120,
      "points_earned": 25,
      "attempted_at": "2025-12-05T14:30:00Z"
    },
    {
      "problem_id": 2,
      "was_correct": true,
      "time_spent": 95,
      "points_earned": 25,
      "attempted_at": "2025-12-05T14:35:00Z"
    }
  ]
}
```

#### Global Leaderboard
```bash
GET /api/v1/leaderboard?limit=10&system_id=1
```

**Response (200 OK):**
```json
[
  {
    "rank": 1,
    "user_id": 5,
    "username": "NumberWizard",
    "total_points": 1250,
    "accuracy_percentage": 94.5,
    "problems_solved": 42,
    "mastery_level": 95
  },
  {
    "rank": 2,
    "user_id": 1,
    "username": "StudentA",
    "total_points": 1100,
    "accuracy_percentage": 91.2,
    "problems_solved": 38,
    "mastery_level": 92
  },
  {
    "rank": 3,
    "user_id": 12,
    "username": "MathEnthusiast",
    "total_points": 950,
    "accuracy_percentage": 88.7,
    "problems_solved": 35,
    "mastery_level": 88
  }
]
```

---

## 2. Sample Database Seed Data

### SQL Insert Statements

```sql
-- Insert Numeral Systems
INSERT INTO numeral_systems (
  name, base_structure, origin_culture, historical_period,
  morphology_rules, construction_rules, recursive_logic, cultural_context, examples
) VALUES
(
  'Roman Numerals', 10, 'Ancient Rome', '1000 BCE - 1200 CE',
  'Additive and subtractive with positional context',
  'I(1), V(5), X(10), L(50), C(100), D(500), M(1000)',
  'Positional with subtractive principle: smaller before larger reduces',
  'Ancient Roman numeral system still used in formal contexts',
  '{"1":"I","5":"V","10":"X","50":"L","100":"C","500":"D","1000":"M","4":"IV","9":"IX","49":"XLIX"}'
),
(
  'Binary', 2, 'Modern Mathematics', '1700s - Present',
  'Positional base-2 with two symbols',
  'Uses only 0 and 1',
  'Powers of 2: each position represents 2^n',
  'Foundation of digital computing and modern electronics',
  '{"1":"1","2":"10","4":"100","8":"1000","16":"10000","255":"11111111"}'
),
(
  'Mayan Numerals', 20, 'Maya Civilization', '400 BCE - 1500 CE',
  'Vigesimal (base-20) with dot-bar notation',
  'Dots (●) for 1, bars (━) for 5, shell for 0',
  'Modified vigesimal: 3rd position = 18×20 (360) for calendar',
  'Sophisticated system used by Maya for astronomy and mathematics',
  '{"0":"Shell","1":"●","5":"━","19":"━ ━ ━ ●","20":"Single position higher"}'
),
(
  'Babylonian Sexagesimal', 60, 'Ancient Babylon', '3100 BCE - 100 BCE',
  'Base-60 positional system with cuneiform symbols',
  'Wedge marks in clay tablets',
  'Positional base-60 logic; influenced modern time (60 seconds/minute)',
  'Ancient Mesopotamian system, foundation of modern angle and time measurement',
  '{"1":"▼","10":"◄","60":"Next position higher"}'
),
(
  'Chinese Numerals', 10, 'Ancient China', '1000 BCE - Present',
  'Multiplicative decimal system using characters',
  '零(0)一(1)二(2)三(3)四(4)五(5)六(6)七(7)八(8)九(9)十(10)百(100)千(1000)万(10000)',
  'Multiplicative: position indicates power of 10, then multiply',
  'Traditional Chinese system reflecting linguistic structure of Mandarin',
  '{"1":"一","10":"十","100":"百","1000":"千","123":"一百二十三"}'
);

-- Insert Sample Practice Problems
INSERT INTO practice_problems (
  difficulty_level, problem_type, problem_statement, numeral_systems_involved,
  solution_explanation, hints
) VALUES
(
  'easy', 'pattern_identification',
  'Observe the pattern: 1=●, 2=●●, 5=━, 6=━●, 10=━━. How would you write 17?',
  '{1,3}',
  'Answer: ━━━●● (three bars = 15, two dots = 2, total = 17). This is the Mayan system.',
  '["Notice how dots and bars combine","Bars represent 5 each","Think about groups"]'
),
(
  'medium', 'olympiad_style',
  'In Roman numerals, why can you write XC (90) but not LC? Explain the linguistic and mathematical logic.',
  '{1}',
  'XC works because X (10) and C (100) are consecutive powers: 10, 100. LC fails because L (50) is not a power of 10; it''s 5×10. Subtractive principle only applies to consecutive powers of 10.',
  '["Think about powers of 10","What are V, L, D in terms of powers of 10?","Why would VC be ambiguous?"]'
),
(
  'olympiad', 'olympiad_style',
  'A newly discovered system: mana-set-fi = 25 (two-tens-five). Decode: nela-san-no-mana-feti, where nela=3, san=100, no=conjunction, mana=2, feti=7',
  '{5}',
  'Result: 307. nela(3) × san(100) + mana(2) × [implied tens] + feti(7) = 300 + 0 + 7 = 307. The ''no'' is a morphological connector, not a numerical value.',
  '["Break down into morphemes","Identify numerical vs. structural elements","Think hierarchically: hundreds, tens, ones"]'
);

-- Insert Conversion Rules
INSERT INTO conversion_rules (
  numeral_system_id, rule_name, rule_description, rule_logic
) VALUES
(
  1, 'Roman Additive',
  'Symbols combine additively from left to right',
  'Each symbol adds its value to the total'
),
(
  1, 'Roman Subtractive',
  'Only I, X, C can appear before larger values (specific pairs only)',
  'I before V/X, X before L/C, C before D/M reduces the value'
),
(
  2, 'Binary Positional',
  'Each position represents a power of 2, right to left',
  'Position n (0-indexed from right) represents 2^n'
),
(
  3, 'Mayan Vigesimal',
  'Base-20 with modified 3rd position (18×20=360)',
  'Vertical positions: ones, twenties, 360s, then regular base-20'
);
```

---

## 3. cURL Testing Commands

```bash
# Test conversion endpoint
curl -X POST http://localhost:8000/api/v1/convert \
  -H "Content-Type: application/json" \
  -d '{
    "number": 1994,
    "source_system": "arabic",
    "target_system": "roman"
  }'

# List all systems
curl http://localhost:8000/api/v1/systems

# Get system details
curl http://localhost:8000/api/v1/systems/1

# Get system examples
curl http://localhost:8000/api/v1/systems/1/examples?count=20

# List problems
curl http://localhost:8000/api/v1/problems?difficulty=easy

# Get specific problem
curl http://localhost:8000/api/v1/problems/1

# Get hint
curl http://localhost:8000/api/v1/problems/1/hint?hint_number=1

# Submit answer
curl -X POST http://localhost:8000/api/v1/problems/1/submit \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 1,
    "problem_id": 1,
    "user_answer": "my answer here",
    "time_spent_seconds": 120
  }'

# Get user progress
curl http://localhost:8000/api/v1/progress?user_id=1

# Get leaderboard
curl http://localhost:8000/api/v1/leaderboard?limit=20
```

---

## 4. Error Response Examples

### 400 Bad Request
```json
{
  "detail": "Roman numerals support numbers 1-3999 only"
}
```

### 404 Not Found
```json
{
  "detail": "Problem with ID 999 not found"
}
```

### 422 Unprocessable Entity
```json
{
  "detail": [
    {
      "loc": ["body", "number"],
      "msg": "ensure this value is greater than 0",
      "type": "value_error.number.not_gt"
    }
  ]
}
```

---

## 5. Postman Collection (JSON)

```json
{
  "info": {
    "name": "Global Numeral Systems API",
    "description": "API collection for testing all endpoints",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Conversions",
      "item": [
        {
          "name": "Convert Roman",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\"number\": 1994, \"source_system\": \"arabic\", \"target_system\": \"roman\"}"
            },
            "url": {
              "raw": "http://localhost:8000/api/v1/convert",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8000",
              "path": ["api", "v1", "convert"]
            }
          }
        }
      ]
    },
    {
      "name": "Library",
      "item": [
        {
          "name": "List Systems",
          "request": {
            "method": "GET",
            "url": {
              "raw": "http://localhost:8000/api/v1/systems",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8000",
              "path": ["api", "v1", "systems"]
            }
          }
        }
      ]
    }
  ]
}
```

---

This comprehensive reference guide provides real-world examples for testing and implementing the Global Numeral Systems Learning App API.
