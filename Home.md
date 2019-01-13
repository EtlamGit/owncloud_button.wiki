To move the login button of ownCloud below the credential forms, these two changes are necessary:
* `core/login.php`: split the two groups into three
* `core/styles.css`: fix style to render button as normal button
