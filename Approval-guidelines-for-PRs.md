Auto-reject

- Spelling errors
- Segue identifiers that do not comply with the standard "toX" (ex. "toProfile", "toDetail")
- Class naming outside of the standard "xVC" (ex. NewsVC, ProfileVC)
- Hardcoded inline STRINGS
- Not using MARK to separate IBActions, delegates and datasources
- Override ATS (App Transport Security) without a *very* good reason
- Non-validated strings
- Excessive or incorrect identation

Debatable

- No associated tests
- Using UserDefaults outside of an specific class. Ideally UserDefaults access should be centralized in only one file.
- Using notifications, unless strictly necessary
- Using IBDesignable (not to be confused IBInspectable). This is due to performance reasons.
