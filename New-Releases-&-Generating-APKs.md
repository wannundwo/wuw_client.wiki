### Increment Version
Increment the Version in the ``config.xml`` file and in ``www/js/app.js``.

### Normal APK:
``$ ionic browser rm crosswalk``     
``$ ionic build android``  

### Crosswalk APK:
``$ ionic browser add crosswalk ``  
``$ ionic build android ``

### Naming
Name the APK in this schema: ``wuw_vMAJOR.MINOR.PATCH.apk`` and for Crosswalk APKs: ``wuw_crosswalk_vMAJOR.MINOR.PATCH.apk``