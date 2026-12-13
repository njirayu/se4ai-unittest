# Reflection

Name: Natthakit Jirayuthanyawat

Answer each question in 1–2 sentences.

**1. How many bugs did your tests catch in your first bug hunt, and how many at the end?**

> My first tests caught only 2 of the 11 bugs (bug05 and bug06), because they used one easy input per method. After adding a test for each missed hint, they caught all 11.

**2. Pick one bug your first tests missed. What kind of input did you not think of, and which test did you add to catch it?**

> My first tests missed bug08 because they only checked the result of `divide`, not whether the number it was called on stayed the same afterwards. I added `test_arithmetic_leaves_operands_unchanged`, which calls `add`, `subtract`, `multiply` and `divide` and then checks that both `x` and `y` still hold their original values.
