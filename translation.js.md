Implement the i18n standard and is in charge of translating the strings on the page based on a specified language.

The JavaScript-file for translation is included on all html pages. The file contains the object tFuncs which includes the functions used by the rest of the code. 

### tFuncs.i18ninit(callback)
This function is used to initialize i18next and add strings to html pages. The call to i18ninit() is asynkront so the function takes a callback as an argument. The callback should include all code that uses translatable strings, i.e. all code that adds string to the page and all code that generates html elements with text.

Example code used to add a string to an html element, using i18next and jQuery:
$(selector).text(i18next.t(path));

selector: An jQuery-selector to find the correct element.
path: Path to the correct value in translation.json

For example, to add “string2” to the body-taggen you would run: 
$(‘body’).text(i18next.t(‘page1.key2’));
### tFuncs.changeLng(newLng)
This function is used to change language. The parameter newLng is a string that specifies the new language, i.e. the name the correct folder in /locales (which should be for example “en” or “sv”). This function also changes the value of lang in the tag <head lang=””>  to the new correct value.

