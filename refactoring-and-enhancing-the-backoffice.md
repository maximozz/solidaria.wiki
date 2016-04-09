1. created mod/backoffice/lib/backoffice.php
1. added function mozz_user_hash($user_id) returns 32 chars md5
1. provide user personal GUID (12 digits)
1. added 'user_id_enc' field int(12) to 'mozz_users' db
1. added function mozz_user_enc($user_id, $time_created) returns 12 chars

/uservalidationbyemail/emailsent --- to inspect
created backup of 'uservalidationbyemail' plugin