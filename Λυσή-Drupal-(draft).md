Χρήση Drupal v7 με webforms plugin (το webforms plugin για το drupal v8 ετοιμάζεται ακόμα)

https://www.drupal.org/project/webform
https://www.drupal.org/node/1526208

###ΥΠΟΣΤΗΡΙΖΕΙ (ήδη):
1. Μπορούμε να ορίσουμε τα δικαιώματα στον υπάλληλο/form editor όπως θέλουμε (πχ create new form ή μόνο επεξεργασία της φόρμας που έχει δημιουργήσει ο form admin(Ηλεκτρ. Διακυβ. )
2. Loop questions/answers (πχ. πόσα παιδιά και τα ονόματα τους) Το 7 υποστηρίζει το buggy Webform Multiple plugin https://ftp.drupal.org/files/projects/wfm-7.x-1.x-dev.tar.gz (Στο 7 είναι buggy στο 8 υποστηρίζεται)
3. CAS authentication ja-sig (έχει ήδη CAS module) ?
4. Πολλαπλες επιλογες (RadioButtons,DropDown,...) με copy/paste (ένα ζευγάρι key|value ανα σειρά) 
5. Custom name στα link για κάθε έρευνα (πχ αντι για forms.minedu.gov.gr/node/1212 --> forms.minedu.gov.gr/ereyna_gia_ergastiria2016
6. Επιτρέπει στον χρήστη να κάνει αλλαγές σε φόρμα που έχει υποβάλλει. (Με ποιά επιλογή το κάνουμε ON/OFF)

####ΝΑ ΔΙΕΡΕΥΝΗΘΕΙ : 
* Multiple Participants μέ copy/paste λίστας ή με εισαγωγή από csv/xls.LDAP (???) Υποστιρίζει ρεστριψτ ανα ρόλο -Να εξετάσουμε εαν επιτρέπει μαζική αποστολή κωδικού... (Επέκταση που υποστιρίζει ΜΟΝΟ δημιουργία invitation passwords-πρέπει  να προσθέσω και μαζικά εμαιλ : https://www.drupal.org/project/webform_invitation)
* Δυνατότητες εξαγωγής αποτελεσμάτων
* Τρόπος αποθήκευσης στην βάση σε σχέση με το limesurvey(αν αρκεί για μεγάλο όγκο)
* Δυναμικό γέμισμα combo-box (χαμηλή προτεραιότητα)


####NOTES:
* How to assign “Edit” permission per Webform? [closed]
 (http://drupal.stackexchange.com/questions/108565/how-to-assign-edit-permission-per-webform#108570)
It actually can be done by "Enable per content node access control settings", which is under "Structure > Content types > Edit Webform > Access Control".