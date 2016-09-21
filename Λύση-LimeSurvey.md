###To LimeSurvey είναι ένα open source εργαλείο γραμμένο σε php/mysql για δημιουργία ερωτηματολογίων.


####Δυνατότητες που λειτουργούν και μας καλύπτουν:
- Δημιουργεί link πχ http://forms.minedu.cu.cc/limesurvey/index.php/262496 για κάθε έρευνα
- Επεξεργασία δικαιωμάτων χρήστη για συγκεκριμένη έρευνας(για τον formcreator/υπάλληλο της υπηρεσίας)
- Μαζική εισαγωγή συμμετεχόντων (csv,LDAP κτλ) και αποστολή κωδικού στα μαιλ τους (κουπόνι)
- Δεν αφήνει να γίνουν αλλαγές στην φόρμα όταν ξεκινήσει η έρευνα. Ο formcreator μπορεί να κάνει αλλαγές στην φόρμα μέχρι την δημοσιοποίηση της.



####Δυνατότητες:
- Υποστηρίζει plug-ins (δυνατότητες ?)
- copy/paste πολλές επιλογές : Υποστηρίζει δυνατότητα πχ σε drop down να κάνουμε copy/paste επιλογές (δηλαδή έχουμε δυνατότητα να δημιουργήσουμε μια δεύτερη εφαρμογή που θα έχει σκοπό την σύνδεση με τα συστήματα του Υπουργείου και εξαγωγή λίστας αποτελεσμάτων. (issue #1)
- Δυνατότητα δημιουργίας πίνακα **Survey participants** χειροκίνητα, από CSV και από LDAP.
- Δοκιμασμένο -δεν φαίνεται να φτάνει στο End Of Life
- Φάινεται να έχει roles (?)


####Plug-ins:
#####Authentication:
?? Μας καλύπτει;??
https://manual.limesurvey.org/Authentication_plugin_development
-  CAS plugin
-  Authdb Database authentication - this is the default method for all new LimeSurvey installations.info
-  **Authwebserver Webserver authentication** - This one skips the login form, and provides methods for user creation. info
-  **AuthLDAP LDAP** authentication - Adds a custom error message and relies on a user being present in the LimeSurvey database. info


####Να 
- 