Any of these variables can go in your map's gsc file in the main function.

`
	level.default_laststandpistol 		= GetWeapon( "pistol_standard" ); //Weapon
	level.default_solo_laststandpistol	= GetWeapon( "pistol_standard_upgraded" ); //Weapon
	level.laststandpistol				= level.default_laststandpistol; //Weapon
	level.start_weapon					= level.default_laststandpistol; //Weapon
	level.first_round					= true;	//Boolean
	level.start_round					= GetGametypeSetting( "startRound" ); //Int
	level.round_number					= level.start_round;  //Int
	level.headshots_only				= GetGametypeSetting( "headshotsonly" ); //Boolean
	level.player_starting_points 		= level.round_number * 500; //Int
`