== Installation ==
Follow these steps to install and set up the tools in this repository.

=== Clone the Repository ===
Execute the following commands in your terminal:
<pre>
git clone https://github.com/yourusername/NextSightOSINT.git
cd NextSightOSINT
</pre>

=== Install Dependencies ===
Use pip to install the required Python libraries:
<pre>
pip install -r requirements.txt
</pre>

=== Optional Configuration ===
If the tools require API keys (e.g., the Have I Been Pwned API for breach checks), store them securely in a `.env` file. Example:
<pre>
HIBP_API_KEY=your_api_key_here
</pre>
