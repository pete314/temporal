## 2026-04-20 - Fast Path for Regex Replacements
**Learning:** Go's `regexp.ReplaceAllStringFunc` is computationally expensive due to closure and allocation overhead. In highly utilized parsing paths like `timestamp.ParseDuration`, running this unconditionally for every input, even when the pattern (like a custom "d" unit) doesn't exist, causes unnecessary performance degradation.
**Action:** Always consider using simple string operations (like `strings.Contains`) as a fast-path guard before executing expensive regular expressions on hot paths.
