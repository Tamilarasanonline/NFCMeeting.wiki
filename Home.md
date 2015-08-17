Android UI App
1. Login & Hold the User credential
2. NFC 
	2.1 On read invalid NFC Tag : In Valid Tag identified.
	2.2 On read Valid NFC Tag : 
			2.2.1 Show Meeting Room Name in UI.
			2.2.2 Call service to know  Room availability for the Room at the given time.
				Room Available [ Green] / Room Already occupied.
	2.3 On Book button click.
			2.3.1 Booking success acknowledge.
			2.3.2 If failed ,Booking failure message.

3. Web Application for Service
	3.1. User Service :
		3.1.1 Add/ Update /Delete Users
		3.1.2 Authenticate User
	
	3.2. Meeting Room  Service 
		3.2.1 Is Valid Meeting Room
		3.2.2 Is Meeting Room available for this time
		3.2.3 get All meeting room details to specific users
		3.2.4 Suggest time for the specific meeting room
4. See all Meeting task you booked today.		

UI Options : 
Web App / Android / NFC Reader ...

Service 
Google Service / Our Custom Service / Outlook ...
`