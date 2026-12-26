# Password Strength Analyzer

A real-time password strength analyzer in a single HTML file.

**Live demo:** https://surajguptacyber.github.io/Password-Strength-Analyzer/

## Features
- Checks length and character mix
- Regex rules for repeats, sequences and common words
- Character-set entropy and pattern-adjusted estimate
- Estimated time to crack
- Secure random password generator
- Optional breach check using Have I Been Pwned

## How to use
Open the live demo, or download `index.html` and open it in a browser.

## Privacy
Strength analysis runs in your browser. The optional breach check sends only
the first 5 characters of the password's SHA-1 hash to Have I Been Pwned.

## Technologies
HTML, CSS, JavaScript and [zxcvbn](https://github.com/dropbox/zxcvbn) (MIT License)

## Limitations
Ratings are estimates. A high score or a "not found" result does not guarantee
that a password is safe.

## Author
Suraj Gupta ([@surajguptacyber](https://github.com/surajguptacyber))
