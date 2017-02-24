### Απαραίτητα:
* **Views**	7.x-3.14
* **Webform**	7.x-4.14
* **Chaos tools**	7.x-1.10
* **webform_participants module** 7.x-1.1d-dev (osmineduteam ) https://github.com/plirof2/webform_participants
* CAS	7.x-1.5  (Θέλει και το  phpCAS δες redmine http://ostmgmt.minedu.gov.gr/attachments/download/12/phpCAS-1.3.4.tgz
αποσυμπίεσε το στο drupal/sites/all/libraries/CAS ώστε να φαίνεται μέσα το cas.php . Μετά στο configuration του drupal CAS module (/?q=admin/config/people/cas ) βάλε σαν παράμετρο Library directory: sites/all/libraries/CAS )
* **Webform authcode**	7.x-1.1  (master password -έχει ένα bug που ενεργοποιείτα αυτόματα . Θα γίνει custom αλλαγή ΣΗΜΕΙΩΣΗ: η αλλαγή βρίσκεται εδώ :  https://github.com/plirof2/d7-webform-authcode )
* Webform Multiple	7.x-1.x-dev	Allows multiple entries per component.
* **Simple Mail**	7.x-1.1	Email functionality for Drupal, simplified. (απαιτείται από webform invitation)
* **Token**	7.x-1.6 (απαιτείται από webform invitation και (νομίζω) ότι χρειάζεται για μπαίνει αυτόματα κείμενο πχ CAS-username , usermail) 
* psd_cas_login (osminedu team)
* **Webform Report**	7.x-1.0	Allows users to create reports from webform data. (**κάνει σωστό export στο webforms multiple)**
* **CAS Attribute Tokens**	7.x-1.0-rc3+5-dev (Μας δίνει πρόσβαση σε επιπλέον token attributes LDAP,CAS)
* Node Export 7.x-3.1 : βοηθήσει να μεταφέρουμε/αντιγράφουμε/κάνουμε backup φόρμες)
* Rules	7.x-2.9 (Χρησιμοποιείται από την "αίτηση νέας φόρμας" για αποστολή email
* Editable Views	7.x-1.0-beta10 (Σε ένα view προσθέτει editable πεδία)

### ΙΣΩΣ ΧΡΕΙΑΖΟΝΤΑΙ (να μπούν μόνο αν υπάρχει dependencies):
* **d7_webform_results_access**  Ορίζει ποιοί θα έχουν πρόσβαση στα webform results (του module webform) dependencies[] = references https://github.com/plirof2/d7_webform_results_access
* **d7-editor-list** - πολλοί διαφορετικοί editors (δηλώνοντας username τους)  σε ένα node/webform -προαπαιτεί το module entityreference. https://github.com/plirof2/d7-editor-list
* Bulk Export	7.x-1.10 (chaos tools)
* Views content panes	7.x-1.10 (Chaos Tools)
* Services	7.x-3.17
* Views UI	7.x-3.14
* Webform MySQL Views	7.x-1.1+4-dev
* Webform Scheduler	7.x-1.0-beta9	(Allows webforms to have a start and end date for their submissions.)
* Webform Views Select	7.x-1.0-beta2
* Localization update	7.x-2.0
* Node Export Webform	7.x-1.0-rc4 (req Node Export : ίσως μας βοηθήσει να μεταφέρουμε φόρμες από το test στο production ... MONO για δοκιμές)
* Devel 7.x-1.5  (για testing - δημιουργεί πολλούς χρήστες , κενές webforms, nodes κτλ ) drupal.org/project/devel
* Front Page	7.x-2.4 (Allows site admins setup custom front pages for the site.)

#####Μη ενεργά:
* Webform Default Fields	7.x-4.6 (ίσως μας χρειαστεί για προκαθορισμένα πεδία σε όλες τις φόρμες -θέλει τεστ)
* Webform Limit Submissions	7.x-1.0-beta1	Close a webform on a chosen date (μάλλον το schedule είναι καλύτερο)
* Webform Locked Fields	7.x-1.0-beta1	Specify locked webform fields that cannot be modified or deleted.
* Webform Submission UUID	7.x-1.0-rc1