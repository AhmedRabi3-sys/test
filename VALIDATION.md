# MyFinance 360 AI 0.10.9 — source update validation

Base: the previously delivered MyFinance360AI-Android-Source-0.10.8.zip. Original archive retained unchanged. Version code 26 / version name 0.10.9.

## Verified in the present environment
- `tools/run-sms-diagnostics-smoke.sh`: PASS. Kotlin/JVM compiled the new structural exporter and executed synthetic samples. Valid JSON checked by Python; ten sample candidates produced four included notices, six exclusions and three distinct templates. Tests cover grouped patterns, masked amounts/card/account/date/time values, private text, Arabic numerals, adjacent SAR values, no-currency explicit amount fields, URL/email suppression, custom sender masking, OTP and control-character variants, JSON escaping and empty results.
- `tools/validation/check_migration_9_10.py`: PASS (existing SQLite fixture, six prior table rows retained). No new Room migration in 0.10.9.
- No change to application ID, database entities, database version, backup code, financial ledger or Android manifest. No new permissions. Full Android/Room runtime behavior has NOT been tested.

## Not verified / build blockers
- `./gradlew --offline testDebugUnitTest assembleDebug` failed before project compilation: wrapper needs Gradle 8.9, network DNS cannot resolve services.gradle.org. Android SDK 35/build-tools and the retained signing keystore are not available in this environment.
- No 0.10.9 APK was produced. Compose integration, SMS provider access, Android permission flow, Room transaction/retry path and on-device installation still require a full Android build and tests. The four new Gradle/JUnit test methods are provided but were not executed by Gradle.
- The 0.10.8 APK is unchanged and must not be relabeled as 0.10.9. For an in-place update, build with the retained original debug signing key; verify the certificate against the 0.10.8 APK before installing.

## Privacy / coverage
- Diagnostics are read-only. Pending samples and optionally unmatched historical bank messages are processed on-device. No raw message text, sender identifier, actual financial values, transaction dates or IDs are written to the diagnostic JSON. Known public bank names, fixed vocabulary, punctuation, number-width placeholders and counts are kept. Non-allowlisted words are replaced with <TEXT>; thus a novel field label may be lost. Security/verification and marketing messages are conservatively excluded. Review the entire preview before saving; the result is not encrypted and must be manually shared. A report is not an account backup or a file for transaction import.
- Historical scan is limited to known/registered sender identities and messages with financial cues plus digits and a currency or explicit amount label. It skips recognized templates, previously resolved/ignored records and duplicate review IDs. It does not discover every financial sender or every possible new SMS format. Counts refer to the candidate notices passed to the collector, not the entire inbox.
- The existing local rule-learning system remains in place; retry now allows a queued fallback message to use a previously confirmed compatible rule and atomically marks the existing review row resolved. This path is source-level only until Android tests are run. Prior manually confirmed history is not bulk rewritten.
