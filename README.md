EnvLinux is a fictional Linux distribution that I am working on to make public and working.
EnvLinux will be rolling release and versions will be formatted in number1.number2-year like right now when I am typing this it is 2026 so an update in 2032 would be -6.
The first 2 numbers in the versioning format EnvLinux will use will mean month.per for example the 7th release in December 2032 will be 12.7-6.
Currently (November 23 2026) EnvLinux is still just a concept.

## Versioning

**Tetragon4** follows a rolling release model using a custom Calendar Versioning (CalVer) format:

`M.R-Y[tag]`

### Format Breakdown
* **`M` (Month):** The calendar month of the release (`1`–`12`).
* **`R` (Release):** The sequential release number within that month (starts at `1`).
* **`Y` (Project Year):** How many years since the project launched in 2024 (rounded down).

*Example:* `12.1-2` is the **1st** release in **December** during **Project Year 2**.

---

### Release Tags
When a release isn't a standard rolling cut, a single-letter suffix indicates its stage or branch:

| Tag | Meaning | Example | Description |
| :--- | :--- | :--- | :--- |
| *(none)* | **Rolling / Stable** | `3.5-7` | Standard rolling release ready for general use. |
| **`t`** | **Testing** | `3.5-7t` | Early experimental build for complex new features; expect rough edges. |
| **`b`** | **Beta** | `3.5-7b` | Feature-complete build undergoing final bug fixes before release. |
| **`l`** | **Legacy Improved** | `1.2-1l-7` | Backported fix or improvement applied to an older baseline (`1.2-1`) during a later project year (`-7`). |
