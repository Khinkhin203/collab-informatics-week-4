# Week 4: XML vs JSON comparison

Team members: ___6722011___________________ , __6726066___________________ , ______________________

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: _As attributes on the opening tag, for example `<patient id="P-101" status="critical">`.__
- JSON: _As ordinary key-value pairs inside the patient object, for example `"id": "P-101", "status": "critical"`.__

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: An `<allergies>` element containing one repeated `<allergy>` element per item (`<allergy>penicillin</allergy>`, `<allergy>latex</allergy>`).
- JSON: A single array of strings: `"allergies": ["penicillin", "latex"]`.

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: _912__ characters
- patients.json: _894__ characters
- patients.json minified: __570_ characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

___

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

_JSON needs nothing special: the `&` can be written as it is, as in `"Sepsis & dehydration"`. Inside a JSON string, the characters that must be escaped are the double quote (`\"`), the backslash (`\\`), and control characters such as a new line (`\n`) and tab (`\t`).__

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| Khin Bhone Wai | clinic.patients[0].allergies[1] | "latex" |
| Aung Myat Oo Gyaw | clinic.patients[1].observations[0].value | 118 |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

__We would pick JSON for web apps and APIs, where data is loaded in the browser with `fetch()` and `JSON.parse()`, because it is shorter and arrays are simpler. We would still pick XML when we need attributes, comments, or a strict structure that can be validated with a schema._
