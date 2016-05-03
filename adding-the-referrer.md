1. added elgg_register_plugin_hook_handler('register', 'user', 'backoffice_add_referrer'); // function backoffice_init() - mod/backoffice/start.php
1. created function backoffice_add_referrer($hook, $type, $result, $params) - mod/backoffice/start.php
1. created function mozz_gen_user_enc($owner_guid) - mod/backoffice/lib/backoffice.php
1. created function mozz_add_referer($user_id, $referer_id_enc) - mod/backoffice/lib/backoffice.php


