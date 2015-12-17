f.e.

    function backoffice_set_icon_url($hook, $type, $url, $params) {

	// if someone already set this, quit
	if ($url) {
		return;
	}

	$user = $params['entity'];
	$size = $params['size'];

	$user_guid = $user->getGUID();
	$icon_time = $user->icontime;

	if (!$icon_time) {
		return "_graphics/icons/user/default{$size}.gif";
	}

	$filehandler = new ElggFile();
	$filehandler->owner_guid = $user_guid;
	$filehandler->setFilename("backoffice/{$user_guid}{$size}.jpg");

	try {
		if ($filehandler->exists()) {
			$join_date = $user->getTimeCreated();
			return "mod/backoffice/icondirect.php?lastcache=$icon_time&joindate=$join_date&guid=$user_guid&size=$size";
		}
	} catch (InvalidParameterException $e) {
		elgg_log("Unable to get Back Office icon for user with GUID $user_guid", 'ERROR');
		return "_graphics/icons/default/$size.png";
	}
    }

make proper params in

    function get_user_image_link($user_id, $get_link = true) { // move to lib !!!
	$sql_select = "SELECT name, username FROM `elgg_users_entity` WHERE guid = {$user_id}";
	$select_data = get_data_row($sql_select);
	$link = '';
	if ($get_link) $link .= '<a class="" href="http://solidaria.one/profile/'.$select_data->username.'">';
	// $link .= '<img class="" title="'.$select_data->name.'" alt="'.$select_data->name.'" src="http://solidaria.one/_graphics/icons/user/defaulttiny.gif"></a>';
	$link .= '<img class="" title="'.$select_data->name.'" alt="'.$select_data->name.'" src="http://solidaria.one/mod/profile/icondirect.php?lastcache=0&joindate=0&guid='.$user_id.'&size=tiny">';
	if ($get_link) $link .= '</a>';
	return $link;
    }
