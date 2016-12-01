|Θέλω να ξεχωρίσω :                                     |Μέλος ΠΣΔ|Συγκεκρι μένο άτομο/ υπηρεσία|Μέλη εκτός ΠΣΔ|tracking|Ομάδα ατόμων (ΠΣΔ mail list)|Περιορισμός αριθμού καταχωρήσεων|
|:-------------------------------------------|:--------|:---------|:--------|:-----|:---------|:---------|
| * Webforms Auth module (Master Password) (1)|      |            |   NΑΙ     |   | NΑΙ(5) ||
| * Submission access (2)  |   NΑΙ   |            |        |   |         ||
| * Webforms Participants module(3)|      |NΑΙ|NΑΙ|NΑΙ |||
| * Per user submission limit (4)|      |            |        |   |         |NΑΙ|
| * Unique Πεδίο με προεπιλεγμένη τιμή (χ) |      |            |        |   |         |Ν|
| * |      |            |        |   |         ||

(1) Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings > Protect this form :
Ορίζουμε έναν κεντρικό κωδικό για την **συγκεκριμένη φόρμα** Webforms Auth module (Master Password)

(2)   Φόρμα δημόσια ή μόνο για μέλη του ΠΣΔ : Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings > Submission access/Ρόλοι που θα μπορούν να υποβάλλουν αυτό το webform   (απαιτεί το Login CAS + Assign role) .πιστοποιημένος χρήστης: οποιοςδήποτε χρήστης έχει κάνει είσοδο στο σύστημα. ανώνυμος χρήστης: απλός επισκέπτης/guest

(3) Webform participants: Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> Participants Settings για ενεργοποίηση. Έπειτα : συγκεκριμένη φόρμα > Webforms>participants-codes Participants Reminder Mail : απο εδώ δίνουμε μια λίστα με τα μαιλ (paste) των participants που θελουμε να συμπληρώσουν την φόρμα πατάμε το κουμπί "generate". Θα δημιουργηθεί ένας κωδικός/token ανά email.
Έπειτα : συγκεκριμένη φόρμα > Webforms>Participants Reminder Mail : Εδώ μπορούμε να δούμε ποια email έχουν κάνει είσοδο στο σύστημα μας. Το κουμπί "αποστολή reminder email" θα στείλει μαιλ σε όλους τους συμμετέχοντες που ΔΕΝ συμπλήρωσαν την φόρμα (στήλη used?=όχι)..

(4) Όριο υποβολών/submit ανα χρήστη - Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings >Per user submission limit : Limit the number of submissions per user. A user is identified by their user login if logged-in, or by their IP Address and Cookie if anonymous. Use of cookies may be modified in the global Webform settings.

(5) Ομάδα ατόμων : μπορούμε με χρήση mailing list να στείλουμε τον κεντρικό κωδικό σε συγκεκριμένη ομάδα αποδεκτών. Πχ στέλνουμε μαιλ στο gym@sch.gr σε όλα τα γυμνάσια με τον master password. Η δυνατότητα αυτή δεν μπορεί να χρησιμοποιηθει για να κάνουμε tracking το ποιοι ΔΕΝ συμπλήρωσαν την φόρμα.

(χ) Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> Επιλέγετε : Προσθήκη πεδίου με webform>συστατικά φόρμας>"Πεδίο"> προεπιλεγμένη τιμή [current-user:cas:name] >Unique : Εξασφαλίζουμε ότι ο χρήστης με το συγκεκριμένο Username δεν θα κάνει δεύτερη καταχώρηση.

Πως λειτουργεί ο περιορισμός Participants: Βπέπουμε από τον παραπάνω πίνακα τις δυνατότητες που θέλουμε και ενεργοποιούμε τις επιλογές αυτές για στην συγκεκριμένη φόρμα.