Ο Παρακάτω πίνακας μπορεί να βοηθήσει στην επιλογή δυνατοτήτων των forms ανάλογα με το κοινό στο οποίο απευθύνεται.

|Θέλω να ξεχωρίσω :                                      |Μέλος ΠΣΔ|Συγκεκρι μένο άτομο/ υπηρεσία|Μέλη εκτός ΠΣΔ / Δημόσια πρόσβαση|θέλω να έχω δυνατότητα tracking|Ομάδα ατόμων (ΠΣΔ mail list)|Περιορισμός αριθμού καταχωρήσεων|
|:-------------------------------------------|:--------|:---------|:--------|:-----|:---------|:---------|
| * Webforms Auth module (Master Password) (1)|      |            |   NΑΙ     |   | NΑΙ(5) ||
| * Submission access (2)  |   NΑΙ   |            |        |   |         ||
| * Webforms Participants module(3)|      |NΑΙ|NΑΙ|NΑΙ |||
| * Per user submission limit (4)|      |            |        |   |         |NΑΙ|
| * Captcha (6)|      |            | NΑΙ       |   |  NΑΙ       ||
| * Unique Πεδίο με προεπιλεγμένη τιμή (7) |      |            |        |   |         |ΝΑΙ|


(1) Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings > Protect this form :
Ορίζουμε έναν κεντρικό κωδικό για την **συγκεκριμένη φόρμα** Webforms Auth module (Master Password)

(2)   Φόρμα δημόσια ή μόνο για μέλη του ΠΣΔ : Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings > Submission access/Ρόλοι που θα μπορούν να υποβάλλουν αυτή την webform   (απαιτεί το Login CAS + Assign role) 
Μερικές επιλογές είναι:
- α).**πιστοποιημένος χρήστης**: οποιοςδήποτε χρήστης έχει κώδικό για στο σύστημα (πχ μέλος ΠΣΔ ,ή απλός χρήστης)
- β) **ανώνυμος χρήστης**: απλός επισκέπτης/guest/οποιοσδήποτε γνωρίζει το URL. 
- γ) ΔΙΕΥΘΥΝΣΗ  **ΔIΔΕ /ΔΙΠΕ , ΠΔΕ** . Εδώ έχετε και την επιλογή να επιτρέψετε
   να συμπληρώνουν την φόρμα ΜΟΝΟ δ/σεις εκπαίδευσης ή περιφερειακές   
   δ/σεις.

(3) Webform participants: Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> Participants Settings για ενεργοποίηση. Έπειτα : συγκεκριμένη φόρμα > Webforms>participants-codes Participants Reminder Mail : απο εδώ δίνουμε μια λίστα με τα μαιλ (paste) των participants που θελουμε να συμπληρώσουν την φόρμα πατάμε το κουμπί "generate". Θα δημιουργηθεί ένας κωδικός/token ανά email.
Έπειτα : συγκεκριμένη φόρμα > Webforms>Participants Reminder Mail : Εδώ μπορούμε να δούμε ποια email έχουν κάνει είσοδο στο σύστημα μας. Το κουμπί "αποστολή reminder email" θα στείλει μαιλ σε όλους τους συμμετέχοντες που ΔΕΝ συμπλήρωσαν την φόρμα (στήλη used?=όχι)..

(4) Όριο υποβολών/submit ανα χρήστη - Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings >Per user submission limit : Limit the number of submissions per user. A user is identified by their user login if logged-in, or by their IP Address and Cookie if anonymous. Use of cookies may be modified in the global Webform settings.

(5) Ομάδα ατόμων από λίστα : μπορούμε με χρήση mailing list να στείλουμε τον κεντρικό κωδικό/master password σε συγκεκριμένη ομάδα αποδεκτών. Πχ στέλνουμε μαιλ στο gym@sch.gr -δηλ. σε όλα τα γυμνάσια- με το master password. Η δυνατότητα αυτή δεν μπορεί να χρησιμοποιηθει για να κάνουμε tracking το ποιοι ΔΕΝ συμπλήρωσαν την φόρμα (δηλαδή δεν μπορεί να χρησιμοποιηθεί σε συνδυασμό με το Webform participants.

(6) Captcha : ενεργοποιούμε την επιλογή αυτή για την συγκεκριμένη φόρμα ως εξής : Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> form settings > SPAM Prevention > Τσεκάρετε το "Enable Captcha" . Αν θέλουμε να αλλάξουμε τον τύπο captcha μπορούμε από την παραμετροποίηση (http://forms-server/admin/config/people/captcha)

(7) Επιλέγουμε την συγκεκριμένη φόρμα > Webforms> Επιλέγετε : Προσθήκη πεδίου με webform>συστατικά φόρμας>"Πεδίο"> προεπιλεγμένη τιμή [current-user:cas:name] >Unique : Εξασφαλίζουμε ότι ο χρήστης με το συγκεκριμένο Username δεν θα κάνει δεύτερη καταχώρηση.

Πως λειτουργεί ο περιορισμός Participants: Βπέπουμε από τον παραπάνω πίνακα τις δυνατότητες που θέλουμε και ενεργοποιούμε τις επιλογές αυτές για στην συγκεκριμένη φόρμα.


(*) Για συντομία για τις ρυθμίσεις μιας συγκεκριμένης φόρμας, μπορείτε να γράψετε (ενώ είστε συνδεδεμένοι σαν διαχειριστές) το URL [http://forms-server.minedu.gov.gr/node/(NODE ID)/webform/configure](http://forms.minedu.gov.gr/node/%28NODE%20ID%29/webform/configure) 
