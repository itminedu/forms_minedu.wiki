Χρήση Drupal v7 με webforms plugin (το webforms plugin για το drupal v8 ετοιμάζεται ακόμα)

https://www.drupal.org/project/webform
https://www.drupal.org/node/1526208

###1. ΥΠΟΣΤΗΡΙΖΕΙ (ήδη):
* 1.1.  Μπορούμε να ορίσουμε τα δικαιώματα στον υπάλληλο/form editor όπως θέλουμε (πχ create new form ή μόνο επεξεργασία της φόρμας που έχει δημιουργήσει ο form admin(Ηλεκτρ. Διακυβ. )
* 1.2.  Loop questions/answers (πχ. πόσα παιδιά και τα ονόματα τους) Το 7 υποστηρίζει το buggy Webform Multiple plugin https://ftp.drupal.org/files/projects/wfm-7.x-1.x-dev.tar.gz (Στο 7 είναι buggy στο 8 υποστηρίζεται). ΠΡΟΣΟΧΗ: στο excel export δεν δείχνει τις πολλαπλές απαντήσεις. Δείχνει ΜΟΝΟ την πρώτη!!!
* 1.3.  CAS authentication ja-sig (έχει ήδη CAS module) ?
* 1.4.  Πολλαπλες επιλογες (RadioButtons,DropDown,...) με copy/paste (ένα ζευγάρι key|value ανα σειρά) 
* 1.5.  Custom name στα link για κάθε έρευνα (πχ αντι για forms.minedu.gov.gr/node/1212 --> forms.minedu.gov.gr/ereyna_gia_ergastiria2016
* 1.6.  Επιτρέπει στον χρήστη να κάνει αλλαγές σε φόρμα που έχει υποβάλλει. (Με ποιά επιλογή το κάνουμε ON/OFF)

####2. ΝΑ ΔΙΕΡΕΥΝΗΘΕΙ : 
* 2.1. Multiple Participants μέ copy/paste λίστας ή με εισαγωγή από csv/xls.LDAP (???) Υποστηρίζει restrict ανα ρόλο -Να εξετάσουμε εαν επιτρέπει μαζική αποστολή κωδικού... (Επέκταση που υποστηρίζει ΜΟΝΟ δημιουργία invitation passwords-πρέπει  να προσθέσω και μαζικά εμαιλ : https://www.drupal.org/project/webform_invitation)
* 2.2. Δυνατότητες εξαγωγής αποτελεσμάτων (JSON (?), excel(υποστηρίζεται) ,csv(υποστηρίζεται), άλλες μορφές)[Σημείωση: να γίνει ξεχωριστός έλεγχος για την εξαγωγή όταν γίνεται χρήση του WFM WebformsMultiple plug-in)
* 2.3. Τρόπος αποθήκευσης στην βάση σε σχέση με το limesurvey(αν αρκεί για μεγάλο όγκο)
* 3.3. Δυναμικό γέμισμα combo-box (από άλλο σύστημα -πχ ονόματα σχολείων μέσω JSON) (χαμηλή προτεραιότητα)
* 3.4. Αν υπάρχει Plugin που να συμπληρώνει αυτόματα το "Form Key" εαν είναι σε ξένη γλώσσα (το κάνει ήδη αλλά μονο για λατινικούς χαρακτήρες - μάλλον πρέπει να γίνει ένας απλός greek-2-greeklish converter.

####NOTES:
* How to assign “Edit” permission per Webform? [closed]
 (http://drupal.stackexchange.com/questions/108565/how-to-assign-edit-permission-per-webform#108570)
It actually can be done by "Enable per content node access control settings", which is under "Structure > Content types > Edit Webform > Access Control".