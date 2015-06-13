# Usage Examples
## Login

	GV gv = new GV();
	gv.login(USERNAME, PASSWORD);

## List Phones
After performing the login procedure outlined above, settings (which includes phone details) can be retrieved from Google Voice.

	Settings settings = gv.fetchSettings();
	for (Phone phone : settings.getPhones()) {
		System.out.println(phone);
	}