# Context:

### *_FestivalContext.js_*: 
pass and set the current festival basic informations (_id_, _strapiId_ and _title_)  in order to display the correct festival on the Festival page.

### *_LanguageContext.js_*: 
pass the language informations to switch between french and english.

### *_LanguageProvider.js_*: 
set three variables/function to deal with the languages (_language_, _LANG_ and _checkEnContext_) and the cookie to save the selection. _LANG_ adds "_en" to some variable names (mostly static,  hardcoded translation). _language_ as two values "en" of "fr. _checkEnContext_ verifies if an english version exists or in case of undefined or null, displays the french version instead.