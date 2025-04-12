<html>
<body>
<hr>
<h2>Main API of Buoy Learning Model</h2>
<p>This is the <strong>core Flask server</strong> responsible for phishing detection using Buoy's AI-based hybrid pipeline. It accepts URLs via HTTP POST and responds with real-time prediction progress through Server-Sent Events (SSE).</p>
<p>All source code related to this API is located in the <code inline="">/app</code> directory.</p>
<hr>
<h3>Running the API Server</h3>
<p>To start the API locally, simply run the <code inline="">app.py</code> file:</p>
<pre><code class="language-python">if __name__ == "__main__":
    port = int(os.environ.get("PORT", 8050))
    app.run(host="0.0.0.0", port=port, debug=False, threaded=True)
</code></pre>
<ul>
<li>
<p><strong>Host:</strong> <code inline="">0.0.0.0</code> binds the server to all available network interfaces.</p>
</li>
<li>
<p><strong>Port:</strong> Defaults to <code inline="">8050</code>, unless overridden by the <code inline="">PORT</code> environment variable.</p>
</li>
<li>
<p><strong>Threaded:</strong> Enables concurrent request handling.</p>
</li>
<li>
<p><strong>Debug:</strong> Set to <code inline="">False</code> for production-ready behavior.</p>
</li>
</ul>
<hr>
<h3>API Endpoint: <code inline="">/buoy</code></h3>
<pre><code class="language-python"># Main API endpoint for phishing detection    
@app.route("/buoy", methods=["POST"])
def buoy():
    api_key = request.headers.get("X-API-KEY")
    if not validate_api_key(api_key):
        return ar.invalid_api_key()

    data = request.get_json()
    input_url = data.get("url")

    if not input_url:
        return ar.invalid_request()

    return predict_url_phishing(input_url, ef, ttmt)
</code></pre>
<h4>What This Does:</h4>
<ul>
<li>
<p><strong>Authorization</strong> is handled via the <code inline="">X-API-KEY</code> header.</p>
</li>
<li>
<p>Accepts a JSON body containing a single key: <code inline="">"url"</code>.</p>
</li>
<li>
<p>Validates input and triggers the phishing detection pipeline.</p>
</li>
<li>
<p>Returns a <strong>stream of events</strong> showing progress updates and final prediction.</p>
</li>
</ul>
<hr>
<h3>Testing the API Locally</h3>
<p>Use the following Python script to test the API endpoint on your local machine:</p>
<pre><code class="language-python">import requests
import dotenv
import os

dotenv.load_dotenv()

API_URL = "http://127.0.0.1:8050/buoy"
API_KEY = os.getenv("BUOY_API_KEY")  # Store your API key in a .env file
payload = {"url": "https://www.google.com"}

headers = {
    "Content-Type": "application/json",
    "X-API-KEY": API_KEY
}

with requests.post(API_URL, json=payload, headers=headers, stream=True) as response:
    for line in response.iter_lines():
        if line:
            print(line.decode('utf-8'))  # Print each streamed event
</code></pre>
<hr>
<h3>Example SSE Response Stream</h3>
<p>When a URL is submitted, the API streams a sequence of status messages to track its progress. Below is an example output from the <code inline="">iter_lines()</code> loop:</p>
<pre><code>data: {"status": "Fetching webpage details...", "response": null, "timestamp": "2025-04-12T12:00:01"}

data: {"status": "Tokenizing URL...", "response": null, "timestamp": "2025-04-12T12:00:02"}

data: {"status": "Extracting features...", "response": null, "timestamp": "2025-04-12T12:00:02"}

data: {"status": "Making prediction...", "response": null, "timestamp": "2025-04-12T12:00:03"}
</code></pre>
<hr>
<h3>Final Response: Phishing Prediction</h3>
<p>Once all steps are completed, the final streamed event includes the prediction result and metadata:</p>
<pre><code class="language-json">data: {
  "status": "Done",
  "response": {
    "final_url": "https://www.google.com/",
    "hostname": "www.google.com",
    "ip_address": "142.251.220.228",
    "certificate": {
      "issuer": { "O": "Google Trust Services" },
      "subject": { "CN": "www.google.com" }
    },
    "hosting_provider": "Google LLC",
    "predicted_class": "Legit",
    "confidence_phishing": 0.14,
    "confidence_legit": 0.85
  },
  "timestamp": "2025-04-12T12:00:04"
}
</code></pre>
<h3>Prediction Breakdown:</h3>
<ul>
<li>
<p><code inline="">predicted_class</code>: <code inline="">"Legit"</code> or <code inline="">"Phishing"</code></p>
</li>
<li>
<p><code inline="">confidence_legit</code> and <code inline="">confidence_phishing</code>: Probabilities returned by the hybrid model</p>
</li>
<li>
<p><code inline="">final_url</code>: After following redirects (if any)</p>
</li>
<li>
<p><code inline="">hostname</code> and <code inline="">ip_address</code>: Useful for forensic or audit logging</p>
</li>
<li>
<p><code inline="">certificate</code>: SSL certificate details for additional trust signals</p>
</li>
</ul>
<hr>
<h3>Related Files</h3>

File | Purpose
-- | --
app/app.py | Main Flask server logic
app/api_response.py | Contains helper modules for response formatting.
app/extract_feature.py | Contains helper functions to scrape the contents of a url given.
app/fetch_database.py | Contains functions to check for presence in Google Safe-Search, and Phishtank before going into the model.
app/ttm_tokenizer.py | Contains tokenization logic.
.env | Stores sensitive config like BUOY_API_KEY
requirements.txt | All Python package dependencies


<hr>
</body>
</html>