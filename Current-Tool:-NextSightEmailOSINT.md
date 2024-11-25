== Current Tool: NextSightEmailOSINT ==

=== Overview ===
The '''NextSightEmailOSINT''' script is designed to perform comprehensive investigations on email addresses. Its functionalities include:
* '''Validation''': Checks email syntax and verifies the domain’s existence.
* '''Data Breach Check''': Queries the Have I Been Pwned (HIBP) API to check if the email address has been compromised in data breaches.
* '''Social Media Lookup''': Searches for associated accounts on platforms like Twitter, GitHub, Instagram, and Facebook.
* '''Domain WHOIS''': Retrieves registration and ownership details for the email’s domain.

=== Usage ===

==== Run the Script ====
Execute the script using the following command:
<pre>
python NextSightEmailOSINT.py
</pre>

==== Input the Email Address ====
Provide the email address you want to analyze when prompted.

==== Input the HIBP API Key ====
If required, enter your Have I Been Pwned API key. This step is optional; however, skipping it will disable the data breach check functionality.

==== View Results ====
The script will:
* Display results in the terminal.
* Save the results to an Excel file named '''osint_results.xlsx'''.
