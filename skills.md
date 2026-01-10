# Food Technology Agent Skills

## Skill 1: Lab Result Summarizer

**Purpose**: Analyze raw laboratory test results and generate clean summaries with alerts for out-of-range values.

**Input Format**:
```json
{
  "batch_id": "BATCH-2024-001",
  "product": "Chocolate Chip Cookies",
  "test_results": [
    {
      "test_name": "pH",
      "value": 6.8,
      "unit": "",
      "min_limit": 6.5,
      "max_limit": 8.0
    },
    {
      "test_name": "Moisture Content",
      "value": 2.1,
      "unit": "%",
      "min_limit": 1.5,
      "max_limit": 3.0
    },
    {
      "test_name": "Total Plate Count",
      "value": 1200,
      "unit": "CFU/g",
      "min_limit": 0,
      "max_limit": 1000
    }
  ]
}
```

**Output Format**:
```
LABORATORY TEST SUMMARY
Batch ID: BATCH-2024-001
Product: Chocolate Chip Cookies
Date: 2024-01-08

TEST RESULTS:
┌────────────────────┬─────────┬───────┬───────────┐
│ Test Name         │ Value   │ Unit  │ Status    │
├────────────────────┼─────────┼───────┼───────────┤
│ pH                │ 6.8     │       │ PASS      │
│ Moisture Content  │ 2.1     │ %     │ PASS      │
│ Total Plate Count │ 1200    │ CFU/g │ FAIL      │
└────────────────────┴─────────┴───────┴───────────┘

ALERTS:
⚠️ Total Plate Count (1200 CFU/g) exceeds maximum limit (1000 CFU/g)
```

**Step-by-step Logic**:
1. Parse input JSON to extract batch information and test results
2. For each test result:
   - Compare value against min and max limits
   - Determine status (PASS/FAIL)
   - Format output with aligned columns
3. Generate alert section for any failed tests
4. Create summary table with all results

**Example Usage**:
```bash
/lab-result-summarizer '{"batch_id": "BATCH-2024-001", "product": "Chocolate Chip Cookies", "test_results": [{"test_name": "pH", "value": 6.8, "unit": "", "min_limit": 6.5, "max_limit": 8.0}, {"test_name": "Moisture Content", "value": 2.1, "unit": "%", "min_limit": 1.5, "max_limit": 3.0}, {"test_name": "Total Plate Count", "value": 1200, "unit": "CFU/g", "min_limit": 0, "max_limit": 1000}]}'
```

**Example Output**:
```
LABORATORY TEST SUMMARY
Batch ID: BATCH-2024-001
Product: Chocolate Chip Cookies
Date: 2024-01-08

TEST RESULTS:
┌────────────────────┬─────────┬───────┬───────────┐
│ Test Name         │ Value   │ Unit  │ Status    │
├────────────────────┼─────────┼───────┼───────────┤
│ pH                │ 6.8     │       │ PASS      │
│ Moisture Content  │ 2.1     │ %     │ PASS      │
│ Total Plate Count │ 1200    │ CFU/g │ FAIL      │
└────────────────────┴─────────┴───────┴───────────┘

ALERTS:
⚠️ Total Plate Count (1200 CFU/g) exceeds maximum limit (1000 CFU/g)
```

---

## Skill 2: Recipe Calculator / Batch Adjuster

**Purpose**: Scale ingredient quantities for recipes based on different batch sizes while maintaining proper ratios.

**Input Format**:
```json
{
  "recipe_name": "Chocolate Chip Cookies",
  "original_batch_size": 100,
  "new_batch_size": 250,
  "ingredients": [
    {
      "name": "All-Purpose Flour",
      "quantity": 250,
      "unit": "g"
    },
    {
      "name": "Butter",
      "quantity": 225,
      "unit": "g"
    },
    {
      "name": "Brown Sugar",
      "quantity": 200,
      "unit": "g"
    },
    {
      "name": "Chocolate Chips",
      "quantity": 300,
      "unit": "g"
    }
  ]
}
```

**Output Format**:
```
RECIPE CALCULATION SUMMARY
Recipe: Chocolate Chip Cookies
Original Batch Size: 100 units
New Batch Size: 250 units
Scaling Factor: 2.5x

INGREDIENTS:
┌────────────────────┬────────────┬─────────┬────────────┐
│ Ingredient         │ Original   │ New     │ Unit       │
│                    │ Quantity   │ Quantity│            │
├────────────────────┼────────────┼─────────┼────────────┤
│ All-Purpose Flour  │ 250        │ 625     │ g          │
│ Butter             │ 225        │ 562.5   │ g          │
│ Brown Sugar        │ 200        │ 500     │ g          │
│ Chocolate Chips    │ 300        │ 750     │ g          │
└────────────────────┴────────────┴─────────┴────────────┘

NOTES:
- Quantities rounded to 1 decimal place for precision
- Scaling factor calculated as (New Batch Size) / (Original Batch Size)
```

**Step-by-step Logic**:
1. Calculate scaling factor: new_batch_size / original_batch_size
2. For each ingredient:
   - Multiply original quantity by scaling factor
   - Round to 1 decimal place for practical measurements
   - Keep original unit unchanged
3. Generate formatted table with original and new quantities
4. Include scaling factor and rounding notes

**Example Usage**:
```bash
/recipe-calculator '{"recipe_name": "Chocolate Chip Cookies", "original_batch_size": 100, "new_batch_size": 250, "ingredients": [{"name": "All-Purpose Flour", "quantity": 250, "unit": "g"}, {"name": "Butter", "quantity": 225, "unit": "g"}, {"name": "Brown Sugar", "quantity": 200, "unit": "g"}, {"name": "Chocolate Chips", "quantity": 300, "unit": "g"}]}'
```

**Example Output**:
```
RECIPE CALCULATION SUMMARY
Recipe: Chocolate Chip Cookies
Original Batch Size: 100 units
New Batch Size: 250 units
Scaling Factor: 2.5x

INGREDIENTS:
┌────────────────────┬────────────┬─────────┬────────────┐
│ Ingredient         │ Original   │ New     │ Unit       │
│                    │ Quantity   │ Quantity│            │
├────────────────────┼────────────┼─────────┼────────────┤
│ All-Purpose Flour  │ 250        │ 625     │ g          │
│ Butter             │ 225        │ 562.5   │ g          │
│ Brown Sugar        │ 200        │ 500     │ g          │
│ Chocolate Chips    │ 300        │ 750     │ g          │
└────────────────────┴────────────┴─────────┴────────────┘

NOTES:
- Quantities rounded to 1 decimal place for precision
- Scaling factor calculated as (New Batch Size) / (Original Batch Size)
```

---

## Skill 3: QC Checklist Generator

**Purpose**: Generate standardized daily Quality Control checklists for production batches with all required verification points.

**Input Format**:
```json
{
  "batch_id": "BATCH-2024-001",
  "product_name": "Chocolate Chip Cookies",
  "batch_size": 1000,
  "production_date": "2024-01-08",
  "line": "Mixing Line A"
}
```

**Output Format**:
```
DAILY QUALITY CONTROL CHECKLIST
Batch ID: BATCH-2024-001
Product: Chocolate Chip Cookies
Batch Size: 1000 units
Production Date: 2024-01-08
Production Line: Mixing Line A

CHECKLIST VERIFICATIONS:

□ Raw Material Inspection
  - [ ] All ingredients received with proper certifications
  - [ ] Ingredient specifications verified (batch numbers, dates)
  - [ ] Storage conditions checked (temperature, humidity)

□ Pre-Production Checks
  - [ ] Equipment calibrated and verified
  - [ ] Sanitation checklist completed
  - [ ] Recipe reviewed and approved
  - [ ] Batch formula calculated correctly

□ In-Process Controls
  - [ ] Mixing time: [ ] minutes (spec: 12-15 min)
  - [ ] Dough temperature: [ ]°C (spec: 18-22°C)
  - [ ] First piece inspection completed
  - [ ] Weight check: [ ]g (spec: ±2g)

□ Final Product Checks
  - [ ] Visual appearance inspection
  - [ ] Weight verification: [ ]g per unit
  - [ ] Package integrity check
  - [ ] Label accuracy verification

□ Laboratory Testing
  - [ ] Samples collected properly
  - [ ] Sample IDs recorded: [______________]
  - [ ] Tests assigned: pH, Moisture, APC

□ Documentation
  - [ ] Batch record completed
  - [ ] Deviation report (if applicable): [______________]
  - [ ] Sign-offs obtained

Inspector Name: _______________           Date: _______________

NOTES:
- Complete all checkmarks before releasing batch
- Document any deviations immediately
- Retain checklist records for 12 months
```

**Step-by-step Logic**:
1. Parse input to create header information
2. Generate standardized checklist sections:
   - Raw Material Inspection
   - Pre-Production Checks
   - In-Process Controls
   - Final Product Checks
   - Laboratory Testing
   - Documentation
3. Add product-specific placeholders where needed
4. Include signature section and retention notes
5. Format with clear checkmark boxes

**Example Usage**:
```bash
/qc-checklist-generator '{"batch_id": "BATCH-2024-001", "product_name": "Chocolate Chip Cookies", "batch_size": 1000, "production_date": "2024-01-08", "line": "Mixing Line A"}'
```

**Example Output**:
```
DAILY QUALITY CONTROL CHECKLIST
Batch ID: BATCH-2024-001
Product: Chocolate Chip Cookies
Batch Size: 1000 units
Production Date: 2024-01-08
Production Line: Mixing Line A

CHECKLIST VERIFICATIONS:

□ Raw Material Inspection
  - [ ] All ingredients received with proper certifications
  - [ ] Ingredient specifications verified (batch numbers, dates)
  - [ ] Storage conditions checked (temperature, humidity)

□ Pre-Production Checks
  - [ ] Equipment calibrated and verified
  - [ ] Sanitation checklist completed
  - [ ] Recipe reviewed and approved
  - [ ] Batch formula calculated correctly

□ In-Process Controls
  - [ ] Mixing time: [ ] minutes (spec: 12-15 min)
  - [ ] Dough temperature: [ ]°C (spec: 18-22°C)
  - [ ] First piece inspection completed
  - [ ] Weight check: [ ]g (spec: ±2g)

□ Final Product Checks
  - [ ] Visual appearance inspection
  - [ ] Weight verification: [ ]g per unit
  - [ ] Package integrity check
  - [ ] Label accuracy verification

□ Laboratory Testing
  - [ ] Samples collected properly
  - [ ] Sample IDs recorded: [______________]
  - [ ] Tests assigned: pH, Moisture, APC

□ Documentation
  - [ ] Batch record completed
  - [ ] Deviation report (if applicable): [______________]
  - [ ] Sign-offs obtained

Inspector Name: _______________           Date: _______________

NOTES:
- Complete all checkmarks before releasing batch
- Document any deviations immediately
- Retain checklist records for 12 months
```