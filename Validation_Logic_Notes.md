# Validation Logic Notes

## Overview

This document outlines the validation checks and logic applied to identify discrepancies in the clinical dataset. These checks simulate real-world edit checks used in clinical data management systems.

---

## 1. Age vs DOB Validation

### Logic:

Entered age should match calculated age based on DOB and Visit Date.

### Formula:

=DATEDIF(DOB, Visit Date, "Y")

### Check:

=IF(Entered Age = Calculated Age, "OK", "Mismatch")

---

## 2. Visit Sequence Validation

### Logic:

Visit 2 date should always be after Visit 1 date.

### Check:

If Visit 2 Date < Visit 1 Date → Flag as error

---

## 3. Missing Data Check

### Logic:

Mandatory fields (e.g., Hemoglobin) should not be blank.

### Formula:

=IF(Cell="", "Missing", "OK")

---

## 4. Out-of-Range Value Check

### Logic:

Values outside physiological range should be flagged.

Examples:

* Weight < 30 kg or > 200 kg
* Hemoglobin > 18 g/dL or < 5 g/dL

### Check:

If value outside expected range → Flag as "Out of Range"

---

## 5. Gender vs Pregnancy Validation

### Logic:

Pregnancy is applicable only for female subjects.

### Formula:

=IF(AND(Gender="M", Pregnancy="Yes"), "Error", "OK")

---

## 6. AE vs AE Start Date Validation

### Logic:

* If AE = Yes → AE Start Date must be present
* If AE = No → AE Start Date should be blank

### Formula:

=IF(AND(AE="Yes", AE Date=""), "Error",
IF(AND(AE="No", AE Date<>""), "Error", "OK"))

---

## 7. Temporal Validation (AE Date vs Visit Date)

### Logic:

AE Start Date should not be before Visit Date.

### Check:

If AE Date < Visit Date → Flag as error

---

## 8. Study Timeline Validation

### Logic:

AE Start Date should not occur before study start (Visit 1).

### Check:

If AE Date < Visit 1 Date → Flag as error

---

## 9. Duplicate Record Check

### Logic:

Same Subject ID + Visit should not repeat.

### Formula:

=COUNTIFS(Subject ID, Subject ID, Visit, Visit)

If count > 1 → Duplicate

---

## 10. Cross-Visit Consistency Check

### Logic:

Values like Age should remain consistent across visits.

### Check:

If Age differs between visits → Flag as inconsistency

---

## Conclusion

These validation checks replicate core clinical data management principles including data consistency, completeness, and logical accuracy, similar to validation rules implemented in EDC systems.
