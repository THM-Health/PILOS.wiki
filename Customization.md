# General info
Currently it is possible to adjust the images and locales of the application. After adding the customized files the following command must be run
to rebuild the application and apply the customizations:
```bash
npm run ENVIRONMENT (e.g. dev or prod)
```
The folders for the customization files are ignored by git and doesn't gets overwritten by pulling a new release.

# Images
To customize the images of the applications (e.g. logo) put the custom image with same name as the original image under the path `resources/custom/images`.

# Locales
To customize the locales put a JavaScript file in the following folder `resources/custom/js` which makes the wanted adjustments, for example:
```javascript
import i18n from '../../js/i18n'

i18n.mergeLocaleMessage('en', {
  auth: {
    ldap: {
      usernameHelp: 'Test',
    }
  }
})
```

It is also possible to adjust the available locales that can be selected by the user by setting the environment variable `MIX_AVAILABLE_LOCALES` in your `.env` file. By default all locales for which a localization file exists can be selected.